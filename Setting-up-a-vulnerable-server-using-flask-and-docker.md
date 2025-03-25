# Pre requisites 
- Have VS code 
- open a new directory 

## Creating the server 

- Create an app.py or refer to the file in the repo under vulnerable-server diirectory 

- Then run the docker file to set up the image. Docker file is already in the repo. 

docker build -t my-vulnerable-server .

- Once the docker image is built run the image in a container on the bridge network we had created from last time or if you have not create your own bridge network 