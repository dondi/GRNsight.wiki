[Node.js/NPM](https://nodejs.org/) v1.1.0 (node.js)& v2.8.1 (NPM) - released on 2/3/2015 (node.js) & released on 4/12/2015
* To install, go to https://nodejs.org/en/download/
* NPM is bundled with node.js
* For GRNsight to run, you must have at least the version specified.

[Node-xlsx](https://github.com/mgcrea/node-xlsx) v0.4.0 - released on 2/6/2014
* To install, use `$ npm install node-xlsx@0.4.0`
* For GRNsight to run, you must use an older version of this library than is currently released.

[Mocha](https://github.com/mochajs/mocha) v2.2.5 - released on 5/14/2015
* To install, use `$ npm install mocha`

[Google Apis](https://github.com/google/google-api-nodejs-client) v2.0.4 - released on 5/17/2015
* To install, use `$ npm install googleapis --save`
* Currently using v1.1.5 in beta (v1.1.3 in master)

[Multiparty](https://github.com/andrewrk/node-multiparty/) v4.1.2 - released on 5/9/2015
* To install, use `$ npm install multiparty`

[Cors](https://github.com/troygoode/node-cors/) v2.6.1 - released on 5/27/2015
* To install, use `$ npm install cors`
* Currently using v2.4.1 (v2.2.1 in master)

[Chai](https://github.com/chaijs/chai) v2.3.0 - released on 4/26/2015
* To install, use `$ npm install chai`

[Stylus](https://github.com/stylus/stylus) v0.51.1 - released on 4/28/2015
* To install, use `$ npm install stylus`
* On beta v0.47.1, on master v0.42.1

[Express](https://github.com/strongloop/express) v3.3.8 - released before 9/2/2014
* To install, use `$ npm install express@v3.3.8`
* For GRNsight to run, you must use an older version of this library than is currently released.

[Jade](https://github.com/jadejs/jade) v1.10.0 - released on 5/24/2015
* To install, use `$ npm install jade`
* Currently on beta v1.3.1, master v1.3.0

[Moment](https://github.com/moment/moment/) v2.10.3 - released on 5/12/2015
* To install, use `$ npm install moment`

[Should](https://github.com/tj/should.js/) v8.2.1 - released on 1/26/2016
* To install, use `$ npm install should`

[Supertest](https://github.com/visionmedia/supertest) v1.1.0 - released on 8/26/2015
* To install, use `$npm install supertest`

## Dependency Update Procedure

When we are made aware of an update to these dependencies (we can proactively sign up for notifications on most of these), the process for validating the update would be:

1. Install the update on `beta`
2. Observe beta to see how well the update fares
3. After sufficient successful use, we can update `master` accordingly and update this document
4. If an update breaks `beta`, we update this document with a fixed version
5. Periodically (~every 6 months) we can revisit the "capped" versions to decide what needs to be done for that version (e.g., the way we are at a crossroads with `node-xlsx` at this writing).
