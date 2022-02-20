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
1. Create a directory for the project: 
> ```mkdir ./Django-PostgreSQL/```
2. Enter the newly created project directory:
>  ```cd Django-PostgreSQL```
3. Create and edit a file called _Dockerfile_: 
> ```vi Dockerfile```
>>  Use the configuration provided [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/Dockerfile) for Dockerfile
4. Create and edit a file called _requrements.txt_: ```vi requirements.txt```
>> Use the configuration provided [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/requirements.txt) for requirements.txt
5. Create and edit a file called _docker-compose.yml_: ```vi docker.compose-yml```
>> Use the configuration provided [HERE](https://github.com/Zacham17/SYS265-SP2022/blob/main/docker_project/Django_PostgreSQL/docker-compose.yml) for docker-compose.yml


