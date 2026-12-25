# serverless__serverless-1910

Local evaluation result: resolved.

Submitted patch SHA-256: `9ec51e0eb1a623a2c3812e8eed3e1392d0c0a20f658102654988c09776ee4334`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; ls lib/plugins/create lib/plugins/create/tests lib/plugins/create/templates; cat lib/plugins/create/create.js; grep -rn "create" docs README.md -il | head -40
~~~

**Result 1**

~~~
exit code 0, 0.3s
67644f72 Merge pull request #2033 from rowanu/throw-error-on-events-object
7e7dcc49 Merge pull request #2138 from danielkoo/serverless-#2016-wip
f8179339 Merge pull request #2162 from serverless/add-docs-for-custom-validations-in-plugin-options
d28e1cc7 Merge pull request #2157 from andymac4182/issue_2146
2cebdff5 Update test to just test description
 M npm-shrinkwrap.json
{
  "name": "serverless",
  "version": "1.0.0-rc.1",
  "engines": {
    "node": ">=4.0"
  },
  "preferGlobal": true,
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
    "ibm open whisk",
    "iot",
    "internet of things",
    "serverless.com"
  ],
  "main": "lib/Serverless.js",
  "bin": {
    "serverless": "./bin/serverless",
    "slss": "./bin/serverless",
    "sls": "./bin/serverless",
    "serverless-run-python-handler": "./bin/serverless-run-python-handler"
  },
  "scripts": {
    "test": "istanbul cover _mocha tests/all -- -R spec --recursive",
    "lint": "eslint .",
    "integration-test": "mocha tests/integration_test"
  },
  "devDependencies": {
    "all-contributors-cli": "^3.0.6",
    "chai": "^3.5.0",
    "coveralls": "^2.11.12",
    "eslint": "^3.3.1",
    "eslint-config-airbnb": "^10.0.1",
    "eslint-config-airbnb-base": "^5.0.2",
    "eslint-plugin-import": "^1.13.0",
    "eslint-plugin-jsx-a11y": "^2.1.0",
    "eslint-plugin-react": "^6.1.1",
    "istanbul": "^0.4.4",
    "jszip": "^3.1.2",
    "mocha": "^3.0.2",
    "mocha-lcov-reporter": "^1.2.0",
    "mock-require": "^1.3.0",
lib/plugins/create:
create.js
templates
tests

lib/plugins/create/templates:
README.md
aws-java-gradle
aws-java-maven
aws-nodejs
aws-python

lib/plugins/create/tests:
create.js
'use strict';

const BbPromise = require('bluebird');
const path = require('path');
const fse = require('fs-extra');

// class wide constants
const validTemplates = [
  'aws-nodejs',
  'aws-python',
  'aws-java-maven',
  'aws-java-gradle',
];

const humanReadableTemplateList = `${validTemplates.slice(0, -1)
  .map((template) => `"${template}"`).join(', ')} and "${validTemplates.slice(-1)}"`;

class Create {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;

    this.commands = {
      create: {
        usage: 'Create new Serverless Service.',
        lifecycleEvents: [
          'create',
        ],
        options: {
          template: {
            usage: `Template for the service. Available templates: ${humanReadableTemplateList}`,
            required: true,
            shortcut: 't',
          },
          path: {
            usage: 'The path where the service should be created (e.g. --path my-service)',
            shortcut: 'p',
          },
        },
      },
    };

    this.hooks = {
      'create:create': () => BbPromise.bind(this)
        .then(this.create),
    };
  }

  create() {
    this.serverless.cli.log('Creating new Serverless service...');

    if (validTemplates.indexOf(this.options.template) === -1) {
      const errorMessage = [
        `Template "${this.options.template}" is not supported.`,
        ` Supported templates are: ${humanReadableTemplateList}.`,
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }

    // store the path option for the service if given
    const servicePath = this.options.path && this.options.path.length ? this.options.path : null;

    // create (if not yet present) and chdir into the directory for the service
    if (servicePath) {
      const newPath = path.join(process.cwd(), servicePath);

      this.serverless.cli.log(`Creating the service in "${newPath}"`);

      fse.mkdirsSync(newPath);
      process.chdir(newPath);
    }

    this.serverless.config.update({ servicePath: process.cwd() });

    // copy template files recursively to cwd
    // while keeping template file tree
    this.serverless.utils.copyDirContentsSync(path.join(this.serverless.config.serverlessPath,
      'plugins', 'create', 'templates', this.options.template), this.serverless.config.servicePath);

    // rename the service if the user has provided a path via options
    if (servicePath) {
      const serviceName = servicePath.split(path.sep).pop();
      const serverlessYmlFilePath = path
        .join(this.serverless.config.servicePath, 'serverless.yml');

      let serverlessYmlFileContent = fse
        .readFileSync(serverlessYmlFilePath).toString();

      serverlessYmlFileContent = serverlessYmlFileContent
        .replace(/service: .+/, `service: ${serviceName}`);

      fse.writeFileSync(serverlessYmlFilePath, serverlessYmlFileContent);
    }

    this.serverless.cli.asciiGreeting();
    this.serverless.cli
      .log(`Successfully created service with template: "${this.options.template}"`);

    if (!servicePath) {
      this.serverless.cli
        .log('NOTE: Please update the "service" property in serverless.yml with your service name');
    }

    return BbPromise.resolve();
  }

}

module.exports = Create;
docs/03-cli-reference/README.md
docs/03-cli-reference/01-create.md
docs/03-cli-reference/02-deploy.md
docs/01-guide/README.md
docs/01-guide/06-custom-provider-resources.md
docs/01-guide/02-creating-services.md
docs/01-guide/10-packaging.md
docs/01-guide/01-installing-serverless.md
docs/01-guide/04-invoking-functions.md
docs/01-guide/03-deploying-services.md
docs/04-extending-serverless/02-creating-provider-plugins.md
docs/04-extending-serverless/01-creating-plugins.md
docs/02-providers/aws/examples/web-api/node/README.md
docs/02-providers/aws/examples/hello-world/node/README.md
docs/02-providers/aws/examples/hello-world/python/README.md
docs/02-providers/aws/examples/using-external-libraries/node/README.md
docs/02-providers/aws/events/06-dynamodb-streams.md
docs/02-providers/aws/events/04-sns.md
docs/02-providers/aws/events/02-s3.md
docs/02-providers/aws/events/05-kinesis-streams.md
docs/02-providers/aws/events/01-apigateway.md
docs/02-providers/aws/events/03-schedule.md
docs/02-providers/aws/04-resource-names-reference.md
docs/02-providers/aws/01-setup.md
README.md

~~~

#### 2. bash

~~~
cd /testbed; cat lib/plugins/create/tests/create.js; cat lib/plugins/create/README.md; find docs -path '*create*' | xargs tail -n +1; head -30 lib/plugins/create/templates/*/serverless.yml; grep -rn "service:\|\"name\"\|artifactId\|rootProject" lib/plugins/create/templates
~~~

**Result 2**

~~~
exit code 0, 0.2s
'use strict';

const expect = require('chai').expect;
const path = require('path');
const fse = require('fs-extra');
const BbPromise = require('bluebird');
const Create = require('../create');
const Serverless = require('../../../Serverless');
const sinon = require('sinon');
const testUtils = require('../../../../tests/utils');

describe('Create', () => {
  let create;

  before(() => {
    const serverless = new Serverless();
    const options = {};
    create = new Create(serverless, options);
    create.serverless.cli = new serverless.classes.CLI();
  });

  describe('#constructor()', () => {
    it('should have commands', () => expect(create.commands).to.be.not.empty);

    it('should have hooks', () => expect(create.hooks).to.be.not.empty);

    it('should run promise chain in order for "create:create" hook', () => {
      const createStub = sinon
        .stub(create, 'create').returns(BbPromise.resolve());

      return create.hooks['create:create']().then(() => {
        expect(createStub.calledOnce).to.be.equal(true);

        create.create.restore();
      });
    });
  });

  describe('#create()', () => {
    let tmpDir;

    beforeEach(() => {
      tmpDir = testUtils.getTmpDirPath();
    });

    it('should throw error if user passed unsupported template', () => {
      create.options.template = 'invalid-template';
      expect(() => create.create()).to.throw(Error);
    });

    it('should set servicePath based on cwd', () => {
      const cwd = process.cwd();
      fse.mkdirsSync(tmpDir);
      process.chdir(tmpDir);
      create.options.template = 'aws-nodejs';
      return create.create().then(() => {
        expect(create.serverless.config.servicePath).to.be.equal(process.cwd());
        process.chdir(cwd);
      });
    });

    it('should display ascii greeting', () => {
      const greetingStub = sinon.stub(create.serverless.cli, 'asciiGreeting');
      create.create();
      expect(greetingStub.callCount).to.be.equal(1);
    });

    it('should generate scaffolding for "aws-nodejs" template', () => {
      const cwd = process.cwd();
      fse.mkdirsSync(tmpDir);
      process.chdir(tmpDir);
      create.options.template = 'aws-nodejs';

      return create.create().then(() => {
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'serverless.yml')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'handler.js')))
          .to.be.equal(true);

        process.chdir(cwd);
      });
    });

    it('should generate scaffolding for "aws-python" template', () => {
      const cwd = process.cwd();
      fse.mkdirsSync(tmpDir);
      process.chdir(tmpDir);
      create.options.template = 'aws-python';

      return create.create().then(() => {
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'serverless.yml')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'handler.py')))
          .to.be.equal(true);

        process.chdir(cwd);
      });
    });

    it('should generate scaffolding for "aws-java-maven" template', () => {
      const cwd = process.cwd();
      fse.mkdirsSync(tmpDir);
      process.chdir(tmpDir);
      create.options.template = 'aws-java-maven';

      return create.create().then(() => {
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'serverless.yml')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'event.json')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'pom.xml')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'src', 'main', 'java',
            'hello', 'Handler.java'
          )))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'src', 'main', 'java',
            'hello', 'Request.java'
          )))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'src', 'main', 'java',
            'hello', 'Response.java'
          )))
          .to.be.equal(true);

        process.chdir(cwd);
      });
    });

    it('should generate scaffolding for "aws-java-gradle" template', () => {
      const cwd = process.cwd();
      fse.mkdirsSync(tmpDir);
      process.chdir(tmpDir);
      create.options.template = 'aws-java-gradle';

      return create.create().then(() => {
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'serverless.yml')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'event.json')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'build.gradle')))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'src', 'main', 'java',
            'hello', 'Handler.java'
          )))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'src', 'main', 'java',
            'hello', 'Request.java'
          )))
          .to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(path.join(tmpDir, 'src', 'main', 'java',
            'hello', 'Response.java'
          )))
          .to.be.equal(true);

        process.chdir(cwd);
      });
    });

    // this test should live here because of process.cwd() which might cause trouble when using
    // nested dirs like its done here
    it('should create a renamed service in the directory if using the "path" option', () => {
      const cwd = process.cwd();
      fse.mkdirsSync(tmpDir);
      process.chdir(tmpDir);

      create.options.path = 'my-new-service';

      // using the nodejs template (this test is completely be independent from the template)
      create.options.template = 'aws-nodejs';

      return create.create().then(() => {
        const serviceDir = path.join(tmpDir, create.options.path);

        // check if files are created in the correct directory
        expect(create.serverless.utils.fileExistsSync(
          path.join(serviceDir, 'serverless.yml'))).to.be.equal(true);
        expect(create.serverless.utils.fileExistsSync(
          path.join(serviceDir, 'handler.js'))).to.be.equal(true);

        // check if the service was renamed
        const serverlessYmlfileContent = fse
          .readFileSync(path.join(serviceDir, 'serverless.yml')).toString();

        expect((/service: my-new-service/).test(serverlessYmlfileContent)).to.equal(true);

        process.chdir(cwd);
      });
    });
  });
});
/usr/bin/cat: lib/plugins/create/README.md: No such file or directory
<!--
title: Serverless Create CLI Command
menuText: Create
description: Create a new service in your current working directory
layout: Doc
-->

# Create

Creates a new service in the current working directory based on the provided template.

```
serverless create --template aws-nodejs
```

## Options
- `--template` or `-t` The name of your new service. **Required**.
- `--path` or `-p` The path where the service should be created.

## Provided lifecycle events
- `create:create`

## Available Templates

To see a list of available templates run `serverless create --help`

Most commonly used templates:

- aws-nodejs
- aws-python
- aws-java-maven
- aws-java-gradle

## Examples

### Creating a new service

```
serverless create --template aws-nodejs
```

This example will generate scaffolding for a service with `AWS` as a provider and `nodejs` as runtime. The scaffolding
will be generated in the current working directory.

Your new service will have a default stage called `dev` and a default region inside that stage called `us-east-1`.
The provider which is used for deployment later on is AWS (Amazon web services).

### Creating a named service in a (new) directory

```
serverless create --template aws-nodejs --path my-new-service
```

This example will generate scaffolding for a service with `AWS` as a provider and `nodejs` as runtime. The scaffolding
will be generated in the `my-new-service` directory. This directory will be created if not present. Otherwise Serverless
will use the already present directory.

Additionally Serverless will rename the service according to the path you provide. In this example the service will be
renamed to `my-new-service`.
==> lib/plugins/create/templates/aws-java-gradle/serverless.yml <==
# Welcome to Serverless!
#
# This file is the main config file for your service.
# It's very minimal at this point and uses default values.
# You can always add more config options for more control.
# We've included some commented out config examples here.
# Just uncomment any of them to get that config option.
#
# For full config options, check the docs:
#    docs.serverless.com
#
# Happy Coding!

service: aws-java-gradle # NOTE: update this with your service name

provider:
  name: aws
  runtime: java8

# you can overwrite defaults here
#  stage: dev
#  region: us-east-1

# you can add statements to the Lambda function's IAM Role here
#  iamRoleStatements:
#    - Effect: "Allow"
#      Action:
#        - "s3:ListBucket"
#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
#    - Effect: "Allow"

==> lib/plugins/create/templates/aws-java-maven/serverless.yml <==
# Welcome to Serverless!
#
# This file is the main config file for your service.
# It's very minimal at this point and uses default values.
# You can always add more config options for more control.
# We've included some commented out config examples here.
# Just uncomment any of them to get that config option.
#
# For full config options, check the docs:
#    docs.serverless.com
#
# Happy Coding!

service: aws-java-maven # NOTE: update this with your service name

provider:
  name: aws
  runtime: java8

# you can overwrite defaults here
#  stage: dev
#  region: us-east-1

# you can add statements to the Lambda function's IAM Role here
#  iamRoleStatements:
#    - Effect: "Allow"
#      Action:
#        - "s3:ListBucket"
#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
#    - Effect: "Allow"

==> lib/plugins/create/templates/aws-nodejs/serverless.yml <==
# Welcome to Serverless!
#
# This file is the main config file for your service.
# It's very minimal at this point and uses default values.
# You can always add more config options for more control.
# We've included some commented out config examples here.
# Just uncomment any of them to get that config option.
#
# For full config options, check the docs:
#    docs.serverless.com
#
# Happy Coding!

service: aws-nodejs # NOTE: update this with your service name

provider:
  name: aws
  runtime: nodejs4.3

# you can overwrite defaults here
#  stage: dev
#  region: us-east-1

# you can add statements to the Lambda function's IAM Role here
#  iamRoleStatements:
#    - Effect: "Allow"
#      Action:
#        - "s3:ListBucket"
#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
#    - Effect: "Allow"

==> lib/plugins/create/templates/aws-python/serverless.yml <==
# Welcome to Serverless!
#
# This file is the main config file for your service.
# It's very minimal at this point and uses default values.
# You can always add more config options for more control.
# We've included some commented out config examples here.
# Just uncomment any of them to get that config option.
#
# For full config options, check the docs:
#    docs.serverless.com
#
# Happy Coding!

service: aws-python # NOTE: update this with your service name

provider:
  name: aws
  runtime: python2.7

# you can overwrite defaults here
#  stage: dev
#  region: us-east-1

# you can add statements to the Lambda function's IAM Role here
#  iamRoleStatements:
#    - Effect: "Allow"
#      Action:
#        - "s3:ListBucket"
#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
#    - Effect: "Allow"
lib/plugins/create/templates/aws-java-maven/serverless.yml:14:service: aws-java-maven # NOTE: update this with your service name
lib/plugins/create/templates/aws-java-maven/pom.xml:5:  <artifactId>hello</artifactId>
lib/plugins/create/templates/aws-java-maven/pom.xml:14:      <artifactId>aws-lambda-java-core</artifactId>
lib/plugins/create/templates/aws-java-maven/pom.xml:33:        <artifactId>maven-shade-plugin</artifactId>
lib/plugins/create/templates/aws-java-gradle/serverless.yml:14:service: aws-java-gradle # NOTE: update this with your service name
lib/plugins/create/templates/aws-nodejs/serverless.yml:14:service: aws-nodejs # NOTE: update this with your service name
lib/plugins/create/templates/aws-python/serverless.yml:14:service: aws-python # NOTE: update this with your service name

~~~

#### 3. bash

~~~
cd /testbed; cat lib/classes/CLI.js; grep -n "shortcut\|required" -B3 -A12 lib/classes/PluginManager.js; grep -rn "shortcut: '" lib --include=*.js | grep -v tests; grep -rn "serverless create\|sls create" --include=*.md --include=*.js . | grep -v node_modules; grep -rn "service.replace\|\.service = \|Service name\|service name" lib/classes/*.js; git log --oneline -8 -- lib/plugins/create/create.js; sed -n 1,80p docs/01-guide/02-creating-services.md
~~~

#### 4. bash

~~~
cd /testbed; npx mocha lib/plugins/create/tests/create.js 2>&1 | tail -40; git log -S"'path'" --oneline -- lib/plugins/create | cat; git log --stat -3 -S"path: {" -- lib/plugins/create/create.js | cat; cat tests/all.js | head -50
~~~

**Result 3**

~~~
exit code 0, 1.4s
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
  }

  setLoadedPlugins(plugins) {
    this.loadedPlugins = plugins;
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
      this.generateMainHelp();
      return true;
    }

    // if "help" was entered in combination with commands (or one command)
    if (commands.length >= 1 && (options.help || options.h)) {
      this.generateCommandsHelp(commands);
      return true;
    }
    return false;
  }

  generateMainHelp() {
    this.consoleLog('');

    this.consoleLog(chalk.yellow.underline('Commands'));
    this.consoleLog(chalk.dim('* Serverless documentation: http://docs.serverless.com'));
    this.consoleLog(chalk.dim('* You can run commands with "serverless" or the shortcut "sls"'));
    this.consoleLog(chalk.dim('* Pass "--help" after any <command> for contextual help'));

    this.consoleLog('');

    const sortedPlugins = _.sortBy(
      this.loadedPlugins,
      (plugin) => plugin.constructor.name
    );

    // TODO: implement recursive command exploration (now only 2 steps are possible)
    const dotsLength = 25;
    sortedPlugins.forEach((plugin) => {
      _.forEach(plugin.commands,
        (firstLevelCommandObject, firstLevelCommand) => {
          // check if command has lifecycleEvents (can be execute)
          if (firstLevelCommandObject.lifecycleEvents) {
            const command = firstLevelCommand;
            const usage = firstLevelCommandObject.usage;
            const dots = _.repeat('.', dotsLength - command.length);
            this.consoleLog(`${chalk
              .yellow(command)} ${chalk
              .dim(dots)} ${usage}`);
          }
          _.forEach(firstLevelCommandObject.commands,
            (secondLevelCommandObject, secondLevelCommand) => {
              // check if command has lifecycleEvents (can be executed)
              if (secondLevelCommandObject.lifecycleEvents) {
                const command = `${firstLevelCommand} ${secondLevelCommand}`;
                const usage = secondLevelCommandObject.usage;
                const dots = _.repeat('.', dotsLength - command.length);
                this.consoleLog(`${chalk
                  .yellow(command)} ${chalk
                  .dim(dots)} ${usage}`);
              }
            });
        });
    });

    this.consoleLog('');

    // print all the installed plugins
    this.consoleLog(chalk.yellow.underline('Plugins'));
    if (sortedPlugins.length) {
      this.consoleLog(sortedPlugins.map((plugin) => plugin.constructor.name).join(', '));
    } else {
      this.consoleLog('No plugins added yet');
    }
  }

  generateCommandsHelp(commands) {
    const dotsLength = 40;

    // TODO: use lodash utility functions to reduce loop usage
    // TODO: support more than 2 levels of nested commands
    if (commands.length === 1) {
      this.loadedPlugins.forEach((plugin) => {
        _.forEach(plugin.commands, (commandObject, command) => {
          if (command === commands[0]) {
            if (commandObject.lifecycleEvents) {
              // print the name of the plugin
              this.consoleLog(chalk.yellow.underline(`Plugin: ${plugin.constructor.name}`));
              // print the command with the corresponding usage
              const commandsDots = _.repeat('.', dotsLength - command.length);
              const commandsUsage = commandObject.usage;
              this.consoleLog(`${chalk
                .yellow(command)} ${chalk
                .dim(commandsDots)} ${commandsUsage}`);
              // print all options
              _.forEach(commandObject.options, (optionsObject, option) => {
                let optionsDots = _.repeat('.', dotsLength - option.length);
                const optionsUsage = optionsObject.usage;

                if (optionsObject.required) {
                  optionsDots = optionsDots.slice(0, optionsDots.length - 17);
                } else {
                  optionsDots = optionsDots.slice(0, optionsDots.length - 7);
                }
                if (optionsObject.shortcut) {
                  optionsDots = optionsDots.slice(0, optionsDots.length - 5);
                }

                const optionInfo = `    --${option}`;
                let shortcutInfo = '';
                let requiredInfo = '';
                if (optionsObject.shortcut) {
                  shortcutInfo = ` / -${optionsObject.shortcut}`;
                }
                if (optionsObject.required) {
                  requiredInfo = ' (required)';
                }

                const thingsToLog = `${optionInfo}${shortcutInfo}${requiredInfo} ${
                  chalk.dim(optionsDots)} ${optionsUsage}`;
                this.consoleLog(chalk.yellow(th
...[2857 characters omitted]...
;
    art = `${art}|   _   .-----.----.--.--.-----.----|  .-----.-----.-----.${os.EOL}`;
    art = `${art}|   |___|  -__|   _|  |  |  -__|   _|  |  -__|__ --|__ --|${os.EOL}`;
    art = `${art}|____   |_____|__|  \\___/|_____|__| |__|_____|_____|_____|${os.EOL}`;
    art = `${art}|   |   |             The Serverless Application Framework${os.EOL}`;
    art = `${art}|       |                           serverless.com, v${version}${os.EOL}`;
    art = `${art} -------\'`;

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
55-    }
56-
57-    _.forEach(options, (value, key) => {
58:      if (value.required && (this.cliOptions[key] === true || !(this.cliOptions[key]))) {
59:        let requiredThings = `the --${key} option`;
60:        if (value.shortcut) {
61:          requiredThings += ` / -${value.shortcut} shortcut`;
62-        }
63:        const errorMessage = `This command requires ${requiredThings}.`;
64-
65-        throw new this.serverless.classes.Error(errorMessage);
66-      }
67-
68-      if (_.isPlainObject(value.customValidation) &&
69-        value.customValidation.regularExpression instanceof RegExp &&
70-        typeof value.customValidation.errorMessage === 'string' &&
71-        !value.customValidation.regularExpression.test(this.cliOptions[key])) {
72-        throw new this.serverless.classes.Error(value.customValidation.errorMessage);
73-      }
74-    });
75-  }
--
109-  convertShortcutsIntoOptions(cliOptions, commands) {
110-    // TODO: implement an option to get deeper than two levels
111-    // check if the command entered is the one in the commands object which holds all commands
112:    // this is necessary so that shortcuts are not treated like global citizens but command
113-    // bound properties
114-    if (this.cliCommands.length === 1) {
115-      _.forEach(commands, (firstCommand, firstCommandKey) => {
116-        if (_.includes(this.cliCommands, firstCommandKey)) {
117-          _.forEach(firstCommand.options, (optionObject, optionKey) => {
118:            if (optionObject.shortcut && _.includes(Object.keys(cliOptions),
119:                optionObject.shortcut)) {
120-              Object.keys(cliOptions).forEach((option) => {
121:                if (option === optionObject.shortcut) {
122-                  this.cliOptions[optionKey] = this.cliOptions[option];
123-                }
124-              });
125-            }
126-          });
127-        }
128-      });
129-    } else if (this.cliCommands.length === 2) {
130-      _.forEach(commands, (firstCommand) => {
131-        _.forEach(firstCommand.commands, (secondCommand, secondCommandKey) => {
132-          if (_.includes(this.cliCommands, secondCommandKey)) {
133-            _.forEach(secondCommand.options, (optionObject, optionKey) => {
134:              if (optionObject.shortcut && _.includes(Object.keys(cliOptions),
135:                  optionObject.shortcut)) {
136-                Object.keys(cliOptions).forEach((option) => {
137:                  if (option === optionObject.shortcut) {
138-                    this.cliOptions[optionKey] = this.cliOptions[option];
139-                  }
140-                });
141-              }
142-            });
143-          }
144-        });
145-      });
146-    }
147-  }
148-
149-  addPlugin(Plugin) {
--
151-
152-    this.loadCommands(pluginInstance);
153-
154:    // shortcuts should be converted into options so that the plugin
155:    // author can use the option (instead of the shortcut)
156-    this.convertShortcutsIntoOptions(this.cliOptions, this.commands);
157-
158-    this.plugins.push(pluginInstance);
159-  }
160-
161-  loadCorePlugins() {
162-    const pluginsDirectoryPath = path.join(__dirname, '../plugins');
163-
164-    const corePlugins = this.serverless.utils
165-      .readFileSync(path.join(pluginsDirectoryPath, 'Plugins.json')).plugins;
166-
167-    corePlugins.forEach((corePlugin) => {
lib/plugins/remove/remove.js:16:            shortcut: 's',
lib/plugins/remove/remove.js:20:            shortcut: 'r',
lib/plugins/remove/remove.js:24:            shortcut: 'v',
lib/plugins/deploy/deploy.js:22:            shortcut: 's',
lib/plugins/deploy/deploy.js:26:            shortcut: 'r',
lib/plugins/deploy/deploy.js:30:            shortcut: 'n',
lib/plugins/deploy/deploy.js:34:            shortcut: 'v',
lib/plugins/deploy/deploy.js:46:                shortcut: 'f',
lib/plugins/deploy/deploy.js:51:                shortcut: 's',
lib/plugins/deploy/deploy.js:55:                shortcut: 'r',
lib/plugins/invoke/invoke.js:17:            shortcut: 'f',
lib/plugins/invoke/invoke.js:21:            shortcut: 's',
lib/plugins/invoke/invoke.js:25:            shortcut: 'r',
lib/plugins/invoke/invoke.js:29:            shortcut: 'p',
lib/plugins/invoke/invoke.js:33:            shortcut: 't',
lib/plugins/invoke/invoke.js:37:            shortcut: 'l',
lib/plugins/tracking/tracking.js:21:            shortcut: 'e',
lib/plugins/tracking/tracking.js:25:            shortcut: 'd',
lib/plugins/logs/logs.js:17:            shortcut: 'f',
lib/plugins/logs/logs.js:21:            shortcut: 's',
lib/plugins/logs/logs.js:25:            shortcut: 'r',
lib/plugins/logs/logs.js:29:            shortcut: 't',
lib/plugins/logs/logs.js:39:            shortcut: 'i',
lib/plugins/info/info.js:16:            shortcut: 's',
lib/plugins/info/info.js:20:            shortcut: 'r',
lib/plugins/create/create.js:33:            shortcut: 't',
lib/plugins/create/create.js:37:            shortcut: 'p',
./README.md:34:|  4.  | `serverless create --template aws-nodejs --path my-service` | Create an AWS Lamdba function in Node.js |
./docs/03-cli-reference/01-create.md:13:serverless create --template aws-nodejs
./docs/03-cli-reference/01-create.md:25:To see a list of available templates run `serverless create --help`
./docs/03-cli-reference/01-create.md:39:serverless create --template aws-nodejs
./docs/03-cli-reference/01-create.md:51:serverless create --template aws-nodejs --path my-new-service
./docs/01-guide/02-creating-services.md:15:serverless create --template aws-nodejs
./lib/plugins/create/templates/README.md:9:3. `serverless create --template aws-nodejs`
./lib/plugins/create/templates/README.md:20:3. `serverless create --template aws-python`
./lib/plugins/create/templates/README.md:34:3. `serverless create --template aws-java-maven`
./lib/plugins/create/templates/README.md:47:3. `serverless create --template aws-java-gradle`
lib/classes/Service.js:14:    this.service = null;
lib/classes/Service.js:81:        that.service = serverlessFile.service;
lib/classes/Variables.js:12:    this.service = this.serverless.service;
cea2c1e2 Add functionality so that the service is renamed according to the path
9eb85b8b Add path option to create plugin
c9d1453d Switch from .yaml to the more convenient .yml
9f9da9c5 Add note to update the service name after creation
4939032b Add aws-java-maven and aws-java-gradle to the template list
806c133f fix issue #1380 - remove ascii greeting from all serverless CLI commands except create
90902c8f Merge pull request #1466 from mthenw/v1.0
7595ae9b Update "available templates information" to be class wide constants
<!--
title: Creating Serverless Services
menuText: Creating Services
description: Creating a Serverless Service
layout: Doc
-->

# Creating a service

You can create a service based on a specific template that specifies which provider and runtime to use.

To create a service with a `nodejs` runtime running on `aws` just pass the `aws-nodejs` template to the create command:

```
serverless create --template aws-nodejs
```

This will create a service and generate `serverless.yml` and `handler.js` files in the current working directory.

You can also check out the [create command docs](../03-cli-reference/01-create.md) for all the details and options.

## Open the service inside your editor

Let's take a closer look at the skeleton Serverless has created for us.

You'll see the following files in your working directory:
- `serverless.yml`
- `handler.js`
- `event.json`

### serverless.yml

Each *Serverless service* configuration is managed in the `serverless.yml` file. The main responsibilities of this file are:

  - Declares a Serverless service
  - Defines one or multiple functions in the service
  - Defines the provider the service will be deployed to (and the runtime if provided)
  - Defines custom plugins to be used
  - Defines events that trigger each function to execute (e.g. HTTP requests)
  - Defines one set of resources (e.g. 1 AWS CloudFormation stack) required by the functions in this service
  - Events listed in the `events` section may automatically create the resources required for the event upon deployment
  - Allow flexible configuration using Serverless Variables.

You can see the name of our service, the provider configuration and the first function inside the `functions` definition which points to the `handler.js` file. Any further service configuration will be done in this file.

### `handler.js`

The `handler.js` file includes a function skeleton which returns a simple message. The function definition in `serverless.yml` will point to this `handler.js` file and the function inside of it.

Check out the code inside of the `handler.js` so you can play around with it once we've deployed the service.

### `event.json`

This file contains event data we'll use later on to invoke our function.

## Conclusion

We've just created our very first service with one simple `create` command. With that in place we're ready to deploy
our service (which now includes one example function) to our provider (in this case Amazon Web Services).

[Next step > Deploying our service](./03-deploying-services.md)

~~~

**Result 4**

~~~
exit code 0, 1.7s
Serverless: Creating new Serverless service...
 _______                             __
|   _   .-----.----.--.--.-----.----|  .-----.-----.-----.
|   |___|  -__|   _|  |  |  -__|   _|  |  -__|__ --|__ --|
|____   |_____|__|  \___/|_____|__| |__|_____|_____|_____|
|   |   |             The Serverless Application Framework
|       |                           serverless.com, v1.0.0-rc.1
 -------'

Serverless: Successfully created service with template: "aws-nodejs"
Serverless: NOTE: Please update the "service" property in serverless.yml with your service name
      ✓ should set servicePath based on cwd
Serverless: Creating new Serverless service...
Serverless: Successfully created service with template: "aws-nodejs"
Serverless: NOTE: Please update the "service" property in serverless.yml with your service name
      ✓ should display ascii greeting
Serverless: Creating new Serverless service...
Serverless: Successfully created service with template: "aws-nodejs"
Serverless: NOTE: Please update the "service" property in serverless.yml with your service name
      ✓ should generate scaffolding for "aws-nodejs" template
Serverless: Creating new Serverless service...
Serverless: Successfully created service with template: "aws-python"
Serverless: NOTE: Please update the "service" property in serverless.yml with your service name
      ✓ should generate scaffolding for "aws-python" template
Serverless: Creating new Serverless service...
Serverless: Successfully created service with template: "aws-java-maven"
Serverless: NOTE: Please update the "service" property in serverless.yml with your service name
      ✓ should generate scaffolding for "aws-java-maven" template
Serverless: Creating new Serverless service...
Serverless: Successfully created service with template: "aws-java-gradle"
Serverless: NOTE: Please update the "service" property in serverless.yml with your service name
      ✓ should generate scaffolding for "aws-java-gradle" template
Serverless: Creating new Serverless service...
Serverless: Creating the service in "/tmp/8859a5c464602c0e/my-new-service"
Serverless: Successfully created service with template: "aws-nodejs"
      ✓ should create a renamed service in the directory if using the "path" option


  11 passing (78ms)

9b101407 added complete test coverage for create plugin
21daae83 added create plugin
commit 9eb85b8bb7b0c8de6e826879005ae985e74405fb
Author: [author removed]
Date:   Tue Aug 23 15:18:48 2016 +0200

    Add path option to create plugin

    So that one can create a service in other directories than the cwd.

 lib/plugins/create/create.js | 16 +++++++++++++++-
 1 file changed, 15 insertions(+), 1 deletion(-)
'use strict';

// Serverless Core Tests
require('./classes/Serverless');
require('./classes/PluginManager');
require('./classes/Utils');
require('./classes/Config');
require('./classes/Service');
require('./classes/Variables');
require('./classes/YamlParser');
require('./classes/CLI');

// Core Plugins Tests
require('../lib/plugins/create/tests/create');
require('../lib/plugins/deploy/tests/deploy');
require('../lib/plugins/info/tests/info');
require('../lib/plugins/invoke/tests/invoke');
require('../lib/plugins/logs/tests/logs');
require('../lib/plugins/remove/tests/remove');
require('../lib/plugins/package/tests/all');
require('../lib/plugins/tracking/tests/tracking');

// AWS Plugins Tests
require('../lib/plugins/aws/tests');
require('../lib/plugins/aws/tests/validate');
require('../lib/plugins/aws/tests/monitorStack');
require('../lib/plugins/aws/info/tests');
require('../lib/plugins/aws/invoke/tests');
require('../lib/plugins/aws/logs/tests');
require('../lib/plugins/aws/remove/tests/all');
require('../lib/plugins/aws/deploy/tests/all');
require('../lib/plugins/aws/deploy/compile/functions/tests');
require('../lib/plugins/aws/deploy/compile/events/s3/tests');
require('../lib/plugins/aws/deploy/compile/events/schedule/tests');
require('../lib/plugins/aws/deploy/compile/events/apiGateway/tests/all');
require('../lib/plugins/aws/deploy/compile/events/sns/tests');
require('../lib/plugins/aws/deployFunction/tests/index');

// Other Tests
require('./utils/tests');

~~~

**Assistant**

~~~
Baseline is green. Next come the tests: the issue's example first, then each template, `--name` with `--path`, empty and missing values, and the existing path behaviour.
~~~

#### 5. edit

~~~
{
 "path": "lib/plugins/create/tests/create.js",
 "old": "        expect((/service: my-new-service/).test(serverlessYmlfileContent)).to.equal(true);\n\n        process.chdir(cwd);\n      });\n    });\n  });\n});",
 "new": "        expect((/service: my-new-service/).test(serverlessYmlfileContent)).to.equal(true);\n\n        process.chdir(cwd);\n      });\n    });\n\n    describe('when using the \"name\" option', () => {\n      let cwd;\n      let logStub;\n\n      const readServiceLine = (dir) => fse\n        .readFileSync(path.join(dir, 'serverless.yml')).toString().match(/^service:.*$/m)[0];\n      const hasRenameNote = () => logStub.args\n        .some((args) => /Please update the \"service\" property/.test(args[0]));\n\n      beforeEach(() => {\n        cwd = process.cwd();\n        fse.mkdirsSync(tmpDir);\n        process.chdir(tmpDir);\n        logStub = sinon.stub(create.serverless.cli, 'log');\n      });\n\n      afterEach(() => {\n        logStub.restore();\n        process.chdir(cwd);\n        create.options = {};\n      });\n\n      it('should offer an optional \"name\" option with a shortcut', () => {\n        const option = create.commands.create.options.name;\n\n        expect(option.usage).to.be.a('string');\n        expect(option.shortcut).to.equal('n');\n        expect(option.required).to.not.equal(true);\n      });\n\n      ['aws-nodejs', 'aws-python', 'aws-java-maven', 'aws-java-gradle'].forEach((template) => {\n        it(`should rename the service in the cwd for the \"${template}\" template`, () => {\n          create.options = { template, name: 'my_service' };\n\n          return create.create().then(() => {\n            expect(create.serverless.config.servicePath).to.equal(process.cwd());\n            expect(readServiceLine(tmpDir)).to.equal('service: my_service');\n            expect(hasRenameNote()).to.equal(false);\n          });\n        });\n      });\n\n      it('should prefer the name over the path when both are given', () => {\n        create.options = { template: 'aws-nodejs', path: 'my-new-service', name: 'my_service' };\n\n        return create.create().then(() => {\n          const serviceDir = path.join(tmpDir, 'my-new-service');\n\n          expect(create.serverless.utils.fileExistsSync(path.join(serviceDir, 'handler.js')))\n            .to.equal(true);\n          expect(readServiceLine(serviceDir)).to.equal('service: my_service');\n          expect(hasRenameNote()).to.equal(false);\n        });\n      });\n\n      it('should write the name literally', () => {\n        create.options = { template: 'aws-nodejs', name: 'my$&service' };\n\n        return create.create().then(() => {\n          expect(readServiceLine(tmpDir)).to.equal('service: my$&service');\n        });\n      });\n\n      // \"true\" is what the CLI passes for a \"--name\" without a value\n      [undefined, '', true].forEach((name) => {\n        it(`should keep the default name and show the note if the name is \"${name}\"`, () => {\n          create.options = { template: 'aws-nodejs', name };\n\n          return create.create().then(() => {\n            expect(readServiceLine(tmpDir)).to.match(/^service: aws-nodejs /);\n            expect(hasRenameNote()).to.equal(true);\n          });\n        });\n      });\n\n      it('should fall back to the path if the name is empty', () => {\n        create.options = { template: 'aws-nodejs', path: 'my-new-service', name: '' };\n\n        return create.create().then(() => {\n          expect(readServiceLine(path.join(tmpDir, 'my-new-service')))\n            .to.equal('service: my-new-service');\n        });\n      });\n    });\n  });\n});"
}
~~~

**Result 5**

~~~
Edited lib/plugins/create/tests/create.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; npx mocha lib/plugins/create/tests/create.js 2>&1 | grep -A60 'when using the "name"' | grep -v "^    at"; git status --short --ignored
~~~

**Result 6**

~~~
exit code 0, 1.6s
      when using the "name" option
        1) should offer an optional "name" option with a shortcut
        2) should rename the service in the cwd for the "aws-nodejs" template
        3) should rename the service in the cwd for the "aws-python" template
        4) should rename the service in the cwd for the "aws-java-maven" template
        5) should rename the service in the cwd for the "aws-java-gradle" template
        6) should prefer the name over the path when both are given
        7) should write the name literally
        ✓ should keep the default name and show the note if the name is "undefined"
        ✓ should keep the default name and show the note if the name is ""
        ✓ should keep the default name and show the note if the name is "true"
        ✓ should fall back to the path if the name is empty


  15 passing (128ms)
  7 failing

  1) Create #create() when using the "name" option should offer an optional "name" option with a shortcut:
     TypeError: Cannot read properties of undefined (reading 'usage')
      at Context.<anonymous> (lib/plugins/create/tests/create.js:216:23)
      at processImmediate (node:internal/timers:466:21)

  2) Create #create() when using the "name" option should rename the service in the cwd for the "aws-nodejs" template:

      AssertionError: expected 'service: aws-nodejs # NOTE: update this with your service name' to equal 'service: my_service'
      + expected - actual

      -service: aws-nodejs # NOTE: update this with your service name
      +service: my_service

      at lib/plugins/create/tests/create.js:227:48
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:509:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:566:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:603:10)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:143:12)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:148:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  3) Create #create() when using the "name" option should rename the service in the cwd for the "aws-python" template:

      AssertionError: expected 'service: aws-python # NOTE: update this with your service name' to equal 'service: my_service'
      + expected - actual

      -service: aws-python # NOTE: update this with your service name
      +service: my_service

      at lib/plugins/create/tests/create.js:227:48
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:509:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:566:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:603:10)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:143:12)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:148:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  4) Create #create() when using the "name" option should rename the service in the cwd for the "aws-java-maven" template:

      AssertionError: expected 'service: aws-java-maven # NOTE: update this with your service name' to equal 'service: my_service'
      + expected - actual

      -service: aws-java-maven # NOTE: update this with your service name
      +service: my_service

      at lib/plugins/create/tests/create.js:227:48
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:509:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:566:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:603:10)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:143:12)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:148:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  5) Create #create() when using the "name" option should rename the service in the cwd for the "aws-java-gradle" template:

      AssertionError: expected 'service: aws-java-gradle # NOTE: update this with your service name' to equal 'service: my_service'
      + expected - actual

      -service: aws-java-gradle # NOTE: update this with your service name
      +service: my_service

      at lib/plugins/create/tests/create.js:227:48
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:509:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:566:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:603:10)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:143:12)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:148:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  6) Create #create() when using the "name" option should prefer the name over the path when both are given:

      AssertionError: expected 'service: my-new-service' to equal 'service: my_service'
      + expected - actual

      -service: my-new-service
      +service: my_service

      at lib/plugins/create/tests/create.js:241:50
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:509:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:566:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:603:10)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:143:12)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:148:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  7) Create #create() when using the "name" option should write the name literally:

      AssertionError: expected 'service: aws-nodejs # NOTE: update this with your service name' to equal 'service: my$&service'
      + expected - actual

      -service: aws-nodejs # NOTE: update this with your service name
      +service: my$&service

      at lib/plugins/create/tests/create.js:250:46
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:509:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:566:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:603:10)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:143:12)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:148:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)



 M lib/plugins/create/tests/create.js
 M npm-shrinkwrap.json
?? event.json
?? handler.js
?? serverless.yml
!! node_modules/

~~~

**Assistant**

~~~
The failures are the ones the issue describes. Now the source and docs. I'll also delete the three scaffold files that an existing test ("ascii greeting") drops in the repo root.
~~~

#### 7. edit

~~~
{
 "path": "lib/plugins/create/create.js",
 "old": "            shortcut: 'p',\n          },\n",
 "new": "            shortcut: 'p',\n          },\n          name: {\n            usage: 'Name for the service. Overwrites the default name of the created service',\n            shortcut: 'n',\n          },\n"
}
~~~

**Result 7**

~~~
Edited lib/plugins/create/create.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/create/create.js",
 "old": "    const servicePath = this.options.path && this.options.path.length ? this.options.path : null;\n",
 "new": "    const servicePath = this.options.path && this.options.path.length ? this.options.path : null;\n\n    // use the name option for the service if given, otherwise derive the name from the path\n    let serviceName = this.options.name && this.options.name.length ? this.options.name : null;\n    if (!serviceName && servicePath) {\n      serviceName = servicePath.split(path.sep).pop();\n    }\n"
}
~~~

**Result 8**

~~~
Edited lib/plugins/create/create.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/create/create.js",
 "old": "    // rename the service if the user has provided a path via options\n    if (servicePath) {\n      const serviceName = servicePath.split(path.sep).pop();\n",
 "new": "    // rename the service if the user has provided a name or a path via options\n    if (servicePath || serviceName) {\n"
}
~~~

**Result 9**

~~~
Edited lib/plugins/create/create.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/create/create.js",
 "old": "        .replace(/service: .+/, `service: ${serviceName}`);",
 "new": "        .replace(/service: .+/, () => `service: ${serviceName}`);"
}
~~~

**Result 10**

~~~
Edited lib/plugins/create/create.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "lib/plugins/create/create.js",
 "old": "    if (!servicePath) {\n      this",
 "new": "    if (!(servicePath || serviceName)) {\n      this"
}
~~~

**Result 11**

~~~
Edited lib/plugins/create/create.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "docs/03-cli-reference/01-create.md",
 "old": "- `--template` or `-t` The name of your new service. **Required**.\n- `--path` or `-p` The path where the service should be created.\n",
 "new": "- `--template` or `-t` The name of one of the available templates. **Required**.\n- `--path` or `-p` The path where the service should be created.\n- `--name` or `-n` The name of the service in `serverless.yml`.\n"
}
~~~

**Result 12**

~~~
Edited docs/03-cli-reference/01-create.md (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "docs/03-cli-reference/01-create.md",
 "old": "### Creating a named service in a (new) directory\n",
 "new": "### Creating a named service\n\n```\nserverless create --template aws-nodejs --name my-special-service\n```\n\nThis example will generate scaffolding for a service with `AWS` as a provider and `nodejs` as runtime. The scaffolding\nwill be generated in the current working directory and the service will be renamed to `my-special-service`.\n\nYou can combine `--name` with `--path`. The name you provide is then used instead of the one derived from the path.\n\n### Creating a named service in a (new) directory\n"
}
~~~

**Result 13**

~~~
Edited docs/03-cli-reference/01-create.md (1 replacement(s)).
~~~

#### 14. bash

~~~
cd /testbed; npx mocha lib/plugins/create/tests/create.js 2>&1 | grep -A30 'when using the "name"'; npx mocha tests/all -R dot 2>&1 | grep -A40 "passing"; npx eslint lib/plugins/create
rm -f event.json handler.js serverless.yml
R=$PWD; for a in "-t aws-nodejs --name my_service" "-t aws-python -n my_service -p dir"; do d=$(mktemp -d); (cd $d; timeout 20 $R/bin/serverless create $a | tail -3; grep -r "^service" .); rm -rf $d; done; bin/serverless create --help; git status --short; git diff lib/plugins/create/create.js
~~~

**Result 14**

~~~
exit code 0, 7.3s
      when using the "name" option
        ✓ should offer an optional "name" option with a shortcut
        ✓ should rename the service in the cwd for the "aws-nodejs" template
        ✓ should rename the service in the cwd for the "aws-python" template
        ✓ should rename the service in the cwd for the "aws-java-maven" template
        ✓ should rename the service in the cwd for the "aws-java-gradle" template
        ✓ should prefer the name over the path when both are given
        ✓ should write the name literally
        ✓ should keep the default name and show the note if the name is "undefined"
        ✓ should keep the default name and show the note if the name is ""
        ✓ should keep the default name and show the note if the name is "true"
        ✓ should fall back to the path if the name is empty


  22 passing (121ms)

  23 passing (116ms)
  3 failing

  1) Serverless #run() should track if tracking is enabled:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/tests/classes/Serverless.js
- /testbed/tests/all.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/Serverless.js
  - /testbed/tests/classes/Serverless.js
  - /testbed/tests/all.js
      at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
      at Function.Module._load (node:internal/modules/cjs/loader:873:27)
      at Function.Module._load (node_modules/mock-require/index.js:14:22)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at lib/classes/PluginManager.js:184:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:183:20)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:33:10)
      at lib/Serverless.js:63:28
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  2) Serverless #run() "before each" hook for "should get the correct Serverless version":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)

  3) Serverless #run() "before each" hook for "should get the correct Serverless version":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)



(node:438) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:438) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:438) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
(node:451) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
 -------'

Serverless: Successfully created service with template: "aws-nodejs"
./serverless.yml:service: my_service
(node:464) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
 -------'

Serverless: Successfully created service with template: "aws-python"
./dir/serverless.yml:service: my_service
Plugin: Create
create .................................. Create new Serverless Service.
    --template / -t (required) .......... Template for the service. Available templates: "aws-nodejs", "aws-python", "aws-java-maven" and "aws-java-gradle"
    --path / -p ........................ The path where the service should be created (e.g. --path my-service)
    --name / -n ........................ Name for the service. Overwrites the default name of the created service

(node:473) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
 M docs/03-cli-reference/01-create.md
 M lib/plugins/create/create.js
 M lib/plugins/create/tests/create.js
 M npm-shrinkwrap.json
diff --git a/lib/plugins/create/create.js b/lib/plugins/create/create.js
index 4d77a7c3..51cdf717 100644
--- a/lib/plugins/create/create.js
+++ b/lib/plugins/create/create.js
@@ -36,6 +36,10 @@ class Create {
             usage: 'The path where the service should be created (e.g. --path my-service)',
             shortcut: 'p',
           },
+          name: {
+            usage: 'Name for the service. Overwrites the default name of the created service',
+            shortcut: 'n',
+          },
         },
       },
     };
@@ -60,6 +64,12 @@ class Create {
     // store the path option for the service if given
     const servicePath = this.options.path && this.options.path.length ? this.options.path : null;

+    // use the name option for the service if given, otherwise derive the name from the path
+    let serviceName = this.options.name && this.options.name.length ? this.options.name : null;
+    if (!serviceName && servicePath) {
+      serviceName = servicePath.split(path.sep).pop();
+    }
+
     // create (if not yet present) and chdir into the directory for the service
     if (servicePath) {
       const newPath = path.join(process.cwd(), servicePath);
@@ -77,9 +87,8 @@ class Create {
     this.serverless.utils.copyDirContentsSync(path.join(this.serverless.config.serverlessPath,
       'plugins', 'create', 'templates', this.options.template), this.serverless.config.servicePath);

-    // rename the service if the user has provided a path via options
-    if (servicePath) {
-      const serviceName = servicePath.split(path.sep).pop();
+    // rename the service if the user has provided a name or a path via options
+    if (servicePath || serviceName) {
       const serverlessYmlFilePath = path
         .join(this.serverless.config.servicePath, 'serverless.yml');

@@ -87,7 +96,7 @@ class Create {
         .readFileSync(serverlessYmlFilePath).toString();

       serverlessYmlFileContent = serverlessYmlFileContent
-        .replace(/service: .+/, `service: ${serviceName}`);
+        .replace(/service: .+/, () => `service: ${serviceName}`);

       fse.writeFileSync(serverlessYmlFilePath, serverlessYmlFileContent);
     }
@@ -96,7 +105,7 @@ class Create {
     this.serverless.cli
       .log(`Successfully created service with template: "${this.options.template}"`);

-    if (!servicePath) {
+    if (!(servicePath || serviceName)) {
       this.serverless.cli
         .log('NOTE: Please update the "service" property in serverless.yml with your service name');
     }

~~~

**Solver note**

~~~
The three failures are in the `Serverless` class tests. I'm running the suite on an untouched copy to see if they predate my changes, and running the other test files separately.


~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; d=$(mktemp -d); git archive HEAD | tar x -C $d; ln -s $PWD/node_modules $d/node_modules\n(cd $d; npx mocha tests/all -R dot 2>&1 | grep -A3 \"passing\\|^  [0-9])\"); \nfor r in $d /testbed; do echo \"== $r\"; (cd $r; for f in $(grep -o \"require('[^']*')\" tests/all.js | cut -d\"'\" -f2); do echo \"$f $(npx mocha tests/$f -R dot 2>&1 | grep -E '^ +[0-9]+ (passing|failing)' | sed 's/(.*//' | tr -s ' \\n' ' ')\"; done); done\nrm -rf $d; rm -f event.json handler.js serverless.yml; git status --short; npx eslint lib/plugins/create && echo lint ok",
 "timeout_s": 300
}
~~~

