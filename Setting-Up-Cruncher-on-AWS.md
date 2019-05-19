## Running Cruncher on AWS or Google

These directions show how to run the **cruncher** application on an Ubuntu 18 instance. I picked a t2.medium instance with about 20GB of space. Ideally we will soon have a Docker image that allows users to run this locally without going to the trouble of doing the following but I wanted to capture the stuff here which is based on JR's comments. There are opportunities for improvements in flow but there always is.

### Instances

Let's setup a new one, a t2.medium,  Ubuntu 18.04, 20GB, open ports on 80,22,8000,8080 although you can remap Django / gunicorn ports to whatever you want. Then login



