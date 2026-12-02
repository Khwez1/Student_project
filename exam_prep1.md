# MOCK ASSESSMENT – PAPER 3

## Complete Answer

---

# PART 1 – SCENARIO INTERPRETATION

## Question 1

### a) Identify TWO API request inputs. (2)

Two API request inputs are:

1. `resource_name`
2. `monthly_cost`

Other valid inputs from the example request include `region` and `status`.

---

### b) Identify TWO stored database values the system uses to track billing records. (2)

Two stored database values are:

1. `resource_name`
2. `monthly_cost`

Other valid answers include `region`, `status`, `created_at`, and `id`.

---

### c) Name the database table and explain what records it stores. (4)

The database table/model is called **BillingRecord**.

It stores billing records for infrastructure resources managed by Backspace Technologies. Each record contains information such as the resource name, target region, operational status, monthly cost, and the date and time the record was created.

The table allows administrators to track infrastructure resources and their associated monthly expenditure.

---

### d) State THREE business rules or validation checks required before saving a billing record. (6)

Three required checks are:

1. **Required fields must be present.**
   The request must contain the required fields such as `resource_name`, `region`, `status`, and `monthly_cost`.
2. **Monthly cost must be greater than zero.**
   A value of `0` or a negative value must be rejected.
3. **Resource names must be unique.**
   Two billing records cannot use the same resource name.

The user must also be authenticated before creating a billing record.

---

### e) Explain how advanced API query parameters (filtering and sorting) assist administrators in auditing cloud expenditure. (3)

Filtering allows administrators to narrow billing records to specific criteria, such as a particular region.

For example:

``` text
/api/billing/?region=eu-west-1
```

This allows an administrator to view only resources operating in the `eu-west-1` region.

Sorting allows administrators to order records by values such as monthly cost. For example:

``` text
/api/billing/?ordering=-monthly_cost
```

This displays the most expensive resources first, making it easier to identify large expenses and investigate unusual cloud spending.

---

### f) Give ONE example of a success response status code/message and ONE example of an error response. (3)

**Successful creation:**

``` http
HTTP 201 Created
```

``` json
{
    "message": "Billing record created successfully."
}
```

**Invalid request:**

``` http
HTTP 400 Bad Request
```

``` json
{
    "monthly_cost": [
        "Monthly cost must be greater than zero."
    ]
}
```

The paper specifically identifies `201 Created` and `400 Bad Request` as examples of appropriate responses.

---

# PART 2 – CORE TECHNICAL IMPLEMENTATION

# Question 2

## a) Database Setup \& Configuration (6)

### MySQL configuration

In `settings.py`, environment variables can be used to configure the MySQL database:

``` python
import os

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": os.environ["DB_HOST"],
        "PORT": os.environ.get("DB_PORT", "3306"),
    }
}
```

Example `.env`:

``` env
DB_NAME=backspace_billing
DB_USER=backspace_user
DB_PASSWORD=secure_password
DB_HOST=mysql
DB_PORT=3306
```

This prevents database credentials from being hard-coded directly into the Django source code.

---

## BillingRecord model

The paper specifies the following BillingRecord fields:

- `id`
- `resource_name`
- `region`
- `status`
- `monthly_cost`
- `created_at`

A suitable model is:

``` python
from django.db import models


class BillingRecord(models.Model):
    STATUS_CHOICES = [
        ("ACTIVE", "Active"),
        ("SUSPENDED", "Suspended"),
        ("PENDING", "Pending"),
    ]

    resource_name = models.CharField(max_length=255, unique=True)
    region = models.CharField(max_length=100)
    status = models.CharField(
        max_length=20,
        choices=STATUS_CHOICES
    )
    monthly_cost = models.DecimalField(
        max_digits=12,
        decimal_places=2
    )
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.resource_name
```

The migrations would then be created and applied with:

``` bash
python manage.py makemigrations
python manage.py migrate
```

---

