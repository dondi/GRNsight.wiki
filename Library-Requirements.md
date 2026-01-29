These requirements were last reviewed March 19, 2025 as part of issue [https://github.com/dondi/GRNsight/issues/1189](#1189). For GRNsight to run, it is safest to have exactly the versions specified.

[Node.js/NPM](https://nodejs.org/) LTS v18.20.8 (Node.js) & v10.8.2 (NPM)
* To install, go to https://nodejs.org/en/download/
* NPM is bundled with node.js
* Note that the server is running Node.js v18.19.1, but v18.20.8 is what is currently available.  Newer versions of Node.js appear to be compatible as well, with the exception of Node 17 due to a [one-time issue involving SSL](https://stackoverflow.com/a/69789658). Changing to Node 16 and below or Node 18 or above addresses this.

_Note that when you run_ `npm install` _as part of the [Initial Setup](https://github.com/dondi/GRNsight/wiki/Initial-Setup#running-the-application), these packages will load automatically._

[Node-xlsx](https://github.com/mgcrea/node-xlsx) v0.24.0 - released on 3/2/2023
* To install, use `$ npm install node-xlsx@0.24.0`

[Mocha](https://github.com/mochajs/mocha) v11.1.0 - released on 2/27/2024
* To install, use `$ npm install mocha`

[Pug](https://github.com/pugjs/pug) v3.0.3 - released on 2/17/2023
* To install, use `$ npm install pug@3.0.3`
* Note: Jade has been renamed to Pug and should be installed with the new package name.

[Google Apis](https://github.com/google/google-api-nodejs-client) v144.0.0 - released on 2/1/2024
* To install, use `$ npm install googleapis --save`

[Multiparty](https://github.com/andrewrk/node-multiparty/) v4.2.3 - released on 10/20/2021
* To install, use `$ npm install multiparty`

[Cors](https://github.com/troygoode/node-cors/) v2.8.1 - released on 9/8/2016
* To install, use `$ npm install cors`

[Chai](https://github.com/chaijs/chai) v4.5.0 - released on 2/16/2024
* To install, use `$ npm install chai`

[Cytoscape](https://github.com/cytoscape/cytoscape.js) v3.31.0 - released on 3/9/2024
* To install, use `$ npm install cytoscape`

[Stylus](https://github.com/stylus/stylus) v0.54.5 - released on 4/27/2016
* To install, use `$ npm install stylus`

[nyc](https://github.com/istanbuljs/nyc) v15.1.0 - released on 5/20/2020
* To install, use `$ npm install nyc`
* Note: Replaces Istanbul for code coverage -- Istanbul has been deprecated in favor of nyc, which provides improved support for modern JavaScript environments."

[Express](https://github.com/strongloop/express) v4.21.2 - released on 9/14/2023
* To install, use `$ npm install express@4.21.2`

[Moment](https://github.com/moment/moment/) v2.30.1 - released on 12/28/2023
* To install, use `$ npm install moment`

[Should](https://github.com/tj/should.js/) v13.2.3 - released on 1/5/2018
* To install, use `$ npm install should`

[Supertest](https://github.com/visionmedia/supertest) v7.0.0 - released on 11/16/2023
* To install, use `$ npm install supertest`

[ESLint](https://github.com/eslint/eslint) v9.20.1 - released on 2/26/2024
* To install, use `$ npm install eslint`
* Note: As of ESLint v9, `.eslintignore` is no longer supported. Instead, define ignored files in `eslint.config.js` under the `ignores` property. 
* Note: `.eslintrc.*` is deprecated; migrate configurations to `eslint.config.js` following [the official migration guide](https://eslint.org/docs/latest/use/configure/migration-guide).


[Webpack](https://github.com/webpack/webpack) v5.97.1 - released on 3/13/2024
* To install, use `$ npm install webpack`

[Coveralls](https://github.com/nickmerwin/node-coveralls) v3.1.1 - released on 11/24/2020
* To install, use `$ npm install coveralls`

[Sequelize](https://github.com/sequelize/sequelize) v6.37.5 - released on 3/10/2024
* To install, use `$ npm install sequelize`

## Dependency Update Procedure

When we are made aware of an update to these dependencies (we can proactively sign up for notifications on most of these), the process for validating the update would be:

1. Install the update on `beta`
2. Observe beta to see how well the update fares
3. After sufficient successful use, we can update `main` accordingly and update this document
4. If an update breaks `beta`, we update this document with a fixed version
5. Periodically (~every 6 months) we can revisit the "capped" versions to decide what needs to be done for that version.