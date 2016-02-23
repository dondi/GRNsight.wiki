The production GRNsight server runs multiple processes, each accessed by the main GRNsight website (http://dondi.github.io/GRNsight) in specific contexts. These contexts are:

* _production_: The most recent stable version of GRNsight
* _beta_: The branch of GRNsight on which development is taking place

For each version of GRNsight, two processes are then needed:

* _server_: This is the process that accepts GRNmap spreadsheets and parses them into JSON objects for visualization by GRNsight; this process also interacts with Google Analytics to track site activity
* _web-client_: This is the process that delivers the GRNsight user interface

Thus, the GRNsight server runs a total of four processes: _production server_, _production web-client_, _beta server_, and _beta web-client_.

This document describes how the production GRNsight server is set up to run these four processes concurrently.

# Server Processes

Currently, `screen` is used for running the four GRNsight server processes. This lets the processes run “headless” while still keeping their console output available. To run the processes:

## Clone the GitHub Repositories

Clone the GitHub repository for GRNsight twice: once for the _production_ deployment and another for the _beta_ deployment. The clones should be given distinct destination directory names so you can tell them apart.

    $ git clone https://github.com/dondi/GRNsight.git GRNsight-production
    $ git clone https://github.com/dondi/GRNsight.git GRNsight-beta

For the clone that will run the _beta_ version of GRNsight, make sure to checkout the `beta` branch.

    $ cd GRNsight-beta
    $ git checkout beta

## Install Dependencies

Follow the instructions in https://github.com/dondi/GRNsight/wiki/Running-the-Applications to get each clone ready.

The GRNsight _production server_ should also have PEM files in the `server` subdirectory for interacting with the GRNsight and GRNmap Google Analytics accounts. This is private data and so must be acquired from the GRNsight principal investigators.

## Start the Processes

The overall outline for starting each process is the same, differing in terms of directory and environment variables:

1. Start `screen`
2. `cd` to the appropriate directory
3. Run `nodejs app.js` with the corresponding environment variables. (in some environments, the Node executable is named `node` alone; adjust accordingly)

With this in mind, the specific instructions are as follows (using the target directories from the earlier examples).

### _production web-client_

    $ screen
    $ cd GRNsight-production/web-client
    $ NODE_ENV=production nodejs app.js

### _production server_

    $ screen
    $ cd GRNsight-production/server
    $ NODE_ENV=production SERVICE_EMAIL=<GRNsight service email> GRNMAP_SERVICE_EMAIL=<GRNmap service email> nodejs app.js

The values of `GRNsight service email` and `GRNmap service email` are private and must be acquired from the GRNsight principal investigators.

### _beta web-client_

    $ screen
    $ cd GRNsight-beta/web-client
    $ NODE_ENV=beta nodejs app.js

### _beta server_

    $ screen
    $ cd GRNsight-beta/server
    $ NODE_ENV=beta SERVICE_EMAIL=<GRNsight service email> GRNMAP_SERVICE_EMAIL=<GRNmap service email> nodejs app.js

Once the processes have launched, test them by accessing the Home and Beta pages of http://dondi.github.io/GRNsight

## Restarting the Server

If the screens were opened in the order above, the screens should be listed as follows:
    
    beta server
    beta web-client
    production server
    production web-client

To restart the server, complete the following steps:

1. Go to screen that contains the server of whichever version was updated.
2. Ctrl+C to stop the server.
3. Enter the command: `git pull origin -name-`
    - `-name-` refers to either beta or master, depending on which server you are restarting.
4. Push up arrow to restart using the previous command (or reenter the "start" command).

# Server Paths

The four processes can coexist because they all run on different ports. To hide these ports from the outside, the GRNsight server uses [Nginx](https://www.nginx.com) to map paths to ports:

    location /server/ {
        proxy_pass http://localhost:3000/;
    }

    location /client/ {
        proxy_pass http://localhost:3001/;
    }

    location /beta/server/ {
        proxy_pass http://grnsight.cs.lmu.edu:4000/;
    }

    location /beta/client/ {
        proxy_pass http://grnsight.cs.lmu.edu:4001/;
    }

# Important SSH Commands

* To start a new screen: `screen`
* To see a list of current screens: `screen -r`
* To start a particular screen: `screen -r ####`
    - The number value corresponds to the screen id listed using `screen -r`.
* Exit a screen (while keeping the screen active): `Ctrl+A d`
* Exit a screen (close the screen): `Ctrl+a :quit`
* To see which node processes are running and who owns them: `ps aux | grep node`