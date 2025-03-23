Here we'll share knowledge regarding the backend development:

We'll share items like:
- Initial setup steps
- Most useful videos/links/articles/etc used to develop the REST API
- Troubleshooting scenarios

# Initial setup steps

For the initial setup of the Django project, we only considered the `Django` and `Django REST framework` dependencies to start with. As we continue with the development of the app, we'll add more dependencies to handle database interactions, encryption, environment variables, etc.

That said, for the initial setup within the `backend` directory, we performed the following steps:

1. Create a virtual environment (will create a `.venv` directory):
```
python3 -m venv .venv
```
2. Activate the virtual environment
```
source .venv/bin/activate
```
3. To check if your virtual environment is activated (the `.venv` folder must be in the path)
```
which python
```
4. To deactivate the virtual environment (not needed right now), run the following command:
```
deactivate
```
5. With the virtual environment activated, install `django` and `djangorestframework` dependencies:
```
pip install django
pip install djangorestframework
```
5. Generate a `requirements.txt` file (will automatically consolidate all installed dependencies with pip):
```
pip freeze > requirements.txt
```
6. With dependencies installed in the virtual environment, create a new Django project (a directory `ventorymgmt` will be created)
```
django-admin startproject ventorymgmt
```
9. Go to the new `ventorymgmt` directory:
```
cd ventorymgmt
```
10. Within this directory, we'll create a new Django app called `api`:
```
python manage.py startapp api
```
11. Next, we need to connect our Django app (`api`) with our Django project (`ventorymgmt`). Thus, within the `ventorymgmt` directory, in the `settings.py` file, in the `INSTALLED_APPS` array, add the values `api` and `rest_framework` to the end of the array. The first one is the name of our app and the 2nd is the Django framework to develop REST APIs.
12. Since we're building a REST API, we'll create a test HTTP response when running our project. So, in the `~/backend/ventorymgmt/api/views.py` file, add the following code:
```
from rest_framework.response import Response
from rest_framework.decorators import api_view

# GET method that will return mock data
@api_view(['GET'])
def get_data(request):
    sample_data = {'name': 'Ventory Management app', 'year': 2025}
    return Response(data=sample_data)
```

13. In the `~/backend/ventorymgmt/api/` directory, create a file named `urls.py`:
```
touch urls.py
```
14. In the recently created file `urls.py`, add the following code:
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.get_data)
]
```
15. In the `~/backend/ventorymgmt/ventorymgmt/urls.py` file, we'll connect our method created within our `api` app to our project's main URLs. Thus, update the code in that file to look like this:
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('api.urls')),
]
```
16. With the initial setup completed, we must run our project. Thus, in the `~/backend/ventorymgmt/` directory (at the level of the `manage.py` file is), run the following command:
```
python manage.py runserver
```
17. From the previous step, we go to `http://127.0.0.1:8000/` in a browser, and we should see a formatted HTTP response in the browser.

# Initial setup videos

## Test endpoint implementation
- Video link: https://youtu.be/cJveiktaOSQ?si=plwiwVcgmc1YAckm
- From minute 1:20 to 4:00, we got the implementation for the initial test endpoint.

## Initial Django project structure
- Video link: https://youtu.be/NoLF7Dlu5mc?si=ND0b181zPTxwkuEe
- From minute 0:00 to 5:20, we got the initial idea for the Django app structure
