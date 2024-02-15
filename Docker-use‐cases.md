# Push local image to own repo in Docker-hub:

1) Create 'Dockerfile' with mention data:

                    FROM ubuntu:latest

                    ENV TZ=Indian

                    RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

                    RUN apt-get update -q && apt-get install -y f3 udev


2) Start local image build: **sudo docker build --tag testimage1 .**
3) Check Image creation: **sudo docker images**
4) Run and test Image created: **sudo docker run -it -d testimage1:latest**
5) Check running images details: **sudo docker ps -a**
6) Setup local image as set to tag to push with mention command according to repo path per docker-hub:

   $ _**sudo docker tag testimage1:latest chitla/auto:sampleimage**_
7) Verify new tagged image creation in local system: **sudo docker images**
8) To push the image: **sudo docker push chitla/auto:sampleimage**
9) To test the image creation in hub and pulling the same, can fallow mention approach:

   * Delete all existing docker images: **sudo docker system prune -a --volumes**
   * Verify all images deletion: **sudo docker images**
10) Pull the image from dockerhub: **sudo docker pull chitla/auto:sampleimage**
11) Check images pull to local system : **sudo docker images**
12) Run the pulled image: **sudo docker run -it chitla/auto:sampleimage**


# Copy sample script to docker Ubuntu image and setup same to execute:

### Files:-

             > cat Dockerfile 

             FROM ubuntu:latest

             ENV TZ=Indian

             RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

             RUN apt-get update -q && apt-get install -y f3 udev

             COPY test.sh /usr/local/bin/ 

             RUN chmod +x /usr/local/bin/test.sh

             ENTRYPOINT ["sh", "/usr/local/bin/test.sh"]

             
             > cat test.sh 

             #!/bin/bash

             echo "Hello, Dell"
             
### Commands for same:-

             1. sudo docker build --tag testimage2 .

             2. sudo docker images

             3. sudo docker ps -a

             4. sudo docker run testimage2:latest
  

