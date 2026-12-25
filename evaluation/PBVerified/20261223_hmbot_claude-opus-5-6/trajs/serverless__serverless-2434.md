# serverless__serverless-2434

Local evaluation result: unresolved.

Submitted patch SHA-256: `de4f9a1ae68b0b21c728d03fa0904c1da5e7cb63323fe6fde753b98ceddf78a6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short; cat package.json | head -60; cat lib/classes/Service.js lib/Serverless.js; grep -rn "must be an array" lib docs tests | head
~~~

**Result 1**

~~~
exit code 0, 0.2s
cf927bf8 Merge pull request #2598 from wwwroth/aws-creds-error-link-update
b3c6c0a7 add rollback link to main documentation page
5dd2e19b Merge pull request #2591 from serverless/show-file-size-deploy
175b4884 Merge pull request #2596 from htynkn/master
a669b46a Updates git.io URL to aws credential setup
 M npm-shrinkwrap.json
{
  "name": "serverless",
  "version": "1.1.0",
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
  "files": [
    "bin",
    "lib",
    "package.json",
    "npm-shrinkwrap.json",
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
    "test": "istanbul cover -x '**/*.test.js' node_modules/mocha/bin/_mocha tests/all -- -R spec --recursive",
    "lint": "eslint .",
    "simple-integration-test": "mocha tests/integration/simple-integration-test",
    "complex-integration-test": "mocha tests/integration/all"
  },
  "devDependencies": {
    "chai": "^3.5.0",
    "coveralls": "^2.11.12",
    "eslint": "^3.3.1",
    "eslint-config-airbnb": "^10.0.1",
    "eslint-config-airbnb-base": "^5.0.2",
'use strict';

const SError = require('./Error').SError;
const path = require('path');
const _ = require('lodash');
const BbPromise = require('bluebird');
const semver = require('semver');

class Service {

  constructor(serverless, data) {
    this.serverless = serverless;

    // Default properties
    this.service = null;
    this.provider = {};
    this.defaults = {
      stage: 'dev',
      region: 'us-east-1',
      variableSyntax: '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
    };
    this.custom = {};
    this.plugins = [];
    this.functions = {};
    this.resources = {};
    this.package = {};

    if (data) this.update(data);
  }

  load(rawOptions) {
    const that = this;
    const options = rawOptions || {};
    options.stage = options.stage || options.s;
    options.region = options.region || options.r;
    const servicePath = that.serverless.config.servicePath;

    // skip if the service path is not found
    // because the user might be creating a new service
    if (!servicePath) {
      return BbPromise.resolve();
    }

    let serverlessYmlPath = path.join(servicePath, 'serverless.yml');
    // change to serverless.yaml if the file could not be found
    if (!this.serverless.utils.fileExistsSync(serverlessYmlPath)) {
      serverlessYmlPath = path
        .join(this.serverless.config.servicePath, 'serverless.yaml');
    }

    return that.serverless.yamlParser
      .parse(serverlessYmlPath)
      .then((serverlessFileParam) => {
        const serverlessFile = serverlessFileParam;
        // basic service level validation
        const version = this.serverless.utils.getVersion();
        const ymlVersion = serverlessFile.frameworkVersion;
        if (ymlVersion && !semver.satisfies(version, ymlVersion)) {
          const errorMessage = [
            `The Serverless version (${version}) does not satisfy the`,
            ` "frameworkVersion" (${ymlVersion}) in serverless.yml`,
          ].join('');
          throw new SError(errorMessage);
        }
        if (!serverlessFile.service) {
          throw new SError('"service" property is missing in serverless.yml');
        }
        if (!serverlessFile.provider) {
          throw new SError('"provider" property is missing in serverless.yml');
        }

        if (typeof serverlessFile.provider !== 'object') {
          const providerName = serverlessFile.provider;
          serverlessFile.provider = {
            name: providerName,
          };
        }

        const providers = ['aws', 'azure', 'google', 'ibm'];
        if (providers.indexOf(serverlessFile.provider.name) === -1) {
          const errorMessage = [
            `Provider "${serverlessFile.provider.name}" is not supported.`,
            ` Valid values for provider are: ${providers.join(', ')}.`,
            ' Please provide one of those values to the "provider" property in serverless.yml.',
          ].join('');
          throw new SError(errorMessage);
        }

        that.service = serverlessFile.service;
        that.provider = serverlessFile.provider;
        that.custom = serverlessFile.custom;
        that.plugins = serverlessFile.plugins;
        that.resources = serverlessFile.resources;
        that.functions = serverlessFile.functions || {};

        if (serverlessFile.package) {
          that.package.individually = serverlessFile.package.individually;
          that.package.artifact = serverlessFile.package.artifact;
          that.package.exclude = serverlessFile.package.exclude;
        }

        if (serverlessFile.defaults && serverlessFile.defaults.stage) {
          this.defaults.stage = serverlessFile.defaults.stage;
        }
        if (serverlessFile.defaults && serverlessFile.defaults.region) {
          this.defaults.region = serverlessFile.defaults.region;
        }
        if (serverlessFile.defaults && serverlessFile.defaults.variableSyntax) {
          this.defaults.variableSyntax = serverlessFile.defaults.variableSyntax;
        }

        // load defaults property for backward compatibility
        if (serverlessFile.defaults) {
          const warningMessage = [
            'Deprecation Notice: the "defaults" property in serverless.yml',
            ' is deprecated. The "stage", "region" & "variableSyntax" properties',
            ' has been moved to the "provider" property instead. Please update',
            ' your serverless.yml file asap. For more info, you can check our docs.',
          ].join('');
          this.serverless.cli.log(warningMessage);

          if (serverlessFile.defaults.stage) {
            this.defaults.stage = serverlessFile.defaults.stage;
          }
          if (serverlessFile.defaults.region) {
            this.defaults.region = serverlessFile.defaults.region;
          }
          if (serverlessFile.defaults.variableSyntax) {
            this.defaults.variableSyntax = serverlessFile.defaults.variableSyntax;
          }
        }

        // if exists, move provider to defaults for backward compatibility
        if (serverlessFile.provider.stage) {
          this.defaults.stage = serverlessFile.provider.stage;
        }
        if (serverlessFile.provider.region) {
          this.defaults.region = serverlessFile.provider.region;
        }
        if (serverlessFile.provider.variableSyntax) {
          this.defaults.variableSyntax = serverlessFile.provider.variableSyntax;
        }

        // make sure provider obj is in sync with default for backward compatibility
        this.provider.stage = this.defaults.stage;
        this.provider.region = this.defaults.region;
        this.provider.variableSyntax = this.defaults.variableSyntax;

        // setup function.name property
        const stageNameForFunction = options.stage || this.provider.stage;
        _.forEach(that.functions, (functionObj, functionName) => {
          if (!functionObj.events) {
            that.functions[functionName].events = [];
          }
          if (!_.isArray(functionObj.events)) {
            throw new SError(`Events for "${functionName}" must be an array,` +
                             ` not an ${typeof functionObj.events}`);
          }

          if (!functionObj.name) {
            that.functions[functionName].name =
              `${that.service}-${stageNameForFunction}-${functionName}`;
          }
        });

        return this;
      });
  }

  update(data) {
    return _.merge(this, data);
  }

  getAllFunctions() {
    return Object.keys(this.functions);
  }

  getFunction(functionName) {
    if (functionName in this.functions) {
      return this.functions[functionName];
    }
    throw new SError(`Function "${functionName}" doesn't exist in this Service`);
  }

  getEventInFunction(eventName, functionName) {
    if (eventName in this.getFunction(functionName).events) {
      return this.getFunction(functionName).events[eventName];
    }
    throw new SError(`Event "${eventName}" doesn't exist in function "${functionName}"`);
  }

  getAllEventsInFunction(functionName) {
    return Object.keys(this.getFunction(functionName).events);
  }
}

module.exports = Service;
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
const SError = require('./classes/Error').SError;
const Version = require('./../package.json').version;

class Serverless {
  constructor(config) {
    let configObject = config;
    configObject = configObject || {};

    this.providers = {};

    this.version = Version;

    this.yamlParser = new YamlParser(this);
    this.pluginManager = new PluginManager(this);
    this.utils = new Utils(this);
    this.service = new Service(this);
    this.variables = new Variables(this);

    // use the servicePath from the options or try to find it in the CWD
    configObject.servicePath = configObject.servicePath || this.utils.findServicePath();

    this.config = new Config(this, configObject);

    this.classes = {};
    this.classes.CLI = CLI;
    this.classes.YamlParser = YamlParser;
    this.classes.PluginManager = PluginManager;
    this.classes.Utils = Utils;
    this.classes.Service = Service;
    this.classes.Variables = Variables;
    this.classes.Error = SError;

    this.serverlessDirPath = path.join(os.homedir(), '.serverless');
  }