# b) API Endpoint \& ViewSet (6)

## Serializer

A serializer can be used to validate incoming data:

``` python
from rest_framework import serializers
from .models import BillingRecord


class BillingRecordSerializer(serializers.ModelSerializer):

    class Meta:
        model = BillingRecord
        fields = [
            "id",
            "resource_name",
            "region",
            "status",
            "monthly_cost",
            "created_at",
        ]

    def validate_monthly_cost(self, value):
        if value <= 0:
            raise serializers.ValidationError(
                "Monthly cost must be greater than zero."
            )

        return value

    def validate_resource_name(self, value):
        if BillingRecord.objects.filter(
            resource_name=value
        ).exists():
            raise serializers.ValidationError(
                "Resource name must be unique."
            )

        return value
```

Django's `unique=True` on the model also provides database-level uniqueness protection, while the serializer gives the API a clear validation response.

---

## ViewSet

The paper specifically requires a `BillingRecordViewSet` inheriting from `viewsets.ModelViewSet`.

``` python
from rest_framework import viewsets
from rest_framework.permissions import IsAuthenticated

from .models import BillingRecord
from .serializers import BillingRecordSerializer


class BillingRecordViewSet(viewsets.ModelViewSet):
    serializer_class = BillingRecordSerializer
    permission_classes = [IsAuthenticated]

    def get_queryset(self):
        return BillingRecord.objects.filter(
            organization=self.request.user.organization
        )
```

### Important assumption

The exam requires records to be scoped to the authenticated user's **organization**, but the provided database structure does not explicitly show an `organization` field.

Therefore, the implementation above assumes that your actual project has an organization relationship, for example:

``` python
organization = models.ForeignKey(
    Organization,
    on_delete=models.CASCADE
)
```

If your academy's existing project already has an organization/tenant model, use that model instead.

---

## Filtering, searching and sorting

The view can use Django REST Framework's filtering backends:

``` python
from django_filters.rest_framework import DjangoFilterBackend
from rest_framework import filters


class BillingRecordViewSet(viewsets.ModelViewSet):
    serializer_class = BillingRecordSerializer
    permission_classes = [IsAuthenticated]

    filter_backends = [
        DjangoFilterBackend,
        filters.SearchFilter,
        filters.OrderingFilter,
    ]

    filterset_fields = ["region", "status"]

    search_fields = ["resource_name"]

    ordering_fields = [
        "monthly_cost",
        "created_at",
        "resource_name",
    ]

    def get_queryset(self):
        return BillingRecord.objects.filter(
            organization=self.request.user.organization
        )
```

This supports requests such as:

``` text
/api/billing/?region=eu-west-1
```

``` text
/api/billing/?search=Prod-K8s
```

``` text
/api/billing/?ordering=-monthly_cost
```

---

## Page-number pagination

The requirement also specifies page-number pagination.

In `settings.py`:

``` python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS":
        "rest_framework.pagination.PageNumberPagination",

    "PAGE_SIZE": 10,
}
```

Administrators can then request:

``` text
/api/billing/?page=2
```

---

# c) Business Logic \& Security (10)

## IDOR protection

IDOR occurs when a user can access another user's or organization's records simply by changing an ID in the URL.

For example, imagine:

``` text
/api/billing/10/
```

belongs to Organization A.

If a user from Organization B can request:

``` text
/api/billing/10/
```

and receive that record, the API has an IDOR vulnerability.

The solution is to restrict the queryset:

``` python
def get_queryset(self):
    return BillingRecord.objects.filter(
        organization=self.request.user.organization
    )
```

Because DRF's detail operations work from the ViewSet's queryset, a user will only be able to retrieve, modify, or delete records belonging to their organization.

This is exactly why the paper requires `get_queryset()` to scope records to the authenticated user's organization.

---

## Monthly cost validation

The serializer validates the monthly cost:

