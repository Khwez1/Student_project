Section 1: True/False


1. True (IDOR occurs when object-level authorization checks are missing when accessing resources via ID).

2. False (Hardcoding secrets in version control exposes credentials regardless of the DEBUG setting).

3. True (Dockerfile builds a single image; docker-compose.yml orchestrates multi-container services).

4. False (Reversed: RabbitMQ is the message broker; Celery is the distributed task queue/worker framework).

5. True (Celery Beat acts as the cron-like scheduler for periodic tasks).

Section 2: Multiple Choice


1. b (Django ORM parameterizes queries, neutralizing SQL injection payloads)

2. b (CI pipelines automate builds and tests on PRs to prevent broken code from merging)

3. b (Gunicorn is a production WSGI server designed for concurrency and stability)

4. b (Exchanges receive messages from producers and route them to queues)

5. a (Offloading prevents heavy tasks from blocking web workers and timing out HTTP requests)

Section 3: Matching 1 - B, 2 - A, 3 - D, 4 - C, 5 - E


Section 4: Short Answer Concepts


1. Authentication verifies who the user is (e.g., validating a JWT or Token), whereas Permissions determine what that authenticated user is allowed to do or access.

2. Exposing raw stack traces, table names, or SQL errors leaks internal architecture details that attackers can use to craft targeted exploits (such as SQL injection or path traversal).

3. A Docker Image is a read-only template/blueprint containing the application code, runtime, and dependencies; a Docker Container is a live, running instance created from that image.

4. collectstatic gathers all static assets (CSS, JS, images for Django Admin/DRF browsable API) from individual apps into a single STATIC_ROOT directory so a web server (like Nginx or WhiteNoise) can serve them efficiently in production.

5. The DRF endpoint calls .delay() / .apply_async() on a task, serializing the task message and sending it to a RabbitMQ exchange -> RabbitMQ routes the message into a queue -> an available Celery Worker pulls the message from the queue and executes the Python function in the background.

Section 5: Practical Solution Code


devices/serializers.py


Python

from rest_framework import serializers

from .models import Device



class DeviceSerializer(serializers.ModelSerializer):

class Meta:

model = Device

fields = ['id', 'serial_number', 'device_type', 'is_active', 'created_at']

read_only_fields = ['id', 'created_at']


def validate_serial_number(self, value):

if len(value) < 8:

raise serializers.ValidationError('Serial number must be at least 8 characters.')

return value

devices/views.py


Python

from rest_framework import viewsets

from .models import Device

from .serializers import DeviceSerializer



class DeviceViewSet(viewsets.ModelViewSet):

queryset = Device.objects.all()

serializer_class = DeviceSerializer

devices/urls.py

Python

from django.urls import path, include

from rest_framework.routers import DefaultRouter

from .views import DeviceViewSet


router = DefaultRouter()

router.register(r'devices', DeviceViewSet, basename='device')


urlpatterns = [

path('', include(router.urls)),

]
