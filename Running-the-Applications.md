### Dependency Installation
Before running the applications for the first time, you must first install the dependencies using npm. These instructions assume you already have Node.js installed.

1. Navigate to the root directory and install the package.

        cd ~/GRNsight
        npm install

2. Repeat for the _server_ directory

        cd ~/GRNsight/server
        npm install

3. Repeat for the _web-client_ directory. 

        cd ~/GRNsight/web-client    
        npm install

***Note: Beta 2.0.0 has been updated such that the dependencies only need to be installed in the root directory (only step 1).***

### Running GRNSight

1. Run the Server: Navigate to the server directory and enter the following in Terminal

        cd ~/GRNsight/server
        node app.js

2. Run the Web Client: In a _separate_ Terminal window, navigate to the web-client directory and enter the following

        cd ~/GRNsight/web-client
        node app.js

3. In a web browser, navigate to **localhost:5001** to access the running local GRNsight application.

***Note: Beta 2.0.0 has been updated such that only "npm start" needs to be run in the root directory (eliminates step 1 and 2).***