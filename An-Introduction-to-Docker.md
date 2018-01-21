# What is Docker
There are tons of articles out there on [Docker](https://en.wikipedia.org/wiki/Docker_(software)). This article assumes that you are already aware of the container technology and Docker and you want to get your hands dirty by installing and playing around a bit with Docker; well fret not, for you have come to the right place. Have fun!

# Setting Up the Environment
You can start by installing the community edition of Docker on your platform (Linux, MAC, Windows) by following the instructions [here](https://docs.docker.com/engine/installation/). Remember to note the per-requisites for your platform. I have a 64 bit Ubuntu 16.04 on x86_64 and below are the instruction to get docker installed on a similar platform. Docker requires 64 bit Ubuntu, at least 14.04 or above. If you have an Ubuntu >= 14.04, copy and run the below command to get Docker installed.

`sudo apt-get update && printf 'y' | sudo apt-get install apt-transport-https  ca-certificates curl software-properties-common && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - && sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" && sudo apt-get update && printf 'y' | sudo apt-get install docker-ce`

## Verification
Run `sudo docker run hello-world` and if you can read the output to verify that the installation was successful. The output also contains the steps that were taken to run the hello-world image. Now, lets get a little bit more adventurous and explore Docker. Read on!

# Running Docker Containers - The Docker run
Lets pick an existing image (ubuntu) and run a container off that for trying out some of the Docker commands. This image and many others can be obtained from public repositories such as Docker hub etc. To pull an image, use
`docker pull ubuntu`. Now lets use the Docker's run command to run a container from this image. The run command has the structure `docker run [options] <image-name|image-name:tag> <command>`. Dont worry about this structure for now; we'll explore these as we journey through this document. Go ahead and type `docker run ubuntu echo 'hello world'` You can see the message echoed out on your terminal and nothing more!. `echo 'hello world'` was the command that was run on the container. The container exited as soon as the command was executed; however this container is still around but not running. Use `docker ps` to look at all the running containers and there should be none right now. Use `docker ps -a` to list all the containers and you can see that the container that you just ran is in an 'exited' state. Every container ha unique id and you can note down yours so that we can remove this container using `docker rm <container-id>`. You know its a good idea to remove the exited containers so that they don't end up using up a lot of space.You can even use `docker rm $(docker ps -ql)` `-ql` options is used to list only the latest(l) container's numeric id (q).

Alrighty then! let's get back to our run command. How about staying inside a container to run some commands before we explicitly exit the container. We can do that by using the interactive options and running a bash shell on the container - `docker run -it ubuntu bash` and voila you are now inside your container. You can play around typing away any commands as you please, install any software or libraries of your choice. You can exit the container using `exit` but remember as soon as you remove your container using `rm`, all the changes you made would be lost. There is a way, of course, to commit the changes to create a new image out that container but we shall save that for later.

# A Few Concepts
Lets pause here a bit to gather some of the concepts that we came across earlier. As was mentioned earlier, this document assumes that you have a basic familiarity regarding Docker and containers but nevertheless, here are few of the concepts in brief 
* image - This is the blueprint of the entire environment/application from which containers are launched. This comprises of the operating system, platform, libraries, software, environment variables etc, all of it packaged and isolated as an image. Images can be build using Docker and we shall see that later.
* containers - This is the running of the image. But what is 'running'? This can be any command that can set as the default to run when a container is launched. This command can start an application or a service and therefore the application would be running as a container. 
* Docker daemon - This is the background Docker service that builds images, runs, manages and distribute Docker containers etc. This is the daemon that the Docker client talks to.
* Docker client -  This is the interface with which we interact with Docker. It has a bunch of command that we can use to build images, run and manage containers etc.







  


