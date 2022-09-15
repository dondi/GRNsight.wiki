These requirements were last reviewed February 11, 2019 as part of issue [https://github.com/dondi/GRNsight/issues/717](#717). For GRNsight to run, it is safest to have exactly the versions specified.

[Node.js/NPM](https://nodejs.org/) LTS v10.15.1 (Node.js) & v6.4.1 (NPM) - released on 1/29/2019 (Node.js) & released on 8/29/2018 (NPM)
* To install, go to https://nodejs.org/en/download/
* NPM is bundled with node.js
* Note: GRNsight uses the LTS (Long Term Support) version of Node, which is the version that will remain constant and be continuously supported until April 2020.
* Newer versions of Node.js appear to be compatible as well, with the exception of Node 17 due to a [one-time issue involving SSL](https://stackoverflow.com/a/69789658). Changing to Node 16 and below or Node 18 or above addresses this.

[Node-xlsx](https://github.com/mgcrea/node-xlsx) v0.7.2 - released on 6/13/2016
* To install, use `$ npm install node-xlsx@0.7.2`

[Mocha](https://github.com/mochajs/mocha) v2.5.3 - released on 5/25/2016
* To install, use `$ npm install mocha`

[Jade](https://github.com/pugjs/pug) v1.11.0 - released on 5/14/2015
* To install, use `$ npm install jade`

[Google Apis](https://github.com/google/google-api-nodejs-client) v1.1.5 - released on 5/17/2015
* To install, use `$ npm install googleapis --save`

[Multiparty](https://github.com/andrewrk/node-multiparty/) v4.1.3 - released on 1/22/2017
* To install, use `$ npm install multiparty`

[Cors](https://github.com/troygoode/node-cors/) v2.8.1 - released on 9/8/2016
* To install, use `$ npm install cors`

[Chai](https://github.com/chaijs/chai) v4.1.2 - released on 8/31/2017
* To install, use `$ npm install chai`

[Cytoscape](https://github.com/cytoscape/cytoscape.js) v2.7.14 - released on 1/1/2017
* To install, use `$ npm install cytoscape`

[Stylus](https://github.com/stylus/stylus) v0.54.5 - released on 4/27/2016
* To install, use `$ npm install stylus`

[Istanbul](https://github.com/gotwarlost/istanbul) v0.4.5 - released on 4/21/2016
* To install, use `$ npm install istanbul`

[Express](https://github.com/strongloop/express) v4.16.0 - released before 9/28/2017
* To install, use `$ npm install express@v3.3.8`
* For GRNsight to run, you must use an older version of this library than is currently released.

[Moment](https://github.com/moment/moment/) v2.17.1 - released on 12/3/2016
* To install, use `$ npm install moment`

[Should](https://github.com/tj/should.js/) v11.2.0 - released on 1/27/2017
* To install, use `$ npm install should`

[Supertest](https://github.com/visionmedia/supertest) v3.0.0 - released on 1/29/2017
* To install, use `$npm install supertest`

[ESLint](https://github.com/eslint/eslint) v3.19.0 - released on 3/31/2017
* To install, use `$npm install eslint`

## Dependency Update Procedure

When we are made aware of an update to these dependencies (we can proactively sign up for notifications on most of these), the process for validating the update would be:

1. Install the update on `beta`
2. Observe beta to see how well the update fares
3. After sufficient successful use, we can update `master` accordingly and update this document
4. If an update breaks `beta`, we update this document with a fixed version
5. Periodically (~every 6 months) we can revisit the "capped" versions to decide what needs to be done for that version (e.g., the way we are at a crossroads with `node-xlsx` at this writing).
