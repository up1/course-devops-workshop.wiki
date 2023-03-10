## References
* https://minikube.sigs.k8s.io/docs/start/

## Install minikube in Ubuntu
```
$apt-get update -y
$apt-get install curl wget apt-transport-https virtualbox virtualbox-ext-pack -y
```

**Minikube**
```
$wget https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
$cp minikube-linux-amd64 /usr/local/bin/minikube
$chmod 755 /usr/local/bin/minikube

$minikube version
```

**Kubectl command**
```
$curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
$echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" | tee /etc/apt/sources.list.d/kubernetes.list
$apt-get update -y
$apt-get install kubectl kubeadm kubectl -y

$kubectl version
```

## Install minikube in Mac M1/M2
```
$curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-arm64
$sudo install minikube-darwin-arm64 /usr/local/bin/minikube
$minikube start --driver=docker --alsologtostderr
```

## Start with minikube

**Create k8s cluster in minikube**
```
$minikube start --driver=none
$minikube status
$kubectl cluster-info
$kubectl config view
$kubectl get nodes
$kubectl get pods --all-namespaces
```

**List of addons**
```
$minikube addons list
$minikube dashboard --url
```