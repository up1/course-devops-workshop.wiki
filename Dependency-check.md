# Workshop dependency check
* Export SBoM (Software Bills of Material)
  * Docker image
* [Dependency Track](https://docs.dependencytrack.org/getting-started/deploy-docker/)

## Install Dependency Track
```
$https://docs.dependencytrack.org/getting-started/deploy-docker/
$docker compose up -d
```

Login to system
* http://178.128.113.160:8080/
  * user=admin
  * password=admin

## Export SBoM from Docker image with Docker sbom
```
$docker sbom --format cyclonedx-json somkiat/backend:1.0 -o demo.json
```

## Send SBoM file to [Dependency track via API](https://docs.dependencytrack.org/usage/cicd/)

### Step to get API Keys
* Home -> Administrator -> Access management -> Teams -> Automation

### Send data to API
```
$curl -X "POST" "http://178.128.113.160:8081/api/v1/bom" \
     -H 'Content-Type: application/json' \
     -H "X-Api-Key: odt_KsW3savCv0j5WQZetxC8DS9r4e5iDPdZ" \
     -F "autoCreate=true" \
     -F "projectName=demo" \
     -F "projectVersion=1.0" \
     -F "bom=@demo.json"
```
