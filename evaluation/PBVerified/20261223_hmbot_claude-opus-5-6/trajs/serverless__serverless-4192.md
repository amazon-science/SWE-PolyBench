# serverless__serverless-4192

Local evaluation result: unresolved.

Submitted patch SHA-256: `4f9d46d45797fe4053ae4d89946bb032fb69a004f94bcaa877534b1fd5f5cca0`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | head -80; cat lib/plugins/deploy/deploy.js; ls lib/plugins/deploy lib/plugins/deploy/* lib/plugins/aws/deployFunction; cat lib/plugins/deploy/deploy.test.js
~~~

**Result 1**

~~~
exit code 0, 0.3s
a43ffcb4 Merge pull request #4139 from medikoo/fix-tests
01efc5d0 Fix failing test to work on Windows
1121a8d3 Update test for remainingTimes to be less strict about the time
907c16da Fix failing Utils class tests
466e8867 Fix Serverless class tests
 M Dockerfile
 M package-lock.json
{
  "name": "serverless",
  "version": "1.21.0",
  "engines": {
    "node": ">=4.0"
  },
  "preferGlobal": true,
  "homepage": "https://github.com/serverless/serverless#readme",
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
    "package-lock.json",
    "README.md",
    "LICENSE.txt",
    "CHANGELOG.md"
  ],
  "main": "lib/Serverless.js",
  "bin": {
    "serverless": "./bin/serverless",
    "slss": "./bin/serverless",
    "sls": "./bin/serverless"
  },
  "scripts": {
    "test-bare": "node bin/test",
    "test": "istanbul cover -x \"**/*.test.js\" bin/test",
    "lint": "eslint . --cache",
    "docs": "node scripts/generate-readme.js",
    "simple-integration-test": "jest --maxWorkers=5 simple-suite",
    "complex-integration-test": "jest --maxWorkers=5 integration",
    "postinstall": "node ./scripts/postinstall.js",
    "prepublishOnly": "node ./scripts/pre-release.js"
  },
  "jest": {
    "testRegex": "(\\.|/)(tests)\\.js$",
    "setupTestFrameworkScriptFile": "<rootDir>/tests/setupTests.js"
  },
  "devDependencies": {
    "chai": "^3.5.0",
    "chai-as-promised": "^6.0.0",
    "coveralls": "^2.12.0",
    "eslint": "^3.3.1",
    "eslint-config-airbnb": "^10.0.1",
    "eslint-config-airbnb-base": "^5.0.2",
    "eslint-plugin-import": "^1.13.0",
    "eslint-plugin-jsx-a11y": "^2.1.0",
    "eslint-plugin-react": "^6.1.1",
    "istanbul": "^0.4.4",
    "jest-cli": "^18.0.0",
    "jszip": "^3.1.2",
    "markdown-magic": "^0.1.15",
'use strict';

const BbPromise = require('bluebird');
const userStats = require('../../utils/userStats');
const validate = require('../lib/validate');

class Deploy {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options || {};

    Object.assign(
      this,
      validate
    );

    this.commands = {
      deploy: {
        usage: 'Deploy a Serverless service',
        lifecycleEvents: [
          'deprecated#cleanup->package:cleanup',
          'deprecated#initialize->package:initialize',
          'deprecated#setupProviderConfiguration->package:setupProviderConfiguration',
          'deprecated#createDeploymentArtifacts->package:createDeploymentArtifacts',
          'deprecated#compileFunctions->package:compileFunctions',
          'deprecated#compileEvents->package:compileEvents',
          'deploy',
          'finalize',
        ],
        options: {
          stage: {
            usage: 'Stage of the service',
            shortcut: 's',
          },
          region: {
            usage: 'Region of the service',
            shortcut: 'r',
          },
          package: {
            usage: 'Path of the deployment package',
            shortcut: 'p',
          },
          verbose: {
            usage: 'Show all stack events during deployment',
            shortcut: 'v',
          },
          force: {
            usage: 'Forces a deployment to take place',
          },
        },
        commands: {
          function: {
            usage: 'Deploy a single function from the service',
            lifecycleEvents: [
              'initialize',
              'packageFunction',
              'deploy',
            ],
            options: {
              function: {
                usage: 'Name of the function',
                shortcut: 'f',
                required: true,
              },
              stage: {
                usage: 'Stage of the function',
                shortcut: 's',
              },
              region: {
                usage: 'Region of the function',
                shortcut: 'r',
              },
              force: {
                usage: 'Forces a deployment to take place',
              },
            },
          },
          list: {
            usage: 'List deployed version of your Serverless Service',
            lifecycleEvents: [
              'log',
            ],
            commands: {
              functions: {
                usage: 'List all the deployed functions and their versions',
                lifecycleEvents: [
                  'log',
                ],
              },
            },
          },
        },
      },
    };

    this.hooks = {
      'before:deploy:deploy': () => BbPromise.bind(this)
        .then(this.validate)
        .then(() => {
          if (!this.options.package && !this.serverless.service.package.path) {
            return this.serverless.pluginManager.spawn('package');
          }
          return BbPromise.resolve();
        }),

      'after:deploy:deploy': () => BbPromise.bind(this).then(this.track),
    };
  }

  track() {
    const sls = this.serverless;
    let serviceInfo = {};
    if (sls && sls.service && sls.service.provider && sls.service.provider.name) {
      serviceInfo = {
        provider: sls.service.provider.name,
        runtime: sls.service.provider.runtime,
      };
    }
    userStats.track('service_deployed', {
      data: serviceInfo,
    });
    return BbPromise.resolve();
  }
}

module.exports = Deploy;
lib/plugins/deploy/deploy.js
lib/plugins/deploy/deploy.test.js

lib/plugins/aws/deployFunction:
index.js
index.test.js

lib/plugins/deploy:
deploy.js
deploy.test.js
'use strict';

const chai = require('chai');
const Deploy = require('./deploy');
const Serverless = require('../../Serverless');
const sinon = require('sinon');

// Configure chai
chai.use(require('chai-as-promised'));
chai.use(require('sinon-chai'));
const expect = require('chai').expect;

describe('Deploy', () => {
  let deploy;
  let serverless;
  let options;

  beforeEach(() => {
    serverless = new Serverless();
    options = {};
    deploy = new Deploy(serverless, options);
  });

  describe('#constructor()', () => {
    it('should have commands', () => expect(deploy.commands).to.be.not.empty);
    it('should have hooks', () => expect(deploy.hooks).to.be.not.empty);
    it('should work without options', () => {
      const noOptionDeploy = new Deploy(serverless);
      expect(noOptionDeploy).to.have.property('options').to.be.eql({});
    });
  });

  describe('"before:deploy:deploy" hook', () => {
    let validateStub;
    let spawnStub;
    let spawnPackageStub;

    beforeEach(() => {
      validateStub = sinon.stub(deploy, 'validate').resolves();
      spawnStub = sinon.stub(serverless.pluginManager, 'spawn');
      spawnPackageStub = spawnStub.withArgs('package').resolves();
    });

    afterEach(() => {
      deploy.validate.restore();
      serverless.pluginManager.spawn.restore();
    });

    it('should run the validation', () => expect(deploy.hooks['before:deploy:deploy']())
      .to.be.fulfilled.then(() => expect(validateStub).to.be.called)
    );

    it('should resolve if the package option is set', () => {
      deploy.options.package = false;
      deploy.serverless.service.package.path = 'some_path';

      return expect(deploy.hooks['before:deploy:deploy']()).to.be.fulfilled
        .then(() => expect(spawnPackageStub).to.be.not.called);
    });

    it('should resolve if the service package path is set', () => {
      deploy.options.package = 'some_path';
      deploy.serverless.service.package.path = false;

      return expect(deploy.hooks['before:deploy:deploy']()).to.be.fulfilled
        .then(() => expect(spawnPackageStub).to.be.not.called);
    });

    it('should use the default packaging mechanism if no packaging config is provided', () => {
      deploy.options.package = false;
      deploy.serverless.service.package.path = false;

      return expect(deploy.hooks['before:deploy:deploy']()).to.be.fulfilled
        .then(() => expect(spawnPackageStub).to.be.calledOnce);
    });
  });
});

~~~

#### 2. bash

~~~
cat lib/classes/PluginManager.js; cat lib/plugins/aws/deployFunction/index.js; cat docs/providers/aws/cli-reference/deploy.md docs/providers/aws/cli-reference/deploy-function.md; grep -rn "deploy:function\|deploy function" --include=* . --exclude-dir=node_modules --exclude-dir=.git | grep -v CHANGELOG | head -60
~~~

**Result 2**

~~~
exit code 0, 0.2s
'use strict';

const path = require('path');
const Module = require('module');
const BbPromise = require('bluebird');
const _ = require('lodash');
const writeFile = require('../utils/fs/writeFile');
const getCacheFilePath = require('../utils/getCacheFilePath');
const getServerlessConfigFile = require('../utils/getServerlessConfigFile');
const crypto = require('crypto');

class PluginManager {
  constructor(serverless) {
    this.serverless = serverless;

    this.cliOptions = {};
    this.cliCommands = [];

    this.plugins = [];
    this.commands = {};
    this.hooks = {};
    this.deprecatedEvents = {};
  }

  setCliOptions(options) {
    this.cliOptions = options;
  }

  setCliCommands(commands) {
    this.cliCommands = commands;
  }

  addPlugin(Plugin) {
    const pluginInstance = new Plugin(this.serverless, this.cliOptions);

    let pluginProvider = null;
    // check if plugin is provider agnostic
    if (pluginInstance.provider) {
      if (typeof pluginInstance.provider === 'string') {
        pluginProvider = pluginInstance.provider;
      } else if (typeof pluginInstance.provider === 'object') {
        pluginProvider = pluginInstance.provider.constructor.getProviderName();
      }
    }

    // ignore plugins that specify a different provider than the current one
    if (pluginProvider
      && (pluginProvider !== this.serverless.service.provider.name)) {
      return;
    }

    // don't load plugins twice
    const loadedPlugins = this.plugins.map(plugin => plugin.constructor.name);
    if (_.includes(loadedPlugins, Plugin.name)) return;

    this.loadCommands(pluginInstance);
    this.loadHooks(pluginInstance);

    this.plugins.push(pluginInstance);
  }

  loadAllPlugins(servicePlugins) {
    this.loadCorePlugins();
    this.loadServicePlugins(servicePlugins);
  }

  loadPlugins(plugins) {
    plugins.forEach((plugin) => {
      try {
        const Plugin = require(plugin); // eslint-disable-line global-require

        this.addPlugin(Plugin);
      } catch (error) {
        // Rethrow the original error in case we're in debug mode.
        if (process.env.SLS_DEBUG) {
          throw error;
        }

        const errorMessage = [
          `Serverless plugin "${plugin}" not found.`,
          ' Make sure it\'s installed and listed in the "plugins" section',
          ' of your serverless config file.',
        ].join('');

        if (!this.cliOptions.help) {
          throw new this.serverless.classes.Error(errorMessage);
        }

        this.serverless.cli.log(`WARNING: ${errorMessage}\n`);
      }
    });
  }

  loadCorePlugins() {
    const pluginsDirectoryPath = path.join(__dirname, '../plugins');
    const corePlugins = this.serverless.utils
      .readFileSync(path.join(pluginsDirectoryPath, 'Plugins.json')).plugins
      .map((corePluginPath) => path.join(pluginsDirectoryPath, corePluginPath));

    this.loadPlugins(corePlugins);
  }

  loadServicePlugins(servicePlugs) {
    const servicePlugins = Array.isArray(servicePlugs) ? servicePlugs : [];

    // eslint-disable-next-line no-underscore-dangle
    module.paths = Module._nodeModulePaths(process.cwd());

    // we want to load plugins installed locally in the service
    if (this.serverless && this.serverless.config && this.serverless.config.servicePath) {
      module.paths.unshift(path.join(this.serverless.config.servicePath, '.serverless_plugins'));
    }

    this.loadPlugins(servicePlugins);
  }

  loadCommand(pluginName, details, key) {
    const commands = _.mapValues(details.commands, (subDetails, subKey) =>
      this.loadCommand(pluginName, subDetails, `${key}:${subKey}`)
    );
    return _.assign({}, details, { key, pluginName, commands });
  }

  loadCommands(pluginInstance) {
    const pluginName = pluginInstance.constructor.name;
    _.forEach(pluginInstance.commands, (details, key) => {
      const command = this.loadCommand(pluginName, details, key);
      // Grab and extract deprecated events
      command.lifecycleEvents = _.map(command.lifecycleEvents, event => {
        if (_.startsWith(event, 'deprecated#')) {
          // Extract event and optional redirect
          const transformedEvent = /^deprecated#(.*?)(?:->(.*?))?$/.exec(event);
          this.deprecatedEvents[`${command.key}:${transformedEvent[1]}`] =
            transformedEvent[2] || null;
          return transformedEvent[1];
        }
        return event;
      });
      this.commands[key] = _.merge({}, this.commands[key], command);
    });
  }

  loadHooks(pluginInstance) {
    const pluginName = pluginInstance.constructor.name;
    _.forEach(pluginInstance.hooks, (hook, event) => {
      let target = event;
      const baseEvent = _.replace(event, /^(?:after:|before:)/, '');
      if (_.has(this.deprecatedEvents, baseEvent)) {
        const redirectedEvent = this.deprecatedEvents[baseEvent];
        if (process.env.SLS_DEBUG) {
          this.serverless.cli.log(`WARNING: Plugin ${pluginName} uses deprecated hook ${event},
                     use ${redirectedEvent} hook instead`);
        }
        if (redirectedEvent) {
          target = _.replace(event, baseEvent, redirectedEvent);
        }
      }
      this.hooks[target] = this.hooks[target] || [];
      this.hooks[target].push({
        pluginName,
        hook,
      });
    });
  }

