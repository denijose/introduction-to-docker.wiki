# What is Docker
There are tons of articles out there on [Docker](https://en.wikipedia.org/wiki/Docker_(software)). This article assumes that you are already aware of the container technology and Docker and you want to get your hands dirty by installing and playing around a bit with Docker; well fret not, for you have come to the right place. Have fun!

# Setting Up the Environment
You can start by installing the community edition of Docker on your platform (Linux, MAC, Windows) by following the instructions [here](https://docs.docker.com/engine/installation/). Remember to note the per-requisites for your platform. I have a 64 bit Ubuntu 16.04 on x86_64 and below are the instruction to get docker installed on a similar platform. Docker requires 64 bit Ubuntu, at least 14.04 or above. If you have an Ubuntu >= 14.04, copy and run the below command to get Docker installed.

`sudo apt-get update && printf 'y' | sudo apt-get install apt-transport-https  ca-certificates curl software-properties-common && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - && sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" && sudo apt-get update && printf 'y' | sudo apt-get install docker-ce`

## Verification
Run `sudo docker run hello-world` and if you can read the output to verify that the installation was successful. The output also contains the steps that were taken to run the hello-world image. Now, lets get a little bit more adventurous and explore Docker. Read on!

# Running Docker Containers - The Docker run
  


