# Static code analysis with Sonarqube
* [SonarQube server](https://www.sonarsource.com/products/sonarqube/downloads/)
* [Sonar scanner](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner/)

## Install SonarQube server
* [Docker image](https://hub.docker.com/_/sonarqube)
```
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192

$docker container run -d -p 9000:9000 sonarqube:10.1.0-community
```