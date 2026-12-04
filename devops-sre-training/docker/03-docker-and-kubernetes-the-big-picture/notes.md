# Docker and Kubernetes: The Big Picture

## Kubernetes

- Kubernetes basically was developed by google and it's open source.
- docker just responsible for starting and stopping containers.
- kubernetes is responsible for looking at how many containers to run in, which nodes to run them on and knowing when to scale them up/down and even update containers without downtime.
- kubernetes issues commands to docker instances telling them when to start/stop cotainers and how to run them.
- if your apps run on kubernetes, it's very easy to migrate your apps on and off the cloud or even one cloud to another.

## Module 7: Suitable Workloads (15m 43s)

- Containers for statesless apps vs stateful apps.
- amazing at stateless apps and average at stateful apps.
- Stateful apps are ones that absolutely need to remember stuff.
- Stateless apps doesn't remember anything.
- both docker and kubernetes are good for both types of apps.
