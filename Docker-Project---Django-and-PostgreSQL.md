# Summary
For this project, I created docker containers that run PostgreSQL and Django. This page is to serve as a build document, following the exacts steps that I took to build this projects and get it running properly.

## What is Django
Django is a python-based web framework that allows for the creation of websites in a secure fashion. Django allows for administrative management and permission setting capabilities.

## What is PostgreSQL
PostgreSQL is a database. It is a back-end database and in this lab, it is used as the database for Django

## Prerequisites
- Have python installed
- Have docker installed
- Have docker-compose installed

## Project Steps
### Creating the Project Directory and Beginning Files
1. Create a directory for the project: ```mkdir ./Django-PostgreSQL/```

2. Enter the newly created project directory: ```cd Django-PostgreSQL```

3. Create and edit a file called _Dockerfile_: ```vi Dockerfile```
>  Use the configuration provided [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/Dockerfile) for Dockerfile
4. Create and edit a file called _requrements.txt_: ```vi requirements.txt```
> Use the configuration provided [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/requirements.txt) for requirements.txt
5. Create and edit a file called _docker-compose.yml_: ```vi docker.compose-yml```
> Use the configuration provided [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/docker-compose.yml) for docker-compose.yml

### Creating the Django Project Container
1. Create a Django project using the command ```docker-compose run web django-admin startproject Django-PostgreSQL .```
> After running this command there should be more files and a new directory in your root project directory
2. There should be a folder inside the main project directory called Django-PostgreSQL. Enter that directory using ```cd Django-PostgreSQL```.
3. Edit the settings.py file, using ```vi settings.py```
4. Find the databases section and fill it with the following information:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'postgres',
        'HOST': 'db',
        'PORT': 5432,
    }
}
```
The full settings.py file is located [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/Django_PostgreSQL/settings.py)

5. Check for file changes using the command ```docker-compose run web python manage.py makemigrations```. You should see "no changes detected" as an output.
6. Type the command ```docker-compose run web python manage.py makemigrations``` to apply changes.

7. Navigate to the settings.py file once more and find the "ALLOWED_HOSTS" variable. Inside the brackets, enter the IP address of the host system. It should look similar to the example below
```
ALLOWED_HOSTS = ['10.0.5.12']
```

### Running the Docker Project
1. Navigate back to the root directory: ```cd ..```
2. From the root project directory run the command, ```docker-compose up``` to start the docker image. To stop the running container, input CTRL-C

Note: An alternative command to use here is ```docker-compose start```. Using start lets you freely use the host system while the container is running. To stop the running docker containers, use the command ```docker-compose stop```

3. While the docker containers for Django and Postgres are running, go to a web browser on a remote system and enter the ip address of the host system which the docker containers are on, along with the port the Django container is listening on to see the default Django web page. You can double check the port using the command ```docker ps```

Ex: https://10.0.5.12:8000

4. Finally, back on the host system, add an admin user for Django using the command ```docker exec -it CONTAINER_ID python manage.py createsuperuser```, while the docker containers are running, and replace CONTAINER_ID with the container ID that is displayed by ```docker ps```. You will be prompted to enter credentials. 

5. Go back to the browser on the remote system and add /admin to the end of the URL.

Ex. https://10.0.5.12:8000/admin

You should now be on the admin login.

6. Login using the credentials you entered in step 4 of this section. You should see a users and groups manager if done successfully.

CONGRATULATIONS! You have successfully containerized Django and PostgreSQL


### Adding a Webpage for Django
1. Make sure your docker containers are not running: ```docker-compose stop```
2. From the project root directory, run the command ```python manage.py startapp hello_world``` to create a Django app called hello_world
This creates a directory called "hello_world", which contains several files
3. Edit the settings.py file once and navigate to the INSTALLED_APPS list. Add 'hello_world' to the list. It should look similar to this:
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'hello_world',
]
```
4. Navigate to the hello_world directory
5. Edit the veiws.py file so the file looks like this:
```
from django.shortcuts import render

# Create your views here.
def hello_world(request):
    return render(request, 'hello_world.html', {})
```
[HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/hello_world/views.py) is a link to the views.py file

6. Create a templates directory within the hello_world directory
7. In the templates directory, create a file called hello_world.html and edit it to contain HTML code for a webpage. An example HTML file can be found [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/hello_world/templates/hello_world.html)

8. Navigate back to the Django project directory within the root project directory. It should be Django_PostgreSQL/Django_PostgreSQL/
9. Edit the urls.py file to include URL configuration for the hello_world app. The file should look like this:
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('hello_world.urls')),
]
```
[HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/Django_PostgreSQL/urls.py) is a link to the urls.py file

10. Navigate back to the root project directory
11. Start the docker containers: ```docker-compose start```
12. On the remote system browse to the IP address of the host system, using the port that Django is listening on. You should now see your newly created web page instead of the default Django page.

If you've made it here, then CONGRATULATIONS!!!! You have successfully completed the project!!














