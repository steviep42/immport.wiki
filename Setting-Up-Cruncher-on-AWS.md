## Running Cruncher on AWS or Google

These directions show how to run the **cruncher** application on an Ubuntu 18 instance. I picked a t2.medium instance with about 20GB of space. Ideally we will soon have a Docker image that allows users to run this locally without going to the trouble of doing the following but I wanted to capture the stuff here which is based on JR's comments. There are opportunities for improvements in flow but there always is.

### Instances and Package Installs

Let's setup a new one, a t2.medium,  Ubuntu 18.04, 20GB, open ports on 80,22,8000,8080 although you can remap Django / gunicorn ports to whatever you want. Then login and do the following. Note that as a side effect of this, both postgres and rabbitmq will be started automatically.

    $ sudo apt-get update
    $ sudo apt install build-essential python3.7-dev  python3.7-tk libxml2 libxml2-dev \ 
       zlib1g-dev python3-pip rabbitmq-server postgresql postgresql-client

### Get cruncher

This is currently maintained in a private repo but I'll push it up over to my github soon. Anyway get a copy of the .zip file and push it up or clone it, whatever. Here is what it looks like on my instance. The Pipfile has all the dependencies specified including a reference to the **hiconet** module which underlies the application.

    ubuntu@ip-172-30-1-157:~/cruncher-master$ ls
    Pipfile  Pipfile.lock  Procfile  cruncher  manage.py




