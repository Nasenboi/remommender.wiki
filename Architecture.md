## Architecture Design Report

We as developers try our best to keep the standards of modern software development. This includes a thought-through architecture. The project has two main components, the backend and frontend which are combined into a single project folder. Yet there are not direct dependencies between them. 

## Project Root

The project root is used to host the two compentents in their respective directories. Additionally the project root folder contains important files used for settings and commands. The _.env_ file, which is not in the github repository for obvious reasons, has to be created and configured manually. To manage the backend server the _manage.py_ file is also located in the project root folder. For deployment purposes a _Dockerfile_ for the backend and a _docker\_compose_ file for the whole deployment are also present in the folder. To assist the deployment run, a _runserver.sh_ is being used as the entrypoint for the backend server. 

## Backend

The backend server uses the django python framework and the ninja syntax for the API endpoints. In he project root there are two folders that are used for the backend: the _remommender_ folder, which contains the basic django server settings, and the  the _apps_ folder, which contains the API endpoints, grouped by their purpose.
In our concept, the remommender folder should not change significantly in the future. Most settings have been configured, or a dynamically set using [environment variables](Environment Variables). 

## Frontend

## Notebooks