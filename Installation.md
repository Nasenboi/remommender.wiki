## Server Setup

The remommender app will run on two Docker containers, managed by a single Docker compose stack: one for the _backend_ (django ninja api server) and one for the _frontend_ (react server).
Because these containers are not yet available on [Docker Hub](https://hub.docker.com/) they have to be built manually.

To build the docker containers from the source code you have to:
1. Clone the repository
```sh
git clone https://github.com/Nasenboi/remommender.git
```
2. Set important environment variables within the docker compose file, see [[Environment Variables]].

You **need to specify the data directory** you want to mount. The rest is set by default.
The data directory can be specified within the Docker Compose file as follows:
```yaml
# ...
volumes:
  - "C:/Users/<username>/remommender_data:/data"
# ...
```
Replace _C:/Users/\<username\>/remommender\_data_ with the path on your local filesystem. _:/data_ means that the specified folder on your own filesystem will be mounted at _/data_ within the container filesystem.
> The path structure within your local directory should look like this if nothing else is specified:  
> /data  
> |- /srv  
> |----|- db.sqlite3  
> |----|- /Media  
> |- /Models  
> |----|- /gmbi_old_nn  
> |----|----|- \<...\>  
> |----|- /gmbi_rf  
> |----|----|- \<...\>  
> |----|- genre.pb  
> |----|- \<...\>  

> Also Note: If you have [pre calculated data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data), you can specify the corresponding directories as environment variables. The rest will be done automatically by the startup script of the docker container.
3. Run the docker compose command (in the project root folder) to build.
```sh
docker compose build backend frontend
```
4. Run the containers
```sh
docker compose up
# If you don't want terminal output, you can run the stack detached by adding the option -d
```
> Note: You may need to add sudo if permissions are failing.

## Backend Server without Docker
> Please note: There are major issues when trying to install / run essentia for Python on Windows. Therefore, we strongly recommend using a Docker container if you are on Windows.  
To run the backend server without a Docker container, you need a python environment. You can use either conda or python venv. **It is important to use Python Version 3.9,** otherwise some packages cannot be installed.
Install the necessary packages into your python environment.
```sh
pip install -r requirements.txt
```
After all packages are installed, make sure to set the necessary [[environment variables]]. Next you have to check that the Django SQL DB is up to date:
```sh
python manage.py makemigrations
```
```sh
python manage.py migrate
```
Then you can run the server:
```sh
python manage.py runserver
```

### Pre Calculated Data

Not every song has to be uploaded by a user. If the emotional features of a song have already been extracted once, they can be imported into the application. All you need is a JSON file containing the features, the song file itself and possibly an album artwork. You need to create a total of three folders: one containing all json files you want to upload to the server, one with the corresponding songs and one with the album artworks. The paths to the folders shall then be specified as an environment variable, see [[Environment Variables]].  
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
To import the data, you need to run a specific Django command in the project root folder. However, it is important that the backend server is currently not running, all the necessary environment variables are set and you have a working and activated python enviroment. After validating these three conditions, you can run:
```sh
python manage.py add_pre_calculated_songs
```

## Frontend
### Starting the frontend without Docker
For development purposes, starting a development server instead of building and serving the frontend within a Docker container is more sensible. To start a development server for the frontend, run the following commands:
1. Change into the frontend directory
```sh
cd frontend/
```
2. Install all necessary packages
```sh
npm install
```
3. Start the development server
```sh
npm run dev
```
4. You can access the development server at the URL shown in the terminal, usually http://localhost:5173/

### Troubleshooting
* Make sure that the `VITE_BACKEND_BASE_URL` environment variable is set whenever you run the frontend. If you use Docker, this is preconfigured. If you do not use Docker, environment variables can also be loaded from a _.env_ file **in the project root folder**, the same location which the backend uses. For further information, see [[environment variables]].
* If network requests to the backend fail, this is likely either because the backend is not running or the `FRONTEND_URL` environment variable is not correctly set. The backend needs the frontend URL to set the correct CORS headers. If these response headers are not correctly set by the backend, requests to the backend are blocked by the browser.

## Deployment Notes
The application in its current state is **not intended for production deployment.** It contains several security issues, such as missing access controls or insecure session cookies. In its current state, it is meant to serve as a prototype / proof-of-concept only.