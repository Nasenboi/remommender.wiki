## Server Setup

The remommender app will run on two Docker containers, managed by a single Docker compose stack: one for the _backend_ (django ninja api server) and one for the _frontend_ (react server).
Because these containers are not yet available on [Docker Hub](https://hub.docker.com/) they have to be built manually.

To build the docker containers from the source code you have to:
1. clone the repository
```sh
git clone https://github.com/Nasenboi/remommender.git
```
2. set important environment variables the docker compose file, see [[Environment Variables]].
> Note: you only need to specify the data directory you want to mount.
> The rest is set by default.
> The path Structure should look like this if nothing else is specified:  
> /data  
> |- /srv  
> |----|- db.sqlite3  
> |----|- /Media  
> |- /Models  
> If you have [pre calculated data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data), you can also specify the corresponding directories as environment variables. The rest will be done automatically by the startup script of the docker container.
3. run the docker compose command (in the project root folder) to build and run the containers.
```sh
docker compose build backend frontend && docker compose up
```
> Note: You may need to add sudo, if permissions are failing.  
> If you don't want terminal output, you can run the stack detached by adding the option -d

## Backend Server without Docker

To run the backend server without a Docker container you need a python environment. You can use either conda, or python venv. **It is important to use Python Version 3.9** otherwise some packages cannot be installed.
Install the necessary packages into your python environment.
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

### Pre Calculated Data

Not every song has to be uploaded by a user. If the emotional features of a song have already been extracted once they can be used on a new, or different server. All you need is a json file per song, that contains the song features, the song file and maybe an album artwork to go along. You need to create a total of three folders: one containing all json files you want to upload to the server, one with the corresponding songs and one with the album artworks. The paths to the folders shall then be specified as an environment variable, see [[Environment Variables]].  
Because of the origin of the source code, the pre calculated features object looks a bit different than the database schema the backend currently uses. Below is a JSON Example of what fields are necessary for the pre calculated features JSON object:
```json
{
  "title": "str",
  "artist": "str", 
  "album": "str",
  "ids": {
    "artwork_id": "str",
    "track_id": "str",
  },
  "features": {
    "valence": "float",
    "arousal": "float", 
    "authenticity": "float",
    "timeliness": "float",
    "complexity": "float",
    "danceability": "float",
    "tonal": "float",
    "voice": "float", 
    "bpm": "int",
    "genres": {
       "top3_genres": "dict",
       "all_genres": "dict",
    }
}
```
Lastly, you need to issue a custom Django command in the project root folder. However it is important that the backend server is currently not running, but all the necessary environment variables are set and you have a working and activated python enviroment. After validating these three things you can run:
```sh
python manage.py add_pre_calculated_songs
```