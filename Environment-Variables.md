## The Variables

For the project there are a few variables that may, or need to be defined. Some are needed by the backend server, some for the front end and some for both.
The table below lists all possible environment variables. These may be set by a _.env_ file or inside of the docker compose file. For example values also see [env file example](https://github.com/Nasenboi/remommender/blob/main/env_example.txt). Necessary environment variables are marked **fat**, the others have default values, _cursive_ environment variables can be blank and will not be used if not defined.

|Name|Scope|Description|
|-|-|-|
|**SECRET\_KEY**|Backend|The secret key for the django backend server, used for cryptographic signing|
|MEDIA\_URL|Backend|The URL where files are available from, these files include the songs and album artworks that were uploaded by users, ex. SERVER_URL/MEDIA\_URL/songs/<id> => link to a specific song|
|MEDIA\_ROOT|Backend|The root folder where media files (songs and album artworks) are stored, additional sub-directories are created automatically, if they do not exist. _This variable is optional, if you run a docker container with a /data directory_|
|SQL\_PATH|Backend| The path to the SQL server file used by the Django DB. _This variable is optional, if you run a docker container with a /data directory_|
|MODEL\_PATH|Backend|The path to pre trained models used for the song feature extraction. _This variable is optional, if you run a docker container with a /data directory_|
|_PRE\_CALC\_JSON\_PATH_|Backend| The path to pre calculated json data, see [Pre Calculated Data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data) |
|_PRE\_CALC\_AUDIO\_PATH_|Backend| The path to the songs from pre calculated song data, see [Pre Calculated Data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data)  |
|_PRE\_CALC\_ALBUM\_ART\_PATH_|Backend| The path to the album artworks from pre calculated song data, see [Pre Calculated Data](https://github.com/Nasenboi/remommender/wiki/Installation#pre-calculated-data)  |
|**FRONTEND_URL**|Backend|A comma separated "list" of URL strings, necessary for CORS.|
|**VITE_BACKEND_BASE_URL**|Frontend|The URL of the backend server|

## Additional Configurations