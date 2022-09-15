### Downloading the Files
The first step to being able to view and edit the code on this project as well as run the application is to clone this repository, either by downloading the zip of the files or by using the following git command in your command line:

    git clone https://github.com/dondi/GRNsight.git

### Running the Application
#### Version Notice
As of this writing, GRNsight uses Node.js 8.4.0, but it also runs on recent versions _except_ Node 17 due to a [one-time issue regarding SSL](https://stackoverflow.com/a/69789658). The following instructions assume you have Node.js installed (see [Library Requirements page](https://github.com/dondi/GRNsight/wiki/Library-Requirements) for download details).

#### Dependency Installation
Before running the applications for the first time, you must first install the dependencies using `npm`.

Navigate to the directory that contains the GRNsight project (substitute `<GRNsight folder>` accordingly in the commands below) and install the project’s dependencies.

    cd <GRNsight folder>
    npm install

When running GRNsight on platforms other than macOS, you may see this error:

    npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.1.1 (node_modules/nodemon/node_modules/chokidar/node_modules/fsevents):
    npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.1.1: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})

As stated by the warning, this is an _optional_ dependency, and thus is not an issue when running GRNsight.

#### Running GRNsight in Development Mode

1. Navigate to the GRNsight directory and enter the following in Terminal

       cd <GRNsight folder>
       npm run start-dev

2. In a web browser, navigate to **localhost:5001** to access the running local GRNsight application. This will provide you with a view of the current state of the GRNsight site as the code on your computer produces it.

* _Compatibility note:_ On recent versions of macOS, a service called “AirPlay Receiver” has been added which happens to use port 5000, the same port used by the GRNsight local dev server. As such, in order to allow the local dev server to run, “AirPlay Receiver” needs to be disabled in System Preferences > Sharing while GRNsight development is taking place
