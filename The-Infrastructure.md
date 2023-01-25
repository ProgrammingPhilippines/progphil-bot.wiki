# The ProgPhil Discord Bot Infrastructure

Infrastructrue and CI/CD pipeline as of Sprint 1

ℹ️ "Progphil Bot" or "Bot" will be referred to ProgPhil Discord Bot itself.

ℹ️ "Server" will refer to "remote server" or "hosted server", not "discord server".

## The Infrastructure Overview

The Current ProgPhil Discord Bot Diagram

```mermaid

```

***

## Containerization with Docker
Docker is a popular software used in creating and building containerized applications. Why do we need to containerize our application? Docker allows us to package our app with its required libs and dependencies inside the docker container to make our deployment into the server more efficient, taking up less space and time. It will be easier for the ops team to deliver changes in the codebase and dependencies to the serving by rebuilding the image of the new app and restarting the running container deployed in the server.

***

### Getting Started

To run Docker in your local machine you must have installed it. You can use other frontend for Docker Management like Portainer if you want to.

Please refer to these link for download and installation:

[Get Docker](https://docs.docker.com/get-docker/)

The Operations team will be utilizing the docker container in maintaining, stabilizing, and scaling the bot. 

### Dockerfile, Dockerignore and Why not Docker Compose?

The **Dockerfile** is like a blueprint, where Docker can read instructions on how to build a Docker image. It includes instructions which operating system will be used, what programming language, dependencies, or libraries are need to be installed to run the ProgPhil Bot, and other specific operations on how we will manage our images, containers, and the bot inside it. 

**Dockerignore** on other hand functions like gitignore, which excludes files and directories to ignore in the code when building the image.

This is the current Dockerfile: [Dockerfile](https://github.com/ProgrammingPhilippines/progphil-bot/blob/main/Dockerfile)

First, we will use python:3.10-slim, an existing image in the dockerhub where we will build our bot.

```
FROM python:3.10-slim
```

ARG are build-time variables, this is useful if you want to pass `discord-token` as ARG in which will be converted into ENV during build-time. ENV are variables available both during build-time and run-time. Remember, passing `discord-token` as ARG is completely optional.

```
ARG token
ENV token=$token
```

This are the essential ENV configurations for python and poetry to work.

```
PYTHONUNBUFFERED=1 \
    PYTHONFAULTHANDLER=1 \
    PYTHONHASHSEED=random \
    PIP_NO_CACHE_DIR=off \
    PIP_DISABLE_PIP_VERSION_CHECK=on \
    PIP_DEFAULT_TIMEOUT=100 \
    POETRY_VERSION=1.3.2
```

This part will install poetry using pip and adds it to PATH.

```
RUN pip install -U pip \
    && apt-get update \
    && pip install "poetry==1.3.2"
ENV PATH="${PATH}:/root/.poetry/bin"
```

Now, it will install the bot's required dependencies and libraries.

```
# Install Poetry dependencies
WORKDIR /progphil-bot
COPY poetry.lock pyproject.toml ./
RUN poetry config virtualenvs.create false \
    && poetry install --no-dev
```

The remaining commands include putting the source code on `/progphil-bot` directory, and the CMD whose function is to run the bot.

**Why not Docker Compose?**

- Due to the current nature of the bot as a standalone container app, we don't need to configure it using a docker compose. Docker compose will be utilized when we evolved our bot that will use multiple containers and needs to be orchestrate. 

### Building Docker Images

```
docker build -t <image-name> .
```

`-t` optional, used to tag image in this form: <image-name>:<tag>.

`--build-args` optional, here we pass our build-time variable e.g. `token`.  

We can run `docker build` to build image from our `dockerfile`. The same command is also used when we want to update our image based on our current repository.

### Building and Running Docker Containers

```
docker run --env token=discord_token_value -it -d  --name <container-name> <image-name>
```

`--env` required for discord bot to run. We used to pass the discord token to our code through `.env` file during runtime.
 
`-d` required. Run the container in detached mode.

`--name` optional. Name the container.

For the bot to actually run, we have to build and start our container using `docker run`. This command alone will build and run the container from our images. Inside the container is where our code for the bot runs and it is isolated. 

### Updating the Image and Rebuilding the Container

```
docker stop <previously-running-container>
docker rm <previously-running-container>
docker build -t <new-image-name> .
docker run --env token=discord_token_value -it -d  --name <container-name> <image-name>
docker image prune -f
```

To update our image and the container, we must stop first the currently running docker container before rebuilding using `docker stop`. Then, we remove it using `docker rm` in order for us to replace it we the new container built with new image. We will use `docker run` to build and run the new container from the updated image we just built using `docker build`. Lastly, we remove any unused image or container.

***

## The CI/CD Pipeline

The current CI/CD Pipeline

```mermaid
    
```

As of sprint 1, we, the operations is using the Github Actions in delivering the CI/CD Pipeline. We have deployed 2 initial automations that will run in parallel. First, is the [Pylint Checks](https://github.com/ProgrammingPhilippines/progphil-bot/blob/main/.github/workflows/main.yml). The purpose of the Pylint Checks is to scan and check all pushed commits if there's any syntax errors or [PEP8](https://peps.python.org/pep-0008/) python coding convention violation. The second one [Docker CICD](https://github.com/ProgrammingPhilippines/progphil-bot/blob/main/.github/workflows/docker-ci.yml) handles both the continuous integration and continuous deployment of the repository. In the deployment of the bot, we used git to pull latest changes from our repository and we did the updating images, and building and running the dev container.