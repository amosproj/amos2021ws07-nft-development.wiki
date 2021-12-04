## Directory structure overview

This is a summary and meaning of different directories. For more information, please have a look at the `README.md` files which are located in these directories.

* ./assets/

  contains graphical artifacts like logo, some first NFT samples and design mockups

* ./backend/

  Home for the cloud functions (a.k.a "serverless functions") and application server management tasks. Cloud functions are provided services that can be called by the client side browser code.

  * appwrite-functions/

    Appwrite Cloud functions reside in this directory. Each has its own subdirectory. A cloud function is an archive containing an executable or a script that is executed in isolation. Return values are written on standard. We are using return values serialized as JSON.

    - announcement/

      Provides database management CRUD functionality for database documents representing *announcements* (see *glossary* in *Planning Documents*). It uses environment variables `APPWRITE_ENDPOINT`, `APPWRITE_FUNCTION_PROJECT_ID`, `APPWRITE_FUNCTION_DATA`, `APPWRITE_API_KEY`.

    - set-wallet/

      Stores a user's wallet address in the database which makes use of environment variables `APPWRITE_FUNCTION_USER_ID`, `APPWRITE_FUNCTION_DATA`, `APPWRITE_FUNCTION_PROJECT_ID`, `WALLET_COLLECTION_ID`, `APPWRITE_API_KEY` and `APPWRITE_ENDPOINT` .

  * database-collection-schemas/

    Its content indirectly describes database document formats which are grouped into so called "*collection*"s. These collections are initialized by python scripts. For example, it contains the document format for wallet information which is written by the `set-wallet` cloud function and for announcements which are managed by the `announcement` cloud function.

  * python_init_script/

    Includes a python script which is used for setting up the appwrite project. It automatically registers the initial teams with admin or user roles. These scripts need to be called to define Admins for the project. Otherwise some frontend functionality cannot be used which requires Admin privileges.

  * python_service/

    A very simple "Hello World" test.

* ./blockchain/

  Hosts code written in Solidity which is executed as smart contracts in the blockchain (Ethereum). Also contains JavaScript for deploying the Solidity code.

* ./Deliverables/

  Contains a sprint history of the planning documents and Kanban board. The Planning Documents contain organizational but also definitional matters. For example a glossary can be found in the Planning Documents.

* ./Documentation/

  Provides explanation and some traceability for this project.

* ./frontend/

  JavaScript code which is sent by an http server (in our case NginX) to a client, displays the application in the browser and interacts with the server. Also includes environment variables for configuration of the javascript code.

  * nginx/

    Only the single NginX configuration file for the http server.

  * public/

    Those files are situated here which are directly sent to clients. These comprise images, an html frame for ReactJS and website metadata.

  * src/

    Takes care of all ReactJS source code which generates the web application html and browser scripts, executed in clients' browsers.

    - api

      Wrappers around external API functions like smart contract / Solidity API and existing Appwrite API.

    - areas

      Account-specific filter code that can be used to write user or admin-specific functionality code.

    - assets

      Visually related artifacts and settings.

      - img

        Scalable Vectorgraphics for the application, for example the green project's main logo.

      - jss

        Commonly used website style defined as global javascript variables.

    - components

      Commonly used custom *React components* to increase code reuse.

    - hooks

      (Very) Commonly used custom *React hooks*.

    - pages

      Programming code which descibes page contents of the app.

    - utils

      Helper functions. For example time delay, email regex and environment variable default values.

  * ./

    There are javascript project configuration for packages, linting and environment variables. Additionally, a Dockerfile is included for building the docker containing using an image of Nginx.

* ./infrastructure/

  Server deployment related artifacts, mostly configuration but also certificate data. Currently not in the `main` branch.

* ./

  Github Workflow and code formatting related configuration.

  - `.flake8`

    Python linter configuration that is used for the backend code.

For an overview diagram over the software architecture, please have a look at the **Documentation** page in the *Planning Documents* which are located in `./Deliverables/` .