# More Docker and Kubernetes

## CMD ENTRYPOINT ENV and ARG
~ The fixed job and the default instructions for it.
* ENTRYPOINT is the program; CMD gives default arguments.
* ARG exists at build time; ENV also at run time.
* Arguments after the image name replace CMD.
@boxes Entrypoint | Args
> The image defines both. :: *Entrypoint: java -jar app.jar ; *Args: port 80
> You run with other arguments. :: *Args: port 90
> The final command is built from both. :: *Entrypoint: java -jar app.jar --server.port=9090
```dockerfile
ARG JAVA_VERSION=25
FROM eclipse-temurin:${JAVA_VERSION}-jre
ENV APP_MODE=prod
ENTRYPOINT ["java","-jar","/app.jar"]
CMD ["--server.port=8080"]
```
Q: Where should a password go?
A: Not in ARG or ENV; use runtime secrets.
! Entrypoint is what, CMD is how by default.

## Health checks and restart policies
~ A nurse checks the pulse and wakes anyone who fainted.
* HEALTHCHECK reports healthy or unhealthy.
* Restart policies bring containers back.
* Compose can wait for health.
@boxes Database | Check | App
> The database is starting. :: *Database: starting
> The check passes. :: *Check: healthy
> Only now the app starts. :: *App: started
```yaml
db:
  healthcheck: { test: ["CMD-SHELL","pg_isready -U app"], interval: 5s, retries: 10 }
app:
  depends_on: { db: { condition: service_healthy } }
  restart: unless-stopped
```
Q: Does depends_on alone wait for readiness?
A: No, only for start order.
! Started is not ready.

## Debugging containers
~ Read the diary, then peek inside the room.
* docker logs shows output.
* docker exec opens a shell.
* docker inspect shows configuration and exit code.
@boxes Container | Logs | Fix
> It exits at once. :: *Container: exited 1
> Logs say why. :: *Logs: missing variable
> Set it and run again. :: *Fix: running
```bash
docker logs -f web
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}}' web
docker stats
```
Q: What does exit code 137 suggest?
A: The process was killed, often for exceeding memory.
! Logs first.

## Kubernetes basics
~ A head teacher making sure every class has its teachers.
* A cluster has a control plane and nodes.
* You declare desired state in YAML.
* Controllers keep reality matching it.
@boxes Desired | Controller | Pods
> You want two pods. :: *Desired: 2 ; *Pods: a, b
> One dies. :: *Pods: a
> The controller replaces it. :: *Controller: create ; *Pods: a, c
```bash
kubectl apply -f app.yaml
kubectl get pods
kubectl describe pod web-abc
kubectl rollout undo deployment/web
```
Q: Why not create Pods directly?
A: Nothing replaces them; use a Deployment.
! Declare, do not command.

