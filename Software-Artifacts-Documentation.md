date: 10th February 2022

## Directory structure overview

This is a summary and meaning of different directories. For more information, please have a look at the `README.md` files which are located in these directories.

* ./assets/

  contains graphical artifacts like logo, some first NFT samples and design mockups

* ./backend/

  Home for the application server management and service configuration. Includes periodic server tasks, database, automatization for deployment and configuration.

  * cronjob-docker

    Scripts supposed to run periodically on the server.

    * blockchain_crawler.py

      Server's Blockchain configuration. It loads up to date blockchain ABIs (for accessing Smart Contracts) into an ABI database collection and NFT Drops into an NFT Drop database collection.

      You can also call this script manually, to initialize the database documents at deployment. The provided README explains environment variables required as arguments.

  * configuration/

    Includes a python script which is used for setting up the appwrite project. It automatically registers the initial teams with admin or user roles plus database collections. The script needs to be called to predefine Admins for the project. Otherwise some frontend functionality cannot be used which requires Admin privileges.

    - configure_appwrite.py

      Its content indirectly describes database document formats which are grouped into so called "*collection*"s. These collections are initialized by this python script during deployment. Part of it is the announcement, blockchain ABI and NFT Drop schema. These need to be initialized for announcement and NFT Drop features to work. Whenever it will call the python scripts, a new eponymous collection is created in Appwrite.

  * setup_appwrite

    Only inteded for System tests. Got kind of obsolete with the Cypress tests in the `frontend` folder. It includes automation scripts for initializing the Appwrite project and admin accounts via API commands and via the Appwrite Web Console using hardcoded DOM element paths as CSS selectors with pupeteer (which is quite unstable, therefore we switchedd to Cypress).

    * integration_tests

      Was intended to provide system tests. This could be easily removed. Since it uses pupeteer and hardcoded CSS selectors, the only example test is likely unreliable and most likely will fail at the moment since the frontend changed often.

* ./blockchain/

  Hosts code written in Solidity which is executed as smart contracts in the blockchain (Ethereum). Also contains JavaScript for deploying the Solidity code.

  For more details, see the README.md there.

* ./Deliverables/

  Contains a sprint history of the planning documents and Kanban board, our homework. The Planning Documents contain organizational but also definitional matters. For example a glossary can be found in the Planning Documents.

  This directory provides some traceability for this project together with the documentation.

* ./Documentation/

  Provides explanation. This is actually has been part of the deliverables.

* ./frontend/

  JavaScript code which is sent by an http server (in our case NginX) to a client, displays the application in the browser and interacts with the server. Also includes environment variables for configuration of the javascript code and some static example assets.

  * cypress/

    Contains system and integration tests using JavaScript Cypress.

  * nginx/

    Only the single NginX configuration file for the frontend http server.

  * public/

    Those files are situated here which are directly sent to clients. These comprise images, an html frame for ReactJS and website metadata.

  * src/

    Takes care of all ReactJS source code which generates the web application html and browser scripts, executed in clients' browsers.

    - api

      Wrappers around external API functions like smart contract / Solidity API and existing Appwrite API.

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

    There are configuration for javascript packages, Cypress, linting and environment variables. Additionally, a Dockerfile is included for building the docker containing using an image of Nginx. The docker container is intended for running in production.

    You can also use Visual Studio Code, load the `frontend` folder and can start (run) a development server right there.

* ./

  Github Workflow and code formatting related configuration.

For an overview diagram over the software architecture, please have a look at the **Documentation** page in the *Planning Documents* which are located in `./Deliverables/` .