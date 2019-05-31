The production GRNsight server runs multiple processes, each accessed by the main GRNsight website (http://dondi.github.io/GRNsight) in specific contexts. These contexts are:

* _production_: The most recent stable version of GRNsight
* _beta_: The branch of GRNsight on which development is taking place

For each version of GRNsight, two processes are then needed:

* _server_: This is the process that accepts GRNmap spreadsheets and parses them into JSON objects for visualization by GRNsight; this process also interacts with Google Analytics to track site activity
* _web-client_: This is the process that delivers the GRNsight user interface

Thus, the GRNsight server runs a total of four processes: _production server_, _production web-client_, _beta server_, and _beta web-client_.

In all, the _beta_ server includes all of the current changes and updates produced by your team before it has been pushed to the current official version of GRNsight. 

This document describes how the production GRNsight server is set up to run these four processes concurrently.

# Server Processes
**NOTE:** The following instructions are not necessary to the initial setup of GRNsight on your machine. Once your team feels the code is running properly and you are all ready to update the current proto-version of GRNsight, only then will you need to worry about refreshing the beta server with the new version of the code.

## Starting the Process
Currently, `screen` is used for running the GRNsight processes. This lets the processes run “headless” while still keeping their console output available. To run the processes:

## Clone the GitHub Repositories

Clone the GitHub repository for GRNsight twice: once for the _production_ deployment and another for the _beta_ deployment. The clones should be given distinct destination directory names so you can tell them apart.

    $ git clone https://github.com/dondi/GRNsight.git GRNsight-production
    $ git clone https://github.com/dondi/GRNsight.git GRNsight-beta

For the clone that will run the _beta_ version of GRNsight, make sure to checkout the `beta` branch.

    $ cd GRNsight-beta
    $ git checkout beta

## Install Dependencies

Follow the installation instructions in https://github.com/dondi/GRNsight/wiki/Running-the-Applications to get each clone ready.

## PEM Files for Production Deployment

The GRNsight _production_ clone should also have PEM files in its directory for interacting with the GRNsight and GRNmap Google Analytics accounts. This is private data and so must be acquired from the GRNsight principal investigators.

## _New_ Self-Signed Key and Certificate Files for Developer Deployment

Now that GRNsight is thoroughly served via the secure HTTPS protocol, developers must create a self-signed certificate and place it into the `encryption` folder located within GRNsight. Two files must be created, one with the suffix ".key" and the other with the suffix ".cert". On Linux/Mac, the command `openssl req -nodes -new -x509 -keyout server.key -out server.cert` will generate these two files.

## _New_ Key and Certificate Files for Production Deployment

The third-party signed keys and certificates have already been generated specifically for GRNsight's production and beta versions. They currently exist in both the production and beta servers. If for any reason, GRNsight must be deleted off any of these two servers, it is important to preserve these two files in a separate location before doing so.

## Start the Processes

The overall outline for starting each process is the same, differing in terms of directory and environment variables:

1. Start `screen`
2. `cd` to the GRNsight directory
3. Run `npm run start-prod` with the corresponding environment variables

With this in mind, the specific instructions are as follows (using the target directories from the earlier examples).

### _production_ clone

These instructions will start both the _server_ and _web-client_ processes for the _production_ deployment.

    $ screen
    $ cd GRNsight-production
    $ NODE_ENV=production SERVICE_EMAIL=<GRNsight service email> GRNMAP_SERVICE_EMAIL=<GRNmap service email> npm run start-prod

The values of `GRNsight service email` and `GRNmap service email` are private and must be acquired from the GRNsight principal investigators.

### _beta_ clone

These instructions will start both the _server_ and _web-client_ processes for the _beta_ deployment.

    $ screen
    $ cd GRNsight-beta
    $ NODE_ENV=beta SERVICE_EMAIL=<GRNsight service email> GRNMAP_SERVICE_EMAIL=<GRNmap service email> npm run start-prod

Once the processes have launched, test them by accessing the Home and Beta pages of http://dondi.github.io/GRNsight

## Updating GRNsight

When a new version is pushed to the GRNsight repository, the corresponding clone (_production_ or _beta_) will need to be updated. To do so, complete the following steps:

1. Go to the GRNsight directory:

        cd GRNsight-production

   or

        cd GRNsight-beta

2. Pull the latest code from GitHub:

        git pull

3. If the updated code includes new library dependencies, install them:

        npm install

The `screen` processes should detect the change and restart the processes accordingly. If in doubt, use `screen -r` (see below) in another command-line window prior to performing the `git pull` in order to monitor the console logs for this restart message.

## Restarting GRNsight

If the screens were opened in the order above, the screens should be listed as follows:
    
    beta
    production

To restart the GRNsight processes, complete the following steps:

1. Go to screen that contains the processes of whichever version needs to be restarted.
2. Ctrl+C to stop the server (if needed).
3. Push the up arrow to restart using the previous command (or retype the appropriate command from the instructions above).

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