# Workshop with Kubernetes
* [minikube](https://minikube.sigs.k8s.io/docs/)
* [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)

## Start minikube
```
$minikube start
$minikube status

minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

## Use kubectl
```
$kubectl get node
NAME       STATUS   ROLES           AGE     VERSION
minikube   Ready    control-plane   6m34s   v1.27.4
```