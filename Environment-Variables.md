## The Variables

For the project there are a few variables that may, or need to be defined. Some are needed by the backend server, some for the front end and some for both. If you are using Docker, these variables must be set within the Docker Compose file. If you are not using Docker, the environment variables can be set in a _.env_ file located in the project root directory. Both the frontend and the backend will read their variables from this file. For example values, see the [env file example](https://github.com/Nasenboi/remommender/blob/main/.env.sample). 

The table below lists all possible environment variables. Necessary environment variables are marked **fat**, the others have default values, _cursive_ environment variables can be blank and will not be used if not defined.

|Name|Scope|Description|
|-|-|-|
|**SECRET\_KEY**|Backend|The secret key for the django backend server, used for cryptographic signing|
|**FRONTEND_URL**|Backend|A comma separated "list" of URL strings, necessary for CORS.|
|**VITE_BACKEND_BASE_URL**|Frontend|The URL of the backend server|
|MEDIA\_URL|Backend|The URL prefix added to the URL of a media file. These media files include the songs and album artworks that were uploaded by users, ex. SERVER_URL/MEDIA\_URL/songs/<id> => link to a specific song|
|MEDIA\_ROOT|Backend|The root folder where media files (songs and album artworks) are stored. Additional sub-directories are created automatically if they do not exist. _This variable is optional if you run a docker container with a /data directory_|
|SQL\_PATH|Backend| The path to the SQL server file used by the Django DB. _This variable is optional if you run a docker container with a /data directory_|
|MODEL\_PATH|Backend|The path to pre trained models used for the song feature extraction. _This variable is optional if you run a docker container with a /data directory_|
|_PRE\_CALC\_JSON\_PATH_|Backend| The path to pre calculated JSON data, see [Pre Calculated Data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data) |
|_PRE\_CALC\_AUDIO\_PATH_|Backend| The path to the songs from pre calculated song data, see [Pre Calculated Data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data)  |
|_PRE\_CALC\_ALBUM\_ART\_PATH_|Backend| The path to the album artworks from pre calculated song data, see [Pre Calculated Data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data) |