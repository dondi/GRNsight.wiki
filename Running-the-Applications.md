### Dependency Installation
Before running the applications for the first time, you must first install the dependencies. These instructions assume you already have Nodejs installed.

Navigate to the server directory

    cd ~/GRNsight/server

Install the package

    npm install

Repeat for the Web Client

    cd ~/GRNsight/server
    
    npm install

For testing, you may need to install mocha at a global level

    npm install -g mocha 

### Running the Server
Navigate to the server directory, i.e.

    cd ~/GRNsight/server

To run the server, enter the following in Terminal

    node app.js

### Running the Web Client
Navigate to Web Client directory in a separate Terminal window

    cd ~/GRNsight/web-client

To run the web client, enter the following

    node app.js
