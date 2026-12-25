# serverless__serverless-7374

Local evaluation result: resolved.

Submitted patch SHA-256: `059bf1ad72256a28b35f754d261ff1eb93b038f2b5524778b70128fc98417865`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short; ls; ls lib/utils lib/utils/config; cat lib/utils/config/*.js; grep -rn "serverlessrc\|utils/config\|rc(" --include=*.js --include=*.md . --exclude-dir=node_modules | head -60
~~~

**Result 1**

~~~
exit code 0, 0.3s
8518000d4 fix: When packaging do not crash on deps with no package.json (#7368)
2c71c0681 docs: Include section on `aws-go-mod` (#7379)
90b3a8f81 fix: Ensure AWS creds resolution for local docker invocation (#7375)
08ec261a3 feat: Support `resource.extensions` for safe resource extensions (#7352)
103fdacc2 fix: Ensure AWS EventBrigde target ids fit 64 chars limit (#7359)
 M Dockerfile
0.5.x-RESOURCES.md
CHANGELOG.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
Dockerfile
LICENSE.txt
README.md
README_CN.md
RELEASE_PROCESS.md
VERSIONING.md
assets
bin
commitlint.config.js
docker-compose.yml
docs
lib
node_modules
package-lock.json
package.json
prettier.config.js
scripts
tests
lib/utils:
autocomplete.js
config
createFromTemplate.js
createFromTemplate.test.js
downloadTemplateFromRepo.js
downloadTemplateFromRepo.test.js
fs
getCacheFile.js
getCacheFilePath.js
getCommandSuggestion.js
getCommandSuggestion.test.js
getFrameworkId.js
getServerlessConfigFile.js
getServerlessConfigFile.test.js
getServerlessDir.js
getTrackingConfigFileName.js
isStandaloneExecutable.js
isTrackingDisabled.js
log
npm-command-deferred.js
open.js
openBrowser.js
renameService.js
renameService.test.js
resolveCliInput.js
sentry.js
standalone-patch.js
tabCompletion
tracking.js
tracking.test.js
userStats.js
userStatsValidation.js
yamlAstParser.js
yamlAstParser.test.js

lib/utils/config:
config.test.js
index.js
initialSetup.js
'use strict';

const expect = require('chai').expect;
const config = require('./index');

describe('Config', () => {
  it('should have CONFIG_FILE_PATH', () => {
    const configPath = config.CONFIG_FILE_PATH;
    expect(configPath).to.exist; // eslint-disable-line
  });

  /* Todo rework for serverlessrc
  it('should throw an error if unable to create the stats file', () => {
    const slStatsStub = sinon.stub(SlStats.prototype, 'createStatsFile').throws(
      new Error('EACCESS: Permission denied')
    );
    slStats.options = { enable: true };

    expect(() => slStats.toggleStats()).to.throw(Error,
    /Enabling \/ Disabling of statistics failed: EACCESS: Permission denied/);
    expect(
      serverless.utils.fileExistsSync(path.join(serverlessDirPath, 'stats-enabled'))
    ).to.equal(false);
    expect(
      serverless.utils.fileExistsSync(path.join(serverlessDirPath, 'stats-disabled'))
    ).to.equal(false);
    slStatsStub.restore();
  });
  */

  describe('When using config.getConfig', () => {
    it('should have userId key', () => {
      const conf = config.getConfig();
      expect(conf).to.have.nested.property('userId');
    });

    it('should have frameworkId key', () => {
      const conf = config.getConfig();
      expect(conf).to.have.nested.property('frameworkId');
    });

    it('should have trackingDisabled key', () => {
      const conf = config.getConfig();
      expect(conf).to.have.nested.property('trackingDisabled');
    });
  });

  describe('When using config.get', () => {
    it('should have frameworkId', () => {
      const frameworkId = config.get('frameworkId');
      expect(frameworkId).to.exist; // eslint-disable-line
    });
    it('should have not have a value that doesnt exist', () => {
      const doesntExist = config.get('frameworkIdzzzz');
      expect(doesntExist).to.not.exist; // eslint-disable-line
    });
  });

  describe('When using config.set', () => {
    it('should add new properties with "set"', () => {
      config.set('foo', true);
      const foo = config.get('foo');
      expect(foo).to.equal(true);
    });

    it('should delete properties with "delete"', () => {
      // cleanup foo
      config.delete('foo');
      const zaz = config.get('foo');
      expect(zaz).to.equal(undefined);
    });
  });
});
'use strict';

/* Config util */
const p = require('path');
const os = require('os');
const _ = require('lodash');
const rc = require('rc');
const chalk = require('chalk');
const writeFileAtomic = require('write-file-atomic');
const fileExistsSync = require('../fs/fileExistsSync');
const readFileSync = require('../fs/readFileSync');
const initialSetup = require('./initialSetup');

let rcFileBase = 'serverless';
let serverlessrcPath = p.join(os.homedir(), `.${rcFileBase}rc`);

if (process.env.SERVERLESS_PLATFORM_STAGE && process.env.SERVERLESS_PLATFORM_STAGE !== 'prod') {
  rcFileBase = 'serverlessdev';
  serverlessrcPath = p.join(os.homedir(), `.${rcFileBase}rc`);
}

function storeConfig(config) {
  try {
    writeFileAtomic.sync(serverlessrcPath, JSON.stringify(config, null, 2));
  } catch (error) {
    if (process.env.SLS_DEBUG) {
      process.stdout.write(`${chalk.red(error.stack)}\n`);
      process.stdout.write(
        `Serverless: ${chalk.red(`Unable to store serverless config due to ${error.code} error`)}\n`
      );
    }
    try {
      return JSON.parse(readFileSync(serverlessrcPath));
    } catch (readError) {
      // Ignore
    }
    return {};
  }
  return config;
}

function createConfig() {
  // set default config options
  const config = {
    userId: null, // currentUserId
    frameworkId: initialSetup.generateFrameworkId(),
    trackingDisabled: initialSetup.configureTrack(), // default false
    enterpriseDisabled: false,
    meta: {
      created_at: Math.round(+new Date() / 1000), // config file creation date
      updated_at: null, // config file updated date
    },
  };

  // remove legacy files
  initialSetup.removeLegacyFrameworkIdFiles();

  // save new config
  return storeConfig(config);
}

// check for global .serverlessrc file
function hasConfigFile() {
  return fileExistsSync(serverlessrcPath);
}

// get global + local .serverlessrc config
// 'rc' module merges local config over global
function getConfig() {
  if (!hasConfigFile()) {
    // create config first
    createConfig();
  }
  // then return config merged via rc module

  return rc(rcFileBase, null, /* Ensure to not read options from CLI */ {});
}

function getGlobalConfig() {
  if (hasConfigFile()) {
    return JSON.parse(readFileSync(serverlessrcPath));
  }
  // else create and return it
  return createConfig();
}

// set global .serverlessrc config value.
function set(key, value) {
  let config = getGlobalConfig();
  if (key && typeof key === 'string' && typeof value !== 'undefined') {
    config = _.set(config, key, value);
  } else if (_.isObject(key)) {
    config = _.merge(config, key);
  } else if (typeof value !== 'undefined') {
    config = _.merge(config, value);
  }
  // update config meta
  config.meta = config.meta || {};
  config.meta.updated_at = Math.round(+new Date() / 1000);
  // write to .serverlessrc file
  return storeConfig(config);
}

function deleteValue(key) {
  let config = getGlobalConfig();
  if (key && typeof key === 'string') {
    config = _.omit(config, [key]);
  } else if (key && _.isArray(key)) {
    config = _.omit(config, key);
  }
  // write to .serverlessrc file
  return storeConfig(config);
}

/* Get config value with object path */
function get(path) {
  const config = getConfig();
  return _.get(config, path);
}

module.exports = {
  set: set, // eslint-disable-line
  get: get, // eslint-disable-line
  delete: deleteValue,
  getConfig: getConfig, // eslint-disable-line
  getGlobalConfig: getGlobalConfig, // eslint-disable-line
  CONFIG_FILE_PATH: serverlessrcPath,
};
'use strict';

const path = require('path');
const uuid = require('uuid');
const readFileSync = require('../fs/readFileSync');
const removeFileSync = require('../fs/removeFileSync');
const fileExistsSync = require('../fs/fileExistsSync');
const getServerlessDir = require('../getServerlessDir');

const slsHomePath = getServerlessDir();
const statsEnabledFile = path.join(slsHomePath, 'stats-enabled');
const statsDisabledFile = path.join(slsHomePath, 'stats-disabled');

module.exports.configureTrack = function configureTrack() {
  // to be updated to .serverlessrc
  if (fileExistsSync(path.join(slsHomePath, 'stats-disabled'))) {
    return true;
  }
  return false;
};

/* Reuse existing tracking ID from stat file or generate new one */
module.exports.generateFrameworkId = function generateFrameworkId() {
  if (fileExistsSync(statsEnabledFile)) {
    const idFromStatsEnabled = readFileSync(statsEnabledFile).toString();
    if (idFromStatsEnabled) return idFromStatsEnabled;
  }
  if (fileExistsSync(statsDisabledFile)) {
    const idFromStatsDisabled = readFileSync(statsDisabledFile).toString();
    if (idFromStatsDisabled) return idFromStatsDisabled;
  }
  // no frameworkID, generate a new one
  return uuid.v1();
};

