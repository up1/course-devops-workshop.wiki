# Workshop with Kubernetes
* [minikube](https://minikube.sigs.k8s.io/docs/)
* [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)
* Enable monitoring
  * Prometheus
  * Grafana

## Add Docker's official GPG key
```
$sudo apt-get update
$sudo apt-get install ca-certificates curl -y
$sudo install -m 0755 -d /etc/apt/keyrings
$sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
$sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## Add the repository to Apt sources:
```
$echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

$sudo apt-get update
```

## Install
```
$sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
$sudo systemctl enable docker
$sudo systemctl status docker
```

## Install minikube
```
$curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb
$sudo dpkg -i minikube_latest_amd64.deb
```

## Start minikube
```
$minikube start --force
$minikube status
```

## Install kubectl
```
$curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
$sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

$kubectl get node
$kubectl get po -A
```

## Config minikube
```
// Stop minikube
$minikube stop

// Change the default memory limit (requires a restart)
$minikube config set memory 9001

// List of addons
$minikube addons list

// Create a second cluster running an older Kubernetes release:
$minikube start -p aged --kubernetes-version=v1.16.1

// Delete all of the minikube clusters:
$minikube delete --all
```