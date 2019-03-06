### Hiconet Docker Image

I put together a basic docker image of the hiconet module that can be run in a container. Note that the image does not contain the hiconet stuff although it could. It's just that hiconet is currently under development and in a private repo at https://github.com/shuzhao-li/hiconet so I'll assume that you can download the module and use it with the Docker. 

### The Least You Need to Know

Docker **images** can be thought of as highly portable, lightweight services that do very specific things. In reality they could be full on operating systems with lots of capabilities but the trend, or so called "best practice", is to create a "lean" image that contains the minimum for what you want to accomplish with your code.
In this case, the hiconet image has the python modules necessary to run the hiconet package. 

We could winnow this down to a smaller size but that is for later. Once the image is created, you can run the image anywhere (your laptop, a desktop, an Amazon or Google instance) there is an installation of the Docker software appropriate for your system. We will take care of that in the next step. 

Docker **containers** take **images** and present them to users. They provide a "house" for the running image. There are a number of **docker** commands that allow you to start, stop, change, edit, and remove images. You will need two terminal windows - one to start the image and another to manage it. 

### Running the Image In a Container

Install the Docker software for your operating system. Most of us use Macs so this means going  to https://docs.docker.com/docker-for-mac/install/ and following the directions. This is straightforward. As part of the install you will be asked to supply your password. Upon successful completion you will see a panel like the following. 

While you do NOT have to create a Docker Hub account it is helpful to do so if you anticipate working at all with Docker images. It's a free service and your Docker images can be found by others which simplifies distribution. Think of Docker Hub as being analgous to Git Hub except for Docker images instead of software code. 

[[https://github.com/steviep42/immport/blob/master/images/docker_log.png]]

### After The Install

The Docker daemon will be started as part of the installation which means you can start using it immediately. To try it out, start a Terminal and type the following. Notice that there are no active containers that are running images. 

      $ docker ps
        CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              
        PORTS               NAMES
      $ 

Before we run the Hiconet docker, consider that we will need to provide a shared file space that both the container can see along with operating system. On the Mac, this is easy since by default the Docker service makes available the **/Users** folder. But you need to tell Docker that you want to use it when you are running a container. 

So here is an example of running the hiconet image in a container. Remember, you want to have two Terminal windows available - one to start and interact with the hiconet Container and another to manage the container using Docker commands. 

      $ docker run -it -v /Users:/Users steviep42/hico
      root@f9f59ee24998:/# ls
      Users  bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  

      # Our home directory is visible to the container      
      root@f9f59ee24998:/# cd Users

      # We can list files
      root@f9f59ee24998:/Users# ls
      Guest  Shared  esteban

      root@f9f59ee24998:/Users# ls esteban
      2017-08-31-nsf-icorps-intro.html                                                 genotype.csv
      2017-08-31-nsf-icorps-intro.md                                                   get_sqrt.R
      2017-08-31-nsf-icorps-intro.rmd                                                  ggplotstuff
      AMAZON.DIR                      
            

