# Digital Twin Summer Internship Project Wiki

This wiki is a guide to setting up / replicating all the work done during the summer internship project. This wiki will provide a step-by-step guide to replicate all the progress made as the project is updated.

## Tech Stack
The following tools and technologies are required to replicate the project. Follow the instructions provided in the respective documentations to setup the tech stack.
1. [Docker](https://docs.docker.com/desktop/) 
1. [Docker-compose](https://docs.docker.com/desktop/)
1. [Eclipse Ditto](https://github.com/eclipse-ditto/ditto)
1. [Arduino IDE](https://docs.arduino.cc/software/ide-v2)


## Project Setup

### Eclipse Mosquitto MQTT Broker Setup and Eclipse Ditto
After cloning the eclipse ditto git repo, open the docker-compose.yaml file located under deployment/docker

`cd ditto/deployment/docker`

create a new directory structure called config/mosquitto

`mkdir config/mosquitto`

Make a new mosquitto.conf file and store the following basic configurations for the mosquitto service

`nano mosquitto.conf`
```
listener 1883
listener 9001
persistence true
persistence_location /mosquitto/data/
persistence_file mosquitto.db
log_dest file /mosquitto/log/mosquitto.log
## Authentication ##
# By default, Mosquitto >=2.0 allows only authenticated connections. Change to true to enable anonymous connections.
allow_anonymous true
```

Add the following eclipse mosquitto service to the docker-compose.yml file to setup a mqtt broker
```
  mosquitto:
    image: eclipse-mosquitto:2.0.15
    hostname: mosquitto
    container_name: mosquitto
    volumes:
      - ./config/mosquitto:/mosquitto/config
    ports:
      - "1883:1883"
      - "9001:9001"

```

Run the docker-compose file to deploy Eclipse Ditto and Mosquitto MQTT containers

`docker-compose up -d`

### Kafka Cluster
Clone the following repository

`git clone https://github.com/husmen/Kafka4Edge`

Run the docker-compose.yml file (Ignore the other docker-compose files)

`docker-compose up -d`