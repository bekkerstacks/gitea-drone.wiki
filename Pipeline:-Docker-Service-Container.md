We can use a Docker Service container to build docker images or run docker commands, our drone `.drone.yml` config:

```
kind: pipeline
name: default

steps:
  - name: test
    image: docker:dind
    volumes:
      - name: dockersock
        path: /var/run
    commands: 
      - sleep 10
      - docker build -f Dockerfile -t local/test:$DRONE_COMMIT_SHA .
      - docker images
      - docker ps -a

services:
  - name: docker
    image: docker:dind
    privileged: true
    volumes:
      - name: dockersock
        path: /var/run

volumes:
  - name: dockersock
    temp: {}
```

Commit a `Dockerfile` to your repository with the following content:

```
FROM alpine
RUN apk update && apk add openssl
```

When our pipeline gets triggered, the output will look like this:

<img width="1098" alt="image" src="https://user-images.githubusercontent.com/567298/63385615-9b0d4580-c3a1-11e9-8141-be1e6d1a703e.png">
