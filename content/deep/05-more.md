## CMD ENTRYPOINT ENV and ARG
### Visibility
Build arguments and environment values can be read from image history or inspect, so treat them as public.

## Health checks and restart policies
### Policies
`no`, `always`, `on-failure`, `unless-stopped`. An app should still retry its database connection.

## Debugging containers
### Common causes
Wrong port mapping, app listening only on 127.0.0.1 inside the container, file permissions, missing environment, wrong CPU architecture.

## Kubernetes basics
### Parts
API server, etcd, scheduler and controller manager; kubelet and a container runtime on each node. Deployment, Service, ConfigMap, Secret, Ingress, Job, StatefulSet, Namespace.
### CrashLoopBackOff
The container keeps failing; read `logs --previous` and the events.