``` python
def validate_monthly_cost(self, value):
    if value <= 0:
        raise serializers.ValidationError(
            "Monthly cost must be greater than zero."
        )

    return value
```

Therefore:

``` json
{
    "monthly_cost": -500
}
```

would be rejected with:

``` http
400 Bad Request
```

---

## Resource name uniqueness

The model should define:

``` python
resource_name = models.CharField(
    max_length=255,
    unique=True
)
```

The serializer can additionally provide a clear API-level validation message:

``` python
def validate_resource_name(self, value):
    if BillingRecord.objects.filter(
        resource_name=value
    ).exists():
        raise serializers.ValidationError(
            "Resource name must be unique."
        )

    return value
```

---

# d) Asynchronous Task Trigger (5)

The paper requires a Celery background task and a DRF endpoint that queues an audit report and returns `202 Accepted`.

## Celery task

`tasks.py`:

``` python
from celery import shared_task


@shared_task
def generate_billing_audit():
    records = BillingRecord.objects.all()

    total = sum(
        record.monthly_cost
        for record in records
    )

    print(
        f"Billing audit completed. "
        f"Total monthly cost: {total}"
    )

    return str(total)
```

The actual audit could obviously be more sophisticated, but this demonstrates the asynchronous operation.

---

## API endpoint

``` python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from rest_framework.permissions import IsAuthenticated

from .tasks import generate_billing_audit


class BillingAuditView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request):
        task = generate_billing_audit.delay()

        return Response(
            {
                "message": "Billing audit queued successfully.",
                "task_id": task.id,
            },
            status=status.HTTP_202_ACCEPTED,
        )
```

The important part is:

``` python
generate_billing_audit.delay()
```

Instead of performing the audit during the HTTP request, Celery sends the task to the broker, RabbitMQ.

The API can immediately return:

``` http
202 Accepted
```

This prevents a long-running billing audit from blocking the HTTP request.

---

# e) Code Quality \& Responses (3)

The implementation uses:

- Clear HTTP status codes such as `201`, `400`, and `202`.
- Descriptive names such as `BillingRecordSerializer`, `BillingRecordViewSet`, and `generate_billing_audit`.
- Separate files for models, serializers, views and tasks.

Example successful response:

``` json
{
    "id": 1,
    "resource_name": "Prod-K8s-Cluster",
    "region": "eu-west-1",
    "status": "ACTIVE",
    "monthly_cost": "1250.00",
    "created_at": "2026-11-19T10:30:00Z"
}
```

---

# PART 3 – TESTING \& EVIDENCE

# Question 3

## a) Successful API Test (5)

The request can be made using Postman, Swagger or curl.

### Request

``` http
POST /api/billing/
Content-Type: application/json
Authorization: Bearer <token>
```

Body:

``` json
{
    "resource_name": "Prod-K8s-Cluster",
    "region": "eu-west-1",
    "status": "ACTIVE",
    "monthly_cost": 1250.00
}
```

### Expected response

``` http
201 Created
```

``` json
{
    "id": 1,
    "resource_name": "Prod-K8s-Cluster",
    "region": "eu-west-1",
    "status": "ACTIVE",
    "monthly_cost": "1250.00"
}
```

For the actual exam, take a screenshot of the request and the response from Postman/Swagger/curl.

---

# b) Database Before/After Records (5)

### Before the request

The database contains no record for `Prod-K8s-Cluster`.

Example:

``` text
BillingRecord
-----------------------------------------
id | resource_name | monthly_cost
-----------------------------------------
```

### After the request

The record should appear:

``` text
BillingRecord
-------------------------------------------------------
id | resource_name       | region    | monthly_cost
-------------------------------------------------------
1  | Prod-K8s-Cluster    | eu-west-1 | 1250.00
```

The important evidence is showing that the successful API request actually created a database record.

---

# c) Rejected API Test (5)

The request should contain a negative monthly cost.

### Request

``` http
POST /api/billing/
Content-Type: application/json
Authorization: Bearer <token>
```

