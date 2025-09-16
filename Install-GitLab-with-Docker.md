# Install GitLab CE with Docker
* [Docker](https://docs.gitlab.com/ee/install/docker/installation.html)
* 2 Servers
  * GitLab server => memory 8+gb
  * Gitlab runner => memory 4+gb

## 1. Start GitLab Server with Docker compose
File `docker-compose.yml`
```
services:
  gitlab:
    image: gitlab/gitlab-ce
    container_name: gitlab
    restart: always
    hostname: 'gitlab.example.com'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://152.42.170.33:8929'
        gitlab_rails['gitlab_shell_ssh_port'] = 2424
    ports:
      - '8929:8929'
      - '443:443'
      - '2424:22'
    volumes:
      - '$GITLAB_HOME/config:/etc/gitlab'
      - '$GITLAB_HOME/logs:/var/log/gitlab'
      - '$GITLAB_HOME/data:/var/opt/gitlab'
    shm_size: '256m'
```

## 2. Start container
```
$export GITLAB_HOME=$(pwd)/gitlab
$docker compose up -d
$docker compose ps
NAME      IMAGE              COMMAND             SERVICE   CREATED         STATUS                            PORTS
gitlab    gitlab/gitlab-ce   "/assets/wrapper"   gitlab    6 seconds ago   Up 5 seconds (health: starting)   0.0.0.0:443->443/tcp, :::443->443/tcp, 80/tcp, 0.0.0.0:8929->8929/tcp, :::8929->8929/tcp, 0.0.0.0:2424->22/tcp, :::2424->22/tcp
```

Access to GitLab from web browser
* http://209.97.170.213:8929
  * user=root
  * password=?

Default password
```
$docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

Try to create project/repository

## 3. Start runner
* Go to menu => settings -> ci_cd#js-runners-settings
* Copy Registration token
* [Reference to install runner](https://docs.gitlab.com/runner/register/?tab=Docker)


Create in server
```
# Download the binary for your system
sudo curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64

# Give it permission to execute
sudo chmod +x /usr/local/bin/gitlab-runner

# Create a GitLab Runner user
sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash

# Install and run as a service
sudo gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner
sudo gitlab-runner start
sudo gitlab-runner status
```

Change permission
```
sudo usermod -aG docker gitlab-runner
sudo chown root:docker /var/run/docker.sock
sudo systemctl restart docker
sudo systemctl restart gitlab-runner

```

Comment file `/home/gitlab-runner/.bash_logout`
```
sudo systemctl restart gitlab-runner
```



## Next steps
* Register and create runner with shell
```
$gitlab-runner register  --url http://128.199.84.199:8929  --token <token>
```


* Create pipeline
```
stages:
  - build
  - push
  - deploy

build-job:    
  stage: build
  script:
    - docker compose build
  tags:
    - docker

push_job:
  stage: push
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD
    - docker compose push
  tags:
    - docker

deploy-job:    
  stage: deploy
  script:
    - docker compose up -d
  tags:
    - docker
```


