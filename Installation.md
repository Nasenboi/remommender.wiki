## Server Setup

The server will need two docker containers, one for the backend code and one for the frontend code.
Because these containers are not yet available on [Docker Hub](https://hub.docker.com/) they have to be built manually.

To build the docker containers from the source code you have to:
1. clone the repository
```sh
git clone https://github.com/Nasenboi/remommender.git
```
2. set important environment variables, either in the docker compose file or in a _.env_ file, see [[Environment Variables]]. We recommend the latter, so it is possible to run backend Server commands without a docker container, see [below](https://github.com/Nasenboi/remommender/wiki/Installation#backend-server-without-docker).
3. run the docker compose command (in the project root folder) to build and run the containers.
```sh
docker compose up -d .
```

## Backend Server without Docker

To run the backend server without a Docker container you need a python environment. You can use either conda, or python venv. **It is important to use Python Version 3.9** otherwise some packages cannot be installed.
Then install the necessary packages into your environment. If you have a cuda enabled GPU you can use the _requirements-cuda.txt_ instead.
```sh
pip install -r requirements.txt
```
After all packages are installed you have to check that the Django DB is up to date:
```sh
python manage.py makemigrations &&
python manage.py migrate
```
Then you can run the server:
```sh
python manage.py runserver
```

## Pre Calculated Data

Not every song has to be uploaded by a user. If the emotional features of a song have already been extracted once they can be used on a new, or different server. All you need is a json file per song, that contains the song features, the song file and maybe an album artwork to go along. You need to create a total of three folders: one containing all json files you want to upload to the server, one with the corresponding songs and one with the album artworks. The paths to the folders shall then be specified as an environment variable, see [[Environment Variables]].
Lastly, you need to issue a custom Django command in the project root folder. However it is important that the backend server is currently not running, but all the necessary environment variables are set and you have a working and activated python enviroment. After validating these three things you can run:
```sh
python manage.py add_pre_calculated_songs
```