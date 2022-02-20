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

5. Run the
6. Check for file changes using the command ```docker-compose run web python manage.py makemigrations```. You should see "no changes detected" as an output.
7. Type the command ```docker-compose run web python manage.py makemigrations``` to apply changes.

8. Navigate to the settings.py file once more and find the "ALLOWED_HOSTS" variable. Inside the brackets, enter the IP address of the host system. It should look similar to the example below
```
ALLOWED_HOSTS = ['10.0.5.12']
```

### Running the Docker Project
13. From the root project directory run the command, ```docker-compose up``` to start the docker image. To stop the running container, input CTRL-C

Note: An alternative command to use here is ```docker-compose start```. Using start lets you freely use the host system while the container is running. To stop the running docker containers, use the command ```docker-compose stop```

14. While the docker containers for Django and Postgres are running, go to a web browser and enter the ip address of the host system which the docker containers are on, along with the port the Django container is listening on to see the default Django web page.
Ex: https://10.0.5.12:8000

15. 










