## Workshop with Spring Boot
* Building Docker Image

### 0. Normal way
```
$./mvnw package
$java -jar target/*.jar
```

### 1. Simple way 
* Copy jar file 

Dockerfile
```
FROM eclipse-temurin
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

Build image
```
$docker image build -t demo:v1 .
```

### 2. Use multi-stage build

Dockerfile
```
FROM eclipse-temurin:17-jdk-jammy as builder
WORKDIR /opt/app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
COPY ./src ./src
RUN ./mvnw clean install
 
FROM eclipse-temurin:17-jre-jammy
WORKDIR /opt/app
EXPOSE 8080
COPY --from=builder /opt/app/target/*.jar /opt/app/*.jar
ENTRYPOINT ["java", "-jar", "/opt/app/*.jar" ]
```

Build image
```
$docker image build -t demo:v2 .
```


### Reference Websites
* https://www.docker.com/blog/9-tips-for-containerizing-your-spring-boot-code/