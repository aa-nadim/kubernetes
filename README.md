# Kubernetes

My Kubernetes learning notes, example manifests and a Helm chart for a Flask app, run on a local [kind](https://kind.sigs.k8s.io/) cluster.

## What's inside

| Path | What it is |
|---|---|
| [`INSTRUCTIONS/`](INSTRUCTIONS) | Step-by-step commands, `000` to `007`: setup, pods, deployments, networking, ingress, config, secrets, Helm, probes, scheduling |
| [`cluster-config.yaml`](cluster-config.yaml) | kind cluster: 1 control plane, 2 workers |
| [`charts/flask-application/`](charts/flask-application) | Helm chart for the Flask app |
| [`HELM/`](HELM) | Helm install and command notes |
| [`nadim-cluster/`](nadim-cluster) | Second cluster example with a StatefulSet and ConfigMap |
| `*.yaml` | One example per resource: Pod, ReplicaSet, Deployment, DaemonSet, Service, Ingress, ConfigMap |

## Quick start

Needs Docker, `kind` and `kubectl`.

```bash
git clone https://github.com/aa-nadim/kubernetes.git
cd kubernetes
kind create cluster --config cluster-config.yaml
kubectl get nodes
kubectl apply -f pod.yaml
kubectl get pods
```

Delete the cluster with `kind delete cluster`.

## Key ideas

- **Node:** a machine in the cluster, like an EC2 instance.
- **Pod:** one or more containers that run together.
- **CNI:** the network plugin that gives pods their IPs.
- **Pod or Deployment?** Use a Deployment for apps. It keeps the chosen number of pods running and handles updates. A bare Pod is not recreated if its node fails.

| Service type | Use |
|---|---|
| ClusterIP (default) | Reachable only inside the cluster |
| NodePort | Adds a port on every node |
| LoadBalancer | Adds an external load balancer (MetalLB on a local cluster) |
| ExternalName | DNS alias to an outside host |
