# Day 3 commands

## Setup
git clone https://github.com/piyushsachdeva/todoapp-docker.git
touch Dockerfile && vi Dockerfile

## Build and inspect
docker build -t multi-stage .
docker images
docker image rm <image>

## Run and debug
docker run -d -p 3000:80 multi-stage
docker ps
docker logs <container>
docker exec -it <container> sh
docker inspect <container>