  getCommands() {
    const result = {};

    // Iterate through the commands and stop at entrypoints to include only public
    // command throughout the hierarchy.
    const stack = [{ commands: this.commands, target: result }];
    while (!_.isEmpty(stack)) {
      const currentCommands = stack.pop();
      const commands = currentCommands.commands;
      const target = currentCommands.target;
      _.forOwn(commands, (command, name) => {
        if (command.type !== 'entrypoint') {
          _.set(target, name, _.omit(command, 'commands'));
          if (_.some(command.commands, childCommand => childCommand.type !== 'entrypoint')) {
            target[name].commands = {};

...[10264 characters omitted]...
 and display any Stack Output.

## Artifacts

After the `serverless deploy` command runs, the framework runs `serverless package` in the background first then deploys the generated package.

## Examples

### Deployment without stage and region options

```bash
serverless deploy
```

This is the simplest deployment usage possible. With this command Serverless will deploy your service to the defined
provider in the default stage (`dev`) to the default region (`us-east-1`).

### Deployment with stage and region options

```bash
serverless deploy --stage production --region eu-central-1
```

With this example we've defined that we want our service to be deployed to the `production` stage in the region
`eu-central-1`.

### Deployment from a pre-packaged directory

```bash
serverless deploy --package /path/to/package/directory
```

With this example, the packaging step will be skipped and the framework will start deploying the package from the `/path/to/package/directory` directory.
<!--
title: Serverless Framework Commands - AWS Lambda - Deploy Function
menuText: deploy function
menuOrder: 6
description: Deploy your AWS Lambda functions quickly without cloudformation
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/cli-reference/deploy-function)
<!-- DOCS-SITE-LINK:END -->

# AWS - Deploy Function

The `sls deploy function` command deploys an individual function without AWS CloudFormation.  This command simply swaps out the zip file that your CloudFormation stack is pointing toward.  This is a much faster way of deploying changes in code.

```bash
serverless deploy function -f functionName
```

**Note:** Because this command is only deploying the function code, function
properties such as environment variables and events will **not** be deployed.
Those properties are deployed via CloudFormation, which does not execute with
this command.

## Options
- `--function` or `-f` The name of the function which should be deployed
- `--stage` or `-s` The stage in your service that you want to deploy to.
- `--region` or `-r` The region in that stage that you want to deploy to.

## Examples

### Deployment without stage and region options

```bash
serverless deploy function --function helloWorld
```

### Deployment with stage and region options

```bash
serverless deploy function --function helloWorld --stage dev --region us-east-1
```
./README.md:68:  serverless deploy function -f hello
./README.md:134:* Safely deploy functions, events and their required resources together via provider resource managers (e.g., AWS CloudFormation).
./docs/providers/aws/cli-reference/deploy.md:15:The `sls deploy` command deploys your entire service via CloudFormation.  Run this command when you have made infrastructure changes (i.e., you edited `serverless.yml`).  Use `serverless deploy function -f myFunction` when you have made code changes and you want to quickly upload your updated code to AWS Lambda.
./docs/providers/aws/cli-reference/rollback-function.md:22:**Note:** You can only rollback a function which was previously deployed through `serverless deploy`. Functions are not versioned when running `serverless deploy function`.
./docs/providers/aws/cli-reference/deploy-function.md:3:menuText: deploy function
./docs/providers/aws/cli-reference/deploy-function.md:15:The `sls deploy function` command deploys an individual function without AWS CloudFormation.  This command simply swaps out the zip file that your CloudFormation stack is pointing toward.  This is a much faster way of deploying changes in code.
./docs/providers/aws/cli-reference/deploy-function.md:18:serverless deploy function -f functionName
./docs/providers/aws/cli-reference/deploy-function.md:36:serverless deploy function --function helloWorld
./docs/providers/aws/cli-reference/deploy-function.md:42:serverless deploy function --function helloWorld --stage dev --region us-east-1
./docs/providers/aws/guide/plugins.md:110:- `before:deploy:functions`
./docs/providers/aws/guide/plugins.md:111:- `deploy:functions`
./docs/providers/aws/guide/plugins.md:112:- `after:deploy:functions`
./docs/providers/aws/guide/plugins.md:137:      'after:deploy:functions': this.afterDeployFunctions
./docs/providers/aws/guide/plugins.md:159:You can also nest commands, e.g. if you want to provide a command `serverless deploy function`. Those nested commands have their own lifecycle events and do not inherit them from their parents.
./docs/providers/aws/guide/plugins.md:231:      'deploy:functions': this.deployFunction.bind(this)
./docs/providers/aws/guide/plugins.md:277:      'deploy:functions': this.deployFunction.bind(this)
./docs/providers/aws/guide/deploying.md:50:* This method uses the AWS CloudFormation Stack Update method.  CloudFormation is slow, so this method is slower.  If you want to develop more quickly, use the `serverless deploy function` command (described below)
./docs/providers/aws/guide/deploying.md:78:serverless deploy function --function myFunction
./docs/providers/aws/guide/quick-start.md:45:  serverless deploy function -f hello
./docs/providers/aws/guide/workflow.md:21:3. Use `serverless deploy function -f myFunction` to rapidly deploy changes when you are working on a specific AWS Lambda Function.
./docs/providers/aws/guide/workflow.md:60:serverless deploy function -f [FUNCTION NAME] -s [STAGE NAME] -r [REGION NAME]
./docs/providers/README.md:71:To deploy functions, specify your provider in your service's `serverless.yml` file under the `provider` key and make sure your provider credentials are setup on your machine or CI/CD system.
./docs/providers/azure/cli-reference/deploy.md:17:you edited `serverless.yml`).  Use `serverless deploy function -f myFunction`
./docs/providers/azure/cli-reference/deploy.md:48:- `deploy:function:deploy`
./docs/providers/azure/cli-reference/deploy-function.md:3:menuText: deploy function
./docs/providers/azure/cli-reference/deploy-function.md:15:The `serverless deploy function` command deploys an individual function.  This
./docs/providers/azure/cli-reference/deploy-function.md:20:serverless deploy function -f functionName
./docs/providers/azure/guide/plugins.md:132:- `before:deploy:functions`
./docs/providers/azure/guide/plugins.md:133:- `deploy:functions`
./docs/providers/azure/guide/plugins.md:134:- `after:deploy:functions`
./docs/providers/azure/guide/plugins.md:159:      'after:deploy:functions': this.afterDeployFunctions
./docs/providers/azure/guide/plugins.md:253:      'deploy:functions': this.deployFunction.bind(this)
./docs/providers/azure/guide/plugins.md:300:      'deploy:functions': this.deployFunction.bind(this)
./docs/providers/azure/guide/deploying.md:53:serverless deploy function --function myFunction
./docs/providers/azure/guide/quick-start.md:55:  serverless deploy function -f hello
./docs/providers/azure/guide/workflow.md:21:3. Use `serverless deploy function -f myFunction` to rapidly deploy changes when you are working on a specific Azure Functions Function.
./docs/providers/azure/guide/workflow.md:66:serverless deploy function -f [FUNCTION NAME]
./docs/providers/openwhisk/cli-reference/deploy.md:15:The `sls deploy` command deploys your entire service via the Apache OpenWhisk platform API. Run this command when you have made service changes (i.e., you edited `serverless.yml`).  Use `serverless deploy function -f myFunction` when you have made code changes and you want to quickly upload your updated code to Apache OpenWhisk.
./docs/providers/openwhisk/cli-reference/deploy.md:48:- `deploy:function:deploy`
./docs/providers/openwhisk/cli-reference/deploy-function.md:3:menuText: deploy function
./docs/providers/openwhisk/cli-reference/deploy-function.md:15:The `sls deploy function` command deploys an individual function.  This command simply compiles a deployment package with a single function handler. This is a much faster way of deploying changes in code.
./docs/providers/openwhisk/cli-reference/deploy-function.md:18:serverless deploy function -f functionName
./docs/providers/openwhisk/guide/plugins.md:110:- `before:deploy:functions`
./docs/providers/openwhisk/guide/plugins.md:111:- `deploy:functions`
./docs/providers/openwhisk/guide/plugins.md:112:- `after:deploy:functions`
./docs/providers/openwhisk/guide/plugins.md:137:      'after:deploy:functions': this.afterDeployFunctions
./docs/providers/openwhisk/guide/plugins.md:226:      'deploy:functions': this.deployFunction.bind(this)
./docs/providers/openwhisk/guide/plugins.md:272:      'deploy:functions': this.deployFunction.bind(this)
./docs/providers/openwhisk/guide/deploying.md:50:serverless deploy function --function myFunction
./docs/providers/openwhisk/guide/quick-start.md:62:  serverless deploy function -f hello
./docs/providers/openwhisk/guide/workflow.md:21:3. Use `serverless deploy function -f myFunction` to rapidly deploy changes when you are working on a specific Apache OpenWhisk Function.
./docs/providers/openwhisk/guide/workflow.md:55:serverless deploy function -f [FUNCTION NAME]
./docs/providers/kubeless/cli-reference/deploy.md:17:Use `serverless deploy function -f my-function` when you have made code changes and you want to quickly upload your updated code to your Kubernetes cluster.
./docs/providers/kubeless/cli-reference/deploy.md:43:- `deploy:function:deploy`
./docs/providers/kubeless/guide/deploying.md:82:serverless deploy function --function myFunction
./docs/providers/kubeless/guide/quick-start.md:46:  serverless deploy function -f hello
./docs/providers/kubeless/guide/workflow.md:21:3. Use `serverless deploy function -f myFunction` to rapidly deploy changes when you are working on a specific Kubeless Function.
./docs/providers/kubeless/guide/workflow.md:53:serverless deploy function -f [FUNCTION NAME]
./docs/providers/google/guide/plugins.md:109:- `before:deploy:functions`
./docs/providers/google/guide/plugins.md:110:- `deploy:functions`

~~~

#### 3. bash

~~~
sed -n 195,520p lib/classes/PluginManager.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
   * @returns {Object} Command
   */
  getCommand(commandsArray, allowEntryPoints) {
    return _.reduce(commandsArray, (current, name, index) => {
      if (name in current.commands &&
         (allowEntryPoints || current.commands[name].type !== 'entrypoint')) {
        return current.commands[name];
      }
      const commandName = commandsArray.slice(0, index + 1).join(' ');
      const errorMessage = `Serverless command "${commandName}" not found

  Run "serverless help" for a list of all available commands.`;
      throw new this.serverless.classes.Error(errorMessage);
    }, { commands: this.commands });
  }

  getEvents(command) {
    return _.flatMap(command.lifecycleEvents, (event) => [
      `before:${command.key}:${event}`,
      `${command.key}:${event}`,
      `after:${command.key}:${event}`,
    ]);
  }

  getPlugins() {
    return this.plugins;
  }

  getHooks(events) {
    return _.flatMap([].concat(events), (event) => this.hooks[event] || []);
  }

  invoke(commandsArray, allowEntryPoints) {
    const command = this.getCommand(commandsArray, allowEntryPoints);

    this.convertShortcutsIntoOptions(command);
    this.assignDefaultOptions(command);
    this.validateOptions(command);

    const events = this.getEvents(command);
    const hooks = this.getHooks(events);

    if (hooks.length === 0 && process.env.SLS_DEBUG) {
      const warningMessage = 'Warning: The command you entered did not catch on any hooks';
      this.serverless.cli.log(warningMessage);
    }

    return BbPromise.reduce(hooks, (__, hook) => hook.hook(), null);
  }

  /**
   * Invokes the given command and starts the command's lifecycle.
   * This method can be called by plugins directly to spawn a separate sub lifecycle.
   */
  spawn(commandsArray) {
    let commands = commandsArray;
    if (_.isString(commandsArray)) {
      commands = _.split(commandsArray, ':');
    }
    return this.invoke(commands, true);
  }

  /**
   * Called by the CLI to start a public command.
   */
  run(commandsArray) {
    return this.invoke(commandsArray);
  }

  /**
   * Check if the command is valid. Internally this function will only find
   * CLI accessible commands (command.type !== 'entrypoint')
   */
  validateCommand(commandsArray) {
    this.getCommand(commandsArray);
  }

  validateOptions(command) {
    _.forEach(command.options, (value, key) => {
      if (value.required && (this.cliOptions[key] === true || !(this.cliOptions[key]))) {
        let requiredThings = `the --${key} option`;

        if (value.shortcut) {
          requiredThings += ` / -${value.shortcut} shortcut`;
        }
        let errorMessage = `This command requires ${requiredThings}.`;

        if (value.usage) {
          errorMessage = `${errorMessage} Usage: ${value.usage}`;
        }

        throw new this.serverless.classes.Error(errorMessage);
      }

      if (_.isPlainObject(value.customValidation) &&
        value.customValidation.regularExpression instanceof RegExp &&
        typeof value.customValidation.errorMessage === 'string' &&
        !value.customValidation.regularExpression.test(this.cliOptions[key])) {
        throw new this.serverless.classes.Error(value.customValidation.errorMessage);
      }
    });
  }

  updateAutocompleteCacheFile() {
    const commands = _.clone(this.getCommands());
    const cacheFile = {
      commands: {},
      validationHash: '',
    };

    _.forEach(commands, (commandObj, commandName) => {
      const command = commandObj;
      if (!command.options) {
        command.options = {};
      }
      if (!command.commands) {
        command.commands = {};
      }
      cacheFile.commands[commandName] = Object.keys(command.options)
        .map(option => `--${option}`)
        .concat(Object.keys(command.commands));
    });

    const servicePath = this.serverless.config.servicePath || 'x';
    return getServerlessConfigFile(servicePath)
      .then((serverlessConfigFile) => {
        const serverlessConfigFileHash = crypto.createHash('sha256')
          .update(JSON.stringify(serverlessConfigFile)).digest('hex');
        cacheFile.validationHash = serverlessConfigFileHash;
        const cacheFilePath = getCacheFilePath(servicePath);
        return writeFile(cacheFilePath, cacheFile);
      })
      .catch((e) => null);  // eslint-disable-line
  }

  convertShortcutsIntoOptions(command) {
    _.forEach(command.options, (optionObject, optionKey) => {
      if (optionObject.shortcut && _.includes(Object.keys(this.cliOptions),
          optionObject.shortcut)) {
        Object.keys(this.cliOptions).forEach((option) => {
          if (option === optionObject.shortcut) {
            this.cliOptions[optionKey] = this.cliOptions[option];
          }
        });
      }
    });
  }

  assignDefaultOptions(command) {
    _.forEach(command.options, (value, key) => {
      if (value.default && (!this.cliOptions[key] || this.cliOptions[key] === true)) {
        this.cliOptions[key] = value.default;
      }
    });
  }
}

module.exports = PluginManager;

~~~

#### 4. bash

~~~
cat lib/plugins/aws/deployFunction/index.js; cat lib/plugins/aws/deploy/index.js; grep -rn "before:deploy:deploy\|'deploy:\|after:deploy:\|before:deploy:" lib --include=*.js | grep -v test; cat lib/utils/userStats.js lib/plugins/lib/validate.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');
const crypto = require('crypto');
const path = require('path');
const fs = require('fs');
const validate = require('../lib/validate');
const filesize = require('filesize');

class AwsDeployFunction {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options || {};
    this.packagePath = this.options.package ||
      this.serverless.service.package.path ||
      path.join(this.serverless.config.servicePath || '.', '.serverless');
    this.provider = this.serverless.getProvider('aws');

    // used to store data received via AWS SDK
    this.serverless.service.provider.remoteFunctionData = null;

    Object.assign(this, validate);

    this.hooks = {
      'deploy:function:initialize': () => BbPromise.bind(this)
        .then(this.validate)
        .then(this.checkIfFunctionExists),

      'deploy:function:packageFunction': () => this.serverless.pluginManager
        .spawn('package:function'),

      'deploy:function:deploy': () => BbPromise.bind(this)
        .then(this.deployFunction)
        .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')),
    };
  }

  checkIfFunctionExists() {
    // check if the function exists in the service
    this.options.functionObj = this.serverless.service.getFunction(this.options.function);

    // check if function exists on AWS
    const params = {
      FunctionName: this.options.functionObj.name,
    };

    return this.provider.request(
      'Lambda',
      'getFunction',
      params,
      this.options.stage, this.options.region
    )
    .then((result) => {
      this.serverless.service.provider.remoteFunctionData = result;
      return result;
    })
    .catch(() => {
      const errorMessage = [
        `The function "${this.options.function}" you want to update is not yet deployed.`,
        ' Please run "serverless deploy" to deploy your service.',
        ' After that you can redeploy your services functions with the',
        ' "serverless deploy function" command.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    });
  }

  deployFunction() {
    const artifactFileName = this.provider.naming
      .getFunctionArtifactName(this.options.function);
    let artifactFilePath = this.serverless.service.package.artifact ||
      path.join(this.packagePath, artifactFileName);

    // check if an artifact is used in function package level
    const functionObject = this.serverless.service.getFunction(this.options.function);
    if (_.has(functionObject, ['package', 'artifact'])) {
      artifactFilePath = functionObject.package.artifact;
    }

    const data = fs.readFileSync(artifactFilePath);

    const remoteHash = this.serverless.service.provider.remoteFunctionData.Configuration.CodeSha256;
    const localHash = crypto.createHash('sha256').update(data).digest('base64');

    if (remoteHash === localHash && !this.options.force) {
      this.serverless.cli.log('Code not changed. Skipping function deployment.');
      return BbPromise.resolve();
    }

    const params = {
      FunctionName: this.options.functionObj.name,
      ZipFile: data,
    };

    const stats = fs.statSync(artifactFilePath);
    this.serverless.cli.log(
      `Uploading function: ${this.options.function} (${filesize(stats.size)})...`
    );

    return this.provider.request(
      'Lambda',
      'updateFunctionCode',
      params,
      this.options.stage, this.options.region
    ).then(() => {
      this.serverless.cli.log(`Successfully deployed function: ${this.options.function}`);
    });
  }
}

module.exports = AwsDeployFunction;
'use strict';

/*
 * serverless package => package in default .serverless dir
 * serverless package --package => package in custom path
 *
 * serverless deploy => package in default .serverless & deploy from default .serverless
 * serverless deploy --package => deploy from custom path
 */

const BbPromise = require('bluebird');
const extendedValidate = require('./lib/extendedValidate');
const setBucketName = require('../lib/setBucketName');
const checkForChanges = require('./lib/checkForChanges');
const monitorStack = require('../lib/monitorStack');
const createStack = require('./lib/createStack');
const cleanupS3Bucket = require('./lib/cleanupS3Bucket');
const uploadArtifacts = require('./lib/uploadArtifacts');
const validateTemplate = require('./lib/validateTemplate');
const updateStack = require('../lib/updateStack');
const path = require('path');

class AwsDeploy {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');
    this.servicePath = this.serverless.config.servicePath || '';
    this.packagePath = this.options.package ||
      this.serverless.service.package.path ||
      path.join(this.servicePath, '.serverless');

    Object.assign(
      this,
      extendedValidate,
      createStack,
      setBucketName,
      checkForChanges,
      cleanupS3Bucket,
      uploadArtifacts,
      validateTemplate,
      updateStack,
      monitorStack
    );

    // Define the internal lifecycle model
    this.commands = {
      aws: {
        type: 'entrypoint',
        commands: {
          deploy: {
            commands: {
              deploy: {
                lifecycleEvents: [
                  'createStack',
                  'checkForChanges',
                  'uploadArtifacts',
                  'validateTemplate',
                  'updateStack',
                ],
              },
              finalize: {
                lifecycleEvents: [
                  'cleanup',
                ],
              },
            },
          },
        },
      },
    };

    this.hooks = {
      'before:deploy:deploy': () => BbPromise.bind(this)
        .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
        .then(() => {
          if (!this.options.package && !this.serverless.service.package.path) {
            return this.extendedValidate();
          }
          return BbPromise.bind(this)
            .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToTemp'))
            .then(this.extendedValidate);
        }),

      // Deploy outer lifecycle
      'deploy:deploy': () => BbPromise.bind(this)
        .then(() => {
          if (this.options.noDeploy) {
            return BbPromise.resolve();
          }
          return this.serverless.pluginManager.spawn('aws:deploy:deploy');
        }),

      'deploy:finalize': () => this.serverless.pluginManager.spawn('aws:deploy:finalize'),

      // Deploy deploy inner lifecycle
      'aws:deploy:deploy:createStack': () => BbPromise.bind(this)
        .then(this.createStack),

      'aws:deploy:deploy:checkForChanges': () => BbPromise.bind(this)
        .then(this.setBucketName)
        .then(this.checkForChanges),

      'aws:deploy:deploy:uploadArtifacts': () => BbPromise.bind(this)
        .then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.uploadArtifacts);
        }),

      'aws:deploy:deploy:validateTemplate': () => BbPromise.bind(this)
        .then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.validateTemplate);
        }),

      'aws:deploy:deploy:updateStack': () => BbPromise.bind(this)
        .then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.updateStack);
        }),

      // Deploy finalize inner lifecycle
      'aws:deploy:finalize:cleanup': () => BbPromise.bind(this)
        .then(() => {
          if (this.options.noDeploy || this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return this.cleanupS3Bucket();
        })
        .then(() => {
          if (this.options.package || this.serverless.service.package.path) {
            return BbPromise.bind(this)
              .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir'));
          }
          return BbPromise.resolve();
        }),
    };
  }
}