/* Remove old tracking files */
module.exports.removeLegacyFrameworkIdFiles = function cleanUp() {
  /* To be removed in future release */
  if (fileExistsSync(statsEnabledFile)) {
    removeFileSync(statsEnabledFile);
  }
  if (fileExistsSync(statsDisabledFile)) {
    removeFileSync(statsDisabledFile);
  }
};
./docs/providers/aws/cli-reference/slstats.md:23:The `slstats` plugin offers functionality to globally disable tracking via a property `trackingDisabled` in `~/.serverlessrc`. This file is automatically created when you install the framework.
./lib/utils/config/index.js:15:let serverlessrcPath = p.join(os.homedir(), `.${rcFileBase}rc`);
./lib/utils/config/index.js:19:  serverlessrcPath = p.join(os.homedir(), `.${rcFileBase}rc`);
./lib/utils/config/index.js:24:    writeFileAtomic.sync(serverlessrcPath, JSON.stringify(config, null, 2));
./lib/utils/config/index.js:33:      return JSON.parse(readFileSync(serverlessrcPath));
./lib/utils/config/index.js:62:// check for global .serverlessrc file
./lib/utils/config/index.js:64:  return fileExistsSync(serverlessrcPath);
./lib/utils/config/index.js:67:// get global + local .serverlessrc config
./lib/utils/config/index.js:76:  return rc(rcFileBase, null, /* Ensure to not read options from CLI */ {});
./lib/utils/config/index.js:81:    return JSON.parse(readFileSync(serverlessrcPath));
./lib/utils/config/index.js:87:// set global .serverlessrc config value.
./lib/utils/config/index.js:100:  // write to .serverlessrc file
./lib/utils/config/index.js:111:  // write to .serverlessrc file
./lib/utils/config/index.js:127:  CONFIG_FILE_PATH: serverlessrcPath,
./lib/utils/config/initialSetup.js:15:  // to be updated to .serverlessrc
./lib/utils/config/config.test.js:12:  /* Todo rework for serverlessrc
./lib/plugins/interactiveCli/tabCompletion.test.js:12:const configUtils = require('../../utils/config');
./lib/plugins/interactiveCli/tabCompletion.js:10:const configUtils = require('../../utils/config');
./lib/plugins/slstats/slstats.js:4:const config = require('../../utils/config');
./lib/plugins/slstats/slstats.js:43:          // set .serverlessrc config
./lib/plugins/slstats/slstats.js:55:          // set .serverlessrc config
./lib/plugins/slstats/slstats.test.js:7:const config = require('../../utils/config');
./lib/classes/PluginManager.js:4:const config = require('../utils/config');
./lib/classes/Utils.test.js:10:const configUtils = require('../utils/config');
./lib/classes/Utils.js:21:const configUtils = require('../utils/config');
./scripts/postinstall.js:47:  // when e.g. trying to access user's .serverlessrc config

~~~

#### 2. bash

~~~
cat package.json; git log --oneline -- lib/utils/config | head -20; cat node_modules/rc/index.js node_modules/rc/lib/utils.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
{
  "name": "serverless",
  "version": "1.64.0",
  "engines": {
    "node": ">=6.0"
  },
  "engineStrict": true,
  "preferGlobal": true,
  "homepage": "https://serverless.com/framework/docs/",
  "description": "Serverless Framework - Build web, mobile and IoT applications with serverless architectures using AWS Lambda, Azure Functions, Google CloudFunctions & more",
  "author": "serverless.com",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/serverless/serverless"
  },
  "keywords": [
    "serverless",
    "serverless framework",
    "serverless applications",
    "serverless modules",
    "api gateway",
    "lambda",
    "aws",
    "aws lambda",
    "amazon",
    "amazon web services",
    "azure",
    "azure functions",
    "google cloud functions",
    "apache open whisk",
    "iot",
    "internet of things",
    "serverless.com"
  ],
  "files": [
    "bin",
    "lib",
    "scripts/postinstall.js",
    "scripts/preuninstall.js",
    "scripts/pre-release.js",
    "package.json",
    "README.md",
    "LICENSE.txt",
    "CHANGELOG.md"
  ],
  "main": "lib/Serverless.js",
  "bin": {
    "serverless": "./bin/serverless.js",
    "slss": "./bin/serverless.js",
    "sls": "./bin/serverless.js"
  },
  "scripts": {
    "commitlint": "commitlint -f HEAD@{15}",
    "commitlint:pull-request": "commitlint -f HEAD~1",
    "coverage": "nyc npm test",
    "integration-test-cleanup": "node tests/utils/aws-cleanup.js",
    "integration-test-run-all": "mocha-isolated --pass-through-aws-creds --skip-fs-cleanup-check --max-workers=20 tests/integration-all/**/tests.js",
    "integration-test-run-basic": "mocha tests/integration-basic/tests.js",
    "integration-test-run-package": "mocha-isolated --skip-fs-cleanup-check tests/integration-package/**/*.tests.js",
    "lint": "eslint . --cache",
    "lint:fix": "npm run lint -- --fix",
    "lint:updated": "pipe-git-updated --ext=js -- eslint --cache",
    "pkg:build": "node ./scripts/pkg/build.js",
    "pkg:generate-choco-package": "node ./scripts/pkg/generate-choco-package.js",
    "pkg:upload": "node ./scripts/pkg/upload.js",
    "postinstall": "node ./scripts/postinstall.js",
    "prepare-release": "standard-version && prettier --write CHANGELOG.md",
    "prettier-check": "prettier -c --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
    "prettier-check:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier -c",
    "prettify": "prettier --write --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
    "prettify:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier --write",
    "test": "mocha \"!(node_modules)/**/*.test.js\"",
    "test:ci": "npm run prettier-check:updated && npm run lint:updated && npm run test:isolated",
    "test:isolated": "mocha-isolated"
  },
  "eslintConfig": {
    "extends": "@serverless/eslint-config/node",
    "root": true,
    "overrides": [
      {
        "files": [
          "scripts/pkg/*"
        ],
        "parserOptions": {
          "ecmaVersion": 2018
        }
      }
    ]
  },
  "eslintIgnore": [
    "lib/plugins/create/templates/**",
    "lib/plugins/aws/customResources/node_modules/**"
  ],
  "mocha": {
    "reporter": "./tests/mocha-reporter",
    "require": [
      "@serverless/test/setup/log",
      "@serverless/test/setup/async-leaks-detector",
      "@serverless/test/setup/async-leaks-detector/bluebird-patch",
      "@serverless/test/setup/mock-homedir",
      "@serverless/test/setup/restore-cwd",
      "@serverless/test/setup/restore-env"
    ],
    "timeout": 15000
  },
  "nyc": {
    "all": true,
    "exclude": [
      "**/*.test.js",
      "bin/**",
      "coverage/**",
      "dist/**",
      "scripts/**",
      "tests/**",
      "tmp/**",
      "prettier.config.js"
    ],
    "reporter": [
      "lcov",
      "html",
      "text-summary"
    ]
  },
  "standard-version": {
    "skip": {
      "commit": true,
      "tag": true
    }
  },
  "devDependencies": {
    "@commitlint/cli": "^8.3.5",
    "@serverless/eslint-config": "^1.2.1",
    "@serverless/test": "^3.5.2",
    "chai": "^4.2.0",
    "chai-as-promised": "^7.1.1",
    "cli-progress-footer": "^1.1.1",
    "eslint": "^6.8.0",
    "eslint-plugin-import": "^2.20.1",
    "git-list-updated": "^1.2.1",
    "github-release-from-cc-changelog": "^2.2.0",
    "log": "^6.0.0",
    "mocha": "^6.2.2",
    "mocha-lcov-reporter": "^1.3.0",
    "mock-require": "^3.0.3",
    "nyc": "^14.1.1",
    "pkg": "^4.4.3",
    "prettier": "^1.19.1",
    "process-utils": "^3.1.0",
    "proxyquire": "^2.1.3",
    "sinon": "^7.5.0",
    "sinon-chai": "^3.4.0",
    "standard-version": "^7.1.0",
    "strip-ansi": "^5.2.0",
    "ws": "^7.2.1",
    "xml2js": "^0.4.23"
  },
  "dependencies": {
    "@serverless/cli": "^1.4.0",
    "@serverless/enterprise-plugin": "^3.4.0",
    "archiver": "^1.3.0",
    "async": "^1.5.2",
    "aws-sdk": "^2.620.0",
    "bluebird": "^3.7.2",
    "boxen": "^3.2.0",
    "cachedir": "^2.3.0",
    "chalk": "^2.4.2",
    "child-process-ext": "^2.1.0",
    "ci-info": "^1.6.0",
    "d": "^1.0.1",
    "dayjs": "^1.8.20",
    "decompress": "^4.2.0",
    "download": "^7.1.0",
    "essentials": "^1.1.1",
    "fast-levenshtein": "^2.0.6",
    "filesize": "^3.6.1",
    "fs-extra": "^0.30.0",
    "get-stdin": "^5.0.1",
    "globby": "^6.1.0",
    "graceful-fs": "^4.2.3",
    "https-proxy-agent": "^4.0.0",
    "inquirer": "^6.5.2",
    "is-docker": "^1.1.0",
    "is-wsl": "^2.1.1",
    "js-yaml": "^3.13.1",
    "json-cycle": "^1.3.0",
    "json-refs": "^2.1.7",
    "jszip": "^3.2.2",
    "jwt-decode": "^2.2.0",
    "lodash": "^4.17.15",
    "memoizee": "^0.4.14",
    "mkdirp": "^0.5.1",
    "nanomatch": "^1.2.13",
    "ncjsm": "^4.0.1",
    "node-fetch": "^1.7.3",
    "object-hash": "^1.3.1",
    "p-limit": "^2.2.2",
    "promise-queue": "^2.2.5",
    "raven": "^1.2.1",
    "rc": "^1.2.8",
    "replaceall": "^0.1.6",
    "semver": "^5.7.1",
    "semver-regex": "^1.0.0",
    "stream-promise": "^3.2.0",
    "tabtab": "^3.0.2",
    "untildify": "^3.0.3",
    "update-notifier": "^2.5.0",
    "uuid": "^2.0.3",
    "write-file-atomic": "^2.4.3",
    "yaml-ast-parser": "0.0.43",
    "yargs-parser": "^16.1.0"
  }
}
bc04da5e4 refactor(User Config): Show config save error only with SLS_DEBUG=*
50dbfcbf0 Improve error handling in config processing
4944f471b Prettify
54bdfdf7e Update after chai upgrade
37e19c429 Ensure to not respect CLI argumenst for SLS config
d76480329 Move require to top
da1587bdb serverlessrc based config instead of env var
8289003b8 Fix rc lookup
12944e4c6 added support for dev env
0eb7a0e8b node 4 support
a9768ce68 update linting
1e5971b12 add access test
c370deb13 add initial config setup
151291b6b clean up config
a5d81e0a4 Remove commented out code
ac7515fb1 add empty obj
b4aced36d add file meta
e97285a5c add createdTimestamp
1b8b8ae0a update test
710ff6fff update test
var cc   = require('./lib/utils')
var join = require('path').join
var deepExtend = require('deep-extend')
var etc = '/etc'
var win = process.platform === "win32"
var home = win
           ? process.env.USERPROFILE
           : process.env.HOME

module.exports = function (name, defaults, argv, parse) {
  if('string' !== typeof name)
    throw new Error('rc(name): name *must* be string')
  if(!argv)
    argv = require('minimist')(process.argv.slice(2))
  defaults = (
      'string' === typeof defaults
    ? cc.json(defaults) : defaults
    ) || {}

  parse = parse || cc.parse

  var env = cc.env(name + '_')

  var configs = [defaults]
  var configFiles = []
  function addConfigFile (file) {
    if (configFiles.indexOf(file) >= 0) return
    var fileConfig = cc.file(file)
    if (fileConfig) {
      configs.push(parse(fileConfig))
      configFiles.push(file)
    }
  }

  // which files do we look at?
  if (!win)
   [join(etc, name, 'config'),
    join(etc, name + 'rc')].forEach(addConfigFile)
  if (home)
   [join(home, '.config', name, 'config'),
    join(home, '.config', name),
    join(home, '.' + name, 'config'),
    join(home, '.' + name + 'rc')].forEach(addConfigFile)
  addConfigFile(cc.find('.'+name+'rc'))
  if (env.config) addConfigFile(env.config)
  if (argv.config) addConfigFile(argv.config)

  return deepExtend.apply(null, configs.concat([
    env,
    argv,
    configFiles.length ? {configs: configFiles, config: configFiles[configFiles.length - 1]} : undefined,
  ]))
}
'use strict';
var fs   = require('fs')
var ini  = require('ini')
var path = require('path')
var stripJsonComments = require('strip-json-comments')

