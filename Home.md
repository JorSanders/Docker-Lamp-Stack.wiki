# Docker Xamp/Lamp stack. With Apache and Nginx

Docker running Aparche, PHP-FPM, MySQL And Nginx. 

This is for DEVELOPMENT purposes!

## Install prerequisites

* [Docker](https://docs.docker.com/engine/installation/)
* [Docker Compose](https://docs.docker.com/compose/install/)

## Setup 

- Clone this repo ```git clone git@github.com:JorSanders/Docker-Lamp-Stack.git```

- Edit the .env file
 
	- Set the Project Name
	- Set the Ip
	- Set the versions
- Start ```docker-compose up```
- (optional) Add entries to your /etc/hosts file
	- ```sudo nano /etc/hosts```