## Architecture Design

We as developers try our best to keep the standards of modern software development. This includes a thought-through architecture. The project has two main components, the backend and frontend, which are combined into a single project folder. Yet there are not direct dependencies between them. 

## Project Root

The project root is used to host the two compentents in their respective directories. Additionally the project root folder contains important files used for settings and commands. The _.env_ file, which is not in the github repository for obvious reasons, has to be created and configured manually, if needed (see [[Installation]]). To manage the backend server, the _manage.py_ file is located in the project root folder as well. For deployment purposes a _Dockerfile_ for the backend and a _docker\_compose_ file for the whole deployment are also present in the folder. To assist the deployment run, a _runserver.sh_ script is being used as the entrypoint of the backend server. 

## Backend

The backend server uses the [Django](https://www.djangoproject.com/) Python framework and the [Ninja](https://django-ninja.dev/) library for the API endpoints. We chose Django based on our previous experience with it and its feature rich yet simple built.  
In the project root, there are two folders that are used by the backend: the _remommender_ folder, which contains the basic Django server settings, and the  the _apps_ folder, which contains the API endpoints and respective logic, grouped by their purpose.
In our concept, the _remommender_ folder should not change significantly in the future. Most settings have been configured, or a dynamically set using [[Environment Variables]].
In contrast, any app in the _apps_ folder is likely being adapted during future development.

### apps

We have implemented a fixed base structure for any API app:
The folders name shall be the same as the app. Inside of the folder the following files are present, if needed:
| File | Purpose |
| - | - |
| \_\_init\_\_.py | Used for python logic, preferably empty |
| api.py | Contains the Router class and a Ninja style method for each app API endpoint |
| consts.py | Might be present and contains constants |
| methods.py | Contains methods used by API functions, this is being done to simplify the api.py file for a better overview |
| models.py | Contains data models that only this app will access |
| schemas.py | Contains API schemas that are used to verify API input and output data |

If there is more logic, like larger classes, or complex algorithms, additional subfolders may also be used to contain them.

Currently, there are four apps:
* The _recommendations_ app is responsible for generating the song recommendations.
* The _session_ app is used to manage sessions.
* The _songs_ (and _albums_) app is used to manage song inventory, e.g., adding / deleting songs and viewing the album library.
* Lastly, a lot of logic and database objects are shared among multiple apps, like song objects for example. To reduce the chance of any circular imports, we created a _core_ app, which contains all data objects, schemas and constant variables that are being used across multiple apps. 

## Frontend

The frontend is built using [React.js](https://react.dev/) and [TypeScript](https://www.typescriptlang.org/). Furthermore, [Tailwind.css](https://tailwindcss.com/) has been used to simplify styling and many UI components have been derived from [shadcn](https://ui.shadcn.com/). This setup reduces frontend development overhead and allows focussing on developing actual features, rather than spending time on layouting and styling from scratch. This was essential due to the complex nature of the project and the limited time available.

The frontend code is located in the _frontend_ folder. In this folder, there are JSON files which npm uses for dependency management (_package.json_ / _package-lock.json_), some configuration files (e.g. for react-router) and a Dockerfile to build a Docker image for running the frontend. The main source code is located in the _frontend/app/_ directory. Here, you will find the following:

| Name | Type | Purpose / Content |
|-|-|-|
| components | Folder | Contains individual components such as the audio player (_audio-player.tsx_) or the recorder settings pane (_recorder-settings.tsx_). _components/ui/_ contains UI elements from the shadcn library which are used within the project. 
| context | Folder | Contains the audio context (_audio-context.tsx_). The audio context is used to store and modify the currently playing song / album. |
| hooks | Folder | Contains hooks, currently only the _useIsMobile()_ hook necessary for the sidebar component. |
| lib | Folder | Contains classes, functions and types, e.g. for communicating with the backend (_APIRequests.ts_) or recording audio (_AudioRecorder.ts_). |
| routes | Folder | Contains TSX files for the actual routes / pages (e.g. _albums.tsx_ for the URL _/library/albums_). |
| app.css | CSS file | Defines custom styling for the application. |
| root.tsx | TSX file | Defines the root layout of the application which is identical for every page (sidebar on the left, audio player at the bottom, ...). |
| routes.tsx | TSX file | Contains the react-router RouteConfig. Defines the routes of the frontend and maps it to specific TSX files located in the _routes/_ folder. |

#### Audio Conversion
Recording audio in a browser can be tricky because each browser vendor records audio in a different format, e.g. Firefox records in OGG, Chrome in a WebM container. To ensure compatibility with the backend, if OGG recording is not supported, [ffmpeg-wasm](https://ffmpegwasm.netlify.app/) is used within the frontend to convert the audio to WAV first. ffmpeg-wasm uses WebAssembly to run directly in the browser. The backend does not support WebM containers, meaning that without this workaround, the application would not be compatible with Google Chrome and other Chromium-based browsers.

## Notebooks

In this folder you can find jupyter notebooks that are being used for testing and development.
In the current version a single notebook is present, which shows the development of the emotion slope detection algorithm. 