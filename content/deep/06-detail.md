## CMD ENTRYPOINT ENV and ARG
### Combinations
With only CMD, the arguments after the image name replace the whole command. With ENTRYPOINT in exec form, they are appended as arguments and replace CMD. `--entrypoint` overrides the entrypoint for debugging.
### Scope of ARG
An ARG declared before `FROM` can be used in `FROM` only; declare it again inside the stage to use it there. `docker run -e` overrides ENV for one container.

## Health checks and restart policies
### Writing a good check
Keep it cheap, check the service itself rather than all its dependencies, and set `start_period` so slow starters are not marked unhealthy too early. Plain Docker does not restart an unhealthy container by itself; restart policies react to the process exiting. Orchestrators replace unhealthy ones.

## Debugging containers
### A routine
Check `docker ps -a` for the status, read the logs, inspect the exit code and configuration, then run the image with a shell as entrypoint to look around. For minimal images without a shell, attach a temporary debug container that shares the process and network namespaces.
### Networking checks
Confirm the published port, the listen address and that both containers share a user-defined network.

## Kubernetes basics
### How a request arrives
Traffic reaches an Ingress or Gateway, goes to a Service, which balances across pods whose labels match its selector and which are ready. Labels and selectors are how objects find each other.
### Scaling and updates
`kubectl scale` changes the replica count; a rolling update creates new pods before removing old ones, controlled by `maxSurge` and `maxUnavailable`.
