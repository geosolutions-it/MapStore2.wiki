Frontend building is delegated to [NPM](https://www.npmjs.com/) and so leverages the NodeJS ecosystem.

In particular:
 * a **[package.json](https://github.com/geosolutions-it/MapStore2/blob/master/package.json)** file is used to configure frontend dependencies, needed tools and building scripts
 * **[browserify](http://browserify.org/)** is used to handle libraries / components dependencies (using the CommonJS standard) and bundling (TBD: we are evaluating migration to webpack)
 * **[watchify](https://github.com/substack/watchify)** is used for realtime building with any file change (TBD: we are evaluating migration to webpack)
 * **[babel](https://babeljs.io/)/[babelify](https://github.com/babel/babelify)** is used for ES6/7 and JSX transpiling integrated with the other tools (e.g. browserify / watchify)
 * **[live-server](https://github.com/tapio/live-server)** is used to host the development application instance (TBD: we are evaluating migration to webpack)
 * **[mocha](http://mochajs.org/)/[expect](https://github.com/mjackson/expect)** is used as a testing framework (with BDD style unit-tests)
 * **[webpack](http://webpack.github.io/)**: as the test suite bundling tool (see [test.webpack.js](https://github.com/geosolutions-it/MapStore2/blob/master/tests.webpack.js) for the related configuration)  (TBD: we are evaluating migration to webpack also for other purposes, such as development and production bundling, watching, development server and so on)
 * **[karma](http://karma-runner.github.io/)** is used as the test suite runner, with several plugins to allow for custom reporting, browser running and so on; the test suite running is configured through a **[karma.conf.js](https://github.com/geosolutions-it/MapStore2/blob/master/karma.conf.js)** file

# Available scripts
 * download dependencies and init developer environment

`npm install`

 * start development instance

`npm start`

 * run test suite once

`npm test`

 * run continuous test suite running

`npm run continuoustest`

 * run continuous watch / build

`npm run watch`
 
 * run single build / bundling

`npm run compile`

 * run development instance

`npm run server:reload`