  init() {
    // create a new CLI instance
    this.cli = new CLI(this);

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
    this.variables.populateService(this.pluginManager.cliOptions);

    // trigger the plugin lifecycle when there's something which should be processed
    return this.pluginManager.run(this.processedInput.commands);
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
lib/plugins/aws/deploy/compile/events/apiGateway/lib/apiKeys.js:10:        throw new this.serverless.classes.Error('apiKeys property must be an array');
lib/classes/Service.js:156:            throw new SError(`Events for "${functionName}" must be an array,` +

~~~

#### 2. bash

~~~
cat lib/classes/Variables.js lib/classes/PluginManager.js; ls tests tests/classes lib/classes; git log --oneline -8 -- lib/classes/Service.js; git log --oneline -S"must be an array" -- lib
~~~

**Result 2**

~~~
exit code 0, 0.4s
'use strict';

const _ = require('lodash');
const path = require('path');
const traverse = require('traverse');
const replaceall = require('replaceall');

class Variables {

  constructor(serverless) {
    this.serverless = serverless;
    this.service = this.serverless.service;

    this.overwriteSyntax = RegExp(/,/g);
    this.fileRefSyntax = RegExp(/^file\(([a-zA-Z0-9._\-/]+?)\)/g);
    this.envRefSyntax = RegExp(/^env:./g);
    this.optRefSyntax = RegExp(/^opt:./g);
    this.selfRefSyntax = RegExp(/^self:./g);
  }

  loadVariableSyntax() {
    this.variableSyntax = RegExp(this.service.defaults.variableSyntax, 'g');
  }

  populateService(processedOptions) {
    const that = this;
    this.options = processedOptions || {};

    this.loadVariableSyntax();

    const variableSyntaxProperty = this.service.defaults.variableSyntax;

    // temporally remove variable syntax from service otherwise it'll match
    this.service.defaults.variableSyntax = true;

    /*
     * we can't use an arrow function in this case cause that would
     * change the lexical scoping required by the traverse module
     */
    traverse(this.service).forEach(function (propertyParam) {
      const t = this;
      let property = propertyParam;

      if (typeof property === 'string') {
        property = that.populateProperty(property);
        t.update(property);
      }
    });

    this.service.defaults.variableSyntax = variableSyntaxProperty;
    return this.service;
  }

  populateProperty(propertyParam) {
    let property = propertyParam;
    let valueToPopulate;
    if (typeof property === 'string' && property.match(this.variableSyntax)) {
      property.match(this.variableSyntax).forEach((matchedString) => {
        const variableString = matchedString
          .replace(this.variableSyntax, (match, varName) => varName.trim())
          .replace(/\s/g, '');

        if (variableString.match(this.overwriteSyntax)) {
          valueToPopulate = this.overwrite(variableString);
        } else {
          valueToPopulate = this.getValueFromSource(variableString);
        }

        property = this.populateVariable(property, matchedString, valueToPopulate);
      });
      return this.populateProperty(property);
    }
    return property;
  }

  populateVariable(propertyParam, matchedString, valueToPopulate) {
    let property = propertyParam;
    if (typeof valueToPopulate === 'string') {
      property = replaceall(matchedString, valueToPopulate, property);
    } else {
      if (property !== matchedString) {
        if (typeof valueToPopulate === 'number') {
          property = replaceall(matchedString, String(valueToPopulate), property);
        } else {
          const errorMessage = [
            'Trying to populate non string value into',
            ` a string for variable ${matchedString}.`,
            ' Please make sure the value of the property is a string.',
          ].join('');
          throw new this.serverless.classes
            .Error(errorMessage);
        }
        return property;
      }
      property = valueToPopulate;
    }
    return property;
  }

  overwrite(variableStringsString) {
    let finalValue;
    const variableStringsArray = variableStringsString.split(',');
    variableStringsArray.find(variableString => {
      finalValue = this.getValueFromSource(variableString);
      return (finalValue !== null && typeof finalValue !== 'undefined') &&
        !(typeof finalValue === 'object' && _.isEmpty(finalValue));
    });

    return finalValue;
  }

  getValueFromSource(variableString) {
    let valueToPopulate;
    if (variableString.match(this.envRefSyntax)) {
      valueToPopulate = this.getValueFromEnv(variableString);
    } else if (variableString.match(this.optRefSyntax)) {
      valueToPopulate = this.getValueFromOptions(variableString);
    } else if (variableString.match(this.selfRefSyntax)) {
      valueToPopulate = this.getValueFromSelf(variableString);
    } else if (variableString.match(this.fileRefSyntax)) {
      valueToPopulate = this.getValueFromFile(variableString);
    } else {
      const errorMessage = [
        `Invalid variable reference syntax for variable ${variableString}.`,
        ' You can only reference env vars, options, & files.',
        ' You can check our docs for more info.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }
    return valueToPopulate;
  }

  getValueFromEnv(variableString) {
    const requestedEnvVar = variableString.split(':')[1];
    const valueToPopulate = process.env[requestedEnvVar];
    return valueToPopulate;
  }

  getValueFromOptions(variableString) {
    const requestedOption = variableString.split(':')[1];
    const valueToPopulate = this.options[requestedOption];
    return valueToPopulate;
  }

  getValueFromSelf(variableString) {
    let valueToPopulate = _.cloneDeep(this.service);
    const deepProperties = variableString.split(':')[1].split('.');
    valueToPopulate = this.getDeepValue(deepProperties, valueToPopulate);
    return valueToPopulate;
  }

  getValueFromFile(variableString) {
    const matchedFileRefString = variableString.match(this.fileRefSyntax)[0];
    const referencedFileRelativePath = matchedFileRefString
      .replace(this.fileRefSyntax, (match, varName) => varName.trim());
    const referencedFileFullPath = path.join(this.serverless.config.servicePath,
      referencedFileRelativePath);

    if (!this.serverless.utils.fileExistsSync(referencedFileFullPath)) {
      return undefined;
    }

    let valueToPopulate = this.serverless.utils.readFileSync(referencedFileFullPath);
    if (matchedFileRefString !== variableString) {
      let deepProperties = variableString
        .replace(matchedFileRefString, '');
      if (deepProperties.substring(0, 1) !== ':') {
        const errorMessage = [
          'Invalid variable syntax when referencing',
          ` file "${referencedFileRelativePath}" sub properties`,
          ' Please use ":" or "." to reference sub properties.',
        ].join('');
        throw new this.serverless.classes
          .Error(errorMessage);
      }
      deepProperties = deepProperties.slice(1).split('.');
      valueToPopulate = this.getDeepValue(deepProperties, valueToPopulate);
    }

    return valueToPopulate;
  }

  getDeepValue(deepProperties, valueToPopulateParam) {
    let valueToPopulate = valueToPopulateParam;
    deepProperties.forEach(subProperty => {
      if (typeof valueToPopulate === 'undefined') {
        valueToPopulate = {};
      } else {
        valueToPopulate = valueToPopulate[subProperty];
      }

      if (typeof valueToPopulate === 'string' && valueToPopulate.match(this.variableSyntax)) {
        valueToPopulate = this.populateProperty(valueToPopulate);
      }
    });
    return valueToPopulate;
  }
}

module.exports = Variables;
'use strict';

const path = require('path');
const BbPromise = require('bluebird');
const _ = require('lodash');

class PluginManager {
  constructor(serverless) {
    this.serverless = serverless;

    this.cliOptions = {};
    this.cliCommands = [];

    this.plugins = [];
    this.commands = {};
    this.hooks = {};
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
      const Plugin = require(plugin); // eslint-disable-line global-require

      this.addPlugin(Plugin);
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
    const servicePlugins = (typeof servicePlugs !== 'undefined' ? servicePlugs : []);

    // we want to load plugins installed locally in the service
    if (this.serverless && this.serverless.config && this.serverless.config.servicePath) {
      module.paths.unshift(
        path.join(this.serverless.config.servicePath, 'node_modules'),
        path.join(this.serverless.config.servicePath, '.serverless_plugins')
        );
    }

    this.loadPlugins(servicePlugins);

    // restore module paths
    if (this.serverless && this.serverless.config && this.serverless.config.servicePath) {
      module.paths.shift();
    }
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
      this.commands[key] = _.merge({}, this.commands[key], command);
    });
  }

  loadHooks(pluginInstance) {
    _.forEach(pluginInstance.hooks, (hook, event) => {
      this.hooks[event] = this.hooks[event] || [];
      this.hooks[event].push(hook);
    });
  }

  getCommands() {
    return this.commands;
  }

  getCommand(commandsArray) {
    return _.reduce(commandsArray, (current, name, index) => {
      if (name in current.commands) {
        return current.commands[name];
      }
      const commandName = commandsArray.slice(0, index + 1).join(' ');
      const errorMessage = [
        `Command "${commandName}" not found`,
        ' Run "serverless help" for a list of all available commands.',
      ].join();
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

  run(commandsArray) {
    const command = this.getCommand(commandsArray);

    this.convertShortcutsIntoOptions(command);
    this.validateOptions(command);

    const events = this.getEvents(command);
    const hooks = _.flatMap(events, (event) => this.hooks[event] || []);

    if (hooks.length === 0) {
      const errorMessage = 'The command you entered did not catch on any hooks';
      throw new this.serverless.classes.Error(errorMessage);
    }

    return BbPromise.reduce(hooks, (__, hook) => hook(), null);
  }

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

}

module.exports = PluginManager;
/usr/bin/ls: cannot access 'tests/classes': No such file or directory
lib/classes:
CLI.js
CLI.test.js
Config.js
Config.test.js
Error.js
PluginManager.js
PluginManager.test.js
Service.js
Service.test.js
Utils.js
Utils.test.js
Variables.js
Variables.test.js
YamlParser.js
YamlParser.test.js

tests:
all.js
integration
templates
utils
fca214c1 add version check tests and refactoring
f47b9025 add semver check
e8248b5e Merge branch 'master' into version-lock
fd1545d8 Allow services with no functions #2267
9ec317aa implement version check
9ebf2967 Merge pull request #2194 from craftship/globs-exclude
d7f9b162 remove package include from classes
228d52cc remove redundant service list
733f9ba5 Add check (and test) that function.events is an array.
0a0de5fc added tests for api keys

~~~

#### 3. bash

~~~
f=$(git ls-files | grep -E "Service(\.test)?\.js$|Serverless(\.test)?\.js$"); echo "$f"; grep -rn "populateService\|service\.load\|mergeResourceArrays\|setFunctionNames\|service.validate" lib tests --include=*.js | grep -v node_modules | head -60
~~~

**Result 3**

~~~
exit code 0, 0.2s
lib/Serverless.js
lib/Serverless.test.js
lib/classes/Service.js
lib/classes/Service.test.js
lib/plugins/package/lib/packageService.js
lib/plugins/package/lib/zipService.js
lib/plugins/package/tests/packageService.js
lib/plugins/package/tests/zipService.js
lib/Serverless.js:61:    return this.service.load(this.processedInput.options)
lib/Serverless.js:85:    this.variables.populateService(this.pluginManager.cliOptions);
lib/classes/Variables.test.js:38:  describe('#populateService()', () => {
lib/classes/Variables.test.js:45:      serverless.variables.populateService();
lib/classes/Variables.test.js:69:      serverless.variables.populateService();
lib/classes/Variables.js:25:  populateService(processedOptions) {

~~~

#### 4. bash

~~~
cat lib/Serverless.test.js; sed -n 1,60p lib/classes/Service.test.js; grep -n "it(\|describe(" lib/classes/Service.test.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
'use strict';

const expect = require('chai').expect;
const Serverless = require('./Serverless');
const semverRegex = require('semver-regex');
const path = require('path');
const YAML = require('js-yaml');

const YamlParser = require('../lib/classes/YamlParser');
const PluginManager = require('../lib/classes/PluginManager');
const Utils = require('../lib/classes/Utils');
const Service = require('../lib/classes/Service');
const CLI = require('../lib/classes/CLI');
const Error = require('../lib/classes/Error').SError;
const testUtils = require('../tests/utils');

describe('Serverless', () => {
  let serverless;

  beforeEach(() => {
    serverless = new Serverless();
  });

  describe('#constructor()', () => {
    it('should set the correct config if a config object is passed', () => {
      const configObj = { some: 'config' };
      const serverlessWithConfig = new Serverless(configObj);

      expect(serverlessWithConfig.config.some).to.equal('config');
    });

    it('should set an empty config object if no config object passed', () => {
      // we're only expecting to have "serverless", "serverlessPath" and "servicePath"
      expect(Object.keys(serverless.config).length).to.equal(3);
      expect(Object.keys(serverless.config)).to.include('serverless');
      expect(Object.keys(serverless.config)).to.include('serverlessPath');
      expect(Object.keys(serverless.config)).to.include('servicePath');
    });

    it('should set an empty providers object', () => {
      expect(serverless.providers).to.deep.equal({});
    });

    it('should set the Serverless version', () => {
      expect(serverless.version.length).to.be.at.least(1);
    });

    it('should set the YamlParser class instance', () => {
      expect(serverless.yamlParser).to.be.instanceof(YamlParser);
    });

    it('should set the PluginManager class instance', () => {
      expect(serverless.pluginManager).to.be.instanceof(PluginManager);
    });

    it('should set the Utils class instance', () => {
      expect(serverless.utils).to.be.instanceof(Utils);
    });

    it('should set the Service class instance', () => {
      expect(serverless.service).to.be.instanceof(Service);
    });

    it('should set the servicePath property if it was set in the config object', () => {
      const configObj = { servicePath: 'some/path' };
      const serverlessWithConfig = new Serverless(configObj);

      expect(serverlessWithConfig.config.servicePath).to.equal('some/path');
    });

    // note: we only test if the property is there
    // the test if the correct servicePath is set is done in the Utils class test file
    it('should set the servicePath property if no config object is given', () => {
      expect(serverless.config.servicePath).to.not.equal(undefined);
    });

    it('should have a config object', () => {
      expect(serverless.config).to.not.equal(undefined);
    });

    it('should have a classes object', () => {
      expect(serverless.classes).to.not.equal(undefined);
    });

    it('should store the CLI class inside the classes object', () => {
      expect(serverless.classes.CLI).to.deep.equal(CLI);
    });

    it('should store the YamlParser class inside the classes object', () => {
      expect(serverless.classes.YamlParser).to.deep.equal(YamlParser);
    });

    it('should store the PluginManager class inside the classes object', () => {
      expect(serverless.classes.PluginManager).to.deep.equal(PluginManager);
    });

    it('should store the Utils class inside the classes object', () => {
      expect(serverless.classes.Utils).to.deep.equal(Utils);
    });

    it('should store the Service class inside the classes object', () => {
      expect(serverless.classes.Service).to.deep.equal(Service);
    });

    it('should store the Error class inside the classes object', () => {
      expect(serverless.classes.Error).to.deep.equal(Error);
    });
  });

  describe('#init()', () => {
    it('should create a new CLI instance', () => {
      serverless.init();
      expect(serverless.cli).to.be.instanceof(CLI);
    });

    // note: we just test that the processedInput variable is set (not the content of it)
    // the test for the correct input is done in the CLI class test file
    it('should receive the processed input form the CLI instance', () => {
      serverless.init();
      expect(serverless.processedInput).to.not.deep.equal({});
    });

    it('should resolve after loading the service', () => {
      const SUtils = new Utils();
      const tmpDirPath = testUtils.getTmpDirPath();
      const serverlessYml = {
        service: 'new-service',
        provider: 'aws',
        custom: {
          selfValues: {
            obj: {
              one: 1,
              two: 'two',
            },
            dev: true,
          },
          variableRefs: {
            testA: '${self:custom.selfValues.obj}',
            testB: '${env:random_env, opt:stage}',
            testC: 'number is ${env:random_env, opt:random_opt, self:custom.selfValues.obj.two}',
            testD: '${self:custom.selfValues.${opt:stage}}',
          },
        },
        plugins: ['testPlugin'],
        functions: {
          functionA: {},
        },
        resources: {
          aws: {
            resourcesProp: 'value',
          },
          azure: {},
          google: {},
        },
        package: {
          exclude: ['exclude-me.js'],
          artifact: 'some/path/foo.zip',
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverlessInstance = new Serverless();
      serverlessInstance.config.update({ servicePath: tmpDirPath });
      serverless.pluginManager.cliOptions = {
        stage: 'dev',
      };

      serverlessInstance.init().then(loadedService => {
        expect(loadedService.custom.variableRefs.testA)
          .to.deep.equal({ one: 1, two: 'two' });
        expect(loadedService.custom.variableRefs.testB).to.equal('dev');
        expect(loadedService.custom.variableRefs.testC).to.equal('number is two');
        expect(loadedService.custom.variableRefs.testD).to.equal(true);
      });
    });
  });

  describe('#run()', () => {
    beforeEach(() => {
      serverless.init();
      serverless.processedInput = { commands: [], options: {} };
    });

    it('should forward the entered command to the PluginManager class', () => {
      serverless.processedInput.commands = ['someNotAvailableCommand'];

      // we expect that an error is returned because the PluginManager will check if
      // there's a plugin which will fail but our command is forwarded to the PluginManager
      // and the PluginManager reports back that the command was not found (therefore the RegExp)
      expect(() => serverless.run()).to.throw(Error, /someNotAvailableCommand/);
    });

    it('should resolve if help is displayed or no commands are entered', (done) => {
      serverless.processedInput.commands = ['help'];
      serverless.run().then(() => done());
    });
  });

  describe('#setProvider()', () => {
    class ProviderMock {}

    it('should set the provider object in the provider object', () => {
      const myProvider = new ProviderMock();

      serverless.setProvider('myProvider', myProvider);

      expect(serverless.providers.myProvider).to.equal(myProvider);
    });
  });

  describe('#getProvider()', () => {
    class ProviderMock {}
    let myProvider;

    beforeEach(() => {
      myProvider = new ProviderMock();
      serverless.setProvider('myProvider', myProvider);
    });

    it('should return the provider object', () => {
      const retrivedProvider = serverless.getProvider('myProvider');

      expect(retrivedProvider).to.deep.equal(myProvider);
    });
  });

  describe('#getVersion()', () => {
    it('should get the correct Serverless version', () => {
      expect(semverRegex().test(serverless.getVersion())).to.equal(true);
    });
  });
});
'use strict';

const path = require('path');
const YAML = require('js-yaml');
const expect = require('chai').expect;
const sinon = require('sinon');
const Service = require('../../lib/classes/Service');
const Utils = require('../../lib/classes/Utils');
const Serverless = require('../../lib/Serverless');
const testUtils = require('../../tests/utils');

describe('Service', () => {
  describe('#constructor()', () => {
    const serverless = new Serverless();

    it('should attach serverless instance', () => {
      const serviceInstance = new Service(serverless);
      expect(typeof serviceInstance.serverless.version).to.be.equal('string');
    });

    it('should construct with defaults', () => {
      const serviceInstance = new Service(serverless);

      expect(serviceInstance.service).to.be.equal(null);
      expect(serviceInstance.provider).to.deep.equal({});
      expect(serviceInstance.defaults).to.deep.equal({
        stage: 'dev',
        region: 'us-east-1',
        variableSyntax: '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
      });
      expect(serviceInstance.custom).to.deep.equal({});
      expect(serviceInstance.plugins).to.deep.equal([]);
      expect(serviceInstance.functions).to.deep.equal({});
      expect(serviceInstance.resources).to.deep.equal({});
      expect(serviceInstance.package).to.deep.equal({});
    });

    it('should construct with data', () => {
      const data = {
        service: 'testService',
        provider: 'testProvider',
        custom: {
          customProp: 'value',
        },
        plugins: ['testPlugin'],
        functions: {
          functionA: {},
        },
        resources: {
          aws: {
            resourcesProp: 'value',
          },
          azure: {},
          google: {},
        },
        package: {
          exclude: ['exclude-me.js'],
          artifact: 'some/path/foo.zip',
        },
      };
12:describe('Service', () => {
13:  describe('#constructor()', () => {
16:    it('should attach serverless instance', () => {
21:    it('should construct with defaults', () => {
38:    it('should construct with data', () => {
76:    it('should support string based provider config', () => {
86:    it('should support object based provider config', () => {
101:  describe('#load()', () => {
109:    it('should resolve if no servicePath is found', () => {
116:    it('should load from filesystem', () => {
147:      serverless.init();
165:    it('should make sure function name contains the default stage', () => {
196:      serverless.init();
205:    it('should support Serverless file with a non-aws provider', () => {
236:    it('should support Serverless file with a .yaml extension', () => {
267:    it('should support Serverless file with a .yml extension', () => {
296:    it('should throw error if service property is missing', () => {
317:    it('should throw error if provider property is missing', () => {
338:    it('should throw error if frameworkVersion is not satisfied', () => {
363:    it('should pass if frameworkVersion is satisfied', () => {
385:    it('should not throw error if functions property is missing', () => {
402:    it("should throw error if a function's event is not an array", () => {
428:    it('should throw error if provider property is invalid', () => {
452:  describe('#update()', () => {
453:    it('should update service instance data', () => {
462:  describe('#getFunction()', () => {
474:    it('should return function object', () => {
478:    it('should throw error if function does not exist', () => {
485:  describe('#getAllFunctions()', () => {
486:    it('should return an array of function names in Service', () => {
501:  describe('#getEventInFunction()', () => {
515:    it('should return an event object based on provided function', () => {
520:    it('should throw error if function does not exist in service', () => {
526:    it('should throw error if event doesnt exist in function', () => {
534:  describe('#getAllEventsInFunction()', () => {
535:    it('should return an array of events in a specified function', () => {

~~~

#### 5. bash

~~~
grep -n -B45 -A25 "events\b" lib/classes/Service.test.js | sed -n 1,420p; cat tests/all.js | head -30; git show 733f9ba5 | head -80
~~~

**Result 5**

~~~
exit code 0, 0.2s
182-          },
183-          azure: {},
184-          google: {},
185-        },
186-        package: {
187-          exclude: ['exclude-me.js'],
188-          artifact: 'some/path/foo.zip',
189-        },
190-      };
191-
192-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
193-        YAML.dump(serverlessYml));
194-
195-      const serverless = new Serverless();
196-      serverless.init();
197-      serverless.config.update({ servicePath: tmpDirPath });
198-      serviceInstance = new Service(serverless);
199-
200-      return serviceInstance.load().then(() => {
201-        expect(serviceInstance.functions.functionA.name).to.be.equal('new-service-dev-functionA');
202-      });
203-    });
204-
205-    it('should support Serverless file with a non-aws provider', () => {
206-      const SUtils = new Utils();
207-      const serverlessYaml = {
208-        service: 'my-service',
209-        provider: 'ibm',
210-        functions: {
211-          functionA: {
212-            name: 'customFunctionName',
213-          },
214-        },
215-      };
216-
217-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yaml'),
218-        YAML.dump(serverlessYaml));
219-
220-      const serverless = new Serverless({ servicePath: tmpDirPath });
221-      serviceInstance = new Service(serverless);
222-
223-      return serviceInstance.load().then(() => {
224-        const expectedFunc = {
225-          functionA: {
226-            name: 'customFunctionName',
227:            events: [],
228-          },
229-        };
230-        expect(serviceInstance.service).to.be.equal('my-service');
231-        expect(serviceInstance.provider.name).to.deep.equal('ibm');
232-        expect(serviceInstance.functions).to.deep.equal(expectedFunc);
233-      });
234-    });
235-
236-    it('should support Serverless file with a .yaml extension', () => {
237-      const SUtils = new Utils();
238-      const serverlessYaml = {
239-        service: 'my-service',
240-        provider: 'aws',
241-        functions: {
242-          functionA: {
243-            name: 'customFunctionName',
244-          },
245-        },
246-      };
247-
248-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yaml'),
249-        YAML.dump(serverlessYaml));
250-
251-      const serverless = new Serverless({ servicePath: tmpDirPath });
252-      serviceInstance = new Service(serverless);
253-
254-      return serviceInstance.load().then(() => {
255-        const expectedFunc = {
256-          functionA: {
257-            name: 'customFunctionName',
258:            events: [],
259-          },
260-        };
261-        expect(serviceInstance.service).to.be.equal('my-service');
262-        expect(serviceInstance.provider.name).to.deep.equal('aws');
263-        expect(serviceInstance.functions).to.deep.equal(expectedFunc);
264-      });
265-    });
266-
267-    it('should support Serverless file with a .yml extension', () => {
268-      const SUtils = new Utils();
269-      const serverlessYml = {
270-        service: 'my-service',
271-        provider: 'aws',
272-        functions: {
273-          functionA: {},
274-        },
275-      };
276-
277-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
278-        YAML.dump(serverlessYml));
279-
280-      const serverless = new Serverless({ servicePath: tmpDirPath });
281-      serviceInstance = new Service(serverless);
282-
283-      return serviceInstance.load({ stage: 'dev' }).then(() => {
284-        const expectedFunc = {
285-          functionA: {
286-            name: 'my-service-dev-functionA',
287:            events: [],
288-          },
289-        };
290-        expect(serviceInstance.service).to.be.equal('my-service');
291-        expect(serviceInstance.provider.name).to.deep.equal('aws');
292-        expect(serviceInstance.functions).to.deep.equal(expectedFunc);
293-      });
294-    });
295-
296-    it('should throw error if service property is missing', () => {
297-      const SUtils = new Utils();
298-      const serverlessYml = {
299-        provider: 'aws',
300-        functions: {},
301-      };
302-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
303-        YAML.dump(serverlessYml));
304-
305-      const serverless = new Serverless({ servicePath: tmpDirPath });
306-      serviceInstance = new Service(serverless);
307-
308-      return serviceInstance.load().then(() => {
309-        // if we reach this, then no error was thrown as expected
310-        // so make assertion fail intentionally to let us know something is wrong
311-        expect(1).to.equal(2);
312-      }).catch(e => {
--
364-      const SUtils = new Utils();
365-      const serverlessYml = {
366-        service: 'service-name',
367-        frameworkVersion: '>=1.0.0',
368-        provider: 'aws',
369-        functions: {},
370-      };
371-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
372-        YAML.dump(serverlessYml));
373-
374-      const serverless = new Serverless({ servicePath: tmpDirPath });
375-      const getVersion = sinon.stub(serverless.utils, 'getVersion');
376-      getVersion.returns('1.2.2');
377-      serviceInstance = new Service(serverless);
378-
379-      return serviceInstance.load().then(() => {
380-        // if this callbar is reached, then no error was thrown as expected
381-        expect(1).to.equal(1);
382-      });
383-    });
384-
385-    it('should not throw error if functions property is missing', () => {
386-      const SUtils = new Utils();
387-      const serverlessYml = {
388-        service: 'service-name',
389-        provider: 'aws',
390-      };
391-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
392-        YAML.dump(serverlessYml));
393-
394-      const serverless = new Serverless({ servicePath: tmpDirPath });
395-      serviceInstance = new Service(serverless);
396-
397-      return serviceInstance.load().then(() => {
398-        expect(serverless.service.functions).to.deep.equal({});
399-      });
400-    });
401-
402-    it("should throw error if a function's event is not an array", () => {
403-      const SUtils = new Utils();
404-      const serverlessYml = {
405-        service: 'service-name',
406-        provider: 'aws',
407-        functions: {
408-          functionA: {
409:            events: {},
410-          },
411-        },
412-      };
413-      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
414-        YAML.dump(serverlessYml));
415-
416-      const serverless = new Serverless({ servicePath: tmpDirPath });
417-      serviceInstance = new Service(serverless);
418-
419-      return serviceInstance.load().then(() => {
420-        // if we reach this, then no error was thrown as expected
421-        // so make assertion fail intentionally to let us know something is wrong
422-        expect(1).to.equal(2);
423-      }).catch(e => {
424-        expect(e.name).to.be.equal('ServerlessError');
425-      });
426-    });
427-
428-    it('should throw error if provider property is invalid', () => {
429-      const SUtils = new Utils();
430-      const serverlessYml = {
431-        service: 'service-name',
432-        provider: 'invalid',
433-        functions: {},
434-      };
--
463-    let serviceInstance;
464-    before(() => {
465-      const serverless = new Serverless();
466-      serviceInstance = new Service(serverless);
467-      serviceInstance.functions = {
468-        create: {
469-          handler: 'users.create',
470-        },
471-      };
472-    });
473-
474-    it('should return function object', () => {
475-      expect(serviceInstance.getFunction('create')).to.deep.equal({ handler: 'users.create' });
476-    });
477-
478-    it('should throw error if function does not exist', () => {
479-      expect(() => {
480-        serviceInstance.getFunction('random');
481-      }).to.throw(Error);
482-    });
483-  });
484-
485-  describe('#getAllFunctions()', () => {
486-    it('should return an array of function names in Service', () => {
487-      const serverless = new Serverless();
488-      const serviceInstance = new Service(serverless);
489-      serviceInstance.functions = {
490-        create: {
491-          handler: 'users.create',
492-        },
493-        list: {
494-          handler: 'users.list',
495-        },
496-      };
497-      expect(serviceInstance.getAllFunctions()).to.deep.equal(['create', 'list']);
498-    });
499-  });
500-
501-  describe('#getEventInFunction()', () => {
502-    let serviceInstance;
503-    before(() => {
504-      const serverless = new Serverless();
505-      serviceInstance = new Service(serverless);
506-      serviceInstance.functions = {
507-        create: {
508:          events: {
509-            schedule: 'rate(5 minutes)',
510-          },
511-        },
512-      };
513-    });
514-
515-    it('should return an event object based on provided function', () => {
516-      expect(serviceInstance.getEventInFunction('schedule', 'create'))
517-        .to.be.equal('rate(5 minutes)');
518-    });
519-
520-    it('should throw error if function does not exist in service', () => {
521-      expect(() => {
522-        serviceInstance.getEventInFunction(null, 'list');
523-      }).to.throw(Error);
524-    });
525-
526-    it('should throw error if event doesnt exist in function', () => {
527-      expect(() => {
528-        serviceInstance.getEventInFunction('randomEvent', 'create');
529-      })
530-        .to.throw(Error);
531-    });
532-  });
533-
534-  describe('#getAllEventsInFunction()', () => {
535:    it('should return an array of events in a specified function', () => {
536-      const serverless = new Serverless();
537-      const serviceInstance = new Service(serverless);
538-      serviceInstance.functions = {
539-        create: {
540:          events: {
541-            schedule: 'rate(5 minutes)',
542-            bucket: 'my_bucket',
543-          },
544-        },
545-      };
546-
547-      expect(serviceInstance.getAllEventsInFunction('create'))
548-        .to.deep.equal(['schedule', 'bucket']);
549-    });
550-  });
551-});
'use strict';

// Serverless Core Tests
require('../lib/Serverless.test');
require('../lib/classes/PluginManager.test');
require('../lib/classes/Utils.test');
require('../lib/classes/Config.test');
require('../lib/classes/Service.test');
require('../lib/classes/Variables.test');
require('../lib/classes/YamlParser.test');
require('../lib/classes/CLI.test');

// Core Plugins Tests
require('../lib/plugins/create/tests/create');
require('../lib/plugins/install/tests/install');
require('../lib/plugins/deploy/tests/deploy');
require('../lib/plugins/info/tests/info');
require('../lib/plugins/invoke/tests/invoke');
require('../lib/plugins/logs/tests/logs');
require('../lib/plugins/remove/tests/remove');
require('../lib/plugins/package/tests/all');
require('../lib/plugins/slstats/tests/slstats');
require('../lib/plugins/rollback/tests/rollback');

// AWS Plugins Tests
require('../lib/plugins/aws/provider/awsProvider.test');
require('../lib/plugins/aws/tests/validate');
require('../lib/plugins/aws/tests/monitorStack');
require('../lib/plugins/aws/tests/setBucketName');
require('../lib/plugins/aws/tests/findAndGroupDeployments');
commit 733f9ba55ce1482f3c1eff7d87feb722c52846ec
Author: [author removed]
Date:   Tue Sep 6 16:07:34 2016 +1000

    Add check (and test) that function.events is an array.

diff --git a/lib/classes/Service.js b/lib/classes/Service.js
index b468c86a..24b50630 100644
--- a/lib/classes/Service.js
+++ b/lib/classes/Service.js
@@ -145,6 +145,10 @@ class Service {
           if (!functionObj.events) {
             that.functions[functionName].events = [];
           }
+          if (!_.isArray(functionObj.events)) {
+            throw new SError(`Events for "${functionName}" must be an array,` +
+                             ` not an ${typeof functionObj.events}`);
+          }

           if (!functionObj.name) {
             that.functions[functionName].name =
diff --git a/tests/classes/Service.js b/tests/classes/Service.js
index 07537336..082bdf51 100644
--- a/tests/classes/Service.js
+++ b/tests/classes/Service.js
@@ -332,6 +332,33 @@ describe('Service', () => {
       });
     });

+    it("should throw error if a function's event is not an array", () => {
+      const SUtils = new Utils();
+      const tmpDirPath = path.join(os.tmpdir(), (new Date()).getTime().toString());
+      const serverlessYml = {
+        service: 'service-name',
+        provider: 'aws',
+        functions: {
+          functionA: {
+            events: {},
+          },
+        },
+      };
+      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
+        YAML.dump(serverlessYml));
+
+      const serverless = new Serverless({ servicePath: tmpDirPath });
+      serviceInstance = new Service(serverless);
+
+      return serviceInstance.load().then(() => {
+        // if we reach this, then no error was thrown as expected
+        // so make assertion fail intentionally to let us know something is wrong
+        expect(1).to.equal(2);
+      }).catch(e => {
+        expect(e.name).to.be.equal('ServerlessError');
+      });
+    });
+
     it('should throw error if provider property is invalid', () => {
       const SUtils = new Utils();
       const tmpDirPath = path.join(os.tmpdir(), (new Date()).getTime().toString());
@@ -420,6 +447,11 @@ describe('Service', () => {
       };
     });

+    it('should throw error if events is not an array', () => {
+      expect(() => {
+        serviceInstance.getEventInFunction('schedule');
+      }).to.throw(Error);
+    });
     it('should return an event object based on provided function', () => {
       expect(serviceInstance.getEventInFunction('schedule', 'create'))
         .to.be.equal('rate(5 minutes)');

~~~

#### 6. bash

~~~
grep -rn "\.events" lib --include=*.js | grep -v test; grep -rn "file(" docs | head -40; sed -n 30,90p lib/classes/Variables.test.js; grep -rn "\.name\b" lib/plugins --include=*.js | grep -iv "test" | grep -i func | head -20; head -30 CHANGELOG.md
~~~

**Result 6**

~~~
exit code 0, 0.2s
lib/plugins/aws/deploy/compile/events/schedule/index.js:20:      if (functionObj.events) {
lib/plugins/aws/deploy/compile/events/schedule/index.js:21:        functionObj.events.forEach(event => {
lib/plugins/aws/deploy/compile/events/stream/index.js:19:      if (functionObj.events) {
lib/plugins/aws/deploy/compile/events/stream/index.js:20:        functionObj.events.forEach(event => {
lib/plugins/aws/deploy/compile/events/s3/index.js:21:      if (functionObj.events) {
lib/plugins/aws/deploy/compile/events/s3/index.js:22:        functionObj.events.forEach(event => {
lib/plugins/aws/deploy/compile/events/apiGateway/index.js:36:        if (this.validated.events.length === 0) {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.js:10:      _.forEach(functionObject.events, (event) => {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/methods.js:338:      functionObject.events.forEach(event => {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/resources.js:13:      functionObject.events.forEach(event => {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/permissions.js:9:    this.validated.events.forEach((event) => {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/authorizers.js:8:    this.validated.events.forEach((event) => {
lib/plugins/aws/deploy/compile/events/sns/index.js:20:      if (functionObj.events) {
lib/plugins/aws/deploy/compile/events/sns/index.js:21:        functionObj.events.forEach(event => {
lib/plugins/aws/logs/index.js:128:        if (results.events) {
lib/plugins/aws/logs/index.js:129:          results.events.forEach(e => {
lib/plugins/aws/logs/index.js:141:          if (results.events && results.events.length) {
lib/plugins/aws/logs/index.js:142:            this.options.startTime = _.last(results.events).timestamp + 1;
lib/plugins/aws/info/index.js:168:        functionObject.events.forEach(event => {
lib/classes/Service.js:152:          if (!functionObj.events) {
lib/classes/Service.js:153:            that.functions[functionName].events = [];
lib/classes/Service.js:155:          if (!_.isArray(functionObj.events)) {
lib/classes/Service.js:157:                             ` not an ${typeof functionObj.events}`);
lib/classes/Service.js:186:    if (eventName in this.getFunction(functionName).events) {
lib/classes/Service.js:187:      return this.getFunction(functionName).events[eventName];
lib/classes/Service.js:193:    return Object.keys(this.getFunction(functionName).events);
lib/classes/Utils.js:214:          if (func.events) {
lib/classes/Utils.js:217:            func.events.forEach((event) => {
docs/providers/aws/guide/variables.md:81:To reference variables in other YAML or JSON files, use the `${file(./myFile.yml):someProperty}` syntax in your `serverless.yml` configuration file. This functionality is recursive, so you can go as deep in that file as you want. Here's an example:
docs/providers/aws/guide/variables.md:92:custom: ${file(./myCustomFile.yml)} # You can reference the entire file
docs/providers/aws/guide/variables.md:97:        - schedule: ${file(./myCustomFile.yml):globalSchedule} # Or you can reference a specific property
docs/providers/aws/guide/variables.md:112:  Resources: ${file(cloudformation-resources.json)}
docs/providers/aws/events/apigateway.md:313:**Note:** The templates are defined as plain text here. However you can also reference an external file with the help of the `${file(templatefile)}` syntax.
docs/providers/aws/events/apigateway.md:414:the `${file(templatefile)}` syntax.

      serverless.service.defaults.variableSyntax = '\\${{([\\s\\S]+?)}}';

      serverless.variables.loadVariableSyntax();
      expect(serverless.variables.variableSyntax).to.be.a('RegExp');
    });
  });

  describe('#populateService()', () => {
    it('should call populateProperty method', () => {
      const serverless = new Serverless();

      const populatePropertyStub = sinon
        .stub(serverless.variables, 'populateProperty');

      serverless.variables.populateService();
      expect(populatePropertyStub.called).to.equal(true);

      serverless.variables.populateProperty.restore();
    });

    it('should use variableSyntax', () => {
      const serverless = new Serverless();

      const variableSyntax = '\\${{([\\s\\S]+?)}}';
      const fooValue = '${clientId()}';
      const barValue = 'test';

      serverless.service.defaults.variableSyntax = variableSyntax;

      serverless.service.custom = {
        var: barValue,
      };

      serverless.service.resources = {
        foo: fooValue,
        bar: '${{self:custom.var}}',
      };

      serverless.variables.populateService();
      expect(serverless.service.defaults.variableSyntax).to.equal(variableSyntax);
      expect(serverless.service.resources.foo).to.equal(fooValue);
      expect(serverless.service.resources.bar).to.equal(barValue);
    });
  });

  describe('#populateProperty()', () => {
    it('should call overwrite if overwrite syntax provided', () => {
      const serverless = new Serverless();
      const property = 'my stage is ${opt:stage, self:provider.stage}';

      serverless.variables.loadVariableSyntax();

      const overwriteStub = sinon
        .stub(serverless.variables, 'overwrite').returns('dev');
      const populateVariableStub = sinon
        .stub(serverless.variables, 'populateVariable').returns('my stage is dev');

      const newProperty = serverless.variables
        .populateProperty(property);
      expect(overwriteStub.called).to.equal(true);
lib/plugins/aws/deployFunction/index.js:43:      FunctionName: this.options.functionObj.name,
lib/plugins/aws/deployFunction/index.js:73:      FunctionName: this.options.functionObj.name,
lib/plugins/aws/invokeLocal/index.js:84:      logGroupName: `/aws/lambda/${this.options.functionObj.name}`,
lib/plugins/aws/invokeLocal/index.js:89:      functionName: this.options.functionObj.name,
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:77:                "LogGroupName" : "/aws/lambda/${functionObject.name}"
lib/plugins/aws/deploy/compile/functions/index.js:52:    const FunctionName = functionObject.name;
lib/plugins/aws/invoke/index.js:53:      FunctionName: this.options.functionObj.name,
lib/plugins/aws/logs/index.js:30:    const lambdaName = this.serverless.service.getFunction(this.options.function).name;
lib/plugins/aws/info/index.js:63:            functionInfo.name = functionInfo.arn.substring(x.OutputValue.lastIndexOf(':') + 1);
lib/plugins/aws/info/index.js:196:        functionsMessage = functionsMessage.concat(`\n  ${f.name}: ${f.arn}`);
lib/plugins/package/lib/packageService.js:29:    return `${functionObject.name}.zip`;
# 1.1.0 (02.11.2016)

* [Github Milestone](https://github.com/serverless/serverless/milestone/15)
* [Comparison since last release](https://github.com/serverless/serverless/compare/v1.0.3...v1.1.0)

## Future breaking changes
We will include the LogGroup for your Lambda function in the CloudFormation template in the future. This will break deployments to existing applications because the log group was already created. You will get a warning about this if you deploy currently. We will force this behaviour in a future release, for now you can set it through the `cfLogs: true` parameter in your provider config. This change will also limit the logging rights to only this LogGroup, which should have no impact on your environment. You can read more in [our docs](https://serverless.com/framework/docs/providers/aws/guide/functions#log-group-resources).

## Features
* [Rollback Support](https://serverless.com/framework/docs/providers/aws/cli-reference/rollback/) (#2495)
* [Log Groups in Cloudformation](https://serverless.com/framework/docs/providers/aws/guide/functions#log-group-resources) (#2520)
* [Allow Services without functions](https://github.com/serverless/serverless/pull/2499) (#2499)
* [Clean up S3 Deployment bucket only after successful deployment](https://github.com/serverless/serverless/pull/2564) (#2564)
* [Allow Inclusion after Exclusion using ! Globs](https://serverless.com/framework/docs/providers/aws/guide/packaging/) (#2266)
* [Version Pinning for Serverless Services to only deploy with specified versions](https://serverless.com/framework/docs/providers/aws/guide/version/) (#2505)
* [Invoke local plugin](https://serverless.com/framework/docs/providers/aws/cli-reference/invoke/) (#2533)
* [Plugin template](https://serverless.com/framework/docs/providers/aws/cli-reference/create/) (#2581)
* [Simple Plugins are now installable in subfolder of the service](https://serverless.com/framework/docs/providers/aws/guide/plugins#service-local-plugin) (#2581)

## Bugs
* Fix variable syntax fallback if the file doesn't exist (#2565)
* Fix overwriting undefined variables (#2541)
* Fix CF deployment issue (#2576)
* Correctly package symlinks (#2266)

## Other
* [Large documentation refactoring](https://serverless.com/framework/docs/) (#2527)

# 1.0.3 (21.10.2016)


~~~

#### 7. bash

~~~
sed -n 125,330p lib/classes/Utils.js; cat bin/serverless; grep -n -A75 "logStat" lib/classes/Utils.test.js
~~~

**Result 7**

~~~
exit code 0, 0.1s
    const fullFilesPaths = this.walkDirSync(srcDir);

    fullFilesPaths.forEach(fullFilePath => {
      const relativeFilePath = fullFilePath.replace(srcDir, '');
      fse.copySync(fullFilePath, path.join(destDir, relativeFilePath));
    });

    return;
  }

  generateShortId(length) {
    return Math.random().toString(36).substr(2, length);
  }

  findServicePath() {
    let servicePath = null;

    if (this.serverless.utils.fileExistsSync(path.join(process.cwd(), 'serverless.yml'))) {
      servicePath = process.cwd();
    } else if (this.serverless.utils.fileExistsSync(path.join(process.cwd(), 'serverless.yaml'))) {
      servicePath = process.cwd();
    }

    return servicePath;
  }

  logStat(serverless) {
    const log = (data) => {
      const writeKey = 'XXXX'; // TODO: Replace me before release
      const auth = `${writeKey}:`;

      return fetch('https://api.segment.io/v1/track', {
        headers: {
          Authorization: `Basic ${new Buffer(auth).toString('base64')}`,
          'content-type': 'application/json',
        },
        method: 'POST',
        timeout: '1000',
        body: JSON.stringify(data),
      })
        .then((response) => response.json())
        .then(() => BbPromise.resolve())
        .catch(() => BbPromise.resolve());
    };

    return new BbPromise((resolve) => {
      const serverlessDirPath = path.join(os.homedir(), '.serverless');
      const statsEnabledFilePath = path.join(serverlessDirPath, 'stats-enabled');
      const statsDisabledFilePath = path.join(serverlessDirPath, 'stats-disabled');

      if (this.fileExistsSync(statsDisabledFilePath)) {
        return resolve();
      }

      let userId = uuid.v1();

      if (!this.fileExistsSync(statsEnabledFilePath)) {
        this.writeFileSync(statsEnabledFilePath, userId);
      } else {
        userId = this.readFileSync(statsEnabledFilePath).toString();
      }

      // function related information retrieval
      const numberOfFunctions = _.size(serverless.service.functions);

      const memorySizeAndTimeoutPerFunction = [];
      if (numberOfFunctions) {
        _.forEach(serverless.service.functions, (func) => {
          const memorySize = Number(func.memorySize)
            || Number(this.serverless.service.provider.memorySize)
            || 1024;
          const timeout = Number(func.timeout)
            || Number(this.serverless.service.provider.timeout)
            || 6;

          const memorySizeAndTimeoutObject = {
            memorySize,
            timeout,
          };

          memorySizeAndTimeoutPerFunction.push(memorySizeAndTimeoutObject);
        });
      }

      // event related information retrieval
      const numberOfEventsPerType = [];
      const eventNamesPerFunction = [];
      if (numberOfFunctions) {
        _.forEach(serverless.service.functions, (func) => {
          if (func.events) {
            const funcEventsArray = [];

            func.events.forEach((event) => {
              const name = Object.keys(event)[0];
              funcEventsArray.push(name);

              const alreadyPresentEvent = _.find(numberOfEventsPerType, { name });
              if (alreadyPresentEvent) {
                alreadyPresentEvent.count++;
              } else {
                numberOfEventsPerType.push({
                  name,
                  count: 1,
                });
              }
            });

            eventNamesPerFunction.push(funcEventsArray);
          }
        });
      }

      let hasCustomResourcesDefined = false;
      // check if configuration in resources.Resources is defined
      if ((serverless.service.resources &&
        serverless.service.resources.Resources &&
        Object.keys(serverless.service.resources.Resources).length)) {
        hasCustomResourcesDefined = true;
      }
      // check if configuration in resources.Outputs is defined
      if ((serverless.service.resources &&
        serverless.service.resources.Outputs &&
        Object.keys(serverless.service.resources.Outputs).length)) {
        hasCustomResourcesDefined = true;
      }

      let hasCustomVariableSyntaxDefined = false;
      const defaultVariableSyntax = '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}';
      // check if the variableSyntax in the defaults section is defined
      if (serverless.service.defaults &&
        serverless.service.defaults.variableSyntax &&
        serverless.service.defaults.variableSyntax !== defaultVariableSyntax) {
        hasCustomVariableSyntaxDefined = true;
      }
      // check if the variableSyntax in the provider section is defined
      if (serverless.service.provider &&
        serverless.service.provider.variableSyntax &&
        serverless.service.provider.variableSyntax !== defaultVariableSyntax) {
        hasCustomVariableSyntaxDefined = true;
      }

      const data = {
        userId,
        event: 'framework_stat',
        properties: {
          version: 2,
          command: {
            name: serverless.processedInput.commands.join(' '),
            isRunInService: (!!serverless.config.servicePath),
          },
          service: {
            numberOfCustomPlugins: _.size(serverless.service.plugins),
            hasCustomResourcesDefined,
            hasVariablesInCustomSectionDefined: (!!serverless.service.custom),
            hasCustomVariableSyntaxDefined,
          },
          provider: {
            name: serverless.service.provider.name,
            runtime: serverless.service.provider.runtime,
            stage: serverless.service.provider.stage,
            region: serverless.service.provider.region,
          },
          functions: {
            numberOfFunctions,
            memorySizeAndTimeoutPerFunction,
          },
          events: {
            numberOfEvents: numberOfEventsPerType.length,
            numberOfEventsPerType,
            eventNamesPerFunction,
          },
          general: {
            userId,
            timestamp: (new Date()).getTime(),
            timezone: (new Date()).toString().match(/([A-Z]+[+-][0-9]+)/)[1],
            operatingSystem: process.platform,
            serverlessVersion: serverless.version,
            nodeJsVersion: process.version,
            isCISystem: process.env.CI || false,
          },
        },
      };

      return resolve(data);
    }).then((data) => {
      // only log the data if it's there
      if (data) log(data);
    });
  }
}

module.exports = Utils;
#!/usr/bin/env node

'use strict';

const BbPromise = require('bluebird');
const logError = require('../lib/classes/Error').logError;

process.on('unhandledRejection', (e) => logError(e));
process.noDeprecation = true;

(() => BbPromise.resolve().then(() => {
  // requiring here so that if anything went wrong,
  // during require, it will be caught.
  const Serverless = require('../lib/Serverless'); // eslint-disable-line global-require
  const serverless = new Serverless({
    interactive: typeof process.env.CI === 'undefined',
  });

  return serverless.init().then(() => serverless.run());
}).catch(e => logError(e)))();
278:  describe('#logStat()', () => {
279-    let serverlessDirPath;
280-    let homeDir;
281-
282-    beforeEach(() => {
283-      serverless.init();
284-
285-      // create a new tmpDir for the homeDir path
286-      const tmpDirPath = testUtils.getTmpDirPath();
287-      fse.mkdirsSync(tmpDirPath);
288-
289-      // save the homeDir so that we can reset this later on
290-      homeDir = os.homedir();
291-      process.env.HOME = tmpDirPath;
292-      process.env.HOMEPATH = tmpDirPath;
293-      process.env.USERPROFILE = tmpDirPath;
294-
295-      serverlessDirPath = path.join(os.homedir(), '.serverless');
296-    });
297-
298-    it('should resolve if a file called stats-disabled is present', () => {
299-      // create a stats-disabled file
300-      serverless.utils.writeFileSync(
301-        path.join(serverlessDirPath, 'stats-disabled'),
302-        'some content'
303-      );
304-
305:      return utils.logStat(serverless).then(() => {
306-        expect(fetchStub.calledOnce).to.equal(false);
307-      });
308-    });
309-
310-    it('should create a new file with a stats id if not found', () => {
311-      const statsFilePath = path.join(serverlessDirPath, 'stats-enabled');
312-
313:      return serverless.utils.logStat(serverless).then(() => {
314-        expect(fs.readFileSync(statsFilePath).toString().length).to.be.above(1);
315-      });
316-    });
317-
318-    it('should re-use an existing file which contains the stats id if found', () => {
319-      const statsFilePath = path.join(serverlessDirPath, 'stats-enabled');
320-      const statsId = 'some-id';
321-
322-      // create a new file with a stats id
323-      fse.ensureFileSync(statsFilePath);
324-      fs.writeFileSync(statsFilePath, statsId);
325-
326:      return serverless.utils.logStat(serverless).then(() => {
327-        expect(fs.readFileSync(statsFilePath).toString()).to.be.equal(statsId);
328-      });
329-    });
330-
331-    it('should send the gathered information', () => {
332-      serverless.service = {
333-        service: 'new-service',
334-        provider: {
335-          name: 'aws',
336-          runtime: 'nodejs4.3',
337-        },
338-        defaults: {
339-          stage: 'dev',
340-          region: 'us-east-1',
341-          variableSyntax: '\\${foo}',
342-        },
343-        plugins: [],
344-        functions: {
345-          functionOne: {
346-            events: [
347-              {
348-                http: {
349-                  path: 'foo',
350-                  method: 'GET',
351-                },
352-              },
353-              {
354-                s3: 'my.bucket',
355-              },
356-            ],
357-          },
358-          functionTwo: {
359-            memorySize: 16,
360-            timeout: 200,
361-            events: [
362-              {
363-                http: 'GET bar',
364-              },
365-              {
366-                sns: 'my-topic-name',
367-              },
368-            ],
369-          },
370-        },
371-        resources: {
372-          Resources: {
373-            foo: 'bar',
374-          },
375-        },
376-      };
377-
378:      return utils.logStat(serverless).then(() => {
379-        expect(fetchStub.calledOnce).to.equal(true);
380-        expect(fetchStub.args[0][0]).to.equal('https://api.segment.io/v1/track');
381-        expect(fetchStub.args[0][1].method).to.equal('POST');
382-        expect(fetchStub.args[0][1].timeout).to.equal('1000');
383-
384-        const parsedBody = JSON.parse(fetchStub.args[0][1].body);
385-
386-        expect(parsedBody.userId.length).to.be.at.least(1);
387-        // command property
388-        expect(parsedBody.properties.command
389-          .isRunInService).to.equal(false); // false because CWD is not a service
390-        // service property
391-        expect(parsedBody.properties.service.numberOfCustomPlugins).to.equal(0);
392-        expect(parsedBody.properties.service.hasCustomResourcesDefined).to.equal(true);
393-        expect(parsedBody.properties.service.hasVariablesInCustomSectionDefined).to.equal(false);
394-        expect(parsedBody.properties.service.hasCustomVariableSyntaxDefined).to.equal(true);
395-        // functions property
396-        expect(parsedBody.properties.functions.numberOfFunctions).to.equal(2);
397-        expect(parsedBody.properties.functions.memorySizeAndTimeoutPerFunction[0]
398-          .memorySize).to.equal(1024);
399-        expect(parsedBody.properties.functions.memorySizeAndTimeoutPerFunction[0]
400-          .timeout).to.equal(6);
401-        expect(parsedBody.properties.functions.memorySizeAndTimeoutPerFunction[1]
402-          .memorySize).to.equal(16);
403-        expect(parsedBody.properties.functions.memorySizeAndTimeoutPerFunction[1]
404-          .timeout).to.equal(200);
405-        // events property
406-        expect(parsedBody.properties.events.numberOfEvents).to.equal(3);
407-        expect(parsedBody.properties.events.numberOfEventsPerType[0].name).to.equal('http');
408-        expect(parsedBody.properties.events.numberOfEventsPerType[0].count).to.equal(2);
409-        expect(parsedBody.properties.events.numberOfEventsPerType[1].name).to.equal('s3');
410-        expect(parsedBody.properties.events.numberOfEventsPerType[1].count).to.equal(1);
411-        expect(parsedBody.properties.events.numberOfEventsPerType[2].name).to.equal('sns');
412-        expect(parsedBody.properties.events.numberOfEventsPerType[2].count).to.equal(1);
413-        expect(parsedBody.properties.events.eventNamesPerFunction[0][0]).to.equal('http');
414-        expect(parsedBody.properties.events.eventNamesPerFunction[0][1]).to.equal('s3');
415-        expect(parsedBody.properties.events.eventNamesPerFunction[1][0]).to.equal('http');
416-        expect(parsedBody.properties.events.eventNamesPerFunction[1][1]).to.equal('sns');
417-        // general property
418-        expect(parsedBody.properties.general.userId.length).to.be.at.least(1);
419-        expect(parsedBody.properties.general.timestamp).to.match(/[0-9]+/);
420-        expect(parsedBody.properties.general.timezone.length).to.be.at.least(1);
421-        expect(parsedBody.properties.general.operatingSystem.length).to.be.at.least(1);
422-        expect(parsedBody.properties.general.serverlessVersion).to.equal(serverlessVersion);
423-        expect(parsedBody.properties.general.nodeJsVersion.length).to.be.at.least(1);
424-      });
425-    });
426-
427-    afterEach(() => {
428-      // recover the homeDir
429-      process.env.HOME = homeDir;
430-      process.env.HOMEPATH = homeDir;
431-      process.env.USERPROFILE = homeDir;
432-    });
433-  });
434-});

~~~

#### 8. bash

~~~
sed -n 60,140p docs/providers/aws/guide/variables.md; cat tests/utils/index.js | head -60; node -v; node_modules/.bin/mocha tests/all -R dot 2>&1 | tail -40
~~~

**Result 8**

~~~
exit code 0, 9.1s

In the above example you're dynamically adding a prefix to the function names by referencing the `FUNC_PREFIX` env var. So you can easily change that prefix for all functions by changing the `FUNC_PREFIX` env var.

## Referencing CLI Options
To reference CLI options that you passed, use the `${opt:some_option}` syntax in your `serverless.yml` configuration file.

```yml
service: new-service
provider: aws
functions:
  hello:
      name: ${opt:stage}-hello
      handler: handler.hello
  world:
      name: ${opt:stage}-world
      handler: handler.world
```

In the above example, you're dynamically adding a prefix to the function names by referencing the `stage` option that you pass in the CLI when you run `serverless deploy --stage dev`. So when you deploy, the function name will always include the stage you're deploying to.

## Reference Variables in Other Files
To reference variables in other YAML or JSON files, use the `${file(./myFile.yml):someProperty}` syntax in your `serverless.yml` configuration file. This functionality is recursive, so you can go as deep in that file as you want. Here's an example:

```yml
# myCustomFile.yml
globalSchedule: rate(10 minutes)
```

```yml
# serverless.yml
service: new-service
provider: aws
custom: ${file(./myCustomFile.yml)} # You can reference the entire file
functions:
  hello:
      handler: handler.hello
      events:
        - schedule: ${file(./myCustomFile.yml):globalSchedule} # Or you can reference a specific property
  world:
      handler: handler.world
      events:
        - schedule: ${self:custom.globalSchedule} # This would also work in this case
```

In the above example, you're referencing the entire `myCustomFile.yml` file in the `custom` property. You need to pass the path relative to your service directory. You can also request specific properties in that file as shown in the `schedule` property. It's completely recursive and you can go as deep as you want.

## Multiple Configuration Files

Adding many custom resources to your `serverless.yml` file could bloat the whole file, so you can use the Serverless Variable syntax to split this up.

```yml
resources:
  Resources: ${file(cloudformation-resources.json)}
```

The corresponding resources which are defined inside the `cloudformation-resources.json` file will be resolved and loaded into the `Resources` section.

## Nesting Variable References
The Serverless variable system allows you to nest variable references within each other for ultimate flexibility. So you can reference certain variables based on other variables. Here's an example:

```yml
service: new-service
provider: aws
custom:
  myFlexibleArn: ${env:${opt:stage}_arn}

functions:
  hello:
      handler: handler.hello
```

In the above example, if you pass `dev` as a stage option, the framework will look for the `dev_arn` environment variable. If you pass `production`, the framework will look for `production_arn`, and so on. This allows you to creatively use multiple variables by using a certain naming pattern without having to update the values of these variables constantly. You can go as deep as you want in your nesting, and can reference variables at any level of nesting from any source (env, opt, self or file).

## Overwriting Variables
The Serverless framework gives you an intuitive way to reference multiple variables as a fallback strategy in case one of the variables is missing. This way you'll be able to use a default value from a certain source, if the variable from another source is missing.

For example, if you want to reference the stage you're deploying to, but you don't want to keep on providing the `stage` option in the CLI. What you can do in `serverless.yml` is:

```yml
service: new-service
provider:
'use strict';

const os = require('os');
const path = require('path');
const crypto = require('crypto');
const BbPromise = require('bluebird');
const fse = require('fs-extra');
const execSync = require('child_process').execSync;
const AWS = require('aws-sdk');
const Serverless = require('../../lib/Serverless');

const serverless = new Serverless();
serverless.init();
const serverlessExec = path.join(serverless.config.serverlessPath, '..', 'bin', 'serverless');

const getTmpDirPath = () => path.join(os.tmpdir(),
  'tmpdirs-serverless', 'serverless', crypto.randomBytes(8).toString('hex'));

const getTmpFilePath = (fileName) => path.join(getTmpDirPath(), fileName);

module.exports = {
  serverlessExec,
  getTmpDirPath,
  getTmpFilePath,

  createTestService: (templateName, testServiceDir) => {
    const serviceName = `service-${(new Date()).getTime().toString()}`;
    const tmpDir = path.join(os.tmpdir(),
      'tmpdirs-serverless',
      'integration-test-suite',
      crypto.randomBytes(8).toString('hex'));

    fse.mkdirsSync(tmpDir);
    process.chdir(tmpDir);

    // create a new Serverless service
    execSync(`${serverlessExec} create --template ${templateName}`, { stdio: 'inherit' });

    if (testServiceDir) {
      fse.copySync(testServiceDir, tmpDir, { clobber: true, preserveTimestamps: true });
    }

    execSync(`sed -i.bak s/${templateName}/${serviceName}/g serverless.yml`);

    process.env.TOPIC_1 = `${serviceName}-1`;
    process.env.TOPIC_2 = `${serviceName}-1`;

    // return the name of the CloudFormation stack
    return `${serviceName}-dev`;
  },

  createAndRemoveInBucket(bucketName) {
    const S3 = new AWS.S3({ region: 'us-east-1' });
    BbPromise.promisifyAll(S3, { suffix: 'Promised' });

    const params = {
      Bucket: bucketName,
      Key: 'object',
      Body: 'hello world',
    };
v16.20.2
CloudFormation - ROLLBACK_COMPLETE - AWS::CloudFormation::Stack - mocha
Serverless: Deployment failed!
․Serverless: Checking Stack update progress…
..
Serverless: Stack update finished…
․Serverless: Checking Stack update progress…
Unhandled rejection (<{"message":"Something went wrong."}>, no stack trace)
․Serverless: Checking Stack update progress…
..Serverless: Deployment failed!
․․․․․․․․Serverless: Creating Stack...
․Serverless: Creating Stack...
․Serverless: Updating Stack…
․Serverless: Updating Stack…
․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․{
    "testProp": "testValue"
}
--------------------------------------------------------------------
��-

  ․․․․․․․․․testtest․testtest․․․․․․Serverless: Getting all objects in S3 bucket…
․Serverless: Getting all objects in S3 bucket…
․Serverless: Removing objects in S3 bucket…
․Serverless: Removing objects in S3 bucket…
․․Serverless: Removing Stack…
․․Serverless: Creating Stack…
․Serverless: Creating Stack…
․․․․․․․․․․․․․․․․․․․․․․Serverless: Removing old service versions…
․․․Serverless: Uploading CloudFormation file to S3…
․․․․!Serverless: Uploading function .zip files to S3…
․․
  ․․․․․․․․․․․․․Serverless: Deprecation Notice: Starting with the next update, we will drop support for Lambda to implicitly create LogGroups. Please remove your log groups and set "provider.cfLogs: true", for CloudFormation to explicitly create them for you.
․Serverless: Deprecation Notice: Starting with the next update, we will drop support for Lambda to implicitly create LogGroups. Please remove your log groups and set "provider.cfLogs: true", for CloudFormation to explicitly create them for you.
․Serverless: Deprecation Notice: Starting with the next update, we will drop support for Lambda to implicitly create LogGroups. Please remove your log groups and set "provider.cfLogs: true", for CloudFormation to explicitly create them for you.
․Serverless: Deprecation Notice: Starting with the next update, we will drop support for Lambda to implicitly create LogGroups. Please remove your log groups and set "provider.cfLogs: true", for CloudFormation to explicitly create them for you.
․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․Serverless: Deploying function: first...
․․․․Serverless: Uploading function: first (25 B)…
Serverless: Successfully deployed function: first
․․․․․․․․․․․․․․․․․․․․․․․․
~~~

#### 9. edit

~~~
{
 "path": "lib/classes/Service.test.js",
 "old": "    it('should throw error if provider property is invalid', () => {",
 "new": "    const loadWithEvents = (events, provider) => {\n      new Utils().writeFileSync(path.join(tmpDirPath, 'serverless.yml'), YAML.dump({\n        service: 'service-name',\n        provider: provider || 'aws',\n        functions: { users: { handler: 'handlers/users/handler.users', events } },\n      }));\n\n      serviceInstance = new Service(new Serverless({ servicePath: tmpDirPath }));\n      return serviceInstance.load();\n    };\n\n    [\n      '${file(./handlers/users/config.yml):events}',\n      '${file(./events.yml)}',\n      '${self:custom.events}',\n      '${file(./${opt:stage}.yml):events, self:custom.events}',\n    ].forEach((variable) => {\n      it(`should not throw error if a function's events is the variable ${variable}`, () =>\n        loadWithEvents(variable).then(() => {\n          expect(serviceInstance.functions.users.events).to.equal(variable);\n          expect(serviceInstance.functions.users.name).to.equal('service-name-dev-users');\n        })\n      );\n    });\n\n    it(\"should respect a custom variableSyntax when checking a function's events\", () => {\n      const provider = { name: 'aws', variableSyntax: '\\\\${{([\\\\s\\\\S]+?)}}' };\n\n      return loadWithEvents('${{self:custom.events}}', provider)\n        .then(() => loadWithEvents('${self:custom.events}', provider))\n        .then(() => {\n          throw new Error('should have been rejected');\n        }, (e) => {\n          expect(e.name).to.equal('ServerlessError');\n        });\n    });\n\n    it(\"should throw error if a function's events is a string without a variable\", () =>\n      loadWithEvents('schedule').then(() => {\n        throw new Error('should have been rejected');\n      }, (e) => {\n        expect(e.name).to.equal('ServerlessError');\n        expect(e.message).to.equal('Events for \"users\" must be an array, not an string');\n      })\n    );\n\n    it('should throw error if provider property is invalid', () => {"
}
~~~

**Result 9**

~~~
Edited lib/classes/Service.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "lib/classes/Service.test.js",
 "old": "  describe('#update()', () => {",
 "new": "  describe('#validate()', () => {\n    let serviceInstance;\n\n    beforeEach(() => {\n      serviceInstance = new Service(new Serverless());\n    });\n\n    it('should pass if there are no functions or all events are arrays', () => {\n      serviceInstance.validate();\n      serviceInstance.functions = { a: { events: [] }, b: { events: [{ http: 'GET b' }] } };\n      serviceInstance.validate();\n      expect(serviceInstance.functions.b.events).to.deep.equal([{ http: 'GET b' }]);\n    });\n\n    it('should default missing and empty events to an empty array', () => {\n      serviceInstance.functions = { a: {}, b: { events: null } };\n      serviceInstance.validate();\n      expect(serviceInstance.functions).to.deep.equal({ a: { events: [] }, b: { events: [] } });\n    });\n\n    [{}, 'schedule', '${self:custom.events}', 1, undefined].forEach((events) => {\n      it(`should throw error if events is ${JSON.stringify(events)}`, () => {\n        serviceInstance.functions = { a: { events } };\n        expect(() => serviceInstance.validate())\n          .to.throw(`Events for \"a\" must be an array, not an ${typeof events}`);\n      });\n    });\n  });\n\n  describe('#update()', () => {"
}
~~~

**Result 10**

~~~
Edited lib/classes/Service.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "lib/Serverless.test.js",
 "old": "      serverless.processedInput.commands = ['help'];\n      serverless.run().then(() => done());\n    });\n",
 "new": "      serverless.processedInput.commands = ['help'];\n      serverless.run().then(() => done());\n    });\n\n    describe('when function events are kept in a separate file', () => {\n      let instance;\n\n      const runWithConfig = (config) => {\n        const utils = new Utils();\n        const servicePath = testUtils.getTmpDirPath();\n        utils.writeFileSync(path.join(servicePath, 'serverless.yml'), YAML.dump({\n          service: 'new-service',\n          provider: 'aws',\n          functions: {\n            users: {\n              handler: 'handlers/users/handler.users',\n              events: '${file(./handlers/users/config.yml):events}',\n            },\n          },\n        }));\n        if (config) {\n          utils.writeFileSync(path.join(servicePath, 'handlers/users/config.yml'),\n            YAML.dump(config));\n        }\n\n        instance = new Serverless({ servicePath });\n        instance.utils.logStat = () => Promise.resolve();\n        return instance.init().then(() => {\n          instance.processedInput = { commands: ['test'], options: {} };\n          instance.cli.displayHelp = () => false;\n          instance.pluginManager.validateCommand = () => {};\n          instance.pluginManager.run = () => 'ran';\n          return instance.run();\n        });\n      };\n\n      it('should load the events', () => {\n        const events = [{ http: { path: 'users', method: 'get' } }, { schedule: 'rate(1 hour)' }];\n        return runWithConfig({ events }).then((result) => {\n          expect(result).to.equal('ran');\n          expect(instance.service.functions.users.events).to.deep.equal(events);\n        });\n      });\n\n      it('should default to no events if they are empty', () =>\n        runWithConfig({ events: null }).then(() => {\n          expect(instance.service.functions.users.events).to.deep.equal([]);\n        })\n      );\n\n      [\n        { name: 'are not an array', config: { events: { http: 'GET users' } }, type: 'object' },\n        { name: 'can not be found', config: null, type: 'undefined' },\n      ].forEach((test) => {\n        it(`should throw an error if they ${test.name}`, () =>\n          runWithConfig(test.config).then(() => {\n            throw new Error('should have been rejected');\n          }, (e) => {\n            expect(e.name).to.equal('ServerlessError');\n            expect(e.message)\n              .to.equal(`Events for \"users\" must be an array, not an ${test.type}`);\n          })\n        );\n      });\n    });\n"
}
~~~

**Result 11**

~~~
Edited lib/Serverless.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
node_modules/.bin/mocha lib/Serverless.test.js lib/classes/Service.test.js -R dot 2>&1 | grep -A200 passing | grep -v "   at " | head -90
~~~

**Result 12**

~~~
exit code 0, 1.2s
  28 passing (198ms)
  2 failing

  1) Serverless #run() should resolve if help is displayed or no commands are entered:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/lib/Serverless.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/Serverless.js
  - /testbed/lib/Serverless.test.js

  2) Serverless #run() "before each" hook for "should set the provider object in the provider object":
     TypeError: Cannot read properties of undefined (reading 'call')




~~~

**Assistant**

~~~
The `testPlugin` failure comes from an existing test whose promise is never awaited, so it isn't related to this issue. Next is the fix.
~~~

#### 13. edit

~~~
{
 "path": "lib/classes/Service.js",
 "old": "          if (!_.isArray(functionObj.events)) {\n            throw new SError(`Events for \"${functionName}\" must be an array,` +\n                             ` not an ${typeof functionObj.events}`);\n          }\n",
 "new": "          // variables are populated later on, their values are checked in validate()\n          if (!this.containsVariable(functionObj.events)) {\n            this.validateEvents(functionName);\n          }\n"
}
~~~

**Result 13**

~~~
Edited lib/classes/Service.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "lib/classes/Service.js",
 "old": "  update(data) {",
 "new": "  // validates the service once all the variables are populated\n  validate() {\n    _.forEach(this.functions, (functionParam, functionName) => {\n      const functionObj = functionParam;\n      // an undefined value means that a variable could not be resolved, so it's not defaulted\n      if (!_.has(functionObj, 'events') || functionObj.events === null) {\n        functionObj.events = [];\n      }\n      this.validateEvents(functionName);\n    });\n  }\n\n  validateEvents(functionName) {\n    const events = this.functions[functionName].events;\n    if (!_.isArray(events)) {\n      throw new SError(`Events for \"${functionName}\" must be an array,` +\n                       ` not an ${typeof events}`);\n    }\n  }\n\n  containsVariable(value) {\n    return typeof value === 'string' && RegExp(this.defaults.variableSyntax).test(value);\n  }\n\n  update(data) {"
}
~~~

**Result 14**

~~~
Edited lib/classes/Service.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "lib/Serverless.js",
 "old": "    this.variables.populateService(this.pluginManager.cliOptions);\n",
 "new": "    this.variables.populateService(this.pluginManager.cliOptions);\n\n    // validate the service now that the values of the variables are known\n    this.service.validate();\n"
}
~~~

**Result 15**

~~~
Edited lib/Serverless.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "lib/classes/Utils.js",
 "old": "          if (func.events) {",
 "new": "          // events can still be an unpopulated variable at this point\n          if (_.isArray(func.events)) {"
}
~~~

**Result 16**

~~~
Edited lib/classes/Utils.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "docs/providers/aws/guide/variables.md",
 "old": "The corresponding resources which are defined inside the `cloudformation-resources.json` file will be resolved and loaded into the `Resources` section.\n",
 "new": "The corresponding resources which are defined inside the `cloudformation-resources.json` file will be resolved and loaded into the `Resources` section.\n\nThe same works for the `events` of a function, as long as the referenced value is an array:\n\n```yml\nfunctions:\n  users:\n    handler: handlers/users/handler.users\n    events: ${file(./handlers/users/config.yml):events}\n```\n"
}
~~~

**Result 17**

~~~
Edited docs/providers/aws/guide/variables.md (1 replacement(s)).
~~~

#### 18. bash

~~~
node_modules/.bin/eslint lib/Serverless.js lib/Serverless.test.js lib/classes
node_modules/.bin/mocha lib/Serverless.test.js -g "separate file" 2>&1 | tail -40
node_modules/.bin/mocha lib/classes/Service.test.js lib/classes/Utils.test.js lib/classes/Variables.test.js -R dot 2>&1 | grep -A60 passing
node_modules/.bin/mocha tests/all -R spec > /tmp/o 2>&1; echo exit $?; grep -a -A60 "passing" /tmp/o | head -80; tail -5 /tmp/o
d=$(mktemp -d); mkdir -p $d/handlers/users; cd $d
printf 'service: s\nprovider: aws\nfunctions:\n  users:\n    handler: handlers/users/handler.users\n    events: ${file(./handlers/users/config.yml):events}\n' > serverless.yml
printf 'events:\n  - http: GET users\n' > handlers/users/config.yml
printf 'module.exports.users=(e,c,cb)=>cb(null,{ok:1})' > handlers/users/handler.js
/testbed/bin/serverless deploy --noDeploy 2>&1 | head -30; grep -c ApiGateway .serverless/*.json
rm handlers/users/config.yml; /testbed/bin/serverless deploy --noDeploy 2>&1 | head; cd /testbed; git status --short
~~~

**Result 18**

~~~
exit code 0, 15.5s
(node:420) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:420) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:420) Warning: Accessing non-existent property 'which' of module exports inside circular dependency


  Serverless
    #run()
      when function events are kept in a separate file
        ✓ should load the events (45ms)
        ✓ should default to no events if they are empty
        ✓ should throw an error if they are not an array
        ✓ should throw an error if they can not be found


  4 passing (216ms)

  98 passing (263ms)
  1 failing

  1) Utils "before each" hook:
     Uncaught ServerlessError: Provider "invalid" is not supported. Valid values for provider are: aws, azure, google, ibm. Please provide one of those values to the "provider" property in serverless.yml.
      at lib/classes/Service.js:86:17



exit 0
            ✓ should resolve if path is not given
          #invokeLocal()
            ✓ should call invokeLocalNodeJs when no runtime is set
            ✓ throw error when using runtime other than Node.js
          #invokeLocalNodeJs()

  Error --------------------------------------------------

     ServerlessError: ServerlessError: AWS provider credentials
     not found. You can find more info on how to set up provider
     credentials in our docs here: https://git.io/vXsdd

     For debugging logs, run again after setting SLS_DEBUG env var.

  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues

     Please report this error. We think it might be a bug.

  Your Environment Information -----------------------------
     OS:                 linux
     Node Version:       16.20.2
     Serverless Version: 1.1.0

0

  Serverless Error ---------------------------------------

     Events for "users" must be an array, not an undefined

  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues

  Your Environment Information -----------------------------
 M docs/providers/aws/guide/variables.md
 M lib/Serverless.js
 M lib/Serverless.test.js
 M lib/classes/Service.js
 M lib/classes/Service.test.js
 M lib/classes/Utils.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
The suite noise needs comparing against an untouched copy. I'll also rerun the end-to-end check with dummy credentials.
~~~

#### 19. bash

~~~
{
 "command": "b=$(mktemp -d); git archive HEAD | tar x -C $b; ln -s /testbed/node_modules $b/node_modules\nrun(){ node_modules/.bin/mocha lib/classes/Service.test.js lib/classes/Utils.test.js lib/classes/Variables.test.js -R dot 2>&1 | grep -A6 passing; \nnode_modules/.bin/mocha tests/all -R spec > $1 2>&1; grep -ac \"✓\" $1; grep -aE \"^ +[0-9]+\\) \" $1; \n# remaining tests hidden by the early process exit\nnode_modules/.bin/mocha tests/all -g invokeLocalNodeJs -i -R spec > $1.rest 2>&1; grep -ac \"✓\" $1.rest; grep -aA15 \" passing\" $1.rest; }\necho BASE; (cd $b; run /tmp/base); echo NEW; run /tmp/new\nexport AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=y\nd=$(mktemp -d); mkdir -p $d/handlers/users; cd $d\nprintf 'service: s\\nprovider: aws\\nfunctions:\\n  users:\\n    handler: handlers/users/handler.users\\n    events: ${file(./handlers/users/config.yml):events}\\n' > serverless.yml\nprintf 'events:\\n  - http: GET users\\n' > handlers/users/config.yml\necho 'module.exports.users=1' > handlers/users/handler.js\n/testbed/bin/serverless deploy --noDeploy 2>&1 | head -12; grep -o 'AWS::ApiGateway::[A-Za-z]*' .serverless/*.json | sort | uniq -c\ncd /testbed; git status --short; rm -rf $b $d",
 "timeout_s": 180
}
~~~

**Result 19**

~~~
exit code 0, 34.6s
BASE
  85 passing (286ms)
  1 failing

  1) Utils "before each" hook:
     Uncaught ServerlessError: Provider "invalid" is not supported. Valid values for provider are: aws, azure, google, ibm. Please provide one of those values to the "provider" property in serverless.yml.
      at lib/classes/Service.js:86:17

551
      1) should resolve if help is displayed or no commands are entered
        2) should return the provider object
          3) "before each" hook
          4) should return ref to docs for missing credentials
          5) should upload the service artifact file to the S3 bucket
552
  552 passing (8s)
  5 failing

  1) Serverless #run() should resolve if help is displayed or no commands are entered:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /tmp/tmp.Vq4iapA6vt/lib/classes/PluginManager.js
- /tmp/tmp.Vq4iapA6vt/lib/Serverless.js
- /tmp/tmp.Vq4iapA6vt/lib/Serverless.test.js
- /tmp/tmp.Vq4iapA6vt/tests/all.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /tmp/tmp.Vq4iapA6vt/lib/classes/PluginManager.js
NEW
  98 passing (323ms)
  1 failing

  1) Utils "before each" hook:
     Uncaught ServerlessError: Provider "invalid" is not supported. Valid values for provider are: aws, azure, google, ibm. Please provide one of those values to the "provider" property in serverless.yml.
      at lib/classes/Service.js:86:17

530
      1) should resolve if help is displayed or no commands are entered
        2) "before each" hook for "should set the provider object in the provider object"
        3) "before each" hook for "should get the correct Serverless version"
            4) "before each" hook
            5) should return ref to docs for missing credentials
            6) should upload the service artifact file to the S3 bucket
26
  26 passing (2s)
  4 failing

  1) Serverless #run() should resolve if help is displayed or no commands are entered:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/lib/Serverless.test.js
- /testbed/tests/all.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js

  Error --------------------------------------------------

     ServerlessError: ServerlessError: getaddrinfo EAI_AGAIN
     cloudformation.us-east-1.amazonaws.com

     For debugging logs, run again after setting SLS_DEBUG env var.

  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues

 M docs/providers/aws/guide/variables.md
 M lib/Serverless.js
 M lib/Serverless.test.js
 M lib/classes/Service.js
 M lib/classes/Service.test.js
 M lib/classes/Utils.js
 M npm-shrinkwrap.json

~~~

**Solver note**

~~~
The count mismatch might come from my edits to the test files, since the stray rejection hits whichever test is running. I'm running the original tests against the fixed source to tell the two apart.


~~~

#### 20. bash

~~~
{
 "command": "b=$(mktemp -d); git archive HEAD | tar x -C $b; ln -s /testbed/node_modules $b/node_modules\ngo(){ for i in 1 2; do node_modules/.bin/mocha tests/all -g invokeLocalNodeJs -i -R spec > /tmp/r 2>&1; grep -aE \"^ +[0-9]+ (passing|failing)\" /tmp/r; grep -aE \"^ +[0-9]+\\) \" /tmp/r | head -12; done; }\ncd $b; echo BASE; go\ncp /testbed/lib/Serverless.js lib/; cp /testbed/lib/classes/{Service,Utils}.js lib/classes/; echo \"FIX+ORIG TESTS\"; go\ncp /testbed/lib/classes/Service.test.js lib/classes/; echo \"+Service.test\"; go; rm -rf $b",
 "timeout_s": 240
}
~~~

**Result 20**

~~~
exit code 0, 56.9s
BASE
  552 passing (8s)
  5 failing
      1) should resolve if help is displayed or no commands are entered
        2) should return the provider object
          3) "before each" hook
            4) should return ref to docs for missing credentials
            5) should upload the service artifact file to the S3 bucket
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
  4) AwsProvider #request() should return ref to docs for missing credentials:
  5) uploadArtifacts #uploadFunctions() should upload the service artifact file to the S3 bucket:
  552 passing (8s)
  5 failing
      1) should resolve if help is displayed or no commands are entered
        2) should return the provider object
          3) "before each" hook
            4) should return ref to docs for missing credentials
            5) should upload the service artifact file to the S3 bucket
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
  4) AwsProvider #request() should return ref to docs for missing credentials:
  5) uploadArtifacts #uploadFunctions() should upload the service artifact file to the S3 bucket:
FIX+ORIG TESTS
  552 passing (8s)
  5 failing
      1) should resolve if help is displayed or no commands are entered
        2) should return the provider object
          3) "before each" hook
            4) should return ref to docs for missing credentials
            5) should upload the service artifact file to the S3 bucket
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
  4) AwsProvider #request() should return ref to docs for missing credentials:
  5) uploadArtifacts #uploadFunctions() should upload the service artifact file to the S3 bucket:
  552 passing (8s)
  5 failing
      1) should resolve if help is displayed or no commands are entered
        2) should return the provider object
          3) "before each" hook
            4) should return ref to docs for missing credentials
            5) should upload the service artifact file to the S3 bucket
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
  4) AwsProvider #request() should return ref to docs for missing credentials:
  5) uploadArtifacts #uploadFunctions() should upload the service artifact file to the S3 bucket:
+Service.test
  565 passing (8s)
  5 failing
      1) should resolve if help is displayed or no commands are entered
        2) should return the provider object
          3) "before each" hook
            4) should return ref to docs for missing credentials
            5) should upload the service artifact file to the S3 bucket
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
  4) AwsProvider #request() should return ref to docs for missing credentials:
  5) uploadArtifacts #uploadFunctions() should upload the service artifact file to the S3 bucket:
  565 passing (8s)
  5 failing
      1) should resolve if help is displayed or no commands are entered
        2) should return the provider object
          3) "before each" hook
            4) should return ref to docs for missing credentials
            5) should upload the service artifact file to the S3 bucket
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
  4) AwsProvider #request() should return ref to docs for missing credentials:
  5) uploadArtifacts #uploadFunctions() should upload the service artifact file to the S3 bucket:

~~~

**Solver note**

~~~
The fix leaves the original suite unchanged at 552 passing and the same 5 failures, and the disruption came from where my tests sat in Serverless.test.js. I'm moving them ahead of the existing test that leaks a rejection.


~~~

#### 21. edit

~~~
{
 "path": "lib/Serverless.test.js",
 "old": "\n    describe('when function events are kept in a separate file', () => {\n      let instance;\n\n      const runWithConfig = (config) => {\n        const utils = new Utils();\n        const servicePath = testUtils.getTmpDirPath();\n        utils.writeFileSync(path.join(servicePath, 'serverless.yml'), YAML.dump({\n          service: 'new-service',\n          provider: 'aws',\n          functions: {\n            users: {\n              handler: 'handlers/users/handler.users',\n              events: '${file(./handlers/users/config.yml):events}',\n            },\n          },\n        }));\n        if (config) {\n          utils.writeFileSync(path.join(servicePath, 'handlers/users/config.yml'),\n            YAML.dump(config));\n        }\n\n        instance = new Serverless({ servicePath });\n        instance.utils.logStat = () => Promise.resolve();\n        return instance.init().then(() => {\n          instance.processedInput = { commands: ['test'], options: {} };\n          instance.cli.displayHelp = () => false;\n          instance.pluginManager.validateCommand = () => {};\n          instance.pluginManager.run = () => 'ran';\n          return instance.run();\n        });\n      };\n\n      it('should load the events', () => {\n        const events = [{ http: { path: 'users', method: 'get' } }, { schedule: 'rate(1 hour)' }];\n        return runWithConfig({ events }).then((result) => {\n          expect(result).to.equal('ran');\n          expect(instance.service.functions.users.events).to.deep.equal(events);\n        });\n      });\n\n      it('should default to no events if they are empty', () =>\n        runWithConfig({ events: null }).then(() => {\n          expect(instance.service.functions.users.events).to.deep.equal([]);\n        })\n      );\n\n      [\n        { name: 'are not an array', config: { events: { http: 'GET users' } }, type: 'object' },\n        { name: 'can not be found', config: null, type: 'undefined' },\n      ].forEach((test) => {\n        it(`should throw an error if they ${test.name}`, () =>\n          runWithConfig(test.config).then(() => {\n            throw new Error('should have been rejected');\n          }, (e) => {\n            expect(e.name).to.equal('ServerlessError');\n            expect(e.message)\n              .to.equal(`Events for \"users\" must be an array, not an ${test.type}`);\n          })\n        );\n      });\n    });\n",
 "new": ""
}
~~~

**Result 21**

~~~
Edited lib/Serverless.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "lib/Serverless.test.js",
 "old": "  describe('#init()', () => {",
 "new": "  describe('#run() with function events in a separate file', () => {\n    let instance;\n\n    const runWithConfig = (config) => {\n      const utils = new Utils();\n      const servicePath = testUtils.getTmpDirPath();\n      utils.writeFileSync(path.join(servicePath, 'serverless.yml'), YAML.dump({\n        service: 'new-service',\n        provider: 'aws',\n        functions: {\n          users: {\n            handler: 'handlers/users/handler.users',\n            events: '${file(./handlers/users/config.yml):events}',\n          },\n        },\n      }));\n      if (config) {\n        utils.writeFileSync(path.join(servicePath, 'handlers/users/config.yml'),\n          YAML.dump(config));\n      }\n\n      instance = new Serverless({ servicePath });\n      instance.utils.logStat = () => Promise.resolve();\n      return instance.init().then(() => {\n        instance.processedInput = { commands: ['test'], options: {} };\n        instance.cli.displayHelp = () => false;\n        instance.pluginManager.validateCommand = () => {};\n        instance.pluginManager.run = () => 'ran';\n        return instance.run();\n      });\n    };\n\n    it('should load the events', () => {\n      const events = [{ http: { path: 'users', method: 'get' } }, { schedule: 'rate(1 hour)' }];\n      return runWithConfig({ events }).then((result) => {\n        expect(result).to.equal('ran');\n        expect(instance.service.functions.users.events).to.deep.equal(events);\n      });\n    });\n\n    it('should default to no events if they are empty', () =>\n      runWithConfig({ events: null }).then(() => {\n        expect(instance.service.functions.users.events).to.deep.equal([]);\n      })\n    );\n\n    [\n      { name: 'are not an array', config: { events: { http: 'GET users' } }, type: 'object' },\n      { name: 'can not be found', config: null, type: 'undefined' },\n    ].forEach((test) => {\n      it(`should throw an error if they ${test.name}`, () =>\n        runWithConfig(test.config).then(() => {\n          throw new Error('should have been rejected');\n        }, (e) => {\n          expect(e.name).to.equal('ServerlessError');\n          expect(e.message)\n            .to.equal(`Events for \"users\" must be an array, not an ${test.type}`);\n        })\n      );\n    });\n  });\n\n  describe('#init()', () => {"
}
~~~

**Result 22**

~~~
Edited lib/Serverless.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
{
 "command": "node_modules/.bin/eslint lib/Serverless.js lib/Serverless.test.js lib/classes; node_modules/.bin/mocha tests/all -g invokeLocalNodeJs -i -R spec > /tmp/r 2>&1; grep -aE \"^ +[0-9]+ (passing|failing)\" /tmp/r; grep -aE \"^  [0-9]+\\) \" /tmp/r; git diff lib/Serverless.js lib/classes/Service.js lib/classes/Utils.js",
 "timeout_s": 120
}
~~~

**Result 23**

~~~
exit code 0, 11.4s
(node:1114) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:1114) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:1114) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  569 passing (8s)
  5 failing
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
  4) AwsProvider #request() should return ref to docs for missing credentials:
  5) uploadArtifacts #uploadFunctions() should upload the service artifact file to the S3 bucket:
diff --git a/lib/Serverless.js b/lib/Serverless.js
index 61675bad..d7559eb1 100644
--- a/lib/Serverless.js
+++ b/lib/Serverless.js
@@ -84,6 +84,9 @@ class Serverless {
     // (https://github.com/serverless/serverless/issues/2041)
     this.variables.populateService(this.pluginManager.cliOptions);

+    // validate the service now that the values of the variables are known
+    this.service.validate();
+
     // trigger the plugin lifecycle when there's something which should be processed
     return this.pluginManager.run(this.processedInput.commands);
   }
diff --git a/lib/classes/Service.js b/lib/classes/Service.js
index 9cff995f..7ccb7e47 100644
--- a/lib/classes/Service.js
+++ b/lib/classes/Service.js
@@ -152,9 +152,9 @@ class Service {
           if (!functionObj.events) {
             that.functions[functionName].events = [];
           }
-          if (!_.isArray(functionObj.events)) {
-            throw new SError(`Events for "${functionName}" must be an array,` +
-                             ` not an ${typeof functionObj.events}`);
+          // variables are populated later on, their values are checked in validate()
+          if (!this.containsVariable(functionObj.events)) {
+            this.validateEvents(functionName);
           }

           if (!functionObj.name) {
@@ -167,6 +167,30 @@ class Service {
       });
   }

+  // validates the service once all the variables are populated
+  validate() {
+    _.forEach(this.functions, (functionParam, functionName) => {
+      const functionObj = functionParam;
+      // an undefined value means that a variable could not be resolved, so it's not defaulted
+      if (!_.has(functionObj, 'events') || functionObj.events === null) {
+        functionObj.events = [];
+      }
+      this.validateEvents(functionName);
+    });
+  }
+
+  validateEvents(functionName) {
+    const events = this.functions[functionName].events;
+    if (!_.isArray(events)) {
+      throw new SError(`Events for "${functionName}" must be an array,` +
+                       ` not an ${typeof events}`);
+    }
+  }
+
+  containsVariable(value) {
+    return typeof value === 'string' && RegExp(this.defaults.variableSyntax).test(value);
+  }
+
   update(data) {
     return _.merge(this, data);
   }
diff --git a/lib/classes/Utils.js b/lib/classes/Utils.js
index 13e6fe3e..8fcbd644 100644
--- a/lib/classes/Utils.js
+++ b/lib/classes/Utils.js
@@ -211,7 +211,8 @@ class Utils {
       const eventNamesPerFunction = [];
       if (numberOfFunctions) {
         _.forEach(serverless.service.functions, (func) => {
-          if (func.events) {
+          // events can still be an unpopulated variable at this point
+          if (_.isArray(func.events)) {
             const funcEventsArray = [];

             func.events.forEach((event) => {

~~~

**Assistant**

~~~
`events: ${file(./handlers/users/config.yml):events}` works again, and events that aren't an array are still rejected.

**Cause:** the "must be an array" check ran while `serverless.yml` was being loaded. Variables are only filled in later, so the check saw the raw `${file(...)}` text and rejected it.

**Fix**
- **While loading (`lib/classes/Service.js`):** `events` can now be text containing a variable, including with a custom `variableSyntax`. A plain string or an object still fails immediately with the same error.
- **After variables are filled in (`lib/Serverless.js`):** a new `service.validate()` checks the real value before any command runs.
    - Missing or empty (`null`) events become an empty list, as they do inline.
    - If the reference can't be resolved, for example because of a mistyped path, you get `Events for "users" must be an array, not an undefined`. Otherwise a deploy could silently drop the function's events.
- **Usage stats (`lib/classes/Utils.js`):** these are gathered before variables are filled in, so they now skip events that are still a variable instead of failing.
- **Docs:** I added this pattern to the AWS variables guide.

**Tests:** I added 17 tests covering loading, validation and the issue's own example, and they all pass. The full suite has the same 5 failures with and without my change. I left out `invokeLocalNodeJs` because it makes the test run exit early, even without this fix.

I couldn't check a real deploy, because even `deploy --noDeploy` contacts AWS and there's no network here. In that run, the issue's config got past validation and stopped only at the AWS call.

`npm-shrinkwrap.json` was already modified when I started, and I left it alone.
~~~

Session completed.
