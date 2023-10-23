This lab explores how OAuth works. This lab focuses on implementation of OAuth Applications through GitHub to be used locally on a system, as well as on an AWS EC2 Instance.

# OAuth Test App
The following steps will outline how to create an OAuth App in GitHub and access it through a web application locally on the xubuntu-WAN virtual machine.

## Creating an OAuth “Test” App in GitHub
An OAuth app can be created in Github in Settings -> Developer Settings. 

- I created a new OAuth App with the settings shown in the screenshot below:<br>
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/ef3913ca-8abf-49c6-944b-ec17711d3765)
<br>

## Test Environment Setup
The xubuntu-WAN system will be used to test the "test" OAuth Application. A flask web application will be used. The following steps outline the process of setting up the environment:

1. Run the following commands to install necessary packages:
  - ```apt update```
  - ```apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev```
  - ```apt install python3.10-venv```

2. Run the following command to install python package virtualenv
  - ```pip3 install virtualenvwrapper```

3. Customize the flask app by following these steps:
  1. test


# OAuth Prod App
The following steps will outline how to create an OAuth App in GitHub and access it through a web application that is hosted on an AWS EC2 Ubuntu Instance.