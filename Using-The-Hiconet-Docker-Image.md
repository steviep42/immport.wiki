### Hiconet Docker Image

I put together a basic docker image of the hiconet module that can be run in a container. This image contains the hiconet module in /usr/local/src for convenience. I've also added a BASH shell script to simply the execution of hiconet but you could also run it against a downloaded version of the repo at https://github.com/shuzhao-li/hiconet This page shows you how to use the repo with the container - specifically how to test out hiconet on the SDY80 which is part of the repo. However, you can easily generalize the following instructions to process other study folders. 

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

### Interacting With The Local Filesystem

So here is an example of running the hiconet image in a container. Remember, you want to have two Terminal windows available - one to start and interact with the hiconet Container and another to manage the container using Docker commands. 

      $ docker run -it -v /Users/esteban/Downloads:/home/Downloads steviep42/hico

        Unable to find image 'steviep42/hico:latest' locally
        latest: Pulling from steviep42/hico
        6cf436f81810: Pull complete 
        987088a85b96: Pull complete 
        b4624b3efe06: Pull complete 
        d42beb8ded59: Pull complete 
        316842f3f373: Pull complete 
        d067d0cd9093: Pull complete 
        82beaa833038: Pull complete 
        Digest: sha256:bfdf2fff41f9076a8ed20278f0271e1325e3cfa8ba9b76c06f66ca3d6c2f3124
        Status: Downloaded newer image for steviep42/hico:latest

        # The folder on my local hard drive /Users/esteban/Downloads is mapped onto the
        # /home/Downloads folder on the Docker image

        root@4f5f8b673bf7:/# cd /home
        root@4f5f8b673bf7:/home# ls
        Downloads

        # I have a copy of the SDY80 study folder in my Downloads folder

        root@4f5f8b673bf7:/home# ls Downloads/SDY80
        BTMactivity_SDY80.txt       SDY80_fcs__observation_annotation.txt  
        neut_ab_titer__observation_annotation.txt  project.yaml
        README.txt                  biosample.txt                          
        SDY80_fcs__data_matrix.txt  neut_ab_titer__data_matrix.txt        
        
## Running Hiconet

So there are two ways to run hiconet with the docker: 1) Using the internal copy of hiconet within the Docker or 2) by using the docker in conjunction with a downloaded or cloned copy of the hiconet repository. The second approach is useful if you want the absolute most up to date version of hiconet and cannot wait till the docker image is updated. 

### Using the internal copy of hiconet with the Docker image

The easiest way is to run the docker and use its internal copy of the hiconet modules. Let's assume that I have a copy of the SDY80 study folder on my local hard drive at /Users/esteban/SDY80
    
        $ docker run -it -v /Users/esteban/Downloads:/home/Downloads steviep42/hico
        root@44300cfe4fff:/# hico /home/Downloads/SDY80
   
        /usr/local/src/hiconet/input_functions.py:151: YAMLLoadWarning: calling yaml.load() without Loader=... is 
        deprecated, as the default Loader is unsafe. Please read https://msg.pyyaml.org/load for full details.
        eturn yaml.load(open(yaml_file).read())
        Working on {'name': 'genes', 'datatype': 'transcriptomics', 'file_data_matrix': 'BTMactivity_SDY80.txt', 
       'file_feature_annotation': '', 'file_observation_annotation': 'biosample.txt', 'file_unstructured': ''}
       [0, 9, 5, None]
        self.timepoints {0, 1, 70, 7, -7, 28}
        number of features:  346
        number of communities:  11

### Use The docker with a cloned version of the repository

The second approach is to download a copy of most recent github version of hiconet. So go clone the [hiconet repo](https://github.com/shuzhao-li/hiconet). Here I will use **/Users/esteban/Downloads/** to contain the repo.
 
      # I'm using an Apple 
      $ cd /Users/esteban/Downloads
      $ git clone https://github.com/shuzhao-li/hiconet.git

      Cloning into 'hiconet'...
      remote: Enumerating objects: 156, done.
      remote: Counting objects: 100% (156/156), done.
      remote: Compressing objects: 100% (120/120), done.
      remote: Total 156 (delta 63), reused 123 (delta 32), pack-reused 0
      Receiving objects: 100% (156/156), 2.15 MiB | 6.17 MiB/s, done.
      Resolving deltas: 100% (63/63), done.

      $ cd hiconet
      $ ls
      LICENSE		README.md	hiconet		setup.py

      # Run the Docker
      $ docker run -it -v ~/Downloads:/home/Downloads steviep42/hico
      root@cd25e1acffee:/# cd /home/Downloads/hiconet

      root@cd25e1acffee:/home/Downloads/hiconet# python3 -m hiconet.HiCoNet /home/Downloads/SDY80

      /home/Downloads/hiconet/hiconet/input_functions.py:151: YAMLLoadWarning: calling yaml.load() without 
      Loader=... is deprecated, as the default Loader is unsafe. Please read https://msg.pyyaml.org/load for full 
      details return yaml.load(open(yaml_file).read())
      Working on {'name': 'genes', 'datatype': 'transcriptomics', 'file_data_matrix': 'BTMactivity_SDY80.txt', 
      'file_feature_annotation': '', 'file_observation_annotation': 'biosample.txt', 'file_unstructured': ''}
      [0, 9, 5, None]

      $ python3 -m hiconet.HiCoNet /home/Downloads/SDY80
      root@77e116fc5494:/Users# ls /Users/esteban/HICO
      hiconet-master  hiconet-master.zip

### Stopping The Container

So if you have more study folders in your home folder you could process them similarly. At this point you could choose to exit the container simply by typing **exit** or hitting **CTRL-d**. You could also stop the docker by using a docker management command in another terminal window. Let's see what Docker thinks is currently happening:

      $ docker ps
       CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                         
       77e116fc5494        steviep42/hico      "/bin/bash"         5 minutes ago       Up 5 minutes                            

      $ docker stop 77e116fc5494

So we have stopped the container, thus the results of the **ps** command are empty

      $ docker ps
        CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS       

 
But the image is still there in case we need it in the future. We could delete it but there really is no reason to. The following command shows all the images I have recently accessed. If an image doesn't exist locally then it will be pulled in (assuming that it is on Docker hub). 

       $ docker images 
       REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
       steviep42/hico      latest              e0adf4cfd32a        18 hours ago        1.02GB
       steviep42/hico      <none>              df41c5def4e9        20 hours ago        213MB
       r-base              latest              880eb7da671b        40 hours ago        655MB
       hello-world         latest              fce289e99eb9        2 months ago        1.84kB

### Getting The Latest Image Version

Note that I can always **pull** the latest version of an image if what I have is old or stale. This is similar to what one might do on Github wherein you pull in the latest version of code. 

      $ docker pull steviep42/hico
        Using default tag: latest
        latest: Pulling from steviep42/hico
        Digest: sha256:bfdf2fff41f9076a8ed20278f0271e1325e3cfa8ba9b76c06f66ca3d6c2f3124
        Status: Image is up to date for steviep42/hico:latest