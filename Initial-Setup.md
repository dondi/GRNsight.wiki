There are multiple steps to setting up your development environment to work on the GRNsight project.

0. [Before you begin](https://github.com/dondi/GRNsight/wiki/Initial-Setup#0-before-you-begin)
1. [Cloning the repository](https://github.com/dondi/GRNsight/wiki/Initial-Setup#1-cloning-the-repository)
2. [Dependency installation](https://github.com/dondi/GRNsight/wiki/Initial-Setup#2-dependency-installation)
3. [Database setup](https://github.com/dondi/GRNsight/wiki/Initial-Setup#3-database-setup)
4. [Running GRNsight Classic in development mode](https://github.com/dondi/GRNsight/wiki/Initial-Setup#4-running-grnsight-classic-in-development-mode)
5. [Running GRNsight React in development mode](https://github.com/dondi/GRNsight/wiki/Initial-Setup#4-running-grnsight-classic-in-development-mode)

### 0. Before You Begin

These instructions assume that you already have the following installed:
- A code editor such as [Visual Studio Code (VS Code)](https://code.visualstudio.com/download)
  - Note that GRNsight uses [Prettier](https://prettier.io/) for code formatting.  Prettier can be installed as an extension from inside VS Code.  Once it is installed, go to File > Preferences > Settings > Editor: Default Formatter and select Prettier from the dropdown menu.  The GRNsight code formatting conventions are stored in the GitHub repository. Code formatting can be invoked manually in VS Code by pressing `Alt-Shift-F` or you can have it format automatically by going to File > Preferences > Settings and checking the box for Editor: Format on Save.
- [Git](https://github.com/git-guides/install-git)
    - You also need to be able to authenticate.  Windows users can use [GitHub CLI](https://cli.github.com/).
- [Node.js/NPM](https://nodejs.org/) LTS v18.20.8 (Node.js) & v10.8.2 (NPM)
    - As of this writing, the GRNsight server uses Node.js 18.19.1 (and npm version 9.2.0), but v18.20.8 is what is currently available. GRNsight also runs on recent versions _except_ Node 17 due to a [one-time issue regarding SSL](https://stackoverflow.com/a/69789658). Changing to Node 16 and below or Node 18 or above addresses this.
    - To install, go to https://nodejs.org/en/download/
    - NPM is bundled with node.js
    - GRNsight may need to run on a different version of node than is used for your other projects. Follow [these instructions](https://github.com/dondi/GRNsight/wiki/Temporary-switch-to-a-different-version-of-node-for-macOS) to make a temporary switch to a different version of node.
- [PostgreSQL](https://www.postgresql.org/download/)
    - As of this writing, the GRNsight server uses PostgreSQL v16.8, but more recent versions should work. There are more detailed instructions for installing PostgreSQL [on this page](https://github.com/dondi/GRNsight/wiki/Installing-PostgreSQL-on-your-computer) and setting up the GRNsight database in [section 3](https://github.com/dondi/GRNsight/wiki/Initial-Setup#3-database-setup).
- [Python](https://www.python.org/downloads/) is required for the loading scripts used to load data into the database.

### 1. Cloning the Repository
The first step to being able to view and edit the code on this project as well as run the application is to clone this repository, either by downloading the zip of the files or by using the following git command in your command line:

    git clone https://github.com/dondi/GRNsight.git
 
### 2. Dependency Installation
Before running the applications for the first time, you must first install the dependencies using `npm`.

Navigate to the directory that contains the GRNsight project (substitute `<GRNsight folder>` accordingly in the commands below) and install the project’s dependencies.

    cd <GRNsight folder>
    npm ci

_Note that `npm ci` is recommended instead of `npm install` because it will provide the exact versions of the libraries that GRNsight uses.  This ensures that each developer is using the same libraries for consistency and helps prevent bugs that would be difficult to track down due to different library versions between developers._

When running GRNsight on platforms other than macOS, you may see this error:

    npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.1.1 (node_modules/nodemon/node_modules/chokidar/node_modules/fsevents):
    npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.1.1: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})

As stated by the warning, this is an _optional_ dependency, and thus is not an issue when running GRNsight.

### 3. Database setup
In order to run the local GRNsight application, you need to set up a local copy of the GRNsight database. 

0. Before you get to the GRNsight-specific steps, you need to do the following, which is discussed in more detail on [this page](https://github.com/dondi/GRNsight/wiki/Installing-PostgreSQL-on-your-computer).
    - Install PostgreSQL.
    - Make sure that you can invoke Postgres commands on the command line.
    - Make sure that you have/add the password for the default user postgres, or create a new user or superuser with a password if this was not done during the installation process. This is necessary so that GRNsight can use these credentials to log in to your database to perform database calls.
    - Manually start the server or configure your system to start it automatically.

1. Setup the Database Schema according to the [instructions found in the `README.md` file located in the `schema` folder](https://github.com/dondi/GRNsight/blob/main/database/schema/README.md).

2. [Install Python Dependencies](https://github.com/dondi/GRNsight/blob/main/database/README.md#2-install-python-dependencies)

3. [Populate Data into the Database](https://github.com/dondi/GRNsight/blob/main/database/README.md#3-populate-data-into-database)
    1. Expression Database: [basic instructions](https://github.com/dondi/GRNsight/blob/main/database/README.md#1-expression-database) for loading released versions of the data and [more details](https://github.com/dondi/GRNsight/blob/main/database/expression-database/README.md) on how to update or add new datasets to the Expression Database (optional)
    2. Network Database: [basic instructions](https://github.com/dondi/GRNsight/blob/main/database/README.md#2-network-database-for-grn-gene-regulatory-network-and-ppi-protein-protein-interactions) for loading released versions of the data and and [more details](https://github.com/dondi/GRNsight/blob/main/database/network-database/README.md) on how to newly retrieve data from AllianceMine (optional)

4. Configure environment variables.  After you have a local instance of the GRNsight database on your machine, you will need to configure the environment variables for GRNsight to access your database.
    
   1. Navigate to the top-level GRNsight directory and create a file named `.env`.

   2. Inside the `.env` file add the following lines, replacing the \<password> and \<user> with the requested information.

           DB_USERNAME=<user>
           DB_PASSWORD=<password>

### 4. Running GRNsight Classic in Development Mode
0. If you are not configured to start the database server automatically, you will need to start it manually: 

       pg_ctl start -D location-of-cluster

1. Navigate to the GRNsight directory and enter the following in Terminal

       cd <GRNsight folder>
       npm run start-dev

   * If you run into the following error:
     ```
     TypeError [ERR_INVALID_ARG_TYPE]: The "options.cwd" property must be of type string or an instance of Buffer or URL. Received function wrappedCwd
     ```

     ...run this command:
     ```
     npm install --save-dev parallelshell@3.0.1
     ```
   
   * If that causes the following error:
     ```
     Error: Cannot find module 'C:\Users\kdahlqui\Desktop\GRNsight\node_modules\parallelshell\index.js'
     ```

     ...delete _node-options_ from inside the GRNsight folder and run `npm install`
    
   * If you receive a Google Analytics error, delete the _node-modules_ folder from the GRNsight folder and run `npm update`

2. In a web browser, navigate to **http://localhost:5001** to access the running local GRNsight application. This will provide you with a view of the current state of the GRNsight site as the code on your computer produces it.

* _Compatibility note:_ On recent versions of macOS, a service called “AirPlay Receiver” has been added which happens to use port 5000, the same port used by the GRNsight local dev server. As such, in order to allow the local dev server to run, “AirPlay Receiver” needs to be disabled. If you have a macOS Monterey 12 or earlier go into System Preferences > Sharing or if you have a macOS Ventura 13 or later go into System Preferences > AirDrop & Continuity (or AirDrop & Handoff) and disable "AirPlay Receiver" while GRNsight development is taking place

#### Reuse Commands 
There are some commands that you only need to use once during the initial setup process, but there are also commands that you have to use every time you run GRNsight from code. 
  - (If necessary) change the version of npm: `export PATH="your path to node@version"`
  - Running GRNsight in developer mode

       ```
       cd <GRNsight folder>
       npm run start-dev
       ```
  - Starting the database: `pg_ctl start -D location-of-cluster`
  - Stopping the database: `pg_ctl stop -D location-of-cluster`
    - _Note that if you have your computer configured to start the database server automatically, you will not need to manually start/stop the database._ 

### 5. Running GRNsight React in Development Mode
0. In order to deploy the React web app version of GRNsight, you need to have GRNsight Classic running first via the steps above.

1. Once GRNsight Classic is running, in a new terminal window, navigate into the `web-client` folder of GRNsight (_not `web-client-classic`_) and run the command `npm run dev`:

       ```
       cd <GRNsight folder>
       cd web-client
       npm run dev
       ```

   * If you run into the following warning:

     ```
     You are using Node.js [XX.XX.XX]. Vite requires Node.js version 20.19+ or 22.12+. Please upgrade your Node.js version.
     ```

     or the following error:
     ```
     error when starting dev server:
     TypeError: crypto.hash is not a function at getHash ...
     ```

     ...run this command:
     ```
     nvm use 22 || nvm use 20
     ```
     and those version numbers can be edited to whichever your device says is needed at the time, in the case of future releases/updates.

     Now try running `npm run dev` again and you should see Vite activate.

2. In a web browser, navigate to **http://localhost:5173/GRNsight/react-thesis-4081/** to access the running local GRNsight React application. This will provide you with a view of the current state of the GRNsight React web app as the code on your computer produces it.