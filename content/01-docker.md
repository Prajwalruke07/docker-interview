# Basics

## Containers and virtual machines
~ A virtual machine is a whole separate house; a container is a room that shares the plumbing.
* A VM runs its own guest operating system on a hypervisor.
* A container is an isolated process sharing the host kernel.
* Containers start in seconds and are small; VMs isolate more strongly.
@boxes Host kernel | Container A | Container B
> One kernel is running. :: *Host kernel: Linux
> Start a room for app A. :: *Container A: app A
> Start another; both share the kernel. :: *Container B: app B ; Host kernel: Linux
```bash
docker run --rm alpine uname -r   # shows the host (or Docker VM) kernel
```
Q: What gives isolation?
A: Linux namespaces (what a process sees) and cgroups (what it may use).
! Same kernel, separate rooms.

## Images, containers and registry
~ A recipe card, the cake baked from it, and the recipe library.
* Image: read-only template made of layers.
* Container: a running instance with its own writable layer.
* Registry: stores images, such as Docker Hub.
@flow Registry | Image | Containers
> The recipe sits in the library. :: *Registry: nginx
> pull brings it home. :: *Image: nginx
> run bakes a cake. :: *Containers: web1
> Bake a second from the same recipe. :: *Containers: web1, web2
```bash
docker pull nginx
docker run -d -p 8080:80 --name web1 nginx
docker ps
docker logs web1
docker stop web1 && docker rm web1
```
Q: docker run or docker start?
A: run creates a new container; start restarts an existing stopped one.
! One image, many containers.

## Dockerfile and layer caching
~ Stack the recipe steps; if a step did not change, do not cook it again.
* Each instruction can create a cached layer.
* Put rarely changing steps first.
* CMD is the default command; ENTRYPOINT is the fixed program.
@boxes FROM | dependencies | source code | Cache
> Start from a base image. :: *FROM: jre
> Copy dependency files and download. :: *dependencies: jars
> Copy your code last. :: *source code: v1
> You change code: earlier layers come from cache. :: *source code: v2 ; *Cache: FROM, dependencies
```dockerfile
FROM eclipse-temurin:25-jre
WORKDIR /app
COPY target/app.jar app.jar
USER 1000
ENTRYPOINT ["java", "-jar", "app.jar"]
```
Q: COPY or ADD?
A: COPY normally. ADD also unpacks local archives and fetches URLs.
! Order steps from stable to changing.

## Multi-stage builds
~ Cook in the big kitchen, serve on a small plate.
* One stage builds with full tools; the final stage copies only the result.
* Smaller and safer images.
@flow Build stage | Artifact | Runtime stage
> The big kitchen has compilers. :: *Build stage: JDK, Maven, source
> It produces one jar. :: *Artifact: app.jar
> Only the jar moves to a small image. :: Artifact: ; *Runtime stage: JRE, app.jar
```dockerfile
FROM maven:3-eclipse-temurin-25 AS build
COPY . .
RUN mvn -q package
FROM eclipse-temurin:25-jre
COPY --from=build /target/app.jar app.jar
ENTRYPOINT ["java","-jar","app.jar"]
```
Q: Why is it safer?
A: Fewer tools and packages means less to attack.
! Ship the cake, not the kitchen.

# Data, network and Compose

## Volumes and bind mounts
~ Keep your drawings in a cupboard outside the room, so cleaning the room does not lose them.
* The container's writable layer is lost when it is removed.
* Volumes are managed by Docker; bind mounts map a host folder.
@boxes Container | Volume
> The database writes data. :: *Container: db ; *Volume: rows
> The container is removed. :: *Container: ; Volume: rows
> A new one mounts the same volume and finds the data. :: *Container: db2 ; Volume: rows
```bash
docker volume create pgdata
docker run -v pgdata:/var/lib/postgresql/data postgres
```
Q: Volume or bind mount?
A: Volumes for data; bind mounts for editing source during development.
! State lives outside the container.

## Networking and ports
~ Rooms talk by name through a hallway; a window lets outsiders in.
* Containers on a user-defined network reach each other by name.
* -p host:container publishes a port.
@flow Browser | Host 8080 | web | db
> A visitor knocks on port 8080. :: *Browser: request ; *Host 8080: open
> It is forwarded to port 80 inside. :: *web: handle on port 80
> web talks to db by name. :: *db: query on port 5432
```bash
docker network create shop
docker run -d --network shop --name db -e POSTGRES_PASSWORD=example postgres
docker run -d --network shop -p 8080:80 nginx
```
Q: Does EXPOSE publish a port?
A: No, it is documentation; -p publishes.
! Names inside, ports outside.

## Docker Compose
~ One instruction sheet that sets up the whole play area.
* Define services, networks and volumes in one YAML file.
* depends_on with a healthcheck waits for readiness.
@boxes compose file | db | api | web
> One command reads the file. :: *compose file: up
> The database starts and becomes healthy. :: *db: healthy
> Then the API, then the web. :: *api: running ; *web: running
```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
```
Q: Does plain depends_on wait until ready?
A: No, only until started.
! One file, whole stack.

## Image security and good practice
~ Do not give the toy robot the keys to the house.
* Run as a non-root user, use small trusted bases, pin versions.
* Never bake secrets into images; layers keep them.
* Scan images for known holes.
@boxes Image | Scanner
> The image has an old library. :: *Image: old lib
> A scan finds it. :: *Scanner: warning
> Update the base and rebuild. :: *Image: new lib ; *Scanner: clean
```bash
docker scout cves my-image
```
Q: Why not latest?
A: It changes under you, so builds are not repeatable.
! Small, pinned, non-root.
