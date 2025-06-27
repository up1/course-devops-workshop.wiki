# Workshop dependency check
* Export SBoM (Software Bills of Material)
  * Docker image
* [Dependency Track](https://docs.dependencytrack.org/getting-started/deploy-docker/)

## [Install Dependency Track](https://docs.dependencytrack.org/getting-started/deploy-docker/)
```
$curl -LO https://dependencytrack.org/docker-compose.yml
$docker compose up -d
```

Login to system
* http://178.128.113.160:8080/
  * user=admin
  * password=admin

## Export SBoM from Docker image with [syft](https://github.com/anchore/syft)
```
$syft somkiat/backend:1.0 -o cyclonedx-json --file 3.json
```

## Send SBoM file to [Dependency track via API](https://docs.dependencytrack.org/usage/cicd/)

### Step to get API Keys
* Home -> Administrator -> Access management -> Teams -> Automation

### Send data to API
```
$curl -X "POST" "http://178.128.113.160:8081/api/v1/bom" \
     -H 'Content-Type: multipart/form-data' \
     -H "X-Api-Key: xxx" \
     -F "autoCreate=false" \
     -F "projectName=demo" \
     -F "bom=@3.json"
```
