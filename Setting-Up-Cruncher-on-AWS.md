## Running Cruncher on AWS or Google

These directions show how to run the **cruncher** application on an Ubuntu 18 instance. I picked a t2.medium instance with about 20GB of space. Ideally we will soon have a Docker image that allows users to run this locally without going to the trouble of doing the following but I wanted to capture the stuff here which is based on JR's comments. There are opportunities for improvements in flow but there always is.

### Instances and Package Installs

Let's setup a new one, a t2.medium,  Ubuntu 18.04, 20GB, open ports on 80, 22, and 8000 although you can remap Django / gunicorn ports to whatever you want. Then login and do the following. Note that as a side effect of this, both postgres and rabbitmq will be started automatically.

    $ sudo apt-get update
    $ sudo apt install build-essential python3.7-dev  python3.7-tk libxml2 \
       libxml2-dev zlib1g-dev python3-pip rabbitmq-server postgresql postgresql-client

Next, you need to install **pipenv** which will allow us to get all the prereqs and to start up a vurtual shell wherein we can run the **cruncher** application. 

    $ python3.7 -m pip install pipenv

You'll also need to add the following to your **.bashrc** file:

    PYTHON_BIN_PATH="$(python3.7 -m site --user-base)/bin"
    PATH="$PATH:$PYTHON_BIN_PATH"

Then you'll need to pick up these changes either by 1) logging out and back in again or 2) doing 
the following:

    $ source ~/.bashrc

### Setting Up Postgres

So we'll use **postgres** instead of the built-in **sqlite3** since it performs better. Do the following:

    ubuntu@ip-172-30-1-157:~/cruncher-master $ sudo su - postgres
    postgres@ip-172-30-1-157:~$ psql
    psql (10.8 (Ubuntu 10.8-0ubuntu0.18.04.1))
    postgres=# create database django_db;
    CREATE DATABASE
    postgres=# create user djdb with password 'djpassword';
    CREATE ROLE
    postgres=# alter role djdb set client_encoding to 'utf8';
    ALTER ROLE
    postgres=# alter role djdb SET default_transaction_isolation TO 'read committed';
    ALTER ROLE
    postgres=# \q
    postgres@ip-172-30-1-157:~$ exit
    $
    
### Get cruncher

This is currently maintained in a private repo but I'll push it up over to my github soon. Anyway get a copy of the .zip file and push it up or clone it, whatever. Here is what it looks like on my instance. The Pipfile has all the dependencies specified including a reference to the **hiconet** module which underlies the application.

    ubuntu@ip-172-30-1-157:~/cruncher-master$ ls
    Pipfile  Pipfile.lock  Procfile  cruncher  manage.py

### Run pipenv

Next, let's actually use **pipenv** to install the **hiconet** package and all the prerequisites. This could take a few minutes.

    $ cd ~/cruncher-master
    $ pipenv install


### Change Django settings.py

You'll need to make some changes to get Django to work correctly with the Postgrea database you just created. Edit the **settings.py** file in the **cruncher-master/cruncher** folder

    DATABASES = {
    'default': {
     #        'ENGINE': 'django.db.backends.sqlite3',
     #        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
     #    }
         'ENGINE': 'django.db.backends.postgresql_psycopg2',
         'NAME': 'django_db',
         'USER': 'djdb',
         'PASSWORD': 'djpassword',
         'HOST': 'localhost',
         'PORT': '',
       }
     }

You might also go ahead and add the IPv4 number associated with your AWS instance into the ALLOWED_HOSTS stanza in the **settings.py** file:

    ALLOWED_HOSTS = [
        'localhost',
        '.herokuapp.com',
        '54.227.124.50',
     ]

### Creating a .env file

In the **cruncher-master** folder create a file in **cruncher-master** called **.env** It can contain the following although it can also contain information relating to the celery module and postgres. 

      ubuntu@ip-172-30-1-157:~/cruncher-master $ more .env
      DJANGO_SECRET_KEY="blahblah"

### Provoke DJANGO Migrations

DJANGO needs to create its database against the Postgres server. 

     $ pipenv shell
     (cruncher-master) ubuntu@ip-172-30-1-157:~/cruncher-master$ python manage.py migrate

### Start Up Some Helpers

This next step allows you to fire up **gunicorn** and **celery** which will handle work in a scalable fashion. Ideally you should put the following into a shell script and use **nohup** to run it or create a service script for management using the **service** tools in Ubuntu. But for now, do the following:

    $ gunicorn cruncher.wsgi:application --preload -b 0.0.0.0:8000 &
    $ celery --without-gossip --without-mingle --without-heartbeat -A cruncher worker -l info &

So now you should be able to now see the interface for the application by aiming a browser at the IPv4 number of your Amazon instance. If this is registered in DNS then you can use the registered host name. For example http://54.227.124.50:8000

### Testing it Out

So clone or download the **hiconet** module at https://github.com/shuzhao-li/hiconet.git Once you have that folder you can go to the **Columbia** folder contained in the **datasets** folder. You can use files in this folder to check things out. Provide the inputs as indicated in the following image and the hit the same **Submit** button. 

[[https://github.com/steviep42/immport/blob/master/images/cruncher_ui.png]]

So after submission, you will see the following screen. At this point you can reload the page until you get a result after which you can view the results.

[[https://github.com/steviep42/immport/blob/master/images/view_status.png]]