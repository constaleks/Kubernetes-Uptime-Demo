# Kubernetes-Uptime-Demo

Kubernetes setup for my uptime monitoring platform, [Subscription-Platform-Demo](https://github.com/constaleks/Subscription-Platform-Demo). Runs locally with kind. Nothing much, just practicing k8s.

> ⚠️ **Disclaimer:** This is a learning project. It runs on a local cluster only and is not intended for production use.

## What I'm Practicing

- Pods, Deployments, ReplicaSets and Services
- StatefulSets and persistent storage
- ConfigMaps and Secrets
- Jobs and CronJobs
- Health probes, rolling updates and rollbacks
- Routing with Gateway API
- Autoscaling

## Tech Stack

- **Kubernetes** - container orchestration
- **kind** - local cluster running in Docker
- **cloud-provider-kind** - local load balancer and Gateway API controller
- **Kustomize** - configuration per environment
- **GitHub Container Registry** - application images

The application code and Dockerfiles live in [Subscription-Platform-Demo](https://github.com/constaleks/Subscription-Platform-Demo). This repository only contains what is needed to run them on Kubernetes.

## Architecture

| Component   | Kind        | Pods         | Service | Purpose                                 |
| ----------- | ----------- | ------------ | ------- | --------------------------------------- |
| `api`       | Deployment  | 3            | Yes     | Laravel API (nginx + PHP-FPM)           |
| `frontend`  | Deployment  | 2            | Yes     | React app served by nginx               |
| `queue`     | Deployment  | 1            | No      | Queue workers (Laravel Horizon)         |
| `reverb`    | Deployment  | 1            | Yes     | WebSocket server (Laravel Reverb)       |
| `scheduler` | CronJob     | 1 per minute | No      | Finds monitors that are due for a check |
| `migrate`   | Job         | 1 per deploy | No      | Database migrations                     |
| `db`        | StatefulSet | 1            | Yes     | PostgreSQL 17                           |
| `redis`     | StatefulSet | 1            | Yes     | Queues, cache and sessions              |
| `mailpit`   | Deployment  | 1            | Yes     | Catches outgoing emails (dev only)      |

### Why it is set up this way

- **Deployments instead of plain ReplicaSets:** a Deployment creates and manages its ReplicaSets, and adds rolling updates and rollbacks.
- **Services only where something connects:** pods are replaced and their IPs change, so a Service provides a stable name. `queue` and `scheduler` only make outgoing connections, so they don't need one.
- **One `reverb` pod:** each pod only knows its own WebSocket connections. Running more requires Reverb's Redis scaling.
- **One `db` pod:** extra PostgreSQL pods would be separate empty databases, not copies. Replication has to be set up separately.
- **100 seconds to shut down `queue`:** a check can take up to 90 seconds, so workers get time to finish.

## Project Structure

```
.
├── k8s/
│   ├── base/                 # one folder per component
│   │   ├── api/
│   │   ├── db/
│   │   ├── frontend/
│   │   ├── gateway/
│   │   ├── migrate/
│   │   ├── queue/
│   │   ├── redis/
│   │   ├── reverb/
│   │   └── scheduler/
│   └── overlays/
│       ├── dev/              # Mailpit, debug-friendly settings
│       └── prod/             # more replicas, stricter limits
├── kind-config.yaml
├── Makefile
└── README.md
```

## Getting Started

### Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [cloud-provider-kind](https://github.com/kubernetes-sigs/cloud-provider-kind)

### Run it

```bash
git clone https://github.com/constaleks/Kubernetes-Uptime-Demo.git
cd Kubernetes-Uptime-Demo

# Create your own secrets
cp k8s/overlays/dev/secret.example.yaml k8s/overlays/dev/secret.yaml

make up       # create the cluster
make deploy   # deploy everything
make down     # delete the cluster
```

## Experiments

Things I break on purpose to see how Kubernetes reacts. Results are added as I go.

| Experiment                            | What I expect                                   | Result                                                                                                      |
| ------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Delete one `api` pod                  | A new pod replaces it, the API stays available  | New pod appeared within seconds, the other two kept running                                                 |
| Delete the `db` pod                   | It comes back with the same data                | db-0 came back with the same name and data                                                                  |
| Deploy an image that doesn't exist    | Old pods keep running, a rollback fixes it      | The new pod got stuck on ImagePullBackOff, the 3 old pods kept running. rollout undo removed the broken one |
| Stop the database                     | `api` pods become "not ready" but don't restart | `api` pods became "not ready" without restarting, and recovered on their own when the database came back    |
| Delete the `queue` pod during a check | The running check finishes before the pod stops | –                                                                                                           |

## Roadmap

- [x] Production images in Subscription-Platform-Demo
- [x] Local cluster with kind
- [x] `api` Deployment + Service
- [x] PostgreSQL and Redis with persistent storage
- [x] ConfigMaps and Secrets
- [x] Migration Job
- [x] Queue workers, scheduler and Reverb
- [ ] Frontend + Gateway API
- [ ] Health probes and resource limits
- [ ] Autoscaling for `api`
- [ ] Kustomize overlays for dev and prod
- [ ] GitHub Action that validates the manifests

## Disclaimer

This is a study project. Feel free to fork and experiment with it.