module.exports = AwsDeploy;
lib/plugins/aws/deployFunction/index.js:26:      'deploy:function:initialize': () => BbPromise.bind(this)
lib/plugins/aws/deployFunction/index.js:30:      'deploy:function:packageFunction': () => this.serverless.pluginManager
lib/plugins/aws/deployFunction/index.js:33:      'deploy:function:deploy': () => BbPromise.bind(this)
lib/plugins/aws/deployList/index.js:22:      'before:deploy:list:log': () => BbPromise.bind(this)
lib/plugins/aws/deployList/index.js:24:      'before:deploy:list:functions:log': () => BbPromise.bind(this)
lib/plugins/aws/deployList/index.js:27:      'deploy:list:log': () => BbPromise.bind(this)
lib/plugins/aws/deployList/index.js:30:      'deploy:list:functions:log': () => BbPromise.bind(this)
lib/plugins/aws/deploy/index.js:74:      'before:deploy:deploy': () => BbPromise.bind(this)
lib/plugins/aws/deploy/index.js:86:      'deploy:deploy': () => BbPromise.bind(this)
lib/plugins/aws/deploy/index.js:94:      'deploy:finalize': () => this.serverless.pluginManager.spawn('aws:deploy:finalize'),
lib/plugins/aws/info/index.js:44:      'deploy:deploy': () => BbPromise.bind(this)
lib/plugins/deploy/deploy.js:97:      'before:deploy:deploy': () => BbPromise.bind(this)
lib/plugins/deploy/deploy.js:106:      'after:deploy:deploy': () => BbPromise.bind(this).then(this.track),
lib/plugins/platform/platform.js:67:        'after:deploy:deploy': this.publishService.bind(this),
'use strict';

/* eslint-disable no-console */

const BbPromise = require('bluebird');
const _ = require('lodash');
const fetch = require('node-fetch');
const configUtils = require('./config');
const isTrackingDisabled = require('./isTrackingDisabled');
const isValidEventName = require('./userStatsValidation');

const TRACK_URL = 'https://serverless.com/api/framework/track';
const IDENTIFY_URL = 'https://serverless.com/api/framework/identify';
const DEBUG = false;

function debug() {
  if (DEBUG) console.log(arguments);
}

/* note tracking swallows errors */
function request(url, payload) {
  return fetch(url, {
    method: 'POST',
    // set to 1000 b/c no response needed
    timeout: '1000',
    body: JSON.stringify(payload),
  })
  .then((response) => {
    if (response.status === 404) {
      return BbPromise.reject('404 api not found');
    }
    return response.json();
  })
  .then((res) => BbPromise.resolve(res))
  .catch((e) => BbPromise.resolve(e));
}

function track(eventName, payload) {
  const data = payload || {};
  let userId = data.id;
  let userEmail = data.email;

  const TRACKING_IS_DISABLED = isTrackingDisabled();

  // exit early if tracking disabled
  if (TRACKING_IS_DISABLED && !data.force) {
    debug('abort .track call TRACKING_IS_DISABLED');
    return BbPromise.resolve();
  }

  const config = configUtils.getConfig();
  const frameworkId = config.frameworkId;
  // getConfig for values if not provided from .track call
  if (!userId || !userEmail) {
    userId = config.userId;
    if (config.users && config.users[userId] && config.users[userId].email) {
      userEmail = config.users[userId].email;
    }
  }

  // automatically add `framework:` prefix
  if (eventName.indexOf('framework:') === -1) {
    eventName = `framework:${eventName}`; // eslint-disable-line
  }

  // to ensure clean data, validate event name
  if (!isValidEventName(eventName)) {
    return BbPromise.resolve();
  }

  const defaultData = {
    event: eventName,
    id: userId,
    frameworkId,
    email: userEmail,
    data: {
      id: userId,
      timestamp: Math.round(+new Date() / 1000),
    },
  };

  delete data.force;
  const eventData = _.merge(defaultData, data);
  if (DEBUG) {
    debug('.track call', eventData);
    return BbPromise.resolve();
  }
  return request(TRACK_URL, eventData);
}

function identify(payload) {
  const TRACKING_IS_DISABLED = isTrackingDisabled();
  const data = payload || {};

  if (TRACKING_IS_DISABLED && !data.force) {
    if (DEBUG) {
      console.log('abort .identify call');
    }
    // exit early is tracking disabled
    return BbPromise.resolve();
  }
  delete data.force;
  if (DEBUG) {
    console.log('.identify call', data);
    return BbPromise.resolve();
  }
  return request(IDENTIFY_URL, data);
}

module.exports = {
  track,
  identify,
};
'use strict';

const BbPromise = require('bluebird');
const getServerlessConfigFile = require('../../utils/getServerlessConfigFile');

module.exports = {
  validate() {
    return getServerlessConfigFile(process.cwd()).then((result) => {
      const isRunInService = !!result;

      if (!isRunInService) {
        const error = new Error('This command can only be run in a Serverless service directory');
        return BbPromise.reject(error);
      }

      return BbPromise.resolve();
    });
  },
};

~~~

#### 5. bash

~~~
cat lib/Serverless.js lib/classes/CLI.js; cat docs/providers/aws/cli-reference/deploy.md; head -20 CHANGELOG.md; for p in azure google kubeless openwhisk spotinst webtasks; do sed -n 10,50p docs/providers/$p/cli-reference/deploy.md; done
~~~

**Result 5**

~~~
exit code 2, 0.2s
'use strict';

require('shelljs/global');

const path = require('path');
const BbPromise = require('bluebird');
const os = require('os');
const CLI = require('./classes/CLI');
const Config = require('./classes/Config');
const YamlParser = require('./classes/YamlParser');
const PluginManager = require('./classes/PluginManager');
const Utils = require('./classes/Utils');
const Service = require('./classes/Service');
const Variables = require('./classes/Variables');
const ServerlessError = require('./classes/Error').ServerlessError;
const Version = require('./../package.json').version;

class Serverless {
  constructor(config) {
    let configObject = config;
    configObject = configObject || {};

    this.providers = {};

    this.version = Version;

    this.yamlParser = new YamlParser(this);
    this.utils = new Utils(this);
    this.service = new Service(this);
    this.variables = new Variables(this);
    this.pluginManager = new PluginManager(this);

    // use the servicePath from the options or try to find it in the CWD
    configObject.servicePath = configObject.servicePath || this.utils.findServicePath();

    this.config = new Config(this, configObject);

    this.classes = {};
    this.classes.CLI = CLI;
    this.classes.YamlParser = YamlParser;
    this.classes.Utils = Utils;
    this.classes.Service = Service;
    this.classes.Variables = Variables;
    this.classes.Error = ServerlessError;
    this.classes.PluginManager = PluginManager;

    this.serverlessDirPath = path.join(os.homedir(), '.serverless');
  }

  init() {
    // create a new CLI instance
    this.cli = new this.classes.CLI(this);

    // get an array of commands and options that should be processed
    this.processedInput = this.cli.processInput();

    // set the options and commands which were processed by the CLI
    this.pluginManager.setCliOptions(this.processedInput.options);
    this.pluginManager.setCliCommands(this.processedInput.commands);

    return this.service.load(this.processedInput.options)
      .then(() => {
        // load all plugins
        this.pluginManager.loadAllPlugins(this.service.plugins);

        // give the CLI the plugins and commands so that it can print out
        // information such as options when the user enters --help
        this.cli.setLoadedPlugins(this.pluginManager.getPlugins());
        this.cli.setLoadedCommands(this.pluginManager.getCommands());
        return this.pluginManager.updateAutocompleteCacheFile();
      });
  }

  run() {
    this.utils.logStat(this).catch(() => BbPromise.resolve());

    if (this.cli.displayHelp(this.processedInput)) {
      return BbPromise.resolve();
    }

    // make sure the command exists before doing anything else
    this.pluginManager.validateCommand(this.processedInput.commands);

    // populate variables after --help, otherwise help may fail to print
    // (https://github.com/serverless/serverless/issues/2041)
    return this.variables.populateService(this.pluginManager.cliOptions).then(() => {
      // populate function names after variables are loaded in case functions were externalized
      // (https://github.com/serverless/serverless/issues/2997)
      this.service.setFunctionNames(this.processedInput.options);

      // merge custom resources after variables have been populated
      // (https://github.com/serverless/serverless/issues/3511)
      this.service.mergeResourceArrays();

      // validate the service configuration, now that variables are loaded
      this.service.validate();

      // trigger the plugin lifecycle when there's something which should be processed
      return this.pluginManager.run(this.processedInput.commands);
    });
  }

  setProvider(name, provider) {
    this.providers[name] = provider;
  }

  getProvider(name) {
    return this.providers[name] ? this.providers[name] : false;
  }

  getVersion() {
    return this.version;
  }
}

module.exports = Serverless;
'use strict';

const version = require('../../package.json').version;
const minimist = require('minimist');
const _ = require('lodash');
const os = require('os');
const chalk = require('chalk');

class CLI {
  constructor(serverless, inputArray) {
    this.serverless = serverless;
    this.inputArray = inputArray || null;
    this.loadedPlugins = [];
    this.loadedCommands = {};
  }

  setLoadedPlugins(plugins) {
    this.loadedPlugins = plugins;
  }

  setLoadedCommands(commands) {
    this.loadedCommands = commands;
  }

  processInput() {
    let inputArray;

    // check if commands are passed externally (e.g. used by tests)
    // otherwise use process.argv to receive the commands
    if (this.inputArray !== null) {
      inputArray = this.inputArray;
    } else {
      inputArray = process.argv.slice(2);
    }

    const argv = minimist(inputArray);

    const commands = [].concat(argv._);
    const options = _.omit(argv, ['_']);

    return { commands, options };
  }

  displayHelp(processedInput) {
    const commands = processedInput.commands;
    const options = processedInput.options;

    // if only "version" or "v" was entered
    if ((commands.length === 0 && (options.version || options.v)) ||
        (commands.length === 1 && (commands.indexOf('version') > -1))) {
      this.getVersionNumber();
      return true;
    }

    // if only "help" or "h" was entered
    if ((commands.length === 0) ||
        (commands.length === 0 && (options.help || options.h)) ||
        (commands.length === 1 && (commands.indexOf('help') > -1))) {
      if (options.verbose || options.v) {
        this.generateVerboseHelp();
      } else {
        this.generateMainHelp();
      }
      return true;
    }

    // if "help" was entered in combination with commands (or one command)
    if (commands.length >= 1 && (options.help || options.h)) {
      this.generateCommandsHelp(commands);
      return true;
    }
    return false;
  }