var parse = exports.parse = function (content) {

  //if it ends in .json or starts with { then it must be json.
  //must be done this way, because ini accepts everything.
  //can't just try and parse it and let it throw if it's not ini.
  //everything is ini. even json with a syntax error.

  if(/^\s*{/.test(content))
    return JSON.parse(stripJsonComments(content))
  return ini.parse(content)

}

var file = exports.file = function () {
  var args = [].slice.call(arguments).filter(function (arg) { return arg != null })

  //path.join breaks if it's a not a string, so just skip this.
  for(var i in args)
    if('string' !== typeof args[i])
      return

  var file = path.join.apply(null, args)
  var content
  try {
    return fs.readFileSync(file,'utf-8')
  } catch (err) {
    return
  }
}

var json = exports.json = function () {
  var content = file.apply(null, arguments)
  return content ? parse(content) : null
}

var env = exports.env = function (prefix, env) {
  env = env || process.env
  var obj = {}
  var l = prefix.length
  for(var k in env) {
    if(k.toLowerCase().indexOf(prefix.toLowerCase()) === 0) {

      var keypath = k.substring(l).split('__')

      // Trim empty strings from keypath array
      var _emptyStringIndex
      while ((_emptyStringIndex=keypath.indexOf('')) > -1) {
        keypath.splice(_emptyStringIndex, 1)
      }

      var cursor = obj
      keypath.forEach(function _buildSubObj(_subkey,i){

        // (check for _subkey first so we ignore empty strings)
        // (check for cursor to avoid assignment to primitive objects)
        if (!_subkey || typeof cursor !== 'object')
          return

        // If this is the last key, just stuff the value in there
        // Assigns actual value from env variable to final key
        // (unless it's just an empty string- in that case use the last valid key)
        if (i === keypath.length-1)
          cursor[_subkey] = env[k]


        // Build sub-object if nothing already exists at the keypath
        if (cursor[_subkey] === undefined)
          cursor[_subkey] = {}

        // Increment cursor used to track the object at the current depth
        cursor = cursor[_subkey]

      })

    }

  }

  return obj
}

var find = exports.find = function () {
  var rel = path.join.apply(null, [].slice.call(arguments))

  function find(start, rel) {
    var file = path.join(start, rel)
    try {
      fs.statSync(file)
      return file
    } catch (err) {
      if(path.dirname(start) !== start) // root
        return find(path.dirname(start), rel)
    }
  }
  return find(process.cwd(), rel)
}



~~~

#### 3. bash

~~~
ls lib/utils/fs; for f in fileExistsSync fileExists dirExistsSync writeFileSync removeFileSync readFileSync walkDirSync; do echo "=== $f"; cat lib/utils/fs/$f.js lib/utils/fs/$f.test.js; done; git log --oneline -- lib/utils/fs | head; grep -rnE "lstat|isSymbolicLink" lib scripts bin --include=*.js; grep -rln "fileExistsSync\|dirExistsSync\|fs/fileExists'" lib scripts bin tests
~~~

**Result 3**

~~~
exit code 0, 0.3s
copyDirContentsSync.js
copyDirContentsSync.test.js
createZipFile.js
createZipFile.test.js
dirExists.js
dirExistsSync.js
fileExists.js
fileExists.test.js
fileExistsSync.js
fileExistsSync.test.js
fse.js
getTmpDirPath.js
getTmpDirPath.test.js
parse.js
parse.test.js
readFile.js
readFile.test.js
readFileIfExists.js
readFileIfExists.test.js
readFileSync.js
readFileSync.test.js
removeFile.js
removeFileSync.js
walkDirSync.js
walkDirSync.test.js
writeFile.js
writeFile.test.js
writeFileSync.js
writeFileSync.test.js
=== fileExistsSync
'use strict';

const fse = require('./fse');

function fileExistsSync(filePath) {
  try {
    const stats = fse.lstatSync(filePath);
    return stats.isFile();
  } catch (e) {
    return false;
  }
}

module.exports = fileExistsSync;
'use strict';

const path = require('path');
const expect = require('chai').expect;
const fileExistsSync = require('./fileExistsSync');

describe('#fileExistsSync()', () => {
  describe('When reading a file', () => {
    it('should detect if a file exists', () => {
      const file = fileExistsSync(__filename);
      expect(file).to.equal(true);
    });

    it("should detect if a file doesn't exist", () => {
      const noFile = fileExistsSync(path.join(__dirname, 'XYZ.json'));
      expect(noFile).to.equal(false);
    });
  });
});
=== fileExists
'use strict';

const fse = require('./fse');

function fileExists(filePath) {
  return fse
    .lstatAsync(filePath)
    .then(stats => stats.isFile())
    .catch(() => false);
}

module.exports = fileExists;
'use strict';

const path = require('path');
const chai = require('chai');
const fileExists = require('./fileExists');

// Configure chai
chai.use(require('chai-as-promised'));
chai.use(require('sinon-chai'));
const expect = require('chai').expect;

describe('#fileExists()', () => {
  describe('When reading a file', () => {
    it('should detect if a file exists', () =>
      expect(fileExists(__filename)).to.eventually.equal(true));

    it("should detect if a file doesn't exist", () =>
      expect(fileExists(path.join(__dirname, 'XYZ.json'))).to.eventually.equal(false));
  });
});
=== dirExistsSync
'use strict';

const fse = require('./fse');

function dirExistsSync(dirPath) {
  try {
    const stats = fse.statSync(dirPath);
    return stats.isDirectory();
  } catch (e) {
    return false;
  }
}

module.exports = dirExistsSync;
/usr/bin/cat: lib/utils/fs/dirExistsSync.test.js: No such file or directory
=== writeFileSync
'use strict';

const fse = require('./fse');
const path = require('path');
const jc = require('json-cycle');
const YAML = require('js-yaml');

function writeFileSync(filePath, conts, cycles) {
  let contents = conts || '';

  fse.mkdirsSync(path.dirname(filePath));

  if (filePath.indexOf('.json') !== -1 && typeof contents !== 'string') {
    if (cycles) {
      contents = jc.stringify(contents, null, 2);
    } else {
      contents = JSON.stringify(contents, null, 2);
    }
  }

  const yamlFileExists = filePath.indexOf('.yaml') !== -1;
  const ymlFileExists = filePath.indexOf('.yml') !== -1;

  if ((yamlFileExists || ymlFileExists) && typeof contents !== 'string') {
    contents = YAML.dump(contents);
  }

  return fse.writeFileSync(filePath, contents);
}

module.exports = writeFileSync;
'use strict';

const fse = require('./fse');
const Serverless = require('../../../lib/Serverless');
const writeFileSync = require('./writeFileSync');
const readFileSync = require('./readFileSync');
const { expect } = require('chai');
const { getTmpFilePath } = require('../../../tests/utils/fs');

describe('#writeFileSync()', () => {
  let serverless;

  beforeEach(() => {
    serverless = new Serverless();
  });

  it('should write a .json file synchronously', () => {
    const tmpFilePath = getTmpFilePath('anything.json');

    writeFileSync(tmpFilePath, { foo: 'bar' });
    const obj = readFileSync(tmpFilePath);

    expect(obj.foo).to.equal('bar');
  });

  it('should write a .yml file synchronously', () => {
    const tmpFilePath = getTmpFilePath('anything.yml');

    writeFileSync(tmpFilePath, { foo: 'bar' });

    return serverless.yamlParser.parse(tmpFilePath).then(obj => {
      expect(obj.foo).to.equal('bar');
    });
  });

  it('should write a .yaml file synchronously', () => {
    const tmpFilePath = getTmpFilePath('anything.yaml');

    writeFileSync(tmpFilePath, { foo: 'bar' });

    return serverless.yamlParser.parse(tmpFilePath).then(obj => {
      expect(obj.foo).to.equal('bar');
    });
  });

  it('should throw error if invalid path is provided', () => {
    expect(() => {
      writeFileSync(null);
    }).to.throw(Error);
  });

  it('should be able to write an object with circular references', () => {
    const tmpFilePath = getTmpFilePath('anything.json');
    const bar = {};
    bar.foo = bar;
    const expected = '{\n  "foo": {\n    "$ref": "$"\n  }\n}';

    writeFileSync(tmpFilePath, bar, true);

    return fse.readFileAsync(tmpFilePath, 'utf8').then(contents => {
      expect(contents).to.equal(expected);
    });
  });
});
=== removeFileSync
'use strict';

const fse = require('./fse');

function removeFileSync(filePath) {
  return fse.removeSync(filePath);
}

module.exports = removeFileSync;
/usr/bin/cat: lib/utils/fs/removeFileSync.test.js: No such file or directory
=== readFileSync
'use strict';

const fse = require('./fse');
const parse = require('./parse');

function readFileSync(filePath) {
  const contents = fse.readFileSync(filePath);
  return parse(filePath, contents);
}

module.exports = readFileSync;
'use strict';

const expect = require('chai').expect;
const writeFileSync = require('./writeFileSync');
const readFileSync = require('./readFileSync');
const { getTmpFilePath } = require('../../../tests/utils/fs');

describe('#readFileSync()', () => {
  it('should read a file synchronously', () => {
    const tmpFilePath = getTmpFilePath('anything.json');

    writeFileSync(tmpFilePath, { foo: 'bar' });
    const obj = readFileSync(tmpFilePath);

    expect(obj.foo).to.equal('bar');
  });

  it('should read a filename extension .yml', () => {
    const tmpFilePath = getTmpFilePath('anything.yml');

    writeFileSync(tmpFilePath, { foo: 'bar' });
    const obj = readFileSync(tmpFilePath);

    expect(obj.foo).to.equal('bar');
  });

  it('should read a filename extension .yaml', () => {
    const tmpFilePath = getTmpFilePath('anything.yaml');

    writeFileSync(tmpFilePath, { foo: 'bar' });
    const obj = readFileSync(tmpFilePath);

    expect(obj.foo).to.equal('bar');
  });

  it('should throw YAMLException with filename if yml file is invalid format', () => {
    const tmpFilePath = getTmpFilePath('invalid.yml');

    writeFileSync(tmpFilePath, ': a');

    expect(() => {
      readFileSync(tmpFilePath);
    }).to.throw(/.*invalid.yml/);
  });
});
=== walkDirSync
'use strict';

const path = require('path');
const fs = require('fs');

function walkDirSync(dirPath, opts) {
  const options = Object.assign(
    {
      noLinks: false,
    },
    opts
  );
  let filePaths = [];
  const list = fs.readdirSync(dirPath);
  list.forEach(filePathParam => {
    let filePath = filePathParam;
    filePath = path.join(dirPath, filePath);
    const stat = options.noLinks ? fs.lstatSync(filePath) : fs.statSync(filePath);
    // skipping symbolic links when noLinks option
    if (options.noLinks && stat && stat.isSymbolicLink()) {
      return;
    } else if (stat && stat.isDirectory()) {
      filePaths = filePaths.concat(walkDirSync(filePath, opts));
    } else {
      filePaths.push(filePath);
    }
  });

  return filePaths;
}

module.exports = walkDirSync;
'use strict';

const fs = require('fs');
const path = require('path');
const writeFileSync = require('./writeFileSync');
const walkDirSync = require('./walkDirSync');
const { expect } = require('chai');
const { getTmpDirPath } = require('../../../tests/utils/fs');
const skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');

describe('#walkDirSync()', () => {
  it('should return an array with corresponding paths to the found files', () => {
    const tmpDirPath = getTmpDirPath();

    const nestedDir1 = path.join(tmpDirPath, 'foo');
    const nestedDir2 = path.join(tmpDirPath, 'foo', 'bar');
    const nestedDir3 = path.join(tmpDirPath, 'baz');

    const tmpFilePath1 = path.join(nestedDir1, 'foo.js');
    const tmpFilePath2 = path.join(nestedDir2, 'bar.js');
    const tmpFilePath3 = path.join(nestedDir3, 'baz.js');

    writeFileSync(tmpFilePath1, 'foo');
    writeFileSync(tmpFilePath2, 'bar');
    writeFileSync(tmpFilePath3, 'baz');

    const filePaths = walkDirSync(tmpDirPath);

    expect(filePaths).to.include(tmpFilePath1);
    expect(filePaths).to.include(tmpFilePath2);
    expect(filePaths).to.include(tmpFilePath3);
  });

  it('should check noLinks option', function() {
    const tmpDirPath = getTmpDirPath();

    const realFile = path.join(tmpDirPath, 'real');
    writeFileSync(realFile, 'content');

    const symLink = path.join(tmpDirPath, 'sym');
    try {
      fs.symlinkSync(realFile, symLink);
    } catch (error) {
      skipOnDisabledSymlinksInWindows(error, this);
      throw error;
    }

    const filePaths = walkDirSync(tmpDirPath, {
      noLinks: true,
    });

    expect(filePaths).to.include(realFile);
    expect(filePaths).not.to.include(symLink);
  });
});
f6d9bfd6c feat: Improve performance of local invocation using docker (#7178)
fead29a5a test: Ensure to call after callback on conditional skip
6c949450b Refactor to rely on @serverless/test/skip-with-notice
7cc8ea62f Allow for tail on GetAtt parsing
595271208 fix(GITHUB-6525-5172): Rewrite copyDirContentsSyncAllow to call fs-extra::copySync() on the directories instead of calling it on the files to copy individually.
871b04e23 Add EventBridge event source
d09b75487 Add support for existing S3 buckets
4944f471b Prettify
cde78a984 Skip with notice on lack of admin rights
304f43ff1 Update after chai upgrade
lib/utils/fs/dirExists.js:6:  return fse.lstatAsync(path).then(
lib/utils/fs/walkDirSync.js:18:    const stat = options.noLinks ? fs.lstatSync(filePath) : fs.statSync(filePath);
lib/utils/fs/walkDirSync.js:20:    if (options.noLinks && stat && stat.isSymbolicLink()) {
lib/utils/fs/createZipFile.js:26:        if (fs.lstatSync(file.input).isFile()) {
lib/utils/fs/fileExists.js:7:    .lstatAsync(filePath)
lib/utils/fs/copyDirContentsSync.js:6:const isNotSymbolicLink = src => !fs.lstatSync(src).isSymbolicLink();
lib/utils/fs/fileExistsSync.js:7:    const stats = fse.lstatSync(filePath);
lib/plugins/aws/utils/credentials.test.js:7:const { outputFile, lstatAsync: lstat, removeAsync: rmDir } = BbPromise.promisifyAll(
lib/plugins/aws/utils/credentials.test.js:20:    return lstat(credentialsDirPath).then(
lib/plugins/aws/customResources/generateZip.js:25:    .lstatAsync(cachedZipFilePath)
lib/plugins/aws/configCredentials/awsConfigCredentials.test.js:29:    return fse.lstatAsync(awsDirectoryPath).then(
lib/plugins/index.js:17:  require('./slstats/slstats.js'),
lib/plugins/interactiveCli/initializeService.test.js:7:const { removeAsync: rmDir, lstatAsync: lstat } = BbPromise.promisifyAll(require('fs-extra'));
lib/plugins/interactiveCli/initializeService.test.js:76:        .then(() => lstat(join(newProjectPath, 'serverless.yml')))
lib/plugins/interactiveCli/setupAws.test.js:10:  lstatAsync: lstat,
lib/plugins/interactiveCli/setupAws.test.js:86:      return lstat(credentialsDirPath).then(
lib/plugins/slstats/slstats.js:13:      slstats: {
lib/plugins/slstats/slstats.js:16:        lifecycleEvents: ['slstats'],
lib/plugins/slstats/slstats.js:31:      'slstats:slstats': this.toggleStats.bind(this),
lib/plugins/slstats/slstats.test.js:5:const SlStats = require('./slstats');
lib/utils/getCacheFile.js
lib/utils/config/index.js
lib/utils/config/initialSetup.js
lib/utils/config/config.test.js
lib/utils/fs/fileExistsSync.test.js
lib/utils/fs/copyDirContentsSync.test.js
lib/utils/fs/dirExistsSync.js
lib/utils/fs/fileExistsSync.js
lib/utils/getServerlessConfigFile.js
lib/utils/downloadTemplateFromRepo.js
lib/utils/renameService.js
lib/plugins/aws/common/lib/cleanupTempDir.js
lib/plugins/aws/common/lib/artifacts.test.js
lib/plugins/aws/common/lib/artifacts.js
lib/plugins/aws/common/lib/cleanupTempDir.test.js
lib/plugins/aws/invokeLocal/index.js
lib/plugins/aws/deploy/lib/uploadArtifacts.js
lib/plugins/aws/deploy/lib/extendedValidate.js
lib/plugins/aws/deploy/lib/extendedValidate.test.js
lib/plugins/aws/invoke/index.js
lib/plugins/plugin/install/install.js
lib/plugins/create/create.js
lib/plugins/create/create.test.js
lib/classes/Variables.test.js
lib/classes/PluginManager.test.js
lib/classes/Variables.js
lib/classes/Utils.test.js
lib/classes/Utils.js

~~~

#### 4. bash

~~~
cat node_modules/write-file-atomic/index.js; cat node_modules/@serverless/test/setup/mock-homedir.js; cat lib/utils/getServerlessDir.js lib/plugins/slstats/slstats.js lib/plugins/slstats/slstats.test.js; grep -rn "serverlessrc" node_modules/@serverless/*/ --include=*.js -l | grep -v "/node_modules/.*/node_modules/" | head; grep -rniE "symlink" lib tests --include=*.js | head -30; node -v
~~~

**Result 4**

~~~
exit code 0, 0.6s
'use strict'
module.exports = writeFile
module.exports.sync = writeFileSync
module.exports._getTmpname = getTmpname // for testing
module.exports._cleanupOnExit = cleanupOnExit

var fs = require('graceful-fs')
var MurmurHash3 = require('imurmurhash')
var onExit = require('signal-exit')
var path = require('path')
var activeFiles = {}

// if we run inside of a worker_thread, `process.pid` is not unique
/* istanbul ignore next */
var threadId = (function getId () {
  try {
    var workerThreads = require('worker_threads')

    /// if we are in main thread, this is set to `0`
    return workerThreads.threadId
  } catch (e) {
    // worker_threads are not available, fallback to 0
    return 0
  }
})()

var invocations = 0
function getTmpname (filename) {
  return filename + '.' +
    MurmurHash3(__filename)
      .hash(String(process.pid))
      .hash(String(threadId))
      .hash(String(++invocations))
      .result()
}

function cleanupOnExit (tmpfile) {
  return function () {
    try {
      fs.unlinkSync(typeof tmpfile === 'function' ? tmpfile() : tmpfile)
    } catch (_) {}
  }
}

function writeFile (filename, data, options, callback) {
  if (options) {
    if (options instanceof Function) {
      callback = options
      options = {}
    } else if (typeof options === 'string') {
      options = { encoding: options }
    }
  } else {
    options = {}
  }

  var Promise = options.Promise || global.Promise
  var truename
  var fd
  var tmpfile
  /* istanbul ignore next -- The closure only gets called when onExit triggers */
  var removeOnExitHandler = onExit(cleanupOnExit(() => tmpfile))
  var absoluteName = path.resolve(filename)

  new Promise(function serializeSameFile (resolve) {
    // make a queue if it doesn't already exist
    if (!activeFiles[absoluteName]) activeFiles[absoluteName] = []

    activeFiles[absoluteName].push(resolve) // add this job to the queue
    if (activeFiles[absoluteName].length === 1) resolve() // kick off the first one
  }).then(function getRealPath () {
    return new Promise(function (resolve) {
      fs.realpath(filename, function (_, realname) {
        truename = realname || filename
        tmpfile = getTmpname(truename)
        resolve()
      })
    })
  }).then(function stat () {
    return new Promise(function stat (resolve) {
      if (options.mode && options.chown) resolve()
      else {
        // Either mode or chown is not explicitly set
        // Default behavior is to copy it from original file
        fs.stat(truename, function (err, stats) {
          if (err || !stats) resolve()
          else {
            options = Object.assign({}, options)

            if (options.mode == null) {
              options.mode = stats.mode
            }
            if (options.chown == null && process.getuid) {
              options.chown = { uid: stats.uid, gid: stats.gid }
            }
            resolve()
          }
        })
      }
    })
  }).then(function thenWriteFile () {
    return new Promise(function (resolve, reject) {
      fs.open(tmpfile, 'w', options.mode, function (err, _fd) {
        fd = _fd
        if (err) reject(err)
        else resolve()
      })
    })
  }).then(function write () {
    return new Promise(function (resolve, reject) {
      if (Buffer.isBuffer(data)) {
        fs.write(fd, data, 0, data.length, 0, function (err) {
          if (err) reject(err)
          else resolve()
        })
      } else if (data != null) {
        fs.write(fd, String(data), 0, String(options.encoding || 'utf8'), function (err) {
          if (err) reject(err)
          else resolve()
        })
      } else resolve()
    })
  }).then(function syncAndClose () {
    return new Promise(function (resolve, reject) {
      if (options.fsync !== false) {
        fs.fsync(fd, function (err) {
          if (err) fs.close(fd, () => reject(err))
          else fs.close(fd, resolve)
        })
      } else {
        fs.close(fd, resolve)
      }
    })
  }).then(function chown () {
    fd = null
    if (options.chown) {
      return new Promise(function (resolve, reject) {
        fs.chown(tmpfile, options.chown.uid, options.chown.gid, function (err) {
          if (err) reject(err)
          else resolve()
        })
      })
    }
  }).then(function chmod () {
    if (options.mode) {
      return new Promise(function (resolve, reject) {
        fs.chmod(tmpfile, options.mode, function (err) {
          if (err) reject(err)
          else resolve()
        })
      })
    }
  }).then(function rename () {
    return new Promise(function (resolve, reject) {
      fs.rename(tmpfile, truename, function (err) {
        if (err) reject(err)
        else resolve()
      })
    })
  }).then(function success () {
    removeOnExitHandler()
    callback()
  }, function fail (err) {
    return new Promise(resolve => {
      return fd ? fs.close(fd, resolve) : resolve()
    }).then(() => {
      removeOnExitHandler()
      fs.unlink(tmpfile, function () {
        callback(err)
      })
    })
  }).then(function checkQueue () {
    activeFiles[absoluteName].shift() // remove the element added by serializeSameFile
    if (activeFiles[absoluteName].length > 0) {
      activeFiles[absoluteName][0]() // start next job if one is pending
    } else delete activeFiles[absoluteName]
  })
}

function writeFileSync (filename, data, options) {
  if (typeof options === 'string') options = { encoding: options }
  else if (!options) options = {}
  try {
    filename = fs.realpathSync(filename)
  } catch (ex) {
    // it's ok, it'll happen on a not yet existing file
  }
  var tmpfile = getTmpname(filename)

  if (!options.mode || !options.chown) {
    // Either mode or chown is not explicitly set
    // Default behavior is to copy it from original file
    try {
      var stats = fs.statSync(filename)
      options = Object.assign({}, options)
      if (!options.mode) {
        options.mode = stats.mode
      }
      if (!options.chown && process.getuid) {
        options.chown = { uid: stats.uid, gid: stats.gid }
      }
    } catch (ex) {
      // ignore stat errors
    }
  }

  var fd
  var cleanup = cleanupOnExit(tmpfile)
  var removeOnExitHandler = onExit(cleanup)

  try {
    fd = fs.openSync(tmpfile, 'w', options.mode)
    if (Buffer.isBuffer(data)) {
      fs.writeSync(fd, data, 0, data.length, 0)
    } else if (data != null) {
      fs.writeSync(fd, String(data), 0, String(options.encoding || 'utf8'))
    }
    if (options.fsync !== false) {
      fs.fsyncSync(fd)
    }
    fs.closeSync(fd)
    if (options.chown) fs.chownSync(tmpfile, options.chown.uid, options.chown.gid)
    if (options.mode) fs.chmodSync(tmpfile, options.mode)
    fs.renameSync(tmpfile, filename)
    removeOnExitHandler()
  } catch (err) {
    if (fd) {
      try {
        fs.closeSync(fd)
      } catch (ex) {
        // ignore close errors at this stage, error may have closed fd already.
      }
    }
    removeOnExitHandler()
    cleanup()
    throw err
  }
}
'use strict';

const os = require('os');
const { emptyDirSync } = require('fs-extra');
const processTmpDir = require('../process-tmp-dir');
const { deferredRunner } = require('./mocha-reporter');
const rmTmpDirIgnorableErrorCodes = require('../lib/private/rm-tmp-dir-ignorable-error-codes');

os.homedir = () => processTmpDir;
if (process.env.USERPROFILE) process.env.USERPROFILE = processTmpDir;
if (process.env.HOME) process.env.HOME = processTmpDir;

deferredRunner.then((runner) => {
  runner.on('suite end', (suite) => {
    if (!suite.parent || !suite.parent.root) return;

    // Cleanup temp homedir after each top level test run
    try {
      emptyDirSync(processTmpDir);
    } catch (error) {
      if (rmTmpDirIgnorableErrorCodes.has(error.code)) return;
      process.nextTick(() => {
        // Crash in next tick, as otherwise Mocha goes bonkers
        throw error;
      });
    }
  });
});
'use strict';

const path = require('path');
const os = require('os');

// get .serverless home path
function getServerlessDir() {
  return path.join(os.homedir(), '.serverless');
}

module.exports = getServerlessDir;
'use strict';

const userStats = require('../../utils/userStats');
const config = require('../../utils/config');
const BbPromise = require('bluebird');

class SlStats {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;

    this.commands = {
      slstats: {
        usage: 'Enable or disable stats',
        configDependent: true,
        lifecycleEvents: ['slstats'],
        options: {
          enable: {
            usage: 'Enable stats ("--enable")',
            shortcut: 'e',
          },
          disable: {
            usage: 'Disable stats ("--disable")',
            shortcut: 'd',
          },
        },
      },
    };

    this.hooks = {
      'slstats:slstats': this.toggleStats.bind(this),
    };
  }

  toggleStats() {
    const enableStats = this.options.enable && !this.options.disable;
    const disabledStats = this.options.disable && !this.options.enable;
    const data = { force: true };
    if (enableStats) {
      return userStats
        .track('user_enabledTracking', data)
        .then(() => {
          // set .serverlessrc config
          config.set('trackingDisabled', false);
          this.serverless.cli.log('Stats successfully enabled');
        })
        .catch(error => {
          const message = error;
          return BbPromise.reject(`Enabling / Disabling of statistics failed: ${message}`);
        });
    } else if (disabledStats) {
      return userStats
        .track('user_disabledTracking', data)
        .then(() => {
          // set .serverlessrc config
          config.set('trackingDisabled', true);
          this.serverless.cli.log('Stats successfully disabled');
        })
        .catch(error => {
          const message = error;
          return BbPromise.reject(`Enabling / Disabling of statistics failed: ${message}`);
        });
    }
    return BbPromise.resolve();
  }
}

module.exports = SlStats;
'use strict';

const expect = require('chai').expect;
const sinon = require('sinon');
const SlStats = require('./slstats');
const Serverless = require('../../Serverless');
const config = require('../../utils/config');
const userStats = require('../../utils/userStats');

describe('SlStats', () => {
  let slStats;
  let serverless;

  beforeEach(() => {
    serverless = new Serverless();
    return serverless.init().then(() => {
      slStats = new SlStats(serverless);
    });
  });

  describe('#constructor()', () => {
    it('should have access to the serverless instance', () => {
      expect(slStats.serverless).to.deep.equal(serverless);
    });

    it('should have commands', () => expect(slStats.commands).to.be.not.empty);

    it('should have hooks', () => expect(slStats.hooks).to.be.not.empty);
  });

  describe('#toggleStats()', () => {
    let setStub;
    let trackStub;

    beforeEach(() => {
      setStub = sinon.stub(config, 'set');
      trackStub = sinon.stub(userStats, 'track');
    });

    afterEach(() => {
      config.set.restore();
      userStats.track.restore();
    });

    it('should set config.trackingDisabled to true if disabled', () => {
      setStub.returns();
      trackStub.resolves();
      slStats.options = { disable: true };

      return slStats.toggleStats().then(() => {
        expect(trackStub.calledOnce).to.equal(true);
        expect(trackStub.calledWithExactly('user_disabledTracking', { force: true })).to.equal(
          true
        );

        expect(setStub.calledOnce).to.equal(true);
        expect(setStub.calledWithExactly('trackingDisabled', true)).to.equal(true);
      });
    });

    it('should set config.trackingDisabled to false if enabled', () => {
      setStub.returns();
      trackStub.resolves();
      slStats.options = { enable: true };

      return slStats.toggleStats().then(() => {
        expect(trackStub.calledOnce).to.equal(true);
        expect(trackStub.calledWithExactly('user_enabledTracking', { force: true })).to.equal(true);

        expect(setStub.calledOnce).to.equal(true);
        expect(setStub.calledWithExactly('trackingDisabled', false)).to.equal(true);
      });
    });

    it('should resolve if no "enabled" / "disabled" options is given', () => {
      setStub.returns();
      trackStub.resolves();
      slStats.options = {};

      return slStats.toggleStats().then(() => {
        expect(trackStub.calledOnce).to.equal(false);
        expect(setStub.calledOnce).to.equal(false);
      });
    });

    it('should catch the error if enabling fails', () => {
      // here we assume that the tracking fails
      setStub.returns();
      trackStub.rejects('error while tracking');
      slStats.options = { enable: true };

      return slStats.toggleStats().catch(error => {
        expect(trackStub.calledOnce).to.equal(true);
        expect(setStub.calledOnce).to.equal(false);
        expect(error).to.match(/of statistics failed/);
      });
    });

    it('should catch the error if enabling fails', () => {
      // here we assume that the config setting fails
      setStub.throws('error while updating config file');
      trackStub.resolves();
      slStats.options = { disable: true };

      return slStats.toggleStats().catch(error => {
        expect(trackStub.calledOnce).to.equal(true);
        expect(setStub.calledOnce).to.equal(true);
        expect(error).to.match(/of statistics failed/);
      });
    });
  });
});
node_modules/@serverless/component-metrics/index.js
node_modules/@serverless/platform-sdk/dist/utils/configFile.js
node_modules/@serverless/platform-sdk/dist/login/login.js
node_modules/@serverless/platform-sdk/dist/logout/index.js
node_modules/@serverless/utils/config.js
lib/utils/fs/copyDirContentsSync.test.js:10:const skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');
lib/utils/fs/copyDirContentsSync.test.js:34:      fs.symlinkSync(srcFile2, srcFile3);
lib/utils/fs/copyDirContentsSync.test.js:36:      skipOnDisabledSymlinksInWindows(error, this, afterCallback);
lib/utils/fs/copyDirContentsSync.test.js:62:      fs.symlinkSync(srcFile2, srcFile3);
lib/utils/fs/copyDirContentsSync.test.js:64:      skipOnDisabledSymlinksInWindows(error, this, afterCallback);
lib/utils/fs/walkDirSync.test.js:9:const skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');
lib/utils/fs/walkDirSync.test.js:40:    const symLink = path.join(tmpDirPath, 'sym');
lib/utils/fs/walkDirSync.test.js:42:      fs.symlinkSync(realFile, symLink);
lib/utils/fs/walkDirSync.test.js:44:      skipOnDisabledSymlinksInWindows(error, this);
lib/utils/fs/walkDirSync.test.js:53:    expect(filePaths).not.to.include(symLink);
lib/plugins/create/templates/azure-nodejs-typescript/webpack.config.js:13:    symlinks: false,
lib/plugins/create/templates/aws-nodejs-typescript/webpack.config.js:13:    symlinks: false,
lib/classes/Variables.test.js:23:const skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');
lib/classes/Variables.test.js:1811:    it('should populate symlinks', function() {
lib/classes/Variables.test.js:1815:      const symlinkPath = path.join(tmpDirPath, 'refSomeFile');
lib/classes/Variables.test.js:1818:        fse.ensureSymlinkSync(realFilePath, symlinkPath);
lib/classes/Variables.test.js:1820:        skipOnDisabledSymlinksInWindows(error, this, afterCallback);
lib/classes/Variables.test.js:1830:          fse.removeSync(symlinkPath);
lib/classes/Variables.js:667:    // Get real path to handle potential symlinks (but don't fatal error)
v16.20.2

~~~

#### 5. bash

~~~
cat lib/utils/fs/dirExists.js lib/utils/fs/copyDirContentsSync.test.js; grep -rnE "dirExists\b|fs/dirExists'|[^a-zA-Z]fileExists\b|dirExistsSync\(|fileExistsSync\(" lib bin scripts --include=*.js | grep -v test.js; cat node_modules/@serverless/platform-sdk/dist/utils/configFile.js node_modules/@serverless/utils/config.js; sed -n 1,30p CHANGELOG.md; sed -n 1800,1840p lib/classes/Variables.test.js; cat tests/utils/fs/index.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
'use strict';

const fse = require('./fse');

function dirExists(path) {
  return fse.lstatAsync(path).then(
    stats => stats.isDirectory(),
    error => {
      if (error.code === 'ENOENT') {
        return false;
      }
      throw error;
    }
  );
}

module.exports = dirExists;
'use strict';

const expect = require('chai').expect;
const fs = require('fs');
const path = require('path');
const copyDirContentsSync = require('./copyDirContentsSync');
const fileExistsSync = require('./fileExistsSync');
const removeFileSync = require('./removeFileSync');
const writeFileSync = require('./writeFileSync');
const skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');

describe('#copyDirContentsSync()', () => {
  const afterCallback = () => {
    removeFileSync(path.join(process.cwd(), 'testSrc'));
    removeFileSync(path.join(process.cwd(), 'testDest'));
  };
  afterEach(afterCallback);

  it('should recursively copy directory files including symbolic links', function() {
    const tmpSrcDirPath = path.join(process.cwd(), 'testSrc');
    const tmpDestDirPath = path.join(process.cwd(), 'testDest');

    const srcFile1 = path.join(tmpSrcDirPath, 'file1.txt');
    const srcFile2 = path.join(tmpSrcDirPath, 'folder', 'file2.txt');
    const srcFile3 = path.join(tmpSrcDirPath, 'folder', 'file3.txt');

    const destFile1 = path.join(tmpDestDirPath, 'file1.txt');
    const destFile2 = path.join(tmpDestDirPath, 'folder', 'file2.txt');
    const destFile3 = path.join(tmpDestDirPath, 'folder', 'file3.txt');

    writeFileSync(srcFile1, 'foo');
    writeFileSync(srcFile2, 'bar');
    try {
      fs.symlinkSync(srcFile2, srcFile3);
    } catch (error) {
      skipOnDisabledSymlinksInWindows(error, this, afterCallback);
      throw error;
    }

    copyDirContentsSync(tmpSrcDirPath, tmpDestDirPath);

    expect(fileExistsSync(destFile1)).to.equal(true);
    expect(fileExistsSync(destFile2)).to.equal(true);
    expect(fileExistsSync(destFile3)).to.equal(true);
  });

  it('should recursively copy directory files excluding symbolic links', function() {
    const tmpSrcDirPath = path.join(process.cwd(), 'testSrc');
    const tmpDestDirPath = path.join(process.cwd(), 'testDest');

    const srcFile1 = path.join(tmpSrcDirPath, 'file1.txt');
    const srcFile2 = path.join(tmpSrcDirPath, 'folder', 'file2.txt');
    const srcFile3 = path.join(tmpSrcDirPath, 'folder', 'file3.txt');

    const destFile1 = path.join(tmpDestDirPath, 'file1.txt');
    const destFile2 = path.join(tmpDestDirPath, 'folder', 'file2.txt');
    const destFile3 = path.join(tmpDestDirPath, 'folder', 'file3.txt');

    writeFileSync(srcFile1, 'foo');
    writeFileSync(srcFile2, 'bar');
    try {
      fs.symlinkSync(srcFile2, srcFile3);
    } catch (error) {
      skipOnDisabledSymlinksInWindows(error, this, afterCallback);
      throw error;
    }

    copyDirContentsSync(tmpSrcDirPath, tmpDestDirPath, {
      noLinks: true,
    });

    expect(fileExistsSync(destFile1)).to.equal(true);
    expect(fileExistsSync(destFile2)).to.equal(true);
    expect(fileExistsSync(destFile3)).to.equal(false);
  });
});
lib/utils/getCacheFile.js:3:const fileExists = require('./fs/fileExists');
lib/utils/getCacheFile.js:9:  return fileExists(cacheFilePath).then(exists => {
lib/utils/config/index.js:64:  return fileExistsSync(serverlessrcPath);
lib/utils/config/initialSetup.js:16:  if (fileExistsSync(path.join(slsHomePath, 'stats-disabled'))) {
lib/utils/config/initialSetup.js:24:  if (fileExistsSync(statsEnabledFile)) {
lib/utils/config/initialSetup.js:28:  if (fileExistsSync(statsDisabledFile)) {
lib/utils/config/initialSetup.js:39:  if (fileExistsSync(statsEnabledFile)) {
lib/utils/config/initialSetup.js:42:  if (fileExistsSync(statsDisabledFile)) {
lib/utils/fs/dirExists.js:5:function dirExists(path) {
lib/utils/fs/dirExists.js:17:module.exports = dirExists;
lib/utils/fs/fileExists.js:5:function fileExists(filePath) {
lib/utils/fs/fileExists.js:12:module.exports = fileExists;
lib/utils/fs/dirExistsSync.js:5:function dirExistsSync(dirPath) {
lib/utils/fs/readFileIfExists.js:3:const fileExists = require('./fileExists');
lib/utils/fs/readFileIfExists.js:8:  return fileExists(filePath).then(exists => {
lib/utils/fs/fileExistsSync.js:5:function fileExistsSync(filePath) {
lib/utils/getServerlessConfigFile.js:6:const fileExists = require('./fs/fileExists');
lib/utils/getServerlessConfigFile.js:12:    return fileExists(customPath).then(exists => {
lib/utils/getServerlessConfigFile.js:23:    json: fileExists(jsonPath),
lib/utils/getServerlessConfigFile.js:24:    yml: fileExists(ymlPath),
lib/utils/getServerlessConfigFile.js:25:    yaml: fileExists(yamlPath),
lib/utils/getServerlessConfigFile.js:26:    js: fileExists(jsPath),
lib/utils/downloadTemplateFromRepo.js:281:    if (dirExistsSync(path.join(process.cwd(), dirName))) {
lib/utils/renameService.js:15:  if (!fileExistsSync(serviceFile)) {
lib/utils/renameService.js:30:  if (fileExistsSync(packageFile)) {
lib/plugins/aws/common/lib/cleanupTempDir.js:12:      if (this.serverless.utils.dirExistsSync(serverlessTmpDirPath)) {
lib/plugins/aws/common/lib/artifacts.js:19:      if (this.serverless.utils.dirExistsSync(serverlessTmpDirPath)) {
lib/plugins/aws/common/lib/artifacts.js:20:        if (this.serverless.utils.dirExistsSync(packagePath)) {
lib/plugins/aws/common/lib/artifacts.js:42:      if (this.serverless.utils.dirExistsSync(packagePath)) {
lib/plugins/aws/common/lib/artifacts.js:43:        if (this.serverless.utils.dirExistsSync(serverlessTmpDirPath)) {
lib/plugins/aws/invokeLocal/index.js:19:const dirExists = require('../../../utils/fs/dirExists');
lib/plugins/aws/invokeLocal/index.js:20:const fileExists = require('../../../utils/fs/fileExists');
lib/plugins/aws/invokeLocal/index.js:52:    return fileExists(absolutePath).then(exists => {
lib/plugins/aws/invokeLocal/index.js:272:              return dirExists(layerArtifactContentPath).then(exists => {
lib/plugins/a
...[6813 characters omitted]...
se(fs.readFileSync(serverlessrcPath));
    } catch (readError) {
      // Ignore
    }
    return {};
  }
  return config;
}

function createConfig() {
  // set default config options
  const config = {
    userId: null, // currentUserId
    frameworkId: uuid.v1(),
    trackingDisabled: false,
    enterpriseDisabled: false,
    meta: {
      created_at: Math.round(Date.now() / 1000), // config file creation date
      updated_at: null, // config file updated date
    },
  };

  // save new config
  return storeConfig(config);
}

// check for global .serverlessrc file
function hasConfigFile() {
  const stats = (() => {
    try {
      return fs.lstatSync(serverlessrcPath);
    } catch (error) {
      if (error.code === 'ENOENT') return null;
      if (process.env.SLS_DEBUG) {
        process.stdout.write(`${chalk.red(error.stack)}\n`);
        process.stdout.write(
          `Serverless: ${chalk.red(`Unable to read config due to ${error.code} error`)}\n`
        );
      }
      return null;
    }
  })();
  if (!stats) return false;
  return stats.isFile();
}

// get global + local .serverlessrc config
// 'rc' module merges local config over global
function getConfig() {
  if (!hasConfigFile()) {
    // create config first
    createConfig();
  }
  // then return config merged via rc module

  return rc(rcFileBase, null, /* Ensure to not read options from CLI */ {});
}

function getGlobalConfig() {
  if (hasConfigFile()) {
    return JSON.parse(fs.readFileSync(serverlessrcPath));
  }
  // else create and return it
  return createConfig();
}

// set global .serverlessrc config value.
function set(key, value) {
  let config = getGlobalConfig();
  if (key && typeof key === 'string' && typeof value !== 'undefined') {
    config = _.set(config, key, value);
  } else if (_.isObject(key)) {
    config = _.merge(config, key);
  } else if (typeof value !== 'undefined') {
    config = _.merge(config, value);
  }
  // update config meta
  config.meta = config.meta || {};
  config.meta.updated_at = Math.round(Date.now() / 1000);
  // write to .serverlessrc file
  return storeConfig(config);
}

function deleteValue(key) {
  let config = getGlobalConfig();
  if (key && typeof key === 'string') {
    config = _.omit(config, [key]);
  } else if (key && Array.isArray(key)) {
    config = _.omit(config, key);
  }
  // write to .serverlessrc file
  return storeConfig(config);
}

/* Get config value with object path */
function get(path) {
  const config = getConfig();
  return _.get(config, path);
}

module.exports = {
  set,
  get,
  delete: deleteValue,
  getConfig,
  getGlobalConfig,
  CONFIG_FILE_PATH: serverlessrcPath,
};
# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [1.64.0](https://github.com/serverless/serverless/compare/v1.63.0...v1.64.0) (2020-02-18)

### Features

- **AWS HTTP API:**
  - Support CORS configuration ([#7336](https://github.com/serverless/serverless/issues/7336)) ([ca69387](https://github.com/serverless/serverless/commit/ca693872855a59799ec22079d20d048b40ab33a1)) ([Mariusz Nowak](https://github.com/medikoo))
  - Support JWT authorizers ([#7346](https://github.com/serverless/serverless/issues/7346)) ([fbf99fa](https://github.com/serverless/serverless/commit/fbf99fa2abf9ce3bc13fc4a6c8439a650d3eaa4e)) ([Mariusz Nowak](https://github.com/medikoo))
- **AWS API Gateway:**
  - Support `provider.logs.restApi.roleManagedExternally` ([#7333](https://github.com/serverless/serverless/issues/7333)) ([9b701a4](https://github.com/serverless/serverless/commit/9b701a405627273fb54e411eb4e87bc085282c6b)) ([coyoteecd](https://github.com/coyoteecd))
    (so CloudWatch IAM role access can be handled externally)
  - Support `authorizer.managedExternally` option for `http` event authorizers ([#7327](https://github.com/serverless/serverless/issues/7327)) ([7abb23e](https://github.com/serverless/serverless/commit/7abb23edc8dfbe5005ac716aa137330741759929)) ([Geoff Baskwill](https://github.com/glb))
    (so permissions for lambda authorizers are handled externally)
- **AWS IAM:** Support `provider.rolePermissionsBoundary` to set IAM boundary ([#7319](https://github.com/serverless/serverless/issues/7319)) ([09466b5](https://github.com/serverless/serverless/commit/09466b5a172a743b1c2d5c1045c08f5c2ad32a2e)) ([Thomas Schaaf](https://github.com/thomaschaaf))
- **AWS ALB:** Support `provider.alb.targetGroupPrefix` setting ([#7322](https://github.com/serverless/serverless/issues/7322)) ([3910df1](https://github.com/serverless/serverless/commit/3910df1ba6a8b39367ce8d51adb90216251be2ba)) ([isen-ng](https://github.com/isen-ng) & [jinhong-](https://github.com/jinhong-))
  (so ALB target groups are prefixed with common strings, and can be easily referenced externally)
- **AWS Kinesis:** Support Enhanced Fan-out (Consumer) streams ([#7320](https://github.com/serverless/serverless/issues/7320)) ([9eba218](https://github.com/serverless/serverless/commit/9eba2187f9565b39d31e88572c06ea2ccaa4bade)) ([Zac Charles](https://github.com/zaccharles))
- **AWS Local invocation:** Improve performance of invocations in Docker containers ([#7178](https://github.com/serverless/serverless/issues/7178)) ([f6d9bfd](https://github.com/serverless/serverless/commit/f6d9bfd6c6bb5cd49ee67ce20e35e78090c18ab3)) ([Richard Davison](https://github.com/richarddd))
- **AWS Deploy:**
  - Support `deploymentBucket.maxPreviousDeploymentArtifacts` customization ([#7283](https://github.com/serverless/serverless/issues/7283)) ([0241468](https://github.com/serverless/serverless/commit/024146885a913f545ebf8b0f5f6734b7650c64cc)) ([Edmundo Santos](https://github.com/rdsedmundo))
  - Support tweaking max concurrent artifact uploads count ([#7295](https://github.com/serverless/serverless/issues/7295)) ([0592a27](https://github.com/serverless/serverless/commit/0592a27dbc084eb9b96791f24c1ef636395e42dc)) ([Edmundo Santos](https://github.com/rdsedmundo))

### Bug Fixes

- **AWS HTTP API:** (design fix) Instead of creating AWS stage, publish to default stage in all cases ([#7331](https://github.com/serverless/serverless/issues/7331)) ([44c2342](https://github.com/serverless/serverless/commit/44c2342aeba76bd98c097a78be1d762eeccbbfd3)) ([Mariusz Nowak](https://github.com/medikoo))
- **AWS API Gateway:** Limit permission scope of authorizers ([#7300](https://github.com/serverless/serverless/issues/7300)) ([c05dcb3](https://github.com/serverless/serverless/commit/c05dcb3432c16fe5cf25bc3c796f9feb92e5421a)) ([Philipp Muens](https://github.com/pmuens))
- **AWS Websocket:** Fix route names normalization ([#7294](https://github.com/serverless/serverless/issues/7294)) ([33291c8](https://github.com/serverless/serverless/commit/33291c8d08c8edd82e807b8fbe3f1796bcfdb4ac)) ([tom-marsh](https://github.com/tom-marsh))
        });
    });

    it('should populate non json/yml files', () => {
      const SUtils = new Utils();
      const tmpDirPath = getTmpDirPath();
      SUtils.writeFileSync(path.join(tmpDirPath, 'someFile'), 'hello world');
      serverless.config.update({ servicePath: tmpDirPath });
      return serverless.variables.getValueFromFile('file(./someFile)').should.become('hello world');
    });

    it('should populate symlinks', function() {
      const SUtils = new Utils();
      const tmpDirPath = getTmpDirPath();
      const realFilePath = path.join(tmpDirPath, 'someFile');
      const symlinkPath = path.join(tmpDirPath, 'refSomeFile');
      SUtils.writeFileSync(realFilePath, 'hello world');
      try {
        fse.ensureSymlinkSync(realFilePath, symlinkPath);
      } catch (error) {
        skipOnDisabledSymlinksInWindows(error, this, afterCallback);
        throw error;
      }
      serverless.config.update({ servicePath: tmpDirPath });
      return serverless.variables
        .getValueFromFile('file(./refSomeFile)')
        .should.become('hello world')
        .then()
        .finally(() => {
          fse.removeSync(realFilePath);
          fse.removeSync(symlinkPath);
        });
    });

    it('should trim trailing whitespace and new line character', () => {
      const SUtils = new Utils();
      const tmpDirPath = getTmpDirPath();
      SUtils.writeFileSync(path.join(tmpDirPath, 'someFile'), 'hello world \n');
      serverless.config.update({ servicePath: tmpDirPath });
      return serverless.variables.getValueFromFile('file(./someFile)').should.become('hello world');
    });
'use strict';

const path = require('path');
const fs = require('fs');
const fse = require('fs-extra');
const crypto = require('crypto');
const YAML = require('js-yaml');
const JSZip = require('jszip');

const tmpDirCommonPath = require('@serverless/test/process-tmp-dir');

function getTmpDirPath() {
  return path.join(tmpDirCommonPath, crypto.randomBytes(8).toString('hex'));
}

function getTmpFilePath(fileName) {
  return path.join(getTmpDirPath(), fileName);
}

function createTmpDir() {
  const dirPath = getTmpDirPath();
  fse.ensureDirSync(dirPath);
  return dirPath;
}

function createTmpFile(name) {
  const filePath = getTmpFilePath(name);
  fse.ensureFileSync(filePath);
  return filePath;
}

function replaceTextInFile(filePath, subString, newSubString) {
  const fileContent = fs.readFileSync(filePath).toString();
  fs.writeFileSync(filePath, fileContent.replace(subString, newSubString));
}

function readYamlFile(filePath) {
  const content = fs.readFileSync(filePath, 'utf8');
  return YAML.safeLoad(content);
}

function writeYamlFile(filePath, content) {
  const yaml = YAML.safeDump(content);
  fs.writeFileSync(filePath, yaml);
  return yaml;
}

function listZipFiles(filename) {
  return new JSZip().loadAsync(fs.readFileSync(filename)).then(zip => Object.keys(zip.files));
}

module.exports = {
  tmpDirCommonPath,
  getTmpDirPath,
  getTmpFilePath,
  createTmpDir,
  createTmpFile,
  replaceTextInFile,
  readYamlFile,
  writeYamlFile,
  listZipFiles,
};

~~~

**Solver note**

~~~
`fileExistsSync` uses `lstat`, so a symlinked `~/.serverlessrc` looks missing and gets overwritten through the link; `fileExists` and `dirExists` share the flaw. I'm writing tests first.


~~~

#### 6. edit

~~~
{
 "path": "lib/utils/fs/fileExistsSync.test.js",
 "old": "const path = require('path');\nconst expect = require('chai').expect;\nconst fileExistsSync = require('./fileExistsSync');\n",
 "new": "const path = require('path');\nconst fse = require('fs-extra');\nconst expect = require('chai').expect;\nconst fileExistsSync = require('./fileExistsSync');\nconst { createTmpDir } = require('../../../tests/utils/fs');\nconst skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');\n"
}
~~~

**Result 6**

~~~
Edited lib/utils/fs/fileExistsSync.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "lib/utils/fs/fileExistsSync.test.js",
 "old": "      expect(noFile).to.equal(false);\n    });\n  });\n",
 "new": "      expect(noFile).to.equal(false);\n    });\n\n    it('should not report a directory as a file', () => {\n      expect(fileExistsSync(__dirname)).to.equal(false);\n    });\n  });\n\n  describe('When reading a symlink', () => {\n    const resolveSymlink = (context, target) => {\n      const symlinkPath = path.join(createTmpDir(), 'sym');\n      try {\n        fse.symlinkSync(target, symlinkPath);\n      } catch (error) {\n        skipOnDisabledSymlinksInWindows(error, context);\n        throw error;\n      }\n      return fileExistsSync(symlinkPath);\n    };\n\n    it('should detect if the linked file exists', function() {\n      expect(resolveSymlink(this, __filename)).to.equal(true);\n    });\n\n    it(\"should detect if the linked file doesn't exist\", function() {\n      expect(resolveSymlink(this, path.join(__dirname, 'XYZ.json'))).to.equal(false);\n    });\n\n    it('should not report a linked directory as a file', function() {\n      expect(resolveSymlink(this, __dirname)).to.equal(false);\n    });\n  });\n"
}
~~~

**Result 7**

~~~
Edited lib/utils/fs/fileExistsSync.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "lib/utils/fs/fileExists.test.js",
 "old": "const chai = require('chai');\nconst fileExists = require('./fileExists');\n",
 "new": "const fse = require('fs-extra');\nconst chai = require('chai');\nconst fileExists = require('./fileExists');\nconst { createTmpDir } = require('../../../tests/utils/fs');\nconst skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');\n"
}
~~~

**Result 8**

~~~
Edited lib/utils/fs/fileExists.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "lib/utils/fs/fileExists.test.js",
 "old": "'XYZ.json'))).to.eventually.equal(false));\n  });\n",
 "new": "'XYZ.json'))).to.eventually.equal(false));\n  });\n\n  describe('When reading a symlink', () => {\n    const resolveSymlink = (context, target) => {\n      const symlinkPath = path.join(createTmpDir(), 'sym');\n      try {\n        fse.symlinkSync(target, symlinkPath);\n      } catch (error) {\n        skipOnDisabledSymlinksInWindows(error, context);\n        throw error;\n      }\n      return fileExists(symlinkPath);\n    };\n\n    it('should detect if the linked file exists', function() {\n      return expect(resolveSymlink(this, __filename)).to.eventually.equal(true);\n    });\n\n    it(\"should detect if the linked file doesn't exist\", function() {\n      return expect(\n        resolveSymlink(this, path.join(__dirname, 'XYZ.json'))\n      ).to.eventually.equal(false);\n    });\n\n    it('should not report a linked directory as a file', function() {\n      return expect(resolveSymlink(this, __dirname)).to.eventually.equal(false);\n    });\n  });\n"
}
~~~

**Result 9**

~~~
Edited lib/utils/fs/fileExists.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "lib/utils/fs/dirExists.test.js",
 "content": "'use strict';\n\nconst path = require('path');\nconst fse = require('fs-extra');\nconst { expect } = require('chai');\nconst dirExists = require('./dirExists');\nconst dirExistsSync = require('./dirExistsSync');\nconst { createTmpDir } = require('../../../tests/utils/fs');\nconst skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');\n\n[\n  { name: 'dirExists', check: dirExists },\n  { name: 'dirExistsSync', check: dirPath => Promise.resolve(dirExistsSync(dirPath)) },\n].forEach(({ name, check }) => {\n  describe(`#${name}()`, () => {\n    const resolveSymlink = (context, target) => {\n      const symlinkPath = path.join(createTmpDir(), 'sym');\n      try {\n        fse.symlinkSync(target, symlinkPath, 'dir');\n      } catch (error) {\n        skipOnDisabledSymlinksInWindows(error, context);\n        throw error;\n      }\n      return check(symlinkPath);\n    };\n\n    it('should detect if a directory exists', () =>\n      check(__dirname).then(result => expect(result).to.equal(true)));\n\n    it(\"should detect if a directory doesn't exist\", () =>\n      check(path.join(__dirname, 'XYZ')).then(result => expect(result).to.equal(false)));\n\n    it('should not report a file as a directory', () =>\n      check(__filename).then(result => expect(result).to.equal(false)));\n\n    it('should detect if a linked directory exists', function() {\n      return resolveSymlink(this, __dirname).then(result => expect(result).to.equal(true));\n    });\n\n    it(\"should detect if a linked directory doesn't exist\", function() {\n      return resolveSymlink(this, path.join(__dirname, 'XYZ')).then(result =>\n        expect(result).to.equal(false)\n      );\n    });\n  });\n});\n"
}
~~~

**Result 10**

~~~
Created lib/utils/fs/dirExists.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "lib/utils/config/config.test.js",
 "old": "const expect = require('chai').expect;\nconst config = require('./index');\n",
 "new": "const path = require('path');\nconst fse = require('fs-extra');\nconst expect = require('chai').expect;\nconst config = require('./index');\nconst { createTmpDir } = require('../../../tests/utils/fs');\nconst skipOnDisabledSymlinksInWindows = require('@serverless/test/skip-on-disabled-symlinks-in-windows');\n"
}
~~~

**Result 11**

~~~
Edited lib/utils/config/config.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "lib/utils/config/config.test.js",
 "old": "      expect(zaz).to.equal(undefined);\n    });\n  });\n",
 "new": "      expect(zaz).to.equal(undefined);\n    });\n  });\n\n  [false, true].forEach(isSymlink => {\n    describe(`When config file already exists${isSymlink ? ' as a symlink' : ''}`, () => {\n      const userConfig = {\n        userId: null,\n        frameworkId: 'some-framework-id',\n        trackingDisabled: true,\n        enterpriseDisabled: true,\n        meta: { created_at: 1581697504, updated_at: null },\n      };\n      const content = `${JSON.stringify(userConfig, null, 2)}\\n`;\n      let realPath;\n\n      beforeEach(function() {\n        fse.removeSync(config.CONFIG_FILE_PATH);\n        realPath = isSymlink ? path.join(createTmpDir(), 'serverlessrc') : config.CONFIG_FILE_PATH;\n        fse.writeFileSync(realPath, content);\n        if (!isSymlink) return;\n        try {\n          fse.symlinkSync(realPath, config.CONFIG_FILE_PATH);\n        } catch (error) {\n          skipOnDisabledSymlinksInWindows(error, this);\n          throw error;\n        }\n      });\n\n      afterEach(() => fse.removeSync(config.CONFIG_FILE_PATH));\n\n      it('should not change the file on read', () => {\n        expect(config.getConfig()).to.include({\n          frameworkId: 'some-framework-id',\n          trackingDisabled: true,\n          enterpriseDisabled: true,\n        });\n        expect(config.get('trackingDisabled')).to.equal(true);\n        expect(config.getGlobalConfig()).to.deep.equal(userConfig);\n        expect(fse.readFileSync(realPath, 'utf8')).to.equal(content);\n      });\n\n      it('should preserve other settings on \"set\" and \"delete\"', () => {\n        config.set('foo', true);\n        expect(JSON.parse(fse.readFileSync(realPath))).to.deep.include({\n          frameworkId: 'some-framework-id',\n          trackingDisabled: true,\n          enterpriseDisabled: true,\n          foo: true,\n        });\n        config.delete('foo');\n        const result = JSON.parse(fse.readFileSync(realPath));\n        expect(result).to.include({ frameworkId: 'some-framework-id', trackingDisabled: true });\n        expect(result).to.not.have.property('foo');\n        expect(fse.lstatSync(config.CONFIG_FILE_PATH).isSymbolicLink()).to.equal(isSymlink);\n      });\n    });\n  });\n"
}
~~~

**Result 12**

~~~
Edited lib/utils/config/config.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
npx mocha lib/utils/fs/*xists*.test.js lib/utils/config/config.test.js 2>&1 | tail -150; grep -rn "utils/config'\|utils/config\"" node_modules/@serverless/*/ --include=*.js -l | head; grep version node_modules/@serverless/{utils,platform-sdk}/package.json; grep -n "stat" node_modules/@serverless/platform-sdk/dist/utils/configFile.js node_modules/@serverless/component-metrics/index.js; grep -rn "configFile\|serverlessrc" node_modules/@serverless/enterprise-plugin/dist -l | head
~~~

**Result 13**

~~~
exit code 0, 1.8s
  #fileExists()
    When reading a file
      ✓ should detect if a file exists
      ✓ should detect if a file doesn't exist
    When reading a symlink
      2) should detect if the linked file exists
      ✓ should detect if the linked file doesn't exist
      ✓ should not report a linked directory as a file

  #fileExistsSync()
    When reading a file
      ✓ should detect if a file exists
      ✓ should detect if a file doesn't exist
      ✓ should not report a directory as a file
    When reading a symlink
      3) should detect if the linked file exists
      ✓ should detect if the linked file doesn't exist
      ✓ should not report a linked directory as a file

  #readFileIfExists()
    ✓ should resolve with file content if file exists
    ✓ should resolve with false if file does not exist

  Config
    ✓ should have CONFIG_FILE_PATH
    When using config.getConfig
      ✓ should have userId key
      ✓ should have frameworkId key
      ✓ should have trackingDisabled key
    When using config.get
      ✓ should have frameworkId
      ✓ should have not have a value that doesnt exist
    When using config.set
      ✓ should add new properties with "set"
      ✓ should delete properties with "delete"
    When config file already exists
      ✓ should not change the file on read
      ✓ should preserve other settings on "set" and "delete"
    When config file already exists as a symlink
      4) should not change the file on read
      5) should preserve other settings on "set" and "delete"


  30 passing (146ms)
  5 failing

  1) #dirExists()
       should detect if a linked directory exists:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at /testbed/lib/utils/fs/dirExists.test.js:37:79
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at Promise._fulfill (node_modules/bluebird/js/release/promise.js:673:18)
      at Promise._resolveCallback (node_modules/bluebird/js/release/promise.js:466:57)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:559:17)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at Promise._fulfill (node_modules/bluebird/js/release/promise.js:673:18)
      at /testbed/node_modules/bluebird/js/release/nodeback.js:42:21
      at callback (node_modules/graceful-fs/polyfills.js:306:20)
      at FSReqCallback.oncomplete (node:fs:203:5)

  2) #fileExists()
       When reading a symlink
         should detect if the linked file exists:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:302:22
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at Promise._fulfill (node_modules/bluebird/js/release/promise.js:673:18)
      at Promise._resolveCallback (node_modules/bluebird/js/release/promise.js:466:57)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:559:17)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at Promise._fulfill (node_modules/bluebird/js/release/promise.js:673:18)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:617:21)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at Promise._fulfill (node_modules/bluebird/js/release/promise.js:673:18)
      at Promise._resolveCallback (node_modules/bluebird/js/release/promise.js:466:57)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:559:17)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at Promise._fulfill (node_modules/bluebird/js/release/promise.js:673:18)
      at /testbed/node_modules/bluebird/js/release/nodeback.js:42:21
      at callback (node_modules/graceful-fs/polyfills.js:306:20)
      at FSReqCallback.oncomplete (node:fs:203:5)

  3) #fileExistsSync()
       When reading a symlink
         should detect if the linked file exists:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (lib/utils/fs/fileExistsSync.test.js:40:51)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  4) Config
       When config file already exists as a symlink
         should not change the file on read:

      AssertionError: expected { userId: null, …(6) } to have property 'frameworkId' of 'some-framework-id', but got '61468fc0-fe02-11f1-a8c0-5d8cc486422f'
      + expected - actual

      -61468fc0-fe02-11f1-a8c0-5d8cc486422f
      +some-framework-id

      at Context.<anonymous> (lib/utils/config/config.test.js:106:39)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  5) Config
       When config file already exists as a symlink
         should preserve other settings on "set" and "delete":

      AssertionError: expected { userId: null, …(5) } to have deep property 'frameworkId' of 'some-framework-id', but got '61475310-fe02-11f1-a8c0-5d8cc486422f'
      + expected - actual

      -61475310-fe02-11f1-a8c0-5d8cc486422f
      +some-framework-id

      at Context.<anonymous> (lib/utils/config/config.test.js:118:64)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)



node_modules/@serverless/utils/package.json:  "version": "1.2.0",
node_modules/@serverless/utils/package.json:    "standard-version": "^8.0.0"
node_modules/@serverless/utils/package.json:  "standard-version": {
node_modules/@serverless/utils/package.json:    "prepare-release": "standard-version && prettier --write CHANGELOG.md",
node_modules/@serverless/platform-sdk/package.json:  "version": "2.3.2",
node_modules/@serverless/platform-sdk/dist/utils/configFile.js:75: * - The Framework always creates a config file on post-install via the logstat method.  (This isn't optimal and should be changed in the Framework.)
/usr/bin/grep: node_modules/@serverless/enterprise-plugin/dist: No such file or directory

~~~

**Assistant**

~~~
The new tests reproduce the issue exactly as reported: a new `frameworkId` and tracking switched back on, only when the file is a symlink. Now the fix.
~~~

#### 14. edit

~~~
{
 "path": "lib/utils/fs/fileExistsSync.js",
 "old": "fse.lstatSync(",
 "new": "fse.statSync("
}
~~~

**Result 14**

~~~
Edited lib/utils/fs/fileExistsSync.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "lib/utils/fs/fileExists.js",
 "old": ".lstatAsync(",
 "new": ".statAsync("
}
~~~

**Result 15**

~~~
Edited lib/utils/fs/fileExists.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "lib/utils/fs/dirExists.js",
 "old": "fse.lstatAsync(",
 "new": "fse.statAsync("
}
~~~

**Result 16**

~~~
Edited lib/utils/fs/dirExists.js (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "npx mocha lib/utils/fs/*xists*.test.js lib/utils/config/config.test.js 2>&1 | grep -A40 passing; npm test 2>&1 | grep -A80 \" passing\" | head -120; npx eslint lib/utils; npx prettier -c \"lib/utils/{fs,config}/*.js\"; git stash list; git status --short; grep -rln \"@serverless/utils\" node_modules/*/package.json node_modules/@serverless/*/package.json; grep -n '\"serverlessrc\\|Sync' node_modules/@serverless/platform-sdk/dist/utils/configFile.js",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 29.5s
  35 passing (154ms)

  2383 passing (22s)
  9 pending
  2 failing

  1) AwsInvokeLocal
       #invokeLocalRuby
         context.remainingTimeInMillis
           should become lower over time:
     SyntaxError: Unexpected token / in JSON at position 0
  SyntaxError: Unexpected token / in JSON at position 0
      at JSON.parse (<anonymous>)
      at /testbed/lib/plugins/aws/invokeLocal/index.test.js:1027:41
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:93:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)
  From previous event:
      at Context.<anonymous> (lib/plugins/aws/invokeLocal/index.test.js:1025:95)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  2) AwsInvokeLocal
       #invokeLocalRuby
         calling a class method
           should execute:
     SyntaxError: Unexpected token r in JSON at position 0
  SyntaxError: Unexpected token r in JSON at position 0
      at JSON.parse (<anonymous>)
      at /testbed/lib/plugins/aws/invokeLocal/index.test.js:1048:35
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:93:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)
  From previous event:
      at Context.<anonymous> (lib/plugins/aws/invokeLocal/index.test.js:1046:12)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)



 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed


Checking formatting...
lib/utils/fs/fileExists.test.js
Code style issues found in the above file(s). Forgot to run Prettier?
 M Dockerfile
 M lib/utils/config/config.test.js
 M lib/utils/fs/dirExists.js
 M lib/utils/fs/fileExists.js
 M lib/utils/fs/fileExists.test.js
 M lib/utils/fs/fileExistsSync.js
 M lib/utils/fs/fileExistsSync.test.js
?? lib/utils/fs/dirExists.test.js
node_modules/@serverless/cli/package.json
node_modules/@serverless/utils/package.json
48:  var localConfigExists = _fs2.default.existsSync(localPath);
49:  var globalConfigExists = _fs2.default.existsSync(globalPath);
81:  var configFile = configFilePath ? _fs2.default.readFileSync(configFilePath) : null;

~~~

**Assistant**

~~~
Two Ruby local-invocation tests fail. I'll run them against a copy of the original commit to see whether that's my change, and fix the formatting nit.
~~~

#### 18. bash

~~~
{
 "command": "which ruby python3; d=$(mktemp -d); git archive HEAD | tar x -C $d; ln -s /testbed/node_modules $d/node_modules; cd $d && npx mocha lib/plugins/aws/invokeLocal/index.test.js 2>&1 | grep -A22 \" passing\"; rm -rf $d; cd /testbed; npx prettier lib/utils/fs/fileExists.test.js | diff lib/utils/fs/fileExists.test.js -; grep -rn \"@serverless/cli\" bin lib --include=*.js | head; grep -rn \"@serverless/utils\" node_modules/@serverless/cli/src | head -5",
 "timeout_s": 300
}
~~~

**Result 18**

~~~
exit code 0, 3.6s
/usr/bin/python3
  81 passing (601ms)
  1 pending
  2 failing

  1) AwsInvokeLocal
       #invokeLocalRuby
         context.remainingTimeInMillis
           should become lower over time:
     SyntaxError: Unexpected token / in JSON at position 0
      at JSON.parse (<anonymous>)
      at /tmp/tmp.4WQV23KFFn/lib/plugins/aws/invokeLocal/index.test.js:1027:41
      at tryCatcher (/testbed/node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (/testbed/node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (/testbed/node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (/testbed/node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (/testbed/node_modules/bluebird/js/release/promise.js:729:18)
      at _drainQueueStep (/testbed/node_modules/bluebird/js/release/async.js:93:12)
      at _drainQueue (/testbed/node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (/testbed/node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (/testbed/node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  2) AwsInvokeLocal
41,43c41,43
<       return expect(
<         resolveSymlink(this, path.join(__dirname, 'XYZ.json'))
<       ).to.eventually.equal(false);
---
>       return expect(resolveSymlink(this, path.join(__dirname, 'XYZ.json'))).to.eventually.equal(
>         false
>       );
bin/serverless.js:26:  const serverlessCli = require('@serverless/cli');
lib/classes/Error.js:119:    const { cliVersion, coreVersion } = require('@serverless/cli');
lib/classes/CLI.js:339:      const { cliVersion, coreVersion } = require('@serverless/cli');
node_modules/@serverless/cli/src/notifications/request.js:1:const notificationsUrl = require('@serverless/utils/analytics-and-notfications-url')
node_modules/@serverless/cli/src/index.js:8:const processBackendNotificationRequest = require('@serverless/utils/process-backend-notification-request')

~~~

#### 19. edit

~~~
{
 "path": "lib/utils/fs/fileExists.test.js",
 "old": "      return expect(\n        resolveSymlink(this, path.join(__dirname, 'XYZ.json'))\n      ).to.eventually.equal(false);",
 "new": "      return expect(resolveSymlink(this, path.join(__dirname, 'XYZ.json'))).to.eventually.equal(\n        false\n      );"
}
~~~

**Result 19**

~~~
Edited lib/utils/fs/fileExists.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
npx prettier -c "lib/utils/{fs,config}/*.js"; npx mocha lib/utils/fs/*xists*.test.js lib/utils/config/config.test.js 2>&1 | grep -A9 passing; git diff lib/utils/fs/*xists.js lib/utils/fs/fileExistsSync.js; grep -n "require(" node_modules/@serverless/utils/process-backend-notification-request.js; sed -n 15,45p bin/serverless.js
~~~

**Result 20**

~~~
exit code 0, 3.4s
Checking formatting...
All matched files use Prettier code style!
  35 passing (169ms)

diff --git a/lib/utils/fs/dirExists.js b/lib/utils/fs/dirExists.js
index ab52ae6ad..b34cd5bb1 100644
--- a/lib/utils/fs/dirExists.js
+++ b/lib/utils/fs/dirExists.js
@@ -3,7 +3,7 @@
 const fse = require('./fse');

 function dirExists(path) {
-  return fse.lstatAsync(path).then(
+  return fse.statAsync(path).then(
     stats => stats.isDirectory(),
     error => {
       if (error.code === 'ENOENT') {
diff --git a/lib/utils/fs/fileExists.js b/lib/utils/fs/fileExists.js
index 81a829ad5..94de78ae9 100644
--- a/lib/utils/fs/fileExists.js
+++ b/lib/utils/fs/fileExists.js
@@ -4,7 +4,7 @@ const fse = require('./fse');

 function fileExists(filePath) {
   return fse
-    .lstatAsync(filePath)
+    .statAsync(filePath)
     .then(stats => stats.isFile())
     .catch(() => false);
 }
diff --git a/lib/utils/fs/fileExistsSync.js b/lib/utils/fs/fileExistsSync.js
index 147300e7b..e11066ef2 100644
--- a/lib/utils/fs/fileExistsSync.js
+++ b/lib/utils/fs/fileExistsSync.js
@@ -4,7 +4,7 @@ const fse = require('./fse');

 function fileExistsSync(filePath) {
   try {
-    const stats = fse.lstatSync(filePath);
+    const stats = fse.statSync(filePath);
     return stats.isFile();
   } catch (e) {
     return false;
3:const isPlainObject = require('type/plain-object/is');
4:const coerceNaturalNumber = require('type/natural-number/coerce');
5:const coerceTimeValue = require('type/time-value/coerce');
6:const toShortString = require('type/lib/to-short-string');
7:const configUtils = require('./config');
// global graceful-fs patch
// https://github.com/isaacs/node-graceful-fs#global-patching
const realFs = require('fs');
const gracefulFs = require('graceful-fs');

gracefulFs.gracefulify(realFs);

const userNodeVersion = Number(process.version.split('.')[0].slice(1));

// only check for components if user is running Node 8
if (userNodeVersion >= 8) {
  const serverlessCli = require('@serverless/cli');
  if (serverlessCli.runningComponents()) {
    serverlessCli.runComponents();
    return;
  }
}

require('essentials');

const autocomplete = require('../lib/utils/autocomplete');
const BbPromise = require('bluebird');
const logError = require('../lib/classes/Error').logError;
const uuid = require('uuid');
const initializeErrorReporter = require('../lib/utils/sentry').initializeErrorReporter;

if (process.env.SLS_DEBUG) {
  // For performance reasons enabled only in SLS_DEBUG mode
  BbPromise.config({
    longStackTraces: true,
  });

~~~

**Assistant**

~~~
Serverless no longer resets a symlinked `~/.serverlessrc`: your `frameworkId`, `trackingDisabled` and `enterpriseDisabled` now survive every command.

**Cause:** the reset happens when `~/.serverlessrc` is a symlink, which is the usual setup when rc files live in source control. The issue doesn't mention a symlink, but in my tests a symlinked file gave exactly the reported result, while a regular file was left alone. The check for whether the config exists looked at the link itself rather than the file it points to. It decided there was no config and wrote a fresh default one through the link.

**Fix:** `fileExistsSync`, `fileExists` and `dirExists` in `lib/utils/fs` now follow symlinks, as `dirExistsSync` already did. Broken links still count as missing. This also means other symlinked files, such as a linked `serverless.yml`, are now recognised.

**Tests:** I added cases for symlinked files, directories and broken links, plus the issue's own config as both a regular file and a symlink. They all pass. The full suite has two failures, both Ruby `invokeLocal` tests. The same test file also has two failures on the original code, and Ruby isn't installed in this container.

**Still open:** the `@serverless/utils` dependency has its own copy of this config code with the same bug. It is loaded through `@serverless/cli`, so a symlinked config could still be reset if that code runs. That needs a fix in the `@serverless/utils` package itself.
~~~

Session completed.