**Result 15**

~~~
exit code 0, 109.9s
  23 passing (148ms)
  3 failing

  1) Serverless #run() should track if tracking is enabled:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /tmp/tmp.aUMOYTvyTt/lib/classes/PluginManager.js
--
  2) Serverless #run() "before each" hook for "should get the correct Serverless version":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)

  3) Serverless #run() "before each" hook for "should get the correct Serverless version":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)

== /tmp/tmp.aUMOYTvyTt
./classes/Serverless  23 passing 3 failing
./classes/PluginManager  40 passing
./classes/Utils  18 passing
./classes/Config  3 passing
./classes/Service  23 passing
./classes/Variables  31 passing
./classes/YamlParser  5 passing
./classes/CLI  17 passing
../lib/plugins/create/tests/create  11 passing
../lib/plugins/deploy/tests/deploy  1 passing
../lib/plugins/info/tests/info  1 passing
../lib/plugins/invoke/tests/invoke  1 passing
../lib/plugins/logs/tests/logs  1 passing
../lib/plugins/remove/tests/remove  2 passing
../lib/plugins/package/tests/all  23 passing
../lib/plugins/tracking/tests/tracking  5 passing
../lib/plugins/aws/tests  26 passing
../lib/plugins/aws/tests/validate  6 passing
../lib/plugins/aws/tests/monitorStack  9 passing
../lib/plugins/aws/info/tests  18 passing
../lib/plugins/aws/invoke/tests  13 passing
../lib/plugins/aws/logs/tests  10 passing
../lib/plugins/aws/remove/tests/all  12 passing
../lib/plugins/aws/deploy/tests/all  46 passing
../lib/plugins/aws/deploy/compile/functions/tests  18 passing
../lib/plugins/aws/deploy/compile/events/s3/tests  6 passing
../lib/plugins/aws/deploy/compile/events/schedule/tests  5 passing
../lib/plugins/aws/deploy/compile/events/apiGateway/tests/all  60 passing
../lib/plugins/aws/deploy/compile/events/sns/tests  6 passing
../lib/plugins/aws/deployFunction/tests/index  9 passing
./utils/tests  2 passing
== /testbed
./classes/Serverless  23 passing 3 failing
./classes/PluginManager  40 passing
./classes/Utils  18 passing
./classes/Config  3 passing
./classes/Service  23 passing
./classes/Variables  31 passing
./classes/YamlParser  5 passing
./classes/CLI  17 passing
../lib/plugins/create/tests/create  22 passing
../lib/plugins/deploy/tests/deploy  1 passing
../lib/plugins/info/tests/info  1 passing
../lib/plugins/invoke/tests/invoke  1 passing
../lib/plugins/logs/tests/logs  1 passing
../lib/plugins/remove/tests/remove  2 passing
../lib/plugins/package/tests/all  23 passing
../lib/plugins/tracking/tests/tracking  5 passing
../lib/plugins/aws/tests  26 passing
../lib/plugins/aws/tests/validate  6 passing
../lib/plugins/aws/tests/monitorStack  9 passing
../lib/plugins/aws/info/tests  18 passing
../lib/plugins/aws/invoke/tests  13 passing
../lib/plugins/aws/logs/tests  10 passing
../lib/plugins/aws/remove/tests/all  12 passing
../lib/plugins/aws/deploy/tests/all  46 passing
../lib/plugins/aws/deploy/compile/functions/tests  18 passing
../lib/plugins/aws/deploy/compile/events/s3/tests  6 passing
../lib/plugins/aws/deploy/compile/events/schedule/tests  5 passing
../lib/plugins/aws/deploy/compile/events/apiGateway/tests/all  60 passing
../lib/plugins/aws/deploy/compile/events/sns/tests  6 passing
../lib/plugins/aws/deployFunction/tests/index  9 passing
./utils/tests  2 passing
 M docs/03-cli-reference/01-create.md
 M lib/plugins/create/create.js
 M lib/plugins/create/tests/create.js
 M npm-shrinkwrap.json