  displayCommandUsage(commandObject, command, indents) {
    const dotsLength = 30;

    // check if comma
...[5679 characters omitted]...
erless.pluginManager.getCommands();
    const command = _.reduce(commandsArray, (currentCmd, cmd) => {
      if (currentCmd.commands && cmd in currentCmd.commands) {
        return currentCmd.commands[cmd];
      }
      return null;
    }, { commands: allCommands });

    // Throw error if command not found.
    if (!command) {
      const errorMessage = [
        `Serverless command "${commandName}" not found.`,
        ' Run "serverless help" for a list of all available commands.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }

    // print the name of the plugin
    this.consoleLog(chalk.yellow.underline(`Plugin: ${command.pluginName}`));

    this.displayCommandUsage(command, commandName);
    this.displayCommandOptions(command);

    this.consoleLog('');
  }

  getVersionNumber() {
    this.consoleLog(version);
  }

  asciiGreeting() {
    let art = '';
    art = `${art} _______                             __${os.EOL}`;
    art = `${art}|   _   .-----.----.--.--.-----.----|  .-----.-----.-----.${os.EOL}`;
    art = `${art}|   |___|  -__|   _|  |  |  -__|   _|  |  -__|__ --|__ --|${os.EOL}`;
    art = `${art}|____   |_____|__|  \\___/|_____|__| |__|_____|_____|_____|${os.EOL}`;
    art = `${art}|   |   |             The Serverless Application Framework${os.EOL}`;
    art = `${art}|       |                           serverless.com, v${version}${os.EOL}`;
    art = `${art} -------'`;

    this.consoleLog(chalk.yellow(art));
    this.consoleLog('');
  }

  printDot() {
    process.stdout.write(chalk.yellow('.'));
  }

  log(message) {
    this.consoleLog(`Serverless: ${chalk.yellow(`${message}`)}`);
  }

  consoleLog(message) {
    console.log(message); // eslint-disable-line no-console
  }
}

module.exports = CLI;
<!--
title: Serverless Framework Commands - AWS Lambda - Deploy
menuText: deploy
menuOrder: 5
description: Deploy your service to the specified provider
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/cli-reference/deploy)
<!-- DOCS-SITE-LINK:END -->

# AWS - deploy

The `sls deploy` command deploys your entire service via CloudFormation.  Run this command when you have made infrastructure changes (i.e., you edited `serverless.yml`).  Use `serverless deploy function -f myFunction` when you have made code changes and you want to quickly upload your updated code to AWS Lambda.

```bash
serverless deploy
```

## Options
- `--stage` or `-s` The stage in your service that you want to deploy to.
- `--region` or `-r` The region in that stage that you want to deploy to.
- `--package` or `-p` path to a pre-packaged directory and skip packaging step.
- `--verbose` or `-v` Shows all stack events during deployment, and display any Stack Output.

## Artifacts

After the `serverless deploy` command runs, the framework runs `serverless package` in the background first then deploys the generated package.

## Examples

### Deployment without stage and region options

```bash
serverless deploy
```

This is the simplest deployment usage possible. With this command Serverless will deploy your service to the defined
provider in the default stage (`dev`) to the default region (`us-east-1`).

### Deployment with stage and region options

```bash
serverless deploy --stage production --region eu-central-1
```

With this example we've defined that we want our service to be deployed to the `production` stage in the region
`eu-central-1`.

### Deployment from a pre-packaged directory

```bash
serverless deploy --package /path/to/package/directory
```

With this example, the packaging step will be skipped and the framework will start deploying the package from the `/path/to/package/directory` directory.
# 1.21.0 (30.08.2017)
- [Allow custom CLI class instances](https://github.com/serverless/serverless/pull/4160)
- [Add support in Spotinst Functions](https://github.com/serverless/serverless/pull/4127)
- [Add PHP support for OpenWhisk](https://github.com/serverless/serverless/pull/4153)
- [Fixed a bug with stack deletion monitoring](https://github.com/serverless/serverless/pull/4132)
- [Allow AWS Profile CLI option to overwrite config and env](https://github.com/serverless/serverless/pull/3980)
- [Improve performance of the package plugin](https://github.com/serverless/serverless/pull/3924)
- [Add support for custom context with Invoke Local](https://github.com/serverless/serverless/pull/4126)
- [Add aws-nodejs-typescript template](https://github.com/serverless/serverless/pull/4058)
- [Add aws-nodejs-ecma-script template](https://github.com/serverless/serverless/pull/4056)
- [Allow updates for AWS profiles](https://github.com/serverless/serverless/pull/3866)
- [Fixed a bug in Invoke Local when using Python in Windows](https://github.com/serverless/serverless/pull/3832)
- [Fixed a bug with the Variable System overwrites](https://github.com/serverless/serverless/pull/4097)

## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.20.2...v1.21.0)


# 1.20.2 (17.08.2017)
- [Bump event-gateway version to 0.5.15](https://github.com/serverless/serverless/pull/4116)
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/azure/cli-reference/deploy)
<!-- DOCS-SITE-LINK:END -->

# Azure - Deploy

The `serverless deploy` command deploys your entire service via the Azure
Resource Manager API. Run this command when you have made service changes (i.e.,
you edited `serverless.yml`).  Use `serverless deploy function -f myFunction`
when you have made code changes and you want to quickly upload your updated code
to Azure Functions.

```bash
serverless deploy
```

## Options
- `--noDeploy` or `-n` Skips the deployment steps and leaves artifacts in the `.serverless` directory
- `--verbose` or `-v` Shows all stack events during deployment, and display any Stack Output.

## Artifacts

After the `serverless deploy` command runs all created deployment artifacts are
placed in the `.serverless` folder of the service.

## Examples

### Deployment

```bash
serverless deploy
```

This is the simplest deployment usage possible. With this command Serverless will
deploy your service to the defined Azure platform endpoints.

## Provided lifecycle events

- `deploy:deploy`
- `deploy:function:deploy`
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/google/cli-reference/deploy)
<!-- DOCS-SITE-LINK:END -->

# Deploy

The `serverless deploy` command deploys your entire service via the Google Cloud API. Run this command when you have made service changes (i.e., you edited `serverless.yml`).

```bash
serverless deploy
```

## Artifacts

After the `serverless deploy` command runs all created deployment artifacts are placed in the `.serverless` folder of the service.
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/kubeless/cli-reference/deploy)
<!-- DOCS-SITE-LINK:END -->

# Kubeless - Deploy

The `sls deploy` command deploys your entire service via the Kubeless API. Run this command when you have made service changes (i.e., you edited `serverless.yml`).

Use `serverless deploy function -f my-function` when you have made code changes and you want to quickly upload your updated code to your Kubernetes cluster.

```bash
serverless deploy
```

This is the simplest deployment usage possible. With this command Serverless will deploy your service to the default Kubernetes cluster in your kubeconfig file.

## Options
- `--noDeploy` or `-n` Skips the deployment steps and leaves artifacts in the `.serverless` directory.
- `--verbose` or `-v` Shows all stack events during deployment, and display any Stack Output.
- `--function` or `-f` The name of the function which should be updated.
- `--package` or `-p` The path of a previously packaged deployment to get deployed (skips packaging step).

## Artifacts

After the `serverless deploy` command runs all created deployment artifacts are placed in the `.serverless` folder of the service.

## Provided lifecycle events
- `deploy:cleanup`
- `deploy:initialize`
- `deploy:setupProviderConfiguration`
- `deploy:createDeploymentArtifacts`
- `deploy:compileFunctions`
- `deploy:compileEvents`
- `deploy:deploy`
- `deploy:function:deploy`
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/openwhisk/cli-reference/deploy)
<!-- DOCS-SITE-LINK:END -->

# OpenWhisk - Deploy

The `sls deploy` command deploys your entire service via the Apache OpenWhisk platform API. Run this command when you have made service changes (i.e., you edited `serverless.yml`).  Use `serverless deploy function -f myFunction` when you have made code changes and you want to quickly upload your updated code to Apache OpenWhisk.

```bash
serverless deploy
```

## Options
- `--noDeploy` or `-n` Skips the deployment steps and leaves artifacts in the `.serverless` directory
- `--verbose` or `-v` Shows all stack events during deployment, and display any Stack Output.

## Artifacts

After the `serverless deploy` command runs all created deployment artifacts are placed in the `.serverless` folder of the service.

## Examples

### Deployment without stage and region options

```bash
serverless deploy
```

This is the simplest deployment usage possible. With this command Serverless will deploy your service to the defined
OpenWhisk platform endpoints.

## Provided lifecycle events
- `deploy:cleanup`
- `deploy:initialize`
- `deploy:setupProviderConfiguration`
- `deploy:createDeploymentArtifacts`
- `deploy:compileFunctions`
- `deploy:compileEvents`
- `deploy:deploy`
- `deploy:function:deploy`
/usr/bin/sed: can't read docs/providers/spotinst/cli-reference/deploy.md: No such file or directory
/usr/bin/sed: can't read docs/providers/webtasks/cli-reference/deploy.md: No such file or directory

~~~

#### 6. bash

~~~
grep -n "spawn\|describe(\| it(" lib/classes/PluginManager.test.js; cat bin/test; grep -rn "\.spawn(\|pluginManager.run(" lib --include=*.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
22:describe('PluginManager', () => {
221:            // EP that will spawn sub lifecycles
222:            spawnep: {
243:            // command that will spawn sub lifecycles
244:            spawncmd: {
250:            spawnep: {
270:        // Event1 spawns mysubcmd, then myep
271:        // Event2 spawns mycmd, then mysubep
272:        'myep:spawnep:event1': () => pluginManager.spawn(['mycmd', 'mysubcmd'])
273:          .then(() => pluginManager.spawn(['myep'])),
274:        'myep:spawnep:event2': () => pluginManager.spawn(['mycmd'])
275:          .then(() => pluginManager.spawn(['myep', 'mysubep'])),
276:        'mycmd:spawncmd:event1': () => pluginManager.spawn(['mycmd', 'mysubcmd'])
277:          .then(() => pluginManager.spawn(['myep'])),
278:        'mycmd:spawncmd:event2': () => pluginManager.spawn(['mycmd'])
279:          .then(() => pluginManager.spawn(['myep', 'mysubep'])),
334:  describe('#constructor()', () => {
335:    it('should set the serverless instance', () => {
339:    it('should create an empty cliOptions object', () => {
343:    it('should create an empty cliCommands array', () => {
347:    it('should create an empty plugins array', () => {
351:    it('should create an empty commands object', () => {
356:  describe('#setCliOptions()', () => {
357:    it('should set the cliOptions object', () => {
365:  describe('#setCliCommands()', () => {
366:    it('should set the cliCommands array', () => {
374:  describe('#updateAutocompleteCacheFile()', () => {
395:    it('should update autocomplete cache file', () => {
432:  describe('#convertShortcutsIntoOptions()', () => {
433:    it('should convert shortcuts into options when a one level deep command matches', () => {
451:    it('should not convert shortcuts into options when the shortcut is not given', () => {
468:  describe('#addPlugin()', () => {
469:    it('should add a plugin instance to the plugins array', () => {
475:    it('should not load plugins twice', () => {
483:    it('should load the plugin commands', () => {
489:    it('should skip service related plugins which not match the services provider', () => {
502:    it('should add service related plugins when provider property is the providers name', () => {
515:    it('should add service related plugins when provider propery is provider plugin', () => {
535:  describe('#loadPlugins()', () => {
541:    it('should throw an error when trying to load unknown plugin', () => {
548:    it('should log a warning when trying to load unknown plugin with help flag', () => {
560:    it('should throw an error when trying to load a broken plugin (without SLS_DEBUG)', () => {
567:    it('should forward any errors when trying to load a broken plugin (with SLS_DEBUG)', () => {
585:  describe('#loadAllPlugins()', () => {
591:    it('should load only core plugins when no service plugins are given', () => {
600:    it('should load all plugins when service plugins are given', () => {
614:    it('should load all plugins in the correct order', () => {
639:  describe('#loadCorePlugins()', () => {
640:    it('should load the Serverless core plugins', () => {
647:  describe('#loadServicePlugins()', () => {
653:    it('should load the service plugins', () => {
664:    it('should not error if plugins = null', () => {
670:    it('should not error if plugins = undefined', () => {
682:  describe('#loadCommands()', () => {
683:    it('should load the plugin commands', () => {
690:    it('should merge plugin commands', () => {
731:  describe('#loadHooks()', () => {
749:    it('should replace deprecated events with the new ones', () => {
762:    it('should log a debug message about deprecated when using SLS_DEBUG', () => {
770:  describe('#getEvents()', () => {
775:    it('should get all the matching events for a root level command in the correct order', () => {
787:    it('should get all the matching events for a nested level command in the correct order', () => {
800:  describe('#getHooks()', () => {
805:    it('should get hooks for an event with some registered', () => {
809:    it('should have the plugin name and function on the hook', () => {
815:    it('should not get hooks for an event that does not have any', () => {
819:    it('should accept a single event in place of an array', () => {
824:  describe('#getPlugins()', () => {
830:    it('should return all loaded plugins', () => {
844:  describe('#validateCommand()', () => {
845:    it('should find commands', () => {
852:    it('should throw on entrypoints', () => {
860:  describe('#assignDefaultOptions()', () => {
861:    it('should assign default values to empty options', () => {
879:    it('should not assign default values to non-empty options', () => {
899:  describe('#validateOptions()', () => {
900:    it('should throw an error if a required option is not set', () => {
926:    it('should throw an error if a customValidation is not met', () => {
946:    it('should succeeds if a custom regex matches in a plain commands object', () => {
967:  describe('#run()', () => {
968:    it('should throw an error when the given command is not available', () => {
976:    it('should throw an error when the given command is an entrypoint', () => {
984:    it('should throw an error when the given command is a child of an entrypoint', () => {
992:    it('should show warning if in debug mode and the given command has no hooks', () => {
1014:    it('should run the hooks in the correct order', () => {
1061:    describe('when using a synchronous hook function', () => {
1066:      describe('when running a simple command', () => {
1067:        it('should run a simple command', () => {
1075:      describe('when running a nested command', () => {
1076:        it('should run the nested command', () => {
1085:    describe('when using a promise based hook function', () => {
1090:      describe('when running a simple command', () => {
1091:        it('should run the simple command', () => {
1099:      describe('when running a nested command', () => {
1100:        it('should run the nested command', () => {
1109:    describe('when using provider specific plugins', () => {
1120:      it('should load only the providers plugins (if the provider is specified)', () => {
1132:    it('should run commands with internal lifecycles', () => {
1135:      const commandsArray = ['mycmd', 'spawncmd'];
1147:  describe('#getCommands()', () => {
1148:    it('should hide entrypoints on any level and only return commands', () => {
1154:      expect(commands).to.have.a.deep.property('mycmd.commands.spawncmd');
1158:      expect(commands).to.not.have.a.deep.property('mycmd.commands.spawnep');
1162:  describe('#spawn()', () => {
1163:    it('should throw an error when the given command is not available', () => {
1168:      expect(() => { pluginManager.spawn(commandsArray); }).to.throw(Error);
1171:    it('should show warning in debug mode and when the given command has no hooks', () => {
1193:    describe('when invoking a command', () => {
1194:      it('should succeed', () => {
1199:        return pluginManager.spawn(commandsArray)
1205:      it('should spawn nested commands', () => {
1210:        return pluginManager.spawn(commandsArray)
1217:    describe('when invoking an entrypoint', () => {
1218:      it('should succeed', () => {
1223:        return pluginManager.spawn(commandsArray)
1229:      it('should spawn nested entrypoints', () => {
1234:        return pluginManager.spawn(commandsArray)
1240:      describe('with string formatted syntax', () => {
1241:        it('should succeed', () => {
1244:          return pluginManager.spawn('myep')
1250:        it('should spawn nested entrypoints', () => {
1253:          return pluginManager.spawn('myep:mysubep')
1262:    it('should spawn entrypoints with internal lifecycles', () => {
1265:      const commandsArray = ['myep', 'spawnep'];
1267:      return pluginManager.spawn(commandsArray)
1277:  describe('Plugin / CLI integration', function () {
1301:    it('should expose a working integration between the CLI and the plugin system', () => {
1308:    it('should load plugins relatively to the working directory', () => {
#!/usr/bin/env node

'use strict';

process.on('unhandledRejection', err => {
  throw err;
});

if (!process.env.FORCE_COLOR) process.env.FORCE_COLOR = '0';

if (process.argv.length <= 2) {
  process.argv.push(
    '!(node_modules)/**/*.test.js',
    '--require=sinon-bluebird',
    '-R',
    'spec',
    '--recursive',
    '--no-exit'
  );
}

require('mocha/bin/_mocha');
lib/Serverless.js:99:      return this.pluginManager.run(this.processedInput.commands);
lib/plugins/aws/deployFunction/index.js:31:        .spawn('package:function'),
lib/plugins/aws/deployFunction/index.js:35:        .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')),
lib/plugins/aws/package/index.js:56:        .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
lib/plugins/aws/package/index.js:57:        .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')),
lib/plugins/aws/package/index.js:69:        .then(() => this.serverless.pluginManager.spawn('aws:package:finalize')),
lib/plugins/aws/package/index.js:82:        .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToPackage')),
lib/plugins/aws/deploy/index.js:75:        .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
lib/plugins/aws/deploy/index.js:81:            .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToTemp'))
lib/plugins/aws/deploy/index.js:91:          return this.serverless.pluginManager.spawn('aws:deploy:deploy');
lib/plugins/aws/deploy/index.js:94:      'deploy:finalize': () => this.serverless.pluginManager.spawn('aws:deploy:finalize'),
lib/plugins/aws/deploy/index.js:139:              .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir'));
lib/plugins/aws/info/index.js:42:      'info:info': () => this.serverless.pluginManager.spawn('aws:info'),
lib/plugins/aws/info/index.js:49:          return this.serverless.pluginManager.spawn('aws:info');
lib/plugins/run/utils/manageLocalEmulator.js:22:  const cp = childProcess.spawn('sle', params);
lib/plugins/run/utils/manageEventGateway.js:40:  const cp = childProcess.spawn(binaryFilePath, args);
lib/plugins/deploy/deploy.js:101:            return this.serverless.pluginManager.spawn('package');
lib/classes/PluginManager.test.js:272:        'myep:spawnep:event1': () => pluginManager.spawn(['mycmd', 'mysubcmd'])
lib/classes/PluginManager.test.js:273:          .then(() => pluginManager.spawn(['myep'])),
lib/classes/PluginManager.test.js:274:        'myep:spawnep:event2': () => pluginManager.spawn(['mycmd'])
lib/classes/PluginManager.test.js:275:          .then(() => pluginManager.spawn(['myep', 'mysubep'])),
lib/classes/PluginManager.test.js:276:        'mycmd:spawncmd:event1': () => pluginManager.spawn(['mycmd', 'mysubcmd'])
lib/classes/PluginManager.test.js:277:          .then(() => pluginManager.spawn(['myep'])),
lib/classes/PluginManager.test.js:278:        'mycmd:spawncmd:event2': () => pluginManager.spawn(['mycmd'])
lib/classes/PluginManager.test.js:279:          .then(() => pluginManager.spawn(['myep', 'mysubep'])),
lib/classes/PluginManager.test.js:973:      expect(() => { pluginManager.run(commandsArray); }).to.throw(Error);
lib/classes/PluginManager.test.js:981:      expect(() => { pluginManager.run(commandsArray); }).to.throw(Error);
lib/classes/PluginManager.test.js:989:      expect(() => { pluginManager.run(commandsArray); }).to.throw(Error);
lib/classes/PluginManager.test.js:1007:      return pluginManager.run(commandsArray).then(() => {
lib/classes/PluginManager.test.js:1053:      return pluginManager.run(commandsArray)
lib/classes/PluginManager.test.js:1069:          return pluginManager.run(commandsArray)
lib/classes/PluginManager.test.js:1078:          return pluginManager.run(commandsArray)
lib/classes/PluginManager.test.js:1093:          return pluginManager.run(commandsArray)
lib/classes/PluginManager.test.js:1102:          return pluginManager.run(commandsArray)
lib/classes/PluginManager.test.js:1122:        return pluginManager.run(commandsArray).then(() => {
lib/classes/PluginManager.test.js:1137:      return pluginManager.run(commandsArray)
lib/classes/PluginManager.test.js:1168:      expect(() => { pluginManager.spawn(commandsArray); }).to.throw(Error);
lib/classes/PluginManager.test.js:1186:      return pluginManager.run(commandsArray).then(() => {
lib/classes/PluginManager.test.js:1199:        return pluginManager.spawn(commandsArray)
lib/classes/PluginManager.test.js:1210:        return pluginManager.spawn(commandsArray)
lib/classes/PluginManager.test.js:1223:        return pluginManager.spawn(commandsArray)
lib/classes/PluginManager.test.js:1234:        return pluginManager.spawn(commandsArray)
lib/classes/PluginManager.test.js:1244:          return pluginManager.spawn('myep')
lib/classes/PluginManager.test.js:1253:          return pluginManager.spawn('myep:mysubep')
lib/classes/PluginManager.test.js:1267:      return pluginManager.spawn(commandsArray)

~~~

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
The connection drop changed nothing, so I'll carry on. Next I'm checking plugin load order and the existing `spawn` tests, because the alias has to stop the full deploy lifecycle.
~~~

#### 7. bash

~~~
git status --short; cat lib/plugins/Plugins.json lib/classes/Error.js; sed -n 1,22p lib/classes/PluginManager.test.js; sed -n 205,332p lib/classes/PluginManager.test.js; sed -n 1105,1345p lib/classes/PluginManager.test.js
~~~

**Result 7**

~~~
exit code 0, 0.2s
 M Dockerfile
 M package-lock.json
{
  "plugins": [
    "./run/index.js",
    "./config/config.js",
    "./create/create.js",
    "./install/install.js",
    "./package/package.js",
    "./deploy/deploy.js",
    "./invoke/invoke.js",
    "./info/info.js",
    "./logs/logs.js",
    "./login/login.js",
    "./logout/logout.js",
    "./metrics/metrics.js",
    "./remove/remove.js",
    "./rollback/index.js",
    "./slstats/slstats.js",
    "./emit/index.js",
    "./aws/configCredentials/awsConfigCredentials.js",
    "./aws/provider/awsProvider.js",
    "./aws/common/index.js",
    "./aws/package/index.js",
    "./aws/deploy/index.js",
    "./aws/invoke/index.js",
    "./aws/info/index.js",
    "./aws/logs/index.js",
    "./aws/metrics/awsMetrics.js",
    "./aws/remove/index.js",
    "./aws/rollback/index.js",
    "./aws/rollbackFunction/index.js",
    "./aws/package/compile/functions/index.js",
    "./aws/package/compile/events/schedule/index.js",
    "./aws/package/compile/events/s3/index.js",
    "./aws/package/compile/events/apiGateway/index.js",
    "./aws/package/compile/events/sns/index.js",
    "./aws/package/compile/events/stream/index.js",
    "./aws/package/compile/events/alexaSkill/index.js",
    "./aws/package/compile/events/iot/index.js",
    "./aws/package/compile/events/cloudWatchEvent/index.js",
    "./aws/package/compile/events/cloudWatchLog/index.js",
    "./aws/package/compile/events/cognitoUserPool/index.js",
    "./aws/deployFunction/index.js",
    "./aws/deployList/index.js",
    "./aws/invokeLocal/index.js",
    "./platform/platform.js"
  ]
}
'use strict';
const chalk = require('chalk');
const version = require('./../../package.json').version;
// raven implementation examples https://www.npmjs.com/browse/depended/raven
const errorReporter = require('../utils/sentry').raven;

const consoleLog = (message) => {
  console.log(message); // eslint-disable-line no-console
};

const writeMessage = (messageType, message) => {
  let line = '';
  while (line.length < 56 - messageType.length) {
    line = `${line}-`;
  }

  consoleLog(' ');
  consoleLog(chalk.yellow(` ${messageType} ${line}`));
  consoleLog(' ');

  if (message) {
    consoleLog(chalk.white(`  ${message}`));
  }

  consoleLog(' ');
};

module.exports.ServerlessError = class ServerlessError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.name = this.constructor.name;
    this.message = message;
    this.statusCode = statusCode;
    Error.captureStackTrace(this, this.constructor);
  }
};

// Deprecated - use ServerlessError instead
module.exports.SError = module.exports.ServerlessError;

module.exports.logError = (e) => {
  try {
    const errorType = e.name.replace(/([A-Z])/g, ' $1');

    writeMessage(errorType, e.message);

    if (e.name !== 'ServerlessError') {
      const errorMessage = [
        '    ',
        ' For debugging logs, run again after setting the',
        ' "SLS_DEBUG=*" environment variable.',
      ].join('');
      consoleLog(chalk.red(errorMessage));
      consoleLog(' ');
    }

    if (process.env.SLS_DEBUG) {
      consoleLog(chalk.yellow('  Stack Trace --------------------------------------------'));
      consoleLog(' ');
      consoleLog(e.stack);
      consoleLog(' ');
    }

    const platform = chalk.white(process.platform);
    const nodeVersion = chalk.white(process.version.replace(/^[v|V]/, ''));
    const slsVersion = chalk.white(version);

    consoleLog(chalk.yellow('  Get Support --------------------------------------------'));
    consoleLog(`${chalk.yellow('     Docs:          ')}${chalk.white('docs.serverless.com')}`);
    consoleLog(`${chalk.yellow('     Bugs:          ')}${chalk
      .white('github.com/serverless/serverless/issues')}`);
    consoleLog(`${chalk.yellow('     Forums:        ')}${chalk.white('forum.serverless.com')}`);
    consoleLog(`${chalk.yellow('     Chat:          ')}${chalk
            .white('gitter.im/serverless/serverless')}`);

    consoleLog(' ');
    consoleLog(chalk.yellow('  Your Environment Information -----------------------------'));
    consoleLog(chalk.yellow(`     OS:                     ${platform}`));
    consoleLog(chalk.yellow(`     Node Version:           ${nodeVersion}`));
    consoleLog(chalk.yellow(`     Serverless Version:     ${slsVersion}`));
    consoleLog(' ');

    // Exit early for users who have opted out of tracking
    if (!errorReporter.installed) {
      // process.exit(1) for CI systems to correctly fail
      process.exit(1);
    }
    // report error to sentry.
    errorReporter.captureException(e, (sendErr, eventId) => { // eslint-disable-line
      // process.exit(1) for CI systems to correctly fail
      process.exit(1);
    });
  } catch (errorHandlingError) {
    throw new Error(e);
  }
};

module.exports.logWarning = (message) => {
  writeMessage('Serverless Warning', message);
};
'use strict';

const expect = require('chai').expect;
let PluginManager = require('../../lib/classes/PluginManager');
const Serverless = require('../../lib/Serverless');
const CLI = require('../../lib/classes/CLI');
const Create = require('../../lib/plugins/create/create');

const _ = require('lodash');
const path = require('path');
const fs = require('fs');
const fse = require('fs-extra');
const execSync = require('child_process').execSync;
const mockRequire = require('mock-require');
const testUtils = require('../../tests/utils');
const os = require('os');
const sinon = require('sinon');
const proxyquire = require('proxyquire');
const BbPromise = require('bluebird');
const getCacheFilePath = require('../utils/getCacheFilePath');

describe('PluginManager', () => {
    constructor() {
      this.commands = {
        myep: {
          type: 'entrypoint',
          lifecycleEvents: [
            'initialize',
            'finalize',
          ],
          commands: {
            // EP, not public command because its parent is decalred as EP
            mysubep: {
              lifecycleEvents: [

...[1011 characters omitted]...
      this.hooks = {
        'myep:initialize': this.initialize.bind(this),
        'myep:finalize': this.finalize.bind(this),
        'myep:mysubep:initialize': this.subEPInitialize.bind(this),
        'myep:mysubep:finalize': this.subEPFinalize.bind(this),
        'mycmd:mysubcmd:initialize': this.subInitialize.bind(this),
        'mycmd:mysubcmd:finalize': this.subFinalize.bind(this),
        'mycmd:run': this.run.bind(this),
        // Event1 spawns mysubcmd, then myep
        // Event2 spawns mycmd, then mysubep
        'myep:spawnep:event1': () => pluginManager.spawn(['mycmd', 'mysubcmd'])
          .then(() => pluginManager.spawn(['myep'])),
        'myep:spawnep:event2': () => pluginManager.spawn(['mycmd'])
          .then(() => pluginManager.spawn(['myep', 'mysubep'])),
        'mycmd:spawncmd:event1': () => pluginManager.spawn(['mycmd', 'mysubcmd'])
          .then(() => pluginManager.spawn(['myep'])),
        'mycmd:spawncmd:event2': () => pluginManager.spawn(['mycmd'])
          .then(() => pluginManager.spawn(['myep', 'mysubep'])),
      };

      this.callResult = '';
    }

    initialize() {
      this.callResult += '>initialize';
    }

    finalize() {
      this.callResult += '>finalize';
    }

    subEPInitialize() {
      this.callResult += '>subEPInitialize';
    }

    subEPFinalize() {
      this.callResult += '>subEPFinalize';
    }

    subInitialize() {
      this.callResult += '>subInitialize';
    }

    subFinalize() {
      this.callResult += '>subFinalize';
    }

    run() {
      this.callResult += '>run';
    }
  }

  class DeprecatedLifecycleEventsPluginMock {
    constructor() {
      this.hooks = {
        'deprecated:deprecated': this.deprecated, // NOTE: we assume that this is deprecated
        'untouched:untouched': this.untouched,
      };
    }

    deprecated() { return; }

    untouched() { return; }
  }

  beforeEach(function () { // eslint-disable-line prefer-arrow-callback
    serverless = new Serverless();
    serverless.cli = new CLI();
    pluginManager = new PluginManager(serverless);
    pluginManager.serverless.config.servicePath = 'foo';
  });
        });
      });
    });

    describe('when using provider specific plugins', () => {
      beforeEach(function () { // eslint-disable-line prefer-arrow-callback
        pluginManager.serverless.service.provider.name = 'provider1';

        pluginManager.addPlugin(Provider1PluginMock);
        pluginManager.addPlugin(Provider2PluginMock);

        // this plugin should be run each and every time as it doesn't specify any provider
        pluginManager.addPlugin(SynchronousPluginMock);
      });

      it('should load only the providers plugins (if the provider is specified)', () => {
        const commandsArray = ['deploy'];
        return pluginManager.run(commandsArray).then(() => {
          expect(pluginManager.plugins.length).to.equal(2);
          expect(pluginManager.plugins[0].deployedFunctions).to.equal(1);
          expect(pluginManager.plugins[0].provider).to.equal('provider1');
          expect(pluginManager.plugins[1].deployedFunctions).to.equal(1);
          expect(pluginManager.plugins[1].provider).to.equal(undefined);
        });
      });
    });

    it('should run commands with internal lifecycles', () => {
      pluginManager.addPlugin(EntrypointPluginMock);

      const commandsArray = ['mycmd', 'spawncmd'];

      return pluginManager.run(commandsArray)
        .then(() => {
          expect(pluginManager.plugins[0].callResult)
          .to.equal(
            '>subInitialize>subFinalize>initialize>finalize>run>subEPInitialize>subEPFinalize'
          );
        });
    });
  });

  describe('#getCommands()', () => {
    it('should hide entrypoints on any level and only return commands', () => {
      pluginManager.addPlugin(EntrypointPluginMock);

      const commands = pluginManager.getCommands();
      expect(commands).to.have.a.property('mycmd');
      expect(commands).to.have.a.deep.property('mycmd.commands.mysubcmd');
      expect(commands).to.have.a.deep.property('mycmd.commands.spawncmd');
      // Check for omitted entrypoints
      expect(commands).to.not.have.a.property('myep');
      expect(commands).to.not.have.a.deep.property('myep.commands.mysubep');
      expect(commands).to.not.have.a.deep.property('mycmd.commands.spawnep');
    });
  });

  describe('#spawn()', () => {
    it('should throw an error when the given command is not available', () => {
      pluginManager.addPlugin(EntrypointPluginMock);

      const commandsArray = ['foo'];

      expect(() => { pluginManager.spawn(commandsArray); }).to.throw(Error);
    });

    it('should show warning in debug mode and when the given command has no hooks', () => {
      const consoleLogStub = sinon.stub(pluginManager.serverless.cli, 'log').returns();
      process.env.SLS_DEBUG = '*';
      class HooklessPlugin {
        constructor() {
          this.commands = {
            foo: {},
          };
        }
      }

      pluginManager.addPlugin(HooklessPlugin);

      const commandsArray = ['foo'];

      return pluginManager.run(commandsArray).then(() => {
        expect(consoleLogStub.called).is.equal(true);
        pluginManager.serverless.cli.log.restore();
        process.env.SLS_DEBUG = undefined;
      });
    });

    describe('when invoking a command', () => {
      it('should succeed', () => {
        pluginManager.addPlugin(EntrypointPluginMock);

        const commandsArray = ['mycmd'];

        return pluginManager.spawn(commandsArray)
          .then(() => {
            expect(pluginManager.plugins[0].callResult).to.equal('>run');
          });
      });

      it('should spawn nested commands', () => {
        pluginManager.addPlugin(EntrypointPluginMock);

        const commandsArray = ['mycmd', 'mysubcmd'];

        return pluginManager.spawn(commandsArray)
          .then(() => {
            expect(pluginManager.plugins[0].callResult).to.equal('>subInitialize>subFinalize');
          });
      });
    });

    describe('when invoking an entrypoint', () => {
      it('should succeed', () => {
        pluginManager.addPlugin(EntrypointPluginMock);

        const commandsArray = ['myep'];

        return pluginManager.spawn(commandsArray)
          .then(() => {
            expect(pluginManager.plugins[0].callResult).to.equal('>initialize>finalize');
          });
      });

      it('should spawn nested entrypoints', () => {
        pluginManager.addPlugin(EntrypointPluginMock);

        const commandsArray = ['myep', 'mysubep'];

        return pluginManager.spawn(commandsArray)
          .then(() => {
            expect(pluginManager.plugins[0].callResult).to.equal('>subEPInitialize>subEPFinalize');
          });
      });

      describe('with string formatted syntax', () => {
        it('should succeed', () => {
          pluginManager.addPlugin(EntrypointPluginMock);

          return pluginManager.spawn('myep')
            .then(() => {
              expect(pluginManager.plugins[0].callResult).to.equal('>initialize>finalize');
            });
        });

        it('should spawn nested entrypoints', () => {
          pluginManager.addPlugin(EntrypointPluginMock);

          return pluginManager.spawn('myep:mysubep')
            .then(() => {
              expect(pluginManager.plugins[0].callResult)
                .to.equal('>subEPInitialize>subEPFinalize');
            });
        });
      });
    });

    it('should spawn entrypoints with internal lifecycles', () => {
      pluginManager.addPlugin(EntrypointPluginMock);

      const commandsArray = ['myep', 'spawnep'];

      return pluginManager.spawn(commandsArray)
        .then(() => {
          expect(pluginManager.plugins[0].callResult)
          .to.equal(
            '>subInitialize>subFinalize>initialize>finalize>run>subEPInitialize>subEPFinalize'
          );
        });
    });
  });

  describe('Plugin / CLI integration', function () {
    this.timeout(0);

    const cwd = process.cwd();
    let serverlessInstance;
    let serviceDir;
    let serverlessExec;

    beforeEach(function () { // eslint-disable-line prefer-arrow-callback
      serverlessInstance = new Serverless();
      serverlessInstance.init();

      // Cannot rely on shebang in severless.js to invoke script using NodeJS on Windows.
      const execPrefix = os.platform() === 'win32' ? 'node ' : '';
      serverlessExec = execPrefix + path.join(serverlessInstance.config.serverlessPath,
              '..', 'bin', 'serverless');
      const tmpDir = testUtils.getTmpDirPath();
      serviceDir = path.join(tmpDir, 'service');
      fse.mkdirsSync(serviceDir);
      process.chdir(serviceDir);

      execSync(`${serverlessExec} create --template aws-nodejs`);
    });

    it('should expose a working integration between the CLI and the plugin system', () => {
      expect(serverlessInstance.utils
        .fileExistsSync(path.join(serviceDir, 'serverless.yml'))).to.equal(true);
      expect(serverlessInstance.utils
        .fileExistsSync(path.join(serviceDir, 'handler.js'))).to.equal(true);
    });

    it('should load plugins relatively to the working directory', () => {
      const localPluginDir = path.join(serviceDir, 'node_modules', 'local-plugin');
      const parentPluginDir = path.join(serviceDir, '..', 'node_modules', 'parent-plugin');
      testUtils.installPlugin(localPluginDir, SynchronousPluginMock);
      testUtils.installPlugin(parentPluginDir, PromisePluginMock);

      fs.appendFileSync(path.join(serviceDir, 'serverless.yml'),
        'plugins:\n  - local-plugin\n  - parent-plugin');

      const output = execSync(serverlessExec);
      const stringifiedOutput = (new Buffer(output, 'base64').toString());
      expect(stringifiedOutput).to.contain('SynchronousPluginMock');
      expect(stringifiedOutput).to.contain('PromisePluginMock');
    });

    afterEach(function () { // eslint-disable-line prefer-arrow-callback
      process.chdir(cwd);
    });
  });
});

~~~

#### 8. bash

~~~
sed -n 60,215p docs/providers/aws/guide/plugins.md; grep -rn "spawn" docs | head -20; sed -n 65,100p docs/providers/aws/guide/deploying.md; cat lib/plugins/platform/platform.js | sed -n 20,75p; node --version; node bin/test lib/plugins/deploy/deploy.test.js lib/classes/PluginManager.test.js --require=sinon-bluebird 2>&1 | tail -30
~~~

**Result 8**

~~~
exit code 0, 2.1s

plugins:
  - plugin1
  - plugin2
```

In this case `plugin1` is loaded before `plugin2`.

## Writing Plugins

### Concepts

#### Plugin

Code which defines *Commands*, any *Events* within a *Command*, and any *Hooks* assigned to a *Lifecycle Event*.

* Command // CLI configuration, commands, subcommands, options
  * LifecycleEvent(s) // Events that happen sequentially when the command is run
    * Hook(s)  // Code that runs when a Lifecycle Event happens during a Command

#### Command

A CLI *Command* that can be called by a user, e.g. `serverless deploy`.  A Command has no logic, but simply defines the CLI configuration (e.g. command, subcommands, parameters) and the *Lifecycle Events* for the command. Every command defines its own lifecycle events.

```javascript
'use strict';

class MyPlugin {
  constructor() {
    this.commands = {
      deploy: {
        lifecycleEvents: [
          'resources',
          'functions'
        ]
      },
    };
  }
}

module.exports = MyPlugin;
```

#### Lifecycle Events

Events that fire sequentially during a Command.  The above example lists two Events.  However, for each Event, an additional `before` and `after` event is created.  Therefore, six Events exist in the above example:

- `before:deploy:resources`
- `deploy:resources`
- `after:deploy:resources`
- `before:deploy:functions`
- `deploy:functions`
- `after:deploy:functions`

The name of the command in front of lifecycle events when they are used for Hooks.

#### Hooks

A Hook binds code to any lifecycle event from any command.

```javascript
'use strict';

class Deploy {
  constructor() {
    this.commands = {
      deploy: {
        lifecycleEvents: [
          'resources',
          'functions'
        ]
      },
    };

    this.hooks = {
      'before:deploy:resources': this.beforeDeployResources,
      'deploy:resources': this.deployResources,
      'after:deploy:functions': this.afterDeployFunctions
    };
  }

  beforeDeployResources() {
    console.log('Before Deploy Resources');
  }

  deployResources() {
    console.log('Deploy Resources');
  }

  afterDeployFunctions() {
    console.log('After Deploy Functions');
  }
}

module.exports = Deploy;
```

### Nesting Commands

You can also nest commands, e.g. if you want to provide a command `serverless deploy function`. Those nested commands have their own lifecycle events and do not inherit them from their parents.

```javascript
'use strict';

class MyPlugin {
  constructor() {
    this.commands = {
      deploy: {
        lifecycleEvents: [
          'resources',
          'functions'
        ],
        commands: {
          function: {
            lifecycleEvents: [
              'package',
              'deploy'
            ],
          },
        },
      },
    }
  }
}

module.exports = MyPlugin;
```

### Defining Options

Each (sub)command can have multiple Options.

Options are passed in with a double dash (`--`) like this: `serverless function deploy --function functionName`.

Option Shortcuts are passed in with a single dash (`-`) like this: `serverless function deploy -f functionName`.

The `options` object will be passed in as the second parameter to the constructor of your plugin.

In it, you can optionally add a `shortcut` property, as well as a `required` property.  The Framework will return an error if a `required` Option is not included. You can also set a `default` property if your option is not required.

**Note:** At this time, the Serverless Framework does not use parameters.

```javascript
'use strict';

class Deploy {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;

    this.commands = {
      deploy: {
        lifecycleEvents: [
          'functions'
        ],
        options: {
  serverless deploy --stage production --region eu-central-1
  ```

* You can specify your own S3 bucket which should be used to store all the deployment artifacts.
  The `deploymentBucket` config which is nested under `provider` lets you e.g. set the `name` or the `serverSideEncryption` method for this bucket

Check out the [deploy command docs](../cli-reference/deploy.md) for all details and options.

## Deploy Function

This deployment method does not touch your AWS CloudFormation Stack.  Instead, it simply overwrites the zip file of the current function on AWS.  This method is much faster, since it does not rely on CloudFormation.

```bash
serverless deploy function --function myFunction
```

**Note:** You can always enforce a deployment using the `--force` option.

### How It Works

* The Framework packages up the targeted AWS Lambda Function into a zip file.
* The Framework fetches the hash of the already uploaded function .zip file and compares it to the local .zip file hash.
* The Framework terminates if both hashes are the same.
* That zip file is uploaded to your S3 bucket using the same name as the previous function, which the CloudFormation stack is pointing to.

### Tips

* Use this when you are developing and want to test on AWS because it's much faster.
* During development, people will often run this command several times, as opposed to `serverless deploy` which is only run when larger infrastructure provisioning is required.

Check out the [deploy command docs](../cli-reference/deploy.md) for all details and options.

## Deploying a package

This deployment option takes a deployment directory that has already been created with `serverless package` and deploys it to the cloud provider. This allows you to easier integrate CI / CD workflows with the Serverless Framework.


const config = {
  PLATFORM_FRONTEND_BASE_URL: 'https://platform.serverless.com/',
  GRAPHQL_ENDPOINT_URL: 'https://graphql.serverless.com/graphql',
};

function addReadme(attributes, readmePath) {
  if (fs.existsSync(readmePath)) {
    const readmeContent = fsExtra.readFileSync(readmePath).toString('utf8');
    // eslint-disable-next-line no-param-reassign
    attributes.readme = readmeContent;
  }
  return attributes;
}

function fetchEndpoint(provider, stage, region) {
  return provider
    .request(
      'CloudFormation',
      'describeStacks',
      { StackName: provider.naming.getStackName(stage) },
      stage,
      region
    )
    .then(result => {
      let endpoint = null;

      if (result) {
        result.Stacks[0].Outputs
          .filter(x => x.OutputKey.match(provider.naming.getServiceEndpointRegex()))
          .forEach(x => {
            endpoint = x.OutputValue;
          });
      }

      return endpoint;
    });
}

class Platform {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');
    // NOTE for the time being we only track services published to AWS
    if (this.provider) {
      this.hooks = {
        'after:deploy:deploy': this.publishService.bind(this),
        'after:remove:remove': this.removeService.bind(this),
      };
    }
  }

  removeService() {
    // TODO implement platform removal here
    return BbPromise.resolve();
v16.20.2
      ✓ should hide entrypoints on any level and only return commands
    #spawn()
      ✓ should throw an error when the given command is not available
      ✓ should show warning in debug mode and when the given command has no hooks
      ✓ should spawn entrypoints with internal lifecycles
      when invoking a command
        ✓ should succeed
        ✓ should spawn nested commands
      when invoking an entrypoint
        ✓ should succeed
        ✓ should spawn nested entrypoints
        with string formatted syntax
          ✓ should succeed
          ✓ should spawn nested entrypoints
    Plugin / CLI integration
      1) "before each" hook for "should expose a working integration between the CLI and the plugin system"


  73 passing (1s)
  1 failing

  1) PluginManager Plugin / CLI integration "before each" hook for "should expose a working integration between the CLI and the plugin system":
     Error: Command failed: /testbed/bin/serverless create --template aws-nodejs
      at checkExecSyncError (node:child_process:861:11)
      at execSync (node:child_process:932:15)
      at Context.<anonymous> (lib/classes/PluginManager.test.js:1298:7)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
The alias goes in the before:deploy:deploy hook to spawn deploy:function and end the outer lifecycle. I'm writing tests against the real plugin manager to show the full deploy doesn't run, and the one Plugin / CLI integration failure predates my edits.


~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/deploy/deploy.test.js",
 "old": "        .then(() => expect(spawnPackageStub).to.be.calledOnce);\n    });\n  });\n",
 "new": "        .then(() => expect(spawnPackageStub).to.be.calledOnce);\n    });\n\n    it('should spawn the function deployment if the function option is set', () => {\n      const spawnDeployFunctionStub = spawnStub.withArgs('deploy:function').resolves();\n      deploy.options.function = 'lolCatz';\n\n      return expect(deploy.hooks['before:deploy:deploy']()).to.be.fulfilled\n        .then(() => {\n          expect(validateStub).to.be.calledOnce;\n          expect(spawnDeployFunctionStub).to.be.calledOnce;\n          expect(spawnPackageStub).to.be.not.called;\n        });\n    });\n  });\n\n  describe('\"function\" option', () => {\n    let calls;\n\n    const run = (commands, cliOptions) => {\n      const pluginManager = serverless.pluginManager;\n      calls = [];\n\n      class Provider {\n        constructor() {\n          this.hooks = {};\n          [\n            'before:deploy:deploy',\n            'deploy:deploy',\n            'after:deploy:deploy',\n            'deploy:finalize',\n            'package:finalize',\n            'before:deploy:function:initialize',\n            'deploy:function:initialize',\n            'deploy:function:packageFunction',\n            'deploy:function:deploy',\n            'after:deploy:function:deploy',\n          ].forEach(event => {\n            this.hooks[event] = () => {\n              calls.push(event);\n              return Promise.resolve();\n            };\n          });\n        }\n      }\n\n      class Package {\n        constructor() {\n          this.commands = { package: { lifecycleEvents: ['finalize'] } };\n        }\n      }\n\n      pluginManager.setCliOptions(cliOptions);\n      pluginManager.addPlugin(Package);\n      pluginManager.addPlugin(Deploy);\n      pluginManager.addPlugin(Provider);\n      const plugin = pluginManager.plugins[1];\n      sinon.stub(plugin, 'validate').resolves();\n      sinon.stub(plugin, 'track').resolves();\n      return pluginManager.run(commands);\n    };\n\n    const functionEvents = [\n      'before:deploy:function:initialize',\n      'deploy:function:initialize',\n      'deploy:function:packageFunction',\n      'deploy:function:deploy',\n      'after:deploy:function:deploy',\n    ];\n\n    const serviceEvents = [\n      'package:finalize',\n      'before:deploy:deploy',\n      'deploy:deploy',\n      'after:deploy:deploy',\n      'deploy:finalize',\n    ];\n\n    it('should only deploy the function with \"deploy -f lolCatz\"', () =>\n      run(['deploy'], { f: 'lolCatz' }).then(() => {\n        expect(calls).to.deep.equal(functionEvents);\n        expect(serverless.pluginManager.cliOptions.function).to.equal('lolCatz');\n      }));\n\n    it('should only deploy the function with \"deploy --function lolCatz\"', () =>\n      run(['deploy'], { function: 'lolCatz' })\n        .then(() => expect(calls).to.deep.equal(functionEvents)));\n\n    it('should only deploy the function if a package path is given', () =>\n      run(['deploy'], { f: 'lolCatz', p: 'some_path' })\n        .then(() => expect(calls).to.deep.equal(functionEvents)));\n\n    it('should still support \"deploy function -f lolCatz\"', () =>\n      run(['deploy', 'function'], { f: 'lolCatz' })\n        .then(() => expect(calls).to.deep.equal(functionEvents)));\n\n    it('should deploy the whole service without the function option', () =>\n      run(['deploy'], {}).then(() => expect(calls).to.deep.equal(serviceEvents)));\n\n    [true, ''].forEach(value => {\n      it(`should reject and deploy nothing if the function name is ${JSON.stringify(value)}`, () =>\n        expect(run(['deploy'], { f: value })).to.be.rejectedWith('--function option')\n          .then(() => expect(calls).to.deep.equal([])));\n    });\n\n    it('should reject if the function deployment fails', () => {\n      const promise = run(['deploy'], { f: 'lolCatz' });\n      serverless.pluginManager.hooks['deploy:function:deploy'][0].hook =\n        () => Promise.reject(new Error('failed'));\n      return expect(promise).to.be.rejectedWith('failed')\n        .then(() => expect(calls).to.not.include('deploy:deploy'));\n    });\n  });\n"
}
~~~

**Result 9**

~~~
Edited lib/plugins/deploy/deploy.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "lib/classes/PluginManager.test.js",
 "old": "    it('should spawn entrypoints with internal lifecycles', () => {",
 "new": "    describe('with the terminateLifecycleAfterExecution option', () => {\n      let calls;\n\n      const addPluginWithOptions = (spawnOptions) => {\n        calls = [];\n        class TerminatingPlugin {\n          constructor() {\n            this.commands = {\n              outer: { lifecycleEvents: ['one'] },\n              middle: { lifecycleEvents: ['one', 'two'] },\n              inner: { lifecycleEvents: ['one'] },\n            };\n            this.hooks = {\n              'outer:one': () => pluginManager.spawn('middle'),\n              'after:outer:one': () => calls.push('after:outer:one'),\n              'before:middle:one': () => pluginManager.spawn('inner', spawnOptions),\n              'middle:one': () => calls.push('middle:one'),\n              'middle:two': () => calls.push('middle:two'),\n              'inner:one': () => calls.push('inner:one'),\n            };\n          }\n        }\n        pluginManager.addPlugin(TerminatingPlugin);\n      };\n\n      it('should terminate the spawning lifecycle', () => {\n        addPluginWithOptions({ terminateLifecycleAfterExecution: true });\n        return pluginManager.run(['middle'])\n          .then(() => expect(calls).to.deep.equal(['inner:one']));\n      });\n\n      it('should not terminate lifecycles further up', () => {\n        addPluginWithOptions({ terminateLifecycleAfterExecution: true });\n        return pluginManager.run(['outer'])\n          .then(() => expect(calls).to.deep.equal(['inner:one', 'after:outer:one']));\n      });\n\n      it('should continue the spawning lifecycle by default', () => {\n        addPluginWithOptions();\n        return pluginManager.run(['middle'])\n          .then(() => expect(calls).to.deep.equal(['inner:one', 'middle:one', 'middle:two']));\n      });\n    });\n\n    it('should spawn entrypoints with internal lifecycles', () => {"
}
~~~

**Result 10**

~~~
Edited lib/classes/PluginManager.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
node bin/test lib/plugins/deploy/deploy.test.js lib/classes/PluginManager.test.js --require=sinon-bluebird 2>&1 | grep -A200 "passing" | head -150
~~~

**Result 11**

~~~
exit code 0, 1.9s
  76 passing (1s)
  10 failing

  1) Deploy "before:deploy:deploy" hook should spawn the function deployment if the function option is set:
     AssertionError: expected stub to have been called exactly once, but it was called 0 times
      at Deploy.<anonymous> (lib/plugins/deploy/deploy.test.js:84:48)
      at Deploy.tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:693:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  2) Deploy "function" option should only deploy the function with "deploy -f lolCatz":

      AssertionError: expected [ Array(5) ] to deeply equal [ Array(5) ]
      + expected - actual

       [
      -  "package:finalize"
      -  "before:deploy:deploy"
      -  "deploy:deploy"
      -  "after:deploy:deploy"
      -  "deploy:finalize"
      +  "before:deploy:function:initialize"
      +  "deploy:function:initialize"
      +  "deploy:function:packageFunction"
      +  "deploy:function:deploy"
      +  "after:deploy:function:deploy"
       ]

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:293:29)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at lib/plugins/deploy/deploy.test.js:154:31
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:693:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  3) Deploy "function" option should only deploy the function with "deploy --function lolCatz":

      AssertionError: expected [ Array(5) ] to deeply equal [ Array(5) ]
      + expected - actual

       [
      -  "package:finalize"
      -  "before:deploy:deploy"
      -  "deploy:deploy"
      -  "after:deploy:deploy"
      -  "deploy:finalize"
      +  "before:deploy:function:initialize"
      +  "deploy:function:initialize"
      +  "deploy:function:packageFunction"
      +  "deploy:function:deploy"
      +  "after:deploy:function:deploy"
       ]

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:293:29)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at lib/plugins/deploy/deploy.test.js:160:43
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:693:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  4) Deploy "function" option should only deploy the function if a package path is given:

      AssertionError: expected [ Array(4) ] to deeply equal [ Array(5) ]
      + expected - actual

       [
      -  "before:deploy:deploy"
      -  "deploy:deploy"
      -  "after:deploy:deploy"
      -  "deploy:finalize"
      +  "before:deploy:function:initialize"
      +  "deploy:function:initialize"
      +  "deploy:function:packageFunction"
      +  "deploy:function:deploy"
      +  "after:deploy:function:deploy"
       ]

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:293:29)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at lib/plugins/deploy/deploy.test.js:164:43
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:693:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  5) Deploy "function" option should reject and deploy nothing if the function name is true:
     AssertionError: expected promise to be rejected with an error including '--function option' but it was fulfilled with undefined


  6) Deploy "function" option should reject and deploy nothing if the function name is "":
     AssertionError: expected promise to be rejected with an error including '--function option' but it was fulfilled with undefined


  7) Deploy "function" option should reject if the function deployment fails:
     AssertionError: expected promise to be rejected with an error including 'failed' but it was fulfilled with undefined


  8) PluginManager #spawn() with the terminateLifecycleAfterExecution option should terminate the spawning lifecycle:

      AssertionError: expected [ Array(3) ] to deeply equal [ 'inner:one' ]
      + expected - actual

       [
         "inner:one"
      -  "middle:one"
      -  "middle:two"
       ]

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:293:29)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at lib/classes/PluginManager.test.js:1290:45
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)

~~~

**Assistant**

~~~
These fail for the issue's reason: the full service deploys. Now the source and docs.
~~~

#### 12. edit

~~~
{
 "path": "lib/classes/PluginManager.js",
 "old": "class PluginManager {\n  constructor",
 "new": "/**\n * Thrown to stop the currently running lifecycle without reporting an error.\n * It is caught by the invocation which runs that lifecycle.\n * @private\n */\nclass TerminateLifecycle extends Error {\n  constructor(commandsArray) {\n    super(`Lifecycle terminated after execution of \"${commandsArray.join(':')}\"`);\n    this.name = 'TerminateLifecycle';\n  }\n}\n\nclass PluginManager {\n  constructor"
}
~~~

**Result 12**

~~~
Edited lib/classes/PluginManager.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "lib/classes/PluginManager.js",
 "old": "    return BbPromise.reduce(hooks, (__, hook) => hook.hook(), null);\n  }\n\n  /**\n   * Invokes the given command and starts the command's lifecycle.\n   * This method can be called by plugins directly to spawn a separate sub lifecycle.\n   */\n  spawn(commandsArray) {\n    let commands = commandsArray;\n    if (_.isString(commandsArray)) {\n      commands = _.split(commandsArray, ':');\n    }\n    return this.invoke(commands, true);\n  }",
 "new": "    return BbPromise.reduce(hooks, (__, hook) => hook.hook(), null)\n      .catch(TerminateLifecycle, (termination) => {\n        if (process.env.SLS_DEBUG) {\n          this.serverless.cli.log(termination.message);\n        }\n        return null;\n      });\n  }\n\n  /**\n   * Invokes the given command and starts the command's lifecycle.\n   * This method can be called by plugins directly to spawn a separate sub lifecycle.\n   * @param commandsArray {Array<String>|String} Commands, either as array or separated by colons\n   * @param options {Object} Optional spawn options\n   * @param options.terminateLifecycleAfterExecution {Boolean} Do not continue with the\n   * lifecycle spawn() was called from after the spawned lifecycle finished successfully\n   */\n  spawn(commandsArray, options) {\n    let commands = commandsArray;\n    if (_.isString(commandsArray)) {\n      commands = _.split(commandsArray, ':');\n    }\n    const execution = this.invoke(commands, true);\n    if (_.get(options, 'terminateLifecycleAfterExecution', false)) {\n      return execution.then(() => BbPromise.reject(new TerminateLifecycle(commands)));\n    }\n    return execution;\n  }"
}
~~~

**Result 13**

~~~
Edited lib/classes/PluginManager.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "lib/plugins/deploy/deploy.js",
 "old": "          force: {\n            usage: 'Forces a deployment to take place',\n          },\n        },\n        commands: {",
 "new": "          force: {\n            usage: 'Forces a deployment to take place',\n          },\n          function: {\n            usage: 'Function name. Deploys a single function (see \\'deploy function\\')',\n            shortcut: 'f',\n          },\n        },\n        commands: {"
}
~~~

**Result 14**

~~~
Edited lib/plugins/deploy/deploy.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "lib/plugins/deploy/deploy.js",
 "old": "        .then(() => {\n          if (!this.options.package ",
 "new": "        .then(() => {\n          // \"deploy -f name\" is an alias for \"deploy function -f name\". An empty name is passed\n          // on too, so that it's rejected there instead of deploying the whole service.\n          if (this.options.function || this.options.function === '') {\n            return this.serverless.pluginManager.spawn('deploy:function', {\n              terminateLifecycleAfterExecution: true,\n            });\n          }\n          if (!this.options.package "
}
~~~

**Result 15**

~~~
Edited lib/plugins/deploy/deploy.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "docs/providers/aws/cli-reference/deploy.md",
 "old": "and display any Stack Output.\n",
 "new": "and display any Stack Output.\n- `--function` or `-f` Deploys only the given function. This is an alias for `serverless deploy function -f myFunction` (see [deploy function](./deploy-function.md)).\n"
}
~~~

**Result 16**

~~~
Edited docs/providers/aws/cli-reference/deploy.md (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "docs/providers/aws/cli-reference/deploy-function.md",
 "old": "serverless deploy function -f functionName\n```\n",
 "new": "serverless deploy function -f functionName\n```\n\nYou can also use the shorter `serverless deploy -f functionName`, which does the same.\n"
}
~~~

**Result 17**

~~~
Edited docs/providers/aws/cli-reference/deploy-function.md (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "npx eslint lib/plugins/deploy lib/classes/PluginManager.js lib/classes/PluginManager.test.js\nnode bin/test lib/plugins/deploy/deploy.test.js lib/classes/PluginManager.test.js --require=sinon-bluebird 2>&1 | grep -A30 \"passing\"\nnpm run test-bare 2>&1 | grep -A60 \" passing\" | grep -v \"^ *at \"\nd=$(mktemp -d); cd $d; printf 'service: x\\nprovider:\\n  name: aws\\n  runtime: nodejs6.10\\nfunctions:\\n  lolCatz:\\n    handler: h.x\\n' > serverless.yml; echo 'exports.x=1' > h.js\nexport AWS_ACCESS_KEY_ID=a AWS_SECRET_ACCESS_KEY=b\nfor a in \"-f lolCatz\" \"-f nope\" \"-f\" \"--help\"; do echo \"== $a\"; timeout 60 node /testbed/bin/serverless deploy $a 2>&1 | head -25; done; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 21.7s

/testbed/lib/plugins/deploy/deploy.test.js
  83:11  error  Expected an assignment or function call and instead saw an expression  no-unused-expressions
  84:11  error  Expected an assignment or function call and instead saw an expression  no-unused-expressions
  85:11  error  Expected an assignment or function call and instead saw an expression  no-unused-expressions

✖ 3 problems (3 errors, 0 warnings)

(node:421) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:421) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:421) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  85 passing (1s)
  1 failing

  1) PluginManager Plugin / CLI integration "before each" hook for "should expose a working integration between the CLI and the plugin system":
     Error: Command failed: /testbed/bin/serverless create --template aws-nodejs
      at checkExecSyncError (node:child_process:861:11)
      at execSync (node:child_process:932:15)
      at Context.<anonymous> (lib/classes/PluginManager.test.js:1342:7)
      at processImmediate (node:internal/timers:466:21)



  1231 passing (13s)
  1 pending
  36 failing

  1) PluginManager Plugin / CLI integration "before each" hook for "should expose a working integration between the CLI and the plugin system":
     Error: Command failed: /testbed/bin/serverless create --template aws-nodejs

  2) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  3) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  4) AwsInvokeLocal #extendedValidate() it should parse file if relative file path is provided:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  5) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  6) Create #create() should overwrite the name for the service if user passed name:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  7) Create #create() should set servicePath based on cwd:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  8) Create #create() should display ascii greeting:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  9) Create #create() should generate scaffolding for "aws-nodejs" template:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  10) Create #create() should generate scaffolding for "aws-nodejs-typescript" template:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

== -f lolCatz

  Serverless Error ---------------------------------------

  The function "lolCatz" you want to update is not yet deployed. Please run "serverless deploy" to deploy your service. After that you can redeploy your services functions with the "serverless deploy function" command.

  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Forums:        forum.serverless.com
     Chat:          gitter.im/serverless/serverless

  Your Environment Information -----------------------------
     OS:                     linux
     Node Version:           16.20.2
     Serverless Version:     1.21.0

== -f nope

  Serverless Error ---------------------------------------

  Function "nope" doesn't exist in this Service

  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Forums:        forum.serverless.com
     Chat:          gitter.im/serverless/serverless

  Your Environment Information -----------------------------
     OS:                     linux
     Node Version:           16.20.2
     Serverless Version:     1.21.0

== -f

  Serverless Error ---------------------------------------

  This command requires the --function option / -f shortcut. Usage: Name of the function

  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Forums:        forum.serverless.com
     Chat:          gitter.im/serverless/serverless

  Your Environment Information -----------------------------
     OS:                     linux
     Node Version:           16.20.2
     Serverless Version:     1.21.0

== --help
Plugin: Deploy
deploy ........................ Deploy a Serverless service
deploy function ............... Deploy a single function from the service
deploy list ................... List deployed version of your Serverless Service
deploy list functions ......... List all the deployed functions and their versions
    --stage / -s ....................... Stage of the service
    --region / -r ...................... Region of the service
    --package / -p ..................... Path of the deployment package
    --verbose / -v ..................... Show all stack events during deployment
    --force ............................ Forces a deployment to take place
    --function / -f .................... Function name. Deploys a single function (see 'deploy function')

 M Dockerfile
 M docs/providers/aws/cli-reference/deploy-function.md
 M docs/providers/aws/cli-reference/deploy.md
 M lib/classes/PluginManager.js
 M lib/classes/PluginManager.test.js
 M lib/plugins/deploy/deploy.js
 M lib/plugins/deploy/deploy.test.js
 M package-lock.json

~~~

**Assistant**

~~~
The alias works through the real CLI. There are two things left: fix the lint errors in my test, and compare the 36 full-suite failures with a clean copy of the original code.
~~~

#### 19. edit

~~~
{
 "path": "lib/plugins/deploy/deploy.test.js",
 "old": "          expect(validateStub).to.be.calledOnce;\n          expect(spawnDeployFunctionStub).to.be.calledOnce;\n          expect(spawnPackageStub).to.be.not.called;",
 "new": "          expect(validateStub.callCount).to.equal(1);\n          expect(spawnDeployFunctionStub.callCount).to.equal(1);\n          expect(spawnPackageStub.callCount).to.equal(0);"
}
~~~

**Result 19**

~~~
Edited lib/plugins/deploy/deploy.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "npx eslint lib/plugins/deploy lib/classes/PluginManager.js lib/classes/PluginManager.test.js 2>/dev/null && echo LINT OK\nf() { grep -A2000 \" passing\" | grep -E \"passing|failing|^\\S*  [0-9]+\\) \" | sed -E 's/^(\\S*) +[0-9]+\\) /\\1/; s/\\([0-9]+m?s\\)//'; }\nnpm run test-bare 2>&1 | f > /tmp/after.txt\nb=$(mktemp -d); git archive HEAD | tar x -C $b; ln -s /testbed/node_modules $b/node_modules\n(cd $b && npm run test-bare 2>&1 | f > /tmp/before.txt)\nwc -l /tmp/before.txt /tmp/after.txt; diff /tmp/before.txt /tmp/after.txt; git status --short",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 32.2s
LINT OK
  35 /tmp/before.txt
  38 /tmp/after.txt
  73 total
1,2c1,2
<   1222 passing
<   33 failing
---
>   1231 passing
>   36 failing
35a36,38
> Deploy "function" option should only deploy the function with "deploy -f lolCatz":
> Deploy "function" option should only deploy the function with "deploy --function lolCatz":
> Deploy "function" option should only deploy the function if a package path is given:
 M Dockerfile
 M docs/providers/aws/cli-reference/deploy-function.md
 M docs/providers/aws/cli-reference/deploy.md
 M lib/classes/PluginManager.js
 M lib/classes/PluginManager.test.js
 M lib/plugins/deploy/deploy.js
 M lib/plugins/deploy/deploy.test.js
 M package-lock.json

~~~

**Assistant**

~~~
33 of those failures also happen on the original code. The other three are my new tests, which pass alone but fail in the full run, so I need to find out why.
~~~

#### 21. bash

~~~
{
 "command": "npm run test-bare 2>&1 | grep -A25 -E '^\\S* +[0-9]+\\) Deploy \"function\"' | head -60; grep -rn \"SLS_DEBUG\" lib --include=*.test.js | head -20",
 "timeout_s": 300
}
~~~

**Result 21**

~~~
exit code 0, 14.6s
  34) Deploy "function" option should only deploy the function with "deploy -f lolCatz":
     TypeError: Cannot read properties of undefined (reading 'log')
      at lib/classes/PluginManager.js:257:31
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at node_modules/bluebird/js/release/catch_filter.js:17:41
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:689:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  35) Deploy "function" option should only deploy the function with "deploy --function lolCatz":
     TypeError: Cannot read properties of undefined (reading 'log')
      at lib/classes/PluginManager.js:257:31
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at node_modules/bluebird/js/release/catch_filter.js:17:41
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:689:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  36) Deploy "function" option should only deploy the function if a package path is given:
     TypeError: Cannot read properties of undefined (reading 'log')
      at lib/classes/PluginManager.js:257:31
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at node_modules/bluebird/js/release/catch_filter.js:17:41
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:689:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)



lib/classes/Error.test.js:71:      delete process.env.SLS_DEBUG;
lib/classes/Error.test.js:99:    it('should notify about SLS_DEBUG and ask report for unexpected errors', () => {
lib/classes/Error.test.js:106:      expect(message).to.have.string('SLS_DEBUG=*');
lib/classes/Error.test.js:109:    it('should print stack trace with SLS_DEBUG', () => {
lib/classes/Error.test.js:110:      process.env.SLS_DEBUG = 1;
lib/classes/Error.test.js:121:    it('should not print stack trace without SLS_DEBUG', () => {
lib/classes/PluginManager.test.js:560:    it('should throw an error when trying to load a broken plugin (without SLS_DEBUG)', () => {
lib/classes/PluginManager.test.js:567:    it('should forward any errors when trying to load a broken plugin (with SLS_DEBUG)', () => {
lib/classes/PluginManager.test.js:571:        _.set(process.env, 'SLS_DEBUG', '*');
lib/classes/PluginManager.test.js:576:        _.unset(process.env, 'SLS_DEBUG');
lib/classes/PluginManager.test.js:746:      delete process.env.SLS_DEBUG;
lib/classes/PluginManager.test.js:750:      delete process.env.SLS_DEBUG;
lib/classes/PluginManager.test.js:762:    it('should log a debug message about deprecated when using SLS_DEBUG', () => {
lib/classes/PluginManager.test.js:763:      process.env.SLS_DEBUG = true;
lib/classes/PluginManager.test.js:994:      process.env.SLS_DEBUG = '*';
lib/classes/PluginManager.test.js:1010:        process.env.SLS_DEBUG = undefined;
lib/classes/PluginManager.test.js:1173:      process.env.SLS_DEBUG = '*';
lib/classes/PluginManager.test.js:1189:        process.env.SLS_DEBUG = undefined;

~~~

**Solver note**

~~~
The failing test comes from its setup, not the alias: an earlier test leaves SLS_DEBUG as "undefined", and my fixture lacks serverless.cli, so I'm adding it as PluginManager.test.js does.


~~~

#### 22. edit

~~~
{
 "path": "lib/plugins/deploy/deploy.test.js",
 "old": "      pluginManager.setCliOptions(cliOptions);",
 "new": "      serverless.cli = { log: sinon.spy() };\n      pluginManager.setCliOptions(cliOptions);"
}
~~~

**Result 22**

~~~
Edited lib/plugins/deploy/deploy.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
{
 "command": "npx eslint lib/plugins/deploy lib/classes/PluginManager.js lib/classes/PluginManager.test.js 2>/dev/null && echo LINT OK\nf() { grep -A2000 \" passing\" | grep -E \"passing|failing|^\\S*  [0-9]+\\) \" | sed -E 's/^(\\S*) +[0-9]+\\) /\\1/; s/\\([0-9]+m?s\\)//'; }\nnpm run test-bare 2>&1 | f > /tmp/after.txt; diff /tmp/before.txt /tmp/after.txt; git diff lib/plugins/deploy/deploy.js lib/classes/PluginManager.js docs",
 "timeout_s": 300
}
~~~

**Result 23**

~~~
exit code 0, 16.8s
LINT OK
1c1
<   1222 passing
---
>   1234 passing
diff --git a/docs/providers/aws/cli-reference/deploy-function.md b/docs/providers/aws/cli-reference/deploy-function.md
index 3397c763..1161b2dd 100644
--- a/docs/providers/aws/cli-reference/deploy-function.md
+++ b/docs/providers/aws/cli-reference/deploy-function.md
@@ -18,6 +18,8 @@ The `sls deploy function` command deploys an individual function without AWS Clo
 serverless deploy function -f functionName
 ```

+You can also use the shorter `serverless deploy -f functionName`, which does the same.
+
 **Note:** Because this command is only deploying the function code, function
 properties such as environment variables and events will **not** be deployed.
 Those properties are deployed via CloudFormation, which does not execute with
diff --git a/docs/providers/aws/cli-reference/deploy.md b/docs/providers/aws/cli-reference/deploy.md
index bf05e94d..95926844 100644
--- a/docs/providers/aws/cli-reference/deploy.md
+++ b/docs/providers/aws/cli-reference/deploy.md
@@ -23,6 +23,7 @@ serverless deploy
 - `--region` or `-r` The region in that stage that you want to deploy to.
 - `--package` or `-p` path to a pre-packaged directory and skip packaging step.
 - `--verbose` or `-v` Shows all stack events during deployment, and display any Stack Output.
+- `--function` or `-f` Deploys only the given function. This is an alias for `serverless deploy function -f myFunction` (see [deploy function](./deploy-function.md)).

 ## Artifacts

diff --git a/lib/classes/PluginManager.js b/lib/classes/PluginManager.js
index 7001cc9c..b279d453 100644
--- a/lib/classes/PluginManager.js
+++ b/lib/classes/PluginManager.js
@@ -9,6 +9,18 @@ const getCacheFilePath = require('../utils/getCacheFilePath');
 const getServerlessConfigFile = require('../utils/getServerlessConfigFile');
 const crypto = require('crypto');

+/**
+ * Thrown to stop the currently running lifecycle without reporting an error.
+ * It is caught by the invocation which runs that lifecycle.
+ * @private
+ */
+class TerminateLifecycle extends Error {
+  constructor(commandsArray) {
+    super(`Lifecycle terminated after execution of "${commandsArray.join(':')}"`);
+    this.name = 'TerminateLifecycle';
+  }
+}
+
 class PluginManager {
   constructor(serverless) {
     this.serverless = serverless;
@@ -239,19 +251,33 @@ class PluginManager {
       this.serverless.cli.log(warningMessage);
     }

-    return BbPromise.reduce(hooks, (__, hook) => hook.hook(), null);
+    return BbPromise.reduce(hooks, (__, hook) => hook.hook(), null)
+      .catch(TerminateLifecycle, (termination) => {
+        if (process.env.SLS_DEBUG) {
+          this.serverless.cli.log(termination.message);
+        }
+        return null;
+      });
   }

   /**
    * Invokes the given command and starts the command's lifecycle.
    * This method can be called by plugins directly to spawn a separate sub lifecycle.
+   * @param commandsArray {Array<String>|String} Commands, either as array or separated by colons
+   * @param options {Object} Optional spawn options
+   * @param options.terminateLifecycleAfterExecution {Boolean} Do not continue with the
+   * lifecycle spawn() was called from after the spawned lifecycle finished successfully
    */
-  spawn(commandsArray) {
+  spawn(commandsArray, options) {
     let commands = commandsArray;
     if (_.isString(commandsArray)) {
       commands = _.split(commandsArray, ':');
     }
-    return this.invoke(commands, true);
+    const execution = this.invoke(commands, true);
+    if (_.get(options, 'terminateLifecycleAfterExecution', false)) {
+      return execution.then(() => BbPromise.reject(new TerminateLifecycle(commands)));
+    }
+    return execution;
   }

   /**
diff --git a/lib/plugins/deploy/deploy.js b/lib/plugins/deploy/deploy.js
index 5290b324..883756d3 100644
--- a/lib/plugins/deploy/deploy.js
+++ b/lib/plugins/deploy/deploy.js
@@ -47,6 +47,10 @@ class Deploy {
           force: {
             usage: 'Forces a deployment to take place',
           },
+          function: {
+            usage: 'Function name. Deploys a single function (see \'deploy function\')',
+            shortcut: 'f',
+          },
         },
         commands: {
           function: {
@@ -97,6 +101,13 @@ class Deploy {
       'before:deploy:deploy': () => BbPromise.bind(this)
         .then(this.validate)
         .then(() => {
+          // "deploy -f name" is an alias for "deploy function -f name". An empty name is passed
+          // on too, so that it's rejected there instead of deploying the whole service.
+          if (this.options.function || this.options.function === '') {
+            return this.serverless.pluginManager.spawn('deploy:function', {
+              terminateLifecycleAfterExecution: true,
+            });
+          }
           if (!this.options.package && !this.serverless.service.package.path) {
             return this.serverless.pluginManager.spawn('package');
           }

~~~

**Assistant**

~~~
`sls deploy -f lolCatz` (or `--function lolCatz`) now deploys only the `lolCatz` function, the same as `sls deploy function -f lolCatz`. The full stack update never starts.

**How it works**
- **Deploy command** (`lib/plugins/deploy/deploy.js`): `deploy` now accepts `--function` / `-f`, and `--help` lists it. When it's set, `deploy` runs the existing `deploy function` command and then stops.
- **Plugin manager** (`lib/classes/PluginManager.js`): `spawn()` takes a new optional setting, `terminateLifecycleAfterExecution`, which ends the command that called it without an error. Existing `spawn()` calls behave as before.
- **Docs**: the AWS `deploy` and `deploy function` pages mention the short form.

**Good to know**
- `sls deploy -f` with no name, or with an empty one such as an unset `"$FN"`, gives the usual "requires the --function option" error. It does not fall back to deploying everything.
- Plugin hooks on `deploy:deploy` don't run with the short form, just as they don't with `deploy function`; the `deploy:function` hooks do.

**Testing**
- I added 12 tests, covering both option forms, missing names, failed function deploys and the unchanged plain `deploy`. They all pass, and lint is clean on the files I changed.
- The full suite still has 33 failures; the same 33 fail on the original code in this container.
- I also ran the real CLI. With no network it couldn't reach AWS, so `-f lolCatz` got as far as the function deploy's check for an existing function on AWS. An actual upload hasn't been tested.
~~~

Session completed.
