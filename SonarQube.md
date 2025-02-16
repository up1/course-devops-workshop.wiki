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

$docker container run -d -p 9000:9000 sonarqube:25.2.0.102705-community
```

## Config with java project

File `sonar-project.properties`
```
sonar.projectKey=demo
sonar.projectName=demo
sonar.projectVersion=1.0

sonar.sources=src
sonar.java.source=src/main/java
sonar.java.binaries=build/classes
sonar.language=java
sonar.sourceEncoding=UTF-8

sonar.junit.reportPaths=build/test-results
sonar.token=sqa_6f68be0a6691dcd789d95cf4546b29a181c01ffb
sonar.login=admin
sonar.password=xitgmLwmp
```