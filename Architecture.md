## Architecture Design Report

We as developers try our best to keep the standards of modern software development. This includes a thought-through architecture. The project has two main components, the backend and frontend which are combined into a single project folder. Yet there are not direct dependencies between them. 

## Project Root

The project root is used to host the two compentents in their respective directories. Additionally the project root folder contains important files used for settings and commands. The _.env_ file, which is not in the github repository for obvious reasons, has to be created and configured manually. To manage the backend server the _manage.py_ file is also located in the project root folder. For deployment purposes a _Dockerfile_ for the backend and a _docker\_compose_ file for the whole deployment are also present in the folder. To assist the deployment run, a _runserver.sh_ is being used as the entrypoint for the backend server. 

## Backend

The backend server uses the django python framework and the ninja syntax for the API endpoints. In he project root there are two folders that are used for the backend: the _remommender_ folder, which contains the basic django server settings, and the  the _apps_ folder, which contains the API endpoints, grouped by their purpose.
In our concept, the _remommender_ folder should not change significantly in the future. Most settings have been configured, or a dynamically set using [[Environment Variables]].
In contrast, any app in the _apps_ folder is likely being adapted during future development.

### apps

We have implemented a fixed base structure for any API app:
The apps folder is also the name of the app. Inside the following files are present, if needed:
|file|purpose|
|-|-|
|init.py|used for python logic, preferably empty|
|api.py|contains the Router class and a ninja style method for each app endpoint|
|consts.py|may be present to contain constant variables|
|methods.py|contains methods that the api functions use, this is being done to simplify the api.py file for a better function overview|
|models.py|contains data models, that only this app will ever access|
|schemas.py|contains api schemas, that are used to verify API input and output data|

If there is more logic, like larger classes, or complex algorithms, additional subfolders may also be used to contain them.

Lastly, a lot of logic and database object are shared among multiple apps, like song objects for example.
To reduce the chance of any circular imports we created a core app, which contains all data objects, schemas and constant variables that are being used across multiple apps. 

## Frontend

\- WIP - 

## Notebooks

In this folder you can find jupyter notebooks that are being used for testing and development.
In the current version a single notebook is present, which shows the development of the emotion slope detection algorithm. 