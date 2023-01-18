# The ProgPhil Discord Bot Infrastructure

## The Infrastructure Overview

## Containerization with Docker
Docker is a popular software used in creating and building containerized applications. Why do we need to containerize our application? Docker allows us to package our app with its required libs and dependencies inside the docker container to make our deployment into the server more efficient, taking up less space and time. It will be easier for the ops team to deliver changes in the codebase and dependencies to the serving by rebuilding the image of the new app and restarting the running container deployed in the server.

```mermaid
flowchart TB;
    A[/New App changes/] --> | on push:main | B(Build new docker image)
    B --> | uploads to | C[(DockerHub Repo)]
    C --> | connect to server via SSH | D(Pull latest image)
    D --> E(Build docker image and restart container)
    F[/Discord Token/] --> | pass via env | E
    E --> G(Updated running Discord Bot)
```
Current Docker workflow 

***

### Getting Started

You need to install Docker Desktop first. Check the link given below on how to get Docker into your desktop. You must sign in in the Docker Hub in order for you to use Docker. 

**Download Links**

[Linux installation](https://docs.docker.com/desktop/install/linux-install/)

[Mac Installation](https://docs.docker.com/desktop/install/mac-install/)

[Windows Installation](https://docs.docker.com/desktop/install/windows-install/)

:warning: **You must have WSL2 installed in your desktop in order to run Docker in Windows.**

For more information on setting up your docker and docker desktop please check the documentation [here](https://docs.docker.com/desktop/)

***

### The Docker Repository

The ProgPhil Bot image can be found in this [repo](https://hub.docker.com/repository/docker/ssuish/progphil-bot/general). You can pull this image by running the command `docker pull ssuish/progphil-bot:latest`.

⚠️ **The image doesn't contain `.env` file for running the Discord Bot in the container.**

***

### Dockerfile, Dockerignore and Why not Docker Compose?



***

### Building Docker Image and pushing it to the docker repository

ℹ️ **This is process is already automated in CI/CD**

Assuming you already made changes in the codebase or dependencies and wanted to update the bot.

1. First, pull the image using `docker pull <hub-user>/<repo-name>[:tag-name]`.
2. Build the new image by running this command: `docker build -t <hub-user>/<repo-name> .` 
3. Re-tagging the image with latest tag using `docker tag <image-name> <hub-user>/<repo-name>[:latest]`
4. Pushing the image to the docker repository `docker push <hub-user>/<repo-name>:<tag>`. 

⚠️ **Docker must be running in the background in order to run docker commands.**

⚠️ **It is recommended to login first at once in the docker cli before running commands.**

⚠️ **Don't forget '.' after the image name.**

***

### Building and running the Docker Container

ℹ️ **This is process is already automated in CI/CD**

After you built the image, assuming you don't have any containers made, we are gonna create one and run it.

**Optional:** You can try to build and run containers in our remote testing server via SSH. You can look at the documentation about our remote server [here]().
 
***

## The CI/CD Pipeline