``` json
{
    "resource_name": "Invalid-Resource",
    "region": "eu-west-1",
    "status": "ACTIVE",
    "monthly_cost": -500.00
}
```

### Expected response

``` http
400 Bad Request
```

``` json
{
    "monthly_cost": [
        "Monthly cost must be greater than zero."
    ]
}
```

This demonstrates that invalid billing data is rejected before the record is saved.

---

# d) Automated DRF Test (5)

An `APITestCase` can test the negative monthly cost rule automatically.

``` python
from django.contrib.auth import get_user_model
from rest_framework.test import APITestCase
from rest_framework import status

from .models import BillingRecord


User = get_user_model()


class BillingRecordTests(APITestCase):

    def setUp(self):
        self.user = User.objects.create_user(
            username="admin",
            password="password123"
        )

        self.client.force_authenticate(
            user=self.user
        )

    def test_negative_monthly_cost_rejected(self):
        data = {
            "resource_name": "Invalid-Resource",
            "region": "eu-west-1",
            "status": "ACTIVE",
            "monthly_cost": -500,
        }

        response = self.client.post(
            "/api/billing/",
            data,
            format="json"
        )

        self.assertEqual(
            response.status_code,
            status.HTTP_400_BAD_REQUEST
        )

        self.assertIn(
            "monthly_cost",
            response.data
        )

        self.assertEqual(
            BillingRecord.objects.count(),
            0
        )
```

Run the test with:

``` bash
python manage.py test
```

Expected result:

``` text
Ran 1 test

OK
```

Again, **the exam evidence should be your actual terminal output**, rather than simply writing `OK`.

---

# PART 4 – SYSTEM DESIGN \& REFLECTION

# Question 4

## a) Briefly describe the step-by-step execution flow when the API receives a billing record creation request and queues background tasks. (4)

The execution flow is:

1. The administrator sends an authenticated `POST` request to `/api/billing/`.
2. Django/DRF authenticates the user and the serializer validates the submitted data, including required fields, uniqueness of the resource name and positive monthly cost.
3. If validation succeeds, the `BillingRecord` is saved to MySQL and the API returns `201 Created`.
4. When an audit is requested, the API calls the Celery task using `.delay()`. Celery sends the task through RabbitMQ to a worker, which processes the billing audit asynchronously. The API immediately returns `202 Accepted`.

The asynchronous design prevents a potentially long billing audit from making the HTTP request wait for completion.

---

## b) Explain why tenant-based query filtering (`get_queryset()`) is critical for preventing IDOR vulnerabilities. (2)

Tenant-based filtering ensures that users can only access records belonging to their own organization.

Without filtering, a malicious user could change an object ID in a URL and potentially retrieve another organization's billing information.

For example:

``` text
/api/billing/25/
```

must only return record `25` if that record belongs to the authenticated user's organization.

Therefore:

``` python
def get_queryset(self):
    return BillingRecord.objects.filter(
        organization=self.request.user.organization
    )
```

helps prevent unauthorized cross-tenant access.

---

## c) Identify ONE limitation of your system architecture. (2)

One limitation is that the system depends on multiple services: Django, MySQL, RabbitMQ and Celery.

If RabbitMQ or the Celery worker becomes unavailable, asynchronous billing audits cannot be processed even though the main Django API may still be running.

This increases deployment and monitoring complexity compared with a simple synchronous application.

---

## d) Suggest ONE simple improvement for production containerization or secret management. (2)

A simple production improvement would be to store sensitive configuration such as database passwords, Django's `SECRET_KEY`, and RabbitMQ credentials in environment variables or a dedicated secrets manager instead of placing them directly in source code.

For example:

``` env
SECRET_KEY=<secret>
DB_PASSWORD=<secret>
CELERY_BROKER_URL=<secret>
```

Docker Compose can then inject these values into the Django container.

This reduces the risk of accidentally committing credentials to Git.
