### Version Notice
As of this writing, GRNsight uses Node.js 8.4.0.

### Dependency Installation
Before running the applications for the first time, you must first install the dependencies using `npm`. These instructions assume you already have Node.js installed.

Navigate to the directory that contains the GRNsight project (substitute `<GRNsight folder>` accordingly in the commands below) and install the project’s dependencies.

    cd <GRNsight folder>
    npm install

When running GRNsight on platforms other than macOS, you may see this error:

    npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.1.1 (node_modules/nodemon/node_modules/chokidar/node_modules/fsevents):
    npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.1.1: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})

As stated by the warning, this is an _optional_ dependency, and thus is not an issue when running GRNsight.

### Running GRNSight in Development Mode

1. Navigate to the GRNsight directory and enter the following in Terminal

       cd <GRNsight folder>
       npm run start-dev

2. In a web browser, navigate to **localhost:5001** to access the running local GRNsight application.