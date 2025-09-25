## Server Setup

The server will need two docker containers, one for the backend code and one for the frontend code.
Because these containers are not yet available on [Docker Hub](https://hub.docker.com/) they have to be built manually.

To build the docker containers from the source code you have to:
1. clone the repository
```sh
git clone https://github.com/Nasenboi/remommender.git
```
2. set important environment variables, either in the docker compose file or in a _.env_ file. (see [[Environment Variables]])
3. run the docker compose command (in the project root folder) to build and run the containers.
```sh
docker compose up -d .
```

## Pre Calculated Data