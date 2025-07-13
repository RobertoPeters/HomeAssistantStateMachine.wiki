# Installation

At this moment only installation using Docker is supported.

## Docker

image: robertpeters/homeassistantstatemachine:dev ([On Docker Hub](https://hub.docker.com/repository/docker/robertpeters/homeassistantstatemachine/general))

The image has 2 settings of interest; port and settings folder.
Default the port is 3020 to access the application (http)
To store your settings outside the docker container (as you should ;-) ) you add a volume setting. The volume to map is /app/Setting

Example:

    ports:
      - "3020:3020"
    volumes:
      - ./Docker:/app/Settings



