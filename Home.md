##  Software requirements
* **Docker** (required)
  * [Docker](https://www.docker.com/get-started)
  * สมัครสมาชิกที่ [Docker Hub](https://hub.docker.com/)
* **Kubernetes** (required)
  * [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)
  * [minikube](https://minikube.sigs.k8s.io/docs/start/)
  * [Helm](https://helm.sh/)
* **Version Control System** (required)
  * [Git](https://git-scm.com/)
  * สมัครสมาชิกที่ [GitHub](https://github.com/)
* **CI/CD** (required)
  * [Jenkins](https://www.jenkins.io/)
    * [WAR file](https://www.jenkins.io/doc/book/installing/war-file/)
  * [JDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
* **Text Editor** (required)
  * [VS Code](https://code.visualstudio.com/)
* Static Code Analysis
  * [SonarQube Community Edition](https://www.sonarqube.org/downloads/)
  * [JDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
* Artifact server
  * [Nexus repository oss](https://www.sonatype.com/nexus/repository-oss)
  * [Harbor](https://goharbor.io/)
* Security
  * Container scanning
    * [Clair](https://github.com/quay/clair)
    * [Trivy](https://trivy.dev/)
    * [GitLeak](https://github.com/gitleaks/gitleaks)
    * [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)


## การตรวจสอบ

### 1. Docker

ตรวจสอบใน command line
```
docker version
````

ผลการทำงาน
```
Client:
 Version:           25.0.4-rd
 API version:       1.44
 Go version:        go1.21.8
 Git commit:        c4cd0a9
 Built:             Fri Mar  8 09:09:46 2024
 OS/Arch:           darwin/arm64
 Context:           desktop-linux

Server: Docker Desktop 4.32.0 (157355)
 Engine:
  Version:          27.0.3
  API version:      1.46 (minimum version 1.24)
  Go version:       go1.21.11
  Git commit:       662f78c
  Built:            Sat Jun 29 00:02:44 2024
  OS/Arch:          linux/arm64
  Experimental:     false
 containerd:
  Version:          1.7.18
  GitCommit:        ae71819c4f5e67bb4d5ae76a6b735f29cc25774e
 runc:
  Version:          1.7.18
  GitCommit:        v1.1.13-0-g58aa920
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0
```

### 2. miniKube
```
$minikune version

minikube version: v1.33.1
commit: 5883c09216182566a63dff4c326a6fc9ed2982ff
```

Create cluster
```
$minikube start

😄  minikube v1.33.1 on Darwin 14.6.1 (arm64)
✨  Using the qemu2 driver based on existing profile
👍  Starting "minikube" primary control-plane node in "minikube" cluster
🏃  Updating the running qemu2 "minikube" VM ...
❗  Image was not built for the current minikube version. To resolve this you can delete and recreate your minikube cluster using the latest images. Expected minikube version: v1.31.0 -> Actual minikube version: v1.33.1
🐳  Preparing Kubernetes v1.30.0 on Docker 24.0.4 ...-
...
Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

Check status
```
$minikube status

minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

Get node in K8s cluster
```
$kubectl get node

NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   16m   v1.30.0
```

### Trouble shooting => Delete all before start installation process
```
$minikube delete --all --purge
```

