##  Software requirements
* Docker
  * [Docker](https://www.docker.com/get-started)
  * สมัครสมาชิกที่ [Docker Hub](https://hub.docker.com/)
* Kubernetes
  * [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)
  * [minikube](https://minikube.sigs.k8s.io/docs/start/)
  * [Helm](https://helm.sh/)
* Version Control System
  * [Git](https://git-scm.com/)
  * สมัครสมาชิกที่ [GitHub](https://github.com/)
* Static Code Analysis
  * [SonarQube Community Edition](https://www.sonarqube.org/downloads/)
  * [JDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
* Artifact server
  * [Nexus repository oss](https://www.sonatype.com/nexus/repository-oss)
  * [Harbor](https://goharbor.io/)
* CI/CD
  * [Jenkins](https://www.jenkins.io/)
* Security
  * Container scanning
    * [Clair](https://github.com/quay/clair)
    * [Trivy](https://trivy.dev/)
    * [GitLeak](https://github.com/gitleaks/gitleaks)
    * [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
* Text Editor
  * [VS Code](https://code.visualstudio.com/)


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