(node:2467) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:2467) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:2467) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
lint ok

~~~

**Assistant**

~~~
`serverless create` now accepts `--name` (shortcut `-n`), so `serverless create -t aws-nodejs --name my_service` writes `service: my_service` into the generated `serverless.yml`. I confirmed this with the real CLI as well as the tests.

**How it behaves** (`lib/plugins/create/create.js`)
- It works for all four templates.
- If you give both `--name` and `--path`, the name is used for the service and the path only decides the directory. With `--path` alone, the service is still named after the directory, as before.
- An empty or missing name changes nothing: the template's default name stays and the "please update the service property" note is still shown. The note no longer appears once you give a name.
- Special characters such as `$&` in a name are written exactly as typed.
- A purely numeric name like `--name 123` is ignored, because the CLI parser turns it into a number. `--path` already works this way.

**Docs:** `docs/03-cli-reference/01-create.md` now covers the option with an example. I also corrected the `--template` description there, which wrongly said it was the name of your new service.

**Tests:** I added 11 cases to `lib/plugins/create/tests/create.js`. All 22 tests in that file pass, and lint is clean for the create plugin. Three tests in `tests/classes/Serverless.js` fail with `Cannot find module 'testPlugin'` and follow-on errors. They fail the same way on the untouched code and stop the full run early, so I ran every other test file separately, and they all pass.

`npm-shrinkwrap.json` was already modified when I started, and I left it alone.
~~~

Session completed.
