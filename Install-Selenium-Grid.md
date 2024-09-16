# Distributed testing with [Selenium grid](https://www.selenium.dev/)

## Install Selenium grid with docker compose
* [Docker Selenium](https://github.com/SeleniumHQ/docker-selenium)

File `docker-compose.yml`
```
services:
  chrome:
    image: selenium/node-chrome:4.24.0-20240907
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443

  selenium-hub:
    image: selenium/hub:4.24.0-20240907
    container_name: selenium-hub
    ports:
      - "4442:4442"
      - "4443:4443"
      - "4444:4444"
```

Run containers
```
$docker compose up -d --scale chrome=5
$docker compose ps
```

Access to Hub of selenium grid
* http://167.172.94.143:4444/ui/

## Testing with Selenium grid 
* Robot framework

```
Try to open in browser
    Open Browser    ${target_url}    ${browser_type} 
    ...  remote_url=http://188.166.219.192:4444
```

