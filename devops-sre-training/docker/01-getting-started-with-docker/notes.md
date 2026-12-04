# Getting Started with Docker

## Getting Docker

- We can get Docker through installing docker desktop or by interacting with Play with Docker on the web.
- Docker Desktop on windows can run linux containers and windows containers
- Play with docker is a time limited 4 hr playground on the web

## Deploying a Containerized App

- Application source code
- Using docker to package it as a container image
- Pushing that image to a registry
- Running it as a container

Process of Docker working:

- docker image build -t abhinav7404/gsd:ctr2023 . (for building the files into a container image)("<docker_hub_id>/repo_name:image_name)
- docker image ls (for seeing the list of images)
- docker image push abhinav7404/gsd:ctr2023(pushing that image to a registry like docker hub)
- docker container run -d --name web -p 8080:8080 abhinav7404/gsd:ctr2023
- docker container ls(for seeing the list of running containers)

- To delete our local image to demonstrate docker hub pulling process -> docker image rm abhinav7404/gsd:ctr2023

- To start and stop cointainer, we use commands like docker container stop <container_name> , docker container start <container_name>
- To check if container running-> docker containrr ls -a
- To delete container -> docker container rm <container_name>

## Microservices and the Real World

- Microservices takes the same overall app and the same set of features but it breaks out every feature into it's own smaller application or service.
- each small feature becomes it's own app which is what we call microservice. each microservice usually runs as it's own container.

Multicontainer Apps with Docker compose:

- Describing an application in a config file and using that file to deploy it in docker swarm. This is called declarative configuration. we define a compose.yaml file.

  Important commands:

- docker compose up --detach (sends compose file to docker and docker will do hardwork of deployment)
- docker container ls (running the containers)
- docker images (to see all images)
- docker container ls (to see if container running or not)
- docker volume ls(to see if volumes are there /not)
- docker ps -> to see running containers
- docker compose ls -> to see app status.
- docker compose down --volumes -> for cleaning up volumes.
- docker compose restart -> for restarting the container
- docker compose stop-> to stop the container.
- docker compose down --rmi all-> to bring down the container and delete all images.
