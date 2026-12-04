# Docker for Software Development: Docker Foundations

## Getting Started with Docker

- Docker is used for containers, for model server for serving AI models, brilliant place to develop agentic AI apps with technologies like MCP, web assembly and kubernetes.
- Docker Engine also known as Docker community edition(CE) is basically just the core server components and the command line.
- We can install docker engine through linux package managers or docker's convenience script.

## Module 2: Containerizing an App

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

## Module 3: Going Beyond the Basics (24m 56s)

- Docker Model Runner: It is a native docker technology seamlessly integrated into docker desktop and the docker CLI that lets you run all the popular models/chatbots locally. It will also use the GPU's on your machine.
- You will not gonna consume models through docker desktop UI but via the API.
- The Model server is part of docker desktop and it runs all the popular models and it serves them on the industry standard as openAI API's.

Kubernetes:

- Kubernetes basically manages multiple docker nodes. Each node is a docker container. There are two types: kubectl which is single node cluster and kind whcih is multinode cluster.
- there will always be one control plane node in the kubernetes cluster. and the reamining will be worker nodes. we are free to specify any nodes we want but there will be only 1 control plane node.
- Kind supports multinode clusters through a yaml file.

- kind version -> to get the version
- kind get clusters -> to see the current clusters
- kind create cluster --name kind-multinode --config "$HOME\kind-multinode.yaml"

Content of kind-multinode.yaml can be like:

- kind:cluster
- apiVersion: kind.X-K85.io/valpha4
- nodes:
- role: control-plane
- role: worker
- role: worker

- kubectl apply -f "https....." (for deploying the new app)
- If there are 10 instances/replicas in the app, to see which nodes it is running on, we can run kubectl get pose -o wide. Id there are 2 worker nodes, the 10 instances will be equally distributed.

  Docker and Web Assembly/WASM:

- great web technology used in all major web broswers and for high performance web apps.
- we can also run web assembly apps in docker containers.
- we can even run them on kubernetes worker nodes.
- we package WASM apps as containers and run them on platforms like docker/kubernetes.

- docker run -d --name wasm-ctr \ -> command for wasm app packaged as a container on docker hub
- docker run -d --name wasm-ctr \ - runtime:io - containerd-spin-v2 \ --platform = wasi/wasm \ -p 5556:80 \ abhinav7404/gsd-book:wasm/
  Docker Offload and Docker Scout:
- Docker offload seamlessly integreates cloud resources into daily workflows.
- docker scout is an image vulnerabaility analysis and recommendations tool.
- docker offload start -> starts an offload session
- docker offload status -> tells whether offload is currently active and which session/account it is using.
- docker context show -> prints the name of the active docker context meaning which docker engine the CLI is talking to.
- docker offload stop -> stops the offload session and switches back to your local engine
