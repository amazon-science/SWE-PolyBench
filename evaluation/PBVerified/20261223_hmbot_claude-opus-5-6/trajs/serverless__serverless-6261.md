# serverless__serverless-6261

Local evaluation result: resolved.

Submitted patch SHA-256: `f70f8f28160f39817ee66d08d60b255f6bcac8ba3411c9dd8160c8ab6b22eff0`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; cat lib/classes/PluginManager.js; grep -rn "localPath" --include=* -r lib docs README.md | grep -v node_modules | head -40; grep -n '"scripts"' -A25 package.json
~~~

**Result 1**

~~~
exit code 0, 0.4s
61f31b22e Merge pull request #6275 from floydnoel/patch-1
c67dec15f fix typo
9df878c77 Merge pull request #6265 from serverless/fix-branch-travis-configuration
'use strict';

const path = require('path');
const config = require('../utils/config');
const Module = require('module');
const BbPromise = require('bluebird');
const _ = require('lodash');
const crypto = require('crypto');
const updateNotifier = require('update-notifier');
const writeFile = require('../utils/fs/writeFile');
const getCacheFilePath = require('../utils/getCacheFilePath');
const serverlessConfigFileUtils = require('../utils/getServerlessConfigFile');
const getCommandSuggestion = require('../utils/getCommandSuggestion');

/**
 * @private
 * Error type to terminate the currently running hook chain successfully without
 * executing the rest of the current command's lifecycle chain.
 */
class TerminateHookChain extends Error {
  constructor(commands) {
    const commandChain = _.join(commands, ':');
    const message = `Terminating ${commandChain}`;

    super(message);
    this.message = message;
    this.name = 'TerminateHookChain';
  }
}

class PluginManager {
  constructor(serverless) {
    this.serverless = serverless;
    this.serverlessConfigFile = null;

    this.cliOptions = {};
    this.cliCommands = [];

    this.plugins = [];
    this.commands = {};
    this.aliases = {};
    this.hooks = {};
    this.deprecatedEvents = {};
  }

  loadConfigFile() {
    return serverlessConfigFileUtils
      .getServerlessConfigFile(this.serverless)
      .then((serverlessConfigFile) => {
        this.serverlessConfigFile = serverlessConfigFile;
        return;
      });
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
      if (_.isString(pluginInstance.provider)) {
        pluginProvider = pluginInstance.provider;
      } else if (_.isObject(pluginInstance.provider)) {
        pluginProvider = pluginInstance.provider.constructor.getProviderName();
      }
    }

    // ignore plugins that specify a different provider than the current one
    if (pluginProvider
      && (pluginProvider !== this.serverless.service.provider.name)) {
      return;
    }

    // don't load plugins twice
    if (this.plugins.some(plugin => plugin instanceof Plugin)) {
      this.serverless.cli.log(`WARNING: duplicate plugin ${Plugin.name} was not loaded\n`);
      return;
    }

    this.loadCommands(pluginInstance);
    this.loadHooks(pluginInstance);

    this.plugins.push(pluginInstance);
  }

  loadAllPlugins(servicePlugins) {
    this.loadCorePlugins();
    this.loadServicePlugins(servicePlugins);
    this.loadEnterprisePlugin();
  }

  loadPlugins(plugins) {
    plugins.forEach((plugin) => {
      try {
        const Plugin = require(plugin); // eslint-disable-line global-require

        this.addPlugin(Plugin);
      } catch (error) {
        if (this.cliCommands[0] === 'plugin') {
          return;
        }
        let errorMessage;
        if (error && error.code === 'MODULE_NOT_FOUND' && error.message.endsWith(`'${plugin}'`)) {
          // Plugin not installed
          errorMessage = [
            `Serverless plugin "${plugin}" not found.`,
            ' Make sure it\'s installed and listed in the "plugins" section',
            ' of your serverless config file.',
          ].join('');
        } else {
          // Plugin initialization error
          // Rethrow the original error in case we're in debug mode.
          if (process.env.SLS_DEBUG) {
            throw error;
          }
          errorMessage =
            `Serverless plugin "${plugin}" initialization errored: ${error.message}`;
        }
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
    // eslint-disable-next-line no-underscore-dangle
    module.paths = Module._nodeModulePaths(process.cwd());

    const pluginsObject = this.parsePluginsObject(servicePlugs);
    // we want to load plugins installed locally in the service
    if (pluginsObject.localPath) {
      module.paths.unshift(pluginsObject.localPath);
    }
    this.loadPlugins(pluginsObject.modules
      .filter(name => name !== '@serverless/enterprise-plugin'));
  }

  loadEnterprisePlugin() {
    if (config.getGlobalConfig().enterpriseDisabled) {
      return;
    }
    // `yarn global add` support, deps of deps are installed as deps
    module.paths.unshift(path.join(__dirname, '../../../../node_modules'));
    // `npm -i g` support, deps of deps are installed inside projects
    module.paths.unshift(path.join(__dirname, '../../node_modules'));
    this.loadPlugins(['@serverless/enterprise-plugin']);
    const sfePkgJson = require('@serverless/enterprise-plugin/package.json');

    if (this.serverless.enterpriseEnabled) {
      const updates = updateNotifier({ pkg: sfePkgJson, interval: 1 });
      if (updates.update) {
        this.serverless.cli.log('An updated version of Serverless Enterprise is available. ' +
                                'Please upgrade by running `npm i -g serverless`');
      }
    }
  }

  parsePluginsObject(servicePlugs) {
    let localPath = (this.serverless && this.serverless.config &&
      this.serverless.config.servicePath) &&
      path.join(this.serverless.config.servicePath
...[8845 characters omitted]...
vents) {
    return _.flatMap([].concat(events), (event) => this.hooks[event] || []);
  }

  invoke(commandsArray, allowEntryPoints) {
    const command = this.getCommand(commandsArray, allowEntryPoints);

    this.convertShortcutsIntoOptions(command);
    this.validateServerlessConfigDependency(command);
    this.assignDefaultOptions(command);
    this.validateOptions(command);

    const events = this.getEvents(command);
    const hooks = this.getHooks(events);

    if (process.env.SLS_DEBUG) {
      this.serverless.cli.log(`Invoke ${_.join(commandsArray, ':')}`);
      if (hooks.length === 0) {
        const warningMessage = 'Warning: The command you entered did not catch on any hooks';
        this.serverless.cli.log(warningMessage);
      }
    }

    return BbPromise.reduce(hooks, (__, hook) => hook.hook(), null)
    .catch(TerminateHookChain, () => {
      if (process.env.SLS_DEBUG) {
        this.serverless.cli.log(`Terminate ${_.join(commandsArray, ':')}`);
      }
      return BbPromise.resolve();
    });
  }

  /**
   * Invokes the given command and starts the command's lifecycle.
   * This method can be called by plugins directly to spawn a separate sub lifecycle.
   */
  spawn(commandsArray, options) {
    let commands = commandsArray;
    if (_.isString(commandsArray)) {
      commands = _.split(commandsArray, ':');
    }
    return this.invoke(commands, true)
    .then(() => {
      if (_.get(options, 'terminateLifecycleAfterExecution', false)) {
        return BbPromise.reject(new TerminateHookChain(commands));
      }
      return BbPromise.resolve();
    });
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

  /**
   * If the command has no use when operated in a working directory with no serverless
   * configuration file, throw an error
   */
  validateServerlessConfigDependency(command) {
    if ('configDependent' in command && command.configDependent) {
      if (!this.serverlessConfigFile) {
        throw new this.serverless.classes.Error(
          'This command can only be run in a Serverless service directory'
        );
      }
    }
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
        _.isString(value.customValidation.errorMessage) &&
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

    const serverlessConfigFileHash = crypto.createHash('sha256')
      .update(JSON.stringify(this.serverlessConfigFile)).digest('hex');
    cacheFile.validationHash = serverlessConfigFileHash;
    const cacheFilePath = getCacheFilePath(this.serverless.config.servicePath);

    return writeFile(cacheFilePath, cacheFile);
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

  asyncPluginInit() {
    return BbPromise.map(this.plugins, plugin => (plugin.asyncInit && plugin.asyncInit()));
  }
}

module.exports = PluginManager;
lib/plugins/package/lib/packageService.js:32:          .parsePluginsObject(this.serverless.service.plugins).localPath;
lib/plugins/package/lib/packageService.js:33:        const localPathExcludes = pluginsLocalPath ? [pluginsLocalPath] : [];
lib/plugins/package/lib/packageService.js:44:          localPathExcludes,
lib/plugins/package/lib/packageService.test.js:96:    it('should exclude plugins localPath defaults', () => {
lib/plugins/package/lib/packageService.test.js:97:      const localPath = './myplugins';
lib/plugins/package/lib/packageService.test.js:98:      serverless.service.plugins = { localPath };
lib/plugins/package/lib/packageService.test.js:103:            _.union(packagePlugin.defaultExcludes, [serverlessConfigFileName], [localPath])
lib/plugins/package/lib/packageService.test.js:108:    it('should not exclude plugins localPath if it is empty', () => {
lib/plugins/package/lib/packageService.test.js:109:      const localPath = '';
lib/plugins/package/lib/packageService.test.js:110:      serverless.service.plugins = { localPath };
lib/plugins/package/lib/packageService.test.js:120:    it('should not exclude plugins localPath if it is not a string', () => {
lib/plugins/package/lib/packageService.test.js:121:      const localPath = {};
lib/plugins/package/lib/packageService.test.js:122:      serverless.service.plugins = { localPath };
lib/plugins/package/lib/packageService.test.js:141:    it('should merge defaults with plugin localPath and excludes', () => {
lib/plugins/package/lib/packageService.test.js:142:      const localPath = './myplugins';
lib/plugins/package/lib/packageService.test.js:143:      serverless.service.plugins = { localPath };
lib/plugins/package/lib/packageService.test.js:153:            [serverlessConfigFileName], [localPath], packageExcludes)
lib/plugins/package/lib/packageService.test.js:158:    it('should merge defaults with plugin localPath package and func excludes', () => {
lib/plugins/package/lib/packageService.test.js:159:      const localPath = './myplugins';
lib/plugins/package/lib/packageService.test.js:160:      serverless.service.plugins = { localPath };
lib/plugins/package/lib/packageService.test.js:174:            [serverlessConfigFileName], [localPath], packageExcludes, funcExcludes)
lib/plugins/plugin/uninstall/uninstall.test.js:379:            localPath: 'test',
lib/plugins/plugin/uninstall/uninstall.test.js:395:                localPath: 'test',
lib/plugins/plugin/uninstall/uninstall.test.js:407:            localPath: 'test',
lib/plugins/plugin/uninstall/uninstall.test.js:421:              localPath: 'test',
lib/plugins/plugin/uninstall/uninstall.test.js:432:            localPath: 'test',
lib/plugins/plugin/uninstall/uninstall.test.js:445:              localPath: 'test',
lib/plugins/plugin/uninstall/uninstall.test.js:456:                  localPath: 'test',
lib/plugins/plugin/uninstall/uninstall.test.js:463:                  localPath: 'test',
lib/plugins/plugin/install/install.test.js:441:            localPath: 'test',
lib/plugins/plugin/install/install.test.js:454:                localPath: 'test',
lib/plugins/plugin/install/install.test.js:467:            localPath: 'test',
lib/plugins/plugin/install/install.test.js:478:                localPath: 'test',
lib/plugins/plugin/install/install.test.js:489:                    localPath: 'test',
lib/classes/PluginManager.js:151:    if (pluginsObject.localPath) {
lib/classes/PluginManager.js:152:      module.paths.unshift(pluginsObject.localPath);
lib/classes/PluginManager.js:179:    let localPath = (this.serverless && this.serverless.config &&
lib/classes/PluginManager.js:187:      localPath = servicePlugs.localPath &&
lib/classes/PluginManager.js:188:        _.isString(servicePlugs.localPath) ? servicePlugs.localPath : localPath;
lib/classes/PluginManager.js:194:    return { modules, localPath };
54:  "scripts": {
55-    "test": "mocha \"!(node_modules)/**/*.test.js\"",
56-    "test-isolated": "node scripts/test-isolated.js",
57-    "coverage": "nyc --reporter=lcov --reporter=html --reporter=text-summary npm test",
58-    "lint": "eslint . --cache",
59-    "lint:fix": "npm run lint -- --fix",
60-    "lint-updated": "pipe-git-updated --ext=js -- eslint --cache",
61-    "integration-test-run-package": "jest --maxWorkers=5 integration-package",
62-    "integration-test-run-basic": "jest --maxWorkers=5 integration-basic",
63-    "integration-test-run-all": "jest --maxWorkers=5 integration-all",
64-    "integration-test-cleanup": "node tests/utils/aws-cleanup.js",
65-    "postinstall": "node ./scripts/postinstall.js"
66-  },
67-  "mocha": {
68-    "reporter": "tests/mocha-reporter",
69-    "timeout": 5000
70-  },
71-  "jest": {
72-    "setupFilesAfterEnv": [
73-      "<rootDir>/tests/setup-tests.js"
74-    ],
75-    "testEnvironment": "node",
76-    "testRegex": "(\\.|/)(tests)\\.js$",
77-    "testRunner": "jest-circus/runner",
78-    "useStderr": true
79-  },

~~~

#### 2. bash

~~~
grep -n "describe(\|  it(\|localPath\|servicePath\|mockRequire\|mockery" lib/classes/PluginManager.test.js; git log --oneline -8 -- lib/classes/PluginManager.js; grep -rn "\.plugins\b" lib --include=*.js | grep -v test.js
~~~

**Result 2**

~~~
exit code 0, 0.4s
16:const mockRequire = require('mock-require');
31:describe('PluginManager', () => {
441:    pluginManager.serverless.config.servicePath = 'foo';
446:  describe('#constructor()', () => {
447:    it('should set the serverless instance', () => {
451:    it('should create an empty cliOptions object', () => {
455:    it('should create an empty cliCommands array', () => {
459:    it('should create an empty plugins array', () => {
463:    it('should create an empty commands object', () => {
468:  describe('#setCliOptions()', () => {
469:    it('should set the cliOptions object', () => {
477:  describe('#setCliCommands()', () => {
478:    it('should set the cliCommands array', () => {
486:  describe('#updateAutocompleteCacheFile()', () => {
497:      pluginManager.serverless.config = { servicePath: 'somePath' };
498:      const servicePath = pluginManager.serverless.config.servicePath;
499:      cacheFilePath = getCacheFilePath(servicePath);
507:    it('should update autocomplete cache file', () => {
544:  describe('#convertShortcutsIntoOptions()', () => {
545:    it('should convert shortcuts into options when a one level deep command matches', () => {
563:    it('should not convert shortcuts into options when the shortcut is not given', () => {
580:  describe('#addPlugin()', () => {
581:    it('should add a plugin instance to the plugins array', () => {
587:    it('should not load plugins twice', () => {
595:    it('should load two plugins that happen to have the same class name', () => {
617:    it('should load the plugin commands', () => {
623:    it('should skip service related plugins which not match the services provider', () => {
636:    it('should add service related plugins when provider property is the providers name', () => {
649:    it('should add service related plugins when provider propery is provider plugin', () => {
669:  describe('#loadPlugins()', () => {
671:      mockRequire('ServicePluginMock1', ServicePluginMock1);
672:      mockRequire('BrokenPluginMock', BrokenPluginMock);
675:    it('should throw an error when trying to load unknown plugin', () => {
682:    it('should log a warning when trying to load unknown plugin with help flag', () => {
694:    it('should throw an error when trying to load a broken plugin (without SLS_DEBUG)', () => {
701:    it('should forward any errors when trying to load a broken plugin (with SLS_DEBUG)', () => {
711:    it('should not throw error when running the plugin commands and given plugins does not exist',
722:      mockRequire.stop('ServicePluginMock1');
725:  describe('#asyncPluginInit()', () => {
726:    it('should call async init on plugins that have it', () => {
736:  describe('#loadAllPlugins()', () => {
738:      mockRequire('ServicePluginMock1', ServicePluginMock1);
739:      mockRequire('ServicePluginMock2', ServicePluginMock2);
740:      mockRequire('@serverless/enterprise-plugin', EnterprisePluginMock);
743:    it('should load only core plugins when no service plugins are given', () => {
752:    it('should load all plugins when service plugins are given', () => {
767:    it('should load all plugins in the correct order', () => {
789:      mockRequire.stop('ServicePluginMock1');
790:      mockRequire.stop('ServicePluginMock2');
791:      mockRequire.stop('@serverless/enterprise-plugin');
795:  describe('#loadCorePlugins()', () => {
796:    it('should load the Serverless core plugins', () => {
803:  describe('#loadServicePlugins()', () => {
805:      mockRequire('ServicePluginMock1', ServicePluginMock1);
806:      mockRequire('ServicePluginMock2', ServicePluginMock2);
809:    it('should load the service plugins', () => {
819:    it('should not error if plugins = null', () => {
825:    it('should not error if plugins = undefined', () => {
832:      mockRequire.stop('ServicePluginMock1');
833:      mockRequire.stop('ServicePluginMock2');
837:  describe('#parsePluginsObject()', () => {
843:    it('should parse array object', () => {
848:        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
852:    it('should parse plugins object', () => {
855:        localPath: './myplugins',
860:        localPath: servicePlugins.localPath,
864:    it('should parse plugins object if format is not correct', () => {
869:        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
873:    it('should parse plugins object if modules property is not an array', () => {
878:        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
882:    it('should parse plugins object if localPath is not correct', () => {
885:        localPath: {},
890:        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
895:  describe('command aliases', () => {
896:    describe('#getAliasCommandTarget', () => {
897:      it('should return an alias target', () => {
916:      it('should return undefined if alias does not exist', () => {
936:    describe('#createCommandAlias', () => {
937:      it('should create an alias for a command', () => {
956:      it('should fail if the alias already exists', () => {
971:      it('should fail if the alias overwrites a command', () => {
978:      it('should fail if the alias overwrites the very own command', () => {
987:  describe('#loadCommands()', () => {
988:    it('should load the plugin commands', () => {
995:    it('should merge plugin commands', () => {
1035:    it('should fail if there is already an alias for a command', () => {
1047:    it('should log the alias when SLS_DEBUG is set', () => {
1057:  describe('#loadHooks()', () => {
1074:    it('should replace deprecated events with the new ones', () => {
1086:    it('should log a debug message about deprecated when using SLS_DEBUG', () => {
1094:  describe('#getEvents()', () => {
1099:    it('should get all the matching events for a root level command in the correct order', () => {
1111:    it('should get all the matching events for a nested level command in the correct order', () => {
1124:  describe('#getHooks()', () => {
1129:    it('should get hooks for an event with some registered', () => {
1133:    it('should have the plugin name and function on the hook', () => {
1139:    it('should not get hooks for an event that does not have any', () => {
1143:    it('should accept a single event in place of an array', () => {
1148:  describe('#getPlugins()', () => {
1150:      mockRequire('ServicePluginMock1', ServicePluginMock1);
1151:      mockRequire('ServicePluginMock2', ServicePluginMock2);
1154:    it('should return all loaded plugins', () => {
1163:      mockRequire.stop('ServicePluginMock1');
1164:      mockRequire.stop('ServicePluginMock2');
1168:  describe('#validateCommand()', () => {
1169:    it('should find commands', () => {
1176:    it('should find container children commands', () => {
1183:    it('should throw on entrypoints', () => {
1190:    it('should throw on container', () => {
1198:  describe('#assignDefaultOptions()', () => {
1199:    it('should assign default values to empty options', () => {
1217:    it('should not assign default values to non-empty options', () => {
1237:  describe('#validateServerlessConfigDependency()', () => {
1243:      serverlessInstance.config.servicePath = 'my-service';
1247:    it('should continue loading if the configDependent property is absent', () => {
1259:    it('should load if the configDependent property is false and config is null', () => {
1273:    it('should throw an error if configDependent is true and no config is found', () => {
1287:    it('should throw an error if configDependent is true and config is an empty string', () => {
1301:    it('should load if the configDependent property is true and config exists', () => {
1303:        servicePath: 'foo',
1318:  describe('#validateOptions()', () => {
1319:    it('should throw an error if a required option is not set', () => {
1345:    it('should throw an error if a customValidation is not met', () => {
1365:    it('should succeeds if a custom regex matches in a plain commands object', () => {
1386:  describe('#run()', () => {
1387:    it('should throw an error when the given command is not available', () => {
1395:    it('should throw an error when the given command is an entrypoint', () => {
1403:    it('should throw an error when the given command is a container', () => {
1411:    it('should NOT throw an error when the given command is a child of a container', () => {
1419:    it('should throw an error when the given command is a child of an entrypoint', () => {
1427:    it('should show warning if in debug mode and the given command has no hooks', () => {
1448:    it('should run the hooks in the correct order', () => {
1495:    describe('when using a synchronous hook function', () => {
1500:      describe('when running a simple command', () => {
1501:        it('should run a simple command', () => {
1509:      describe('when running a nested command', () => {
1510:        it('should run the nested command', () => {
1519:    describe('when using a promise based hook function', () => {
1524:      describe('when running a simple command', () => {
1525:        it('should run the simple command', () => {
1533:      describe('when running a nested command', () => {
1534:        it('should run the nested command', () => {
1543:    describe('when using provider specific plugins', () => {
1554:      it('should load only the providers plugins (if the provider is specified)', () => {
1566:    it('should run commands with internal lifecycles', () => {
1581:  describe('#getCommands()', () => {
1582:    it('should hide entrypoints on any level and only return commands', () => {
1595:    it('should return aliases', () => {
1605:  describe('#getCommand()', () => {
1681:    it('should give a suggestion for an unknown command', (done) => {
1693:    it('should not give a suggestion for valid top level command', (done) => {
1706:  describe('#spawn()', () => {
1707:    it('should throw an error when the given command is not available', () => {
1715:    it('should show warning in debug mode and when the given command has no hooks', () => {
1739:    describe('when invoking a command', () => {
1740:      it('should succeed', () => {
1751:      it('should spawn nested commands', () => {
1762:      it('should terminate the hook chain if requested', () => {
1777:    describe('when invoking a container', () => {
1778:      it('should fail', () => {
1788:      it('should spawn nested commands', () => {
1800:    describe('when invoking an entrypoint', () => {
1801:      it('should succeed', () => {
1812:      it('should spawn nested entrypoints', () => {
1823:      describe('with string formatted syntax', () => {
1824:        it('should succeed', () => {
1833:        it('should spawn nested entrypoints', () => {
1845:    it('should spawn entrypoints with internal lifecycles', () => {
1860:  describe('Plugin / Load local plugins', () => {
1869:      pluginManager.serverless.config.servicePath = serviceDir;
1872:    it('should load plugins from .serverless_plugins', () => {
1881:    it('should load plugins from custom folder', () => {
1886:        localPath: path.join(serviceDir, 'serverless-plugins-custom'),
1895:    it('should load plugins from custom folder outside of serviceDir', () => {
1901:        localPath: serviceDir,
1920:  describe('Plugin / CLI integration', function () {
1951:    it('should expose a working integration between the CLI and the plugin system', () => {
1958:    it('should load plugins relatively to the working directory', () => {
970a1cc3f refactor getServerlessConfigFile to simply accept a serverless object
94bf5a438 delint
2b8130337 `--config` option.
6135a1e14 fix yarn install of SFE integration
9e4621cb2 re add enterprise disable d sflag support
18befe012 remove unneeded eslint directive
82065121f lint
631a93962 fat fingers
lib/Serverless.js:74:      this.pluginManager.loadAllPlugins(this.service.plugins);
lib/plugins/package/lib/packageService.js:32:          .parsePluginsObject(this.serverless.service.plugins).localPath;
lib/plugins/plugin/uninstall/uninstall.js:91:          const isArrayPluginsObject = _.isArray(serverlessFileObj.plugins);
lib/plugins/plugin/uninstall/uninstall.js:93:            serverlessFileObj.plugins :
lib/plugins/plugin/uninstall/uninstall.js:94:            serverlessFileObj.plugins && serverlessFileObj.plugins.modules;
lib/plugins/plugin/uninstall/uninstall.js:102:                _.unset(serverlessFileObj.plugins, 'modules');
lib/plugins/plugin/uninstall/uninstall.js:115:          serverlessFilePath, _.isArray(serverlessFileObj.plugins) ?
lib/plugins/plugin/install/install.js:132:          const isArrayPluginsObject = checkIsArrayPluginsObject(newServerlessFileObj.plugins);
lib/plugins/plugin/install/install.js:134:          let plugins = isArrayPluginsObject ? newServerlessFileObj.plugins || [] :
lib/plugins/plugin/install/install.js:135:            newServerlessFileObj.plugins.modules;
lib/plugins/plugin/install/install.js:145:            newServerlessFileObj.plugins = plugins;
lib/plugins/plugin/install/install.js:147:            newServerlessFileObj.plugins.modules = plugins;
lib/plugins/plugin/install/install.js:158:            checkIsArrayPluginsObject(serverlessFileObj.plugins) ?
lib/classes/PluginManager.js:39:    this.plugins = [];
lib/classes/PluginManager.js:83:    if (this.plugins.some(plugin => plugin instanceof Plugin)) {
lib/classes/PluginManager.js:91:    this.plugins.push(pluginInstance);
lib/classes/PluginManager.js:139:      .readFileSync(path.join(pluginsDirectoryPath, 'Plugins.json')).plugins
lib/classes/PluginManager.js:420:    return this.plugins;
lib/classes/PluginManager.js:578:    return BbPromise.map(this.plugins, plugin => (plugin.asyncInit && plugin.asyncInit()));
lib/classes/Service.js:28:    this.plugins = [];
lib/classes/Service.js:108:    that.plugins = serverlessFile.plugins;
lib/classes/Utils.js:289:            numberOfCustomPlugins: _.size(service.plugins),

~~~

#### 3. bash

~~~
sed -n 1,30p lib/classes/PluginManager.test.js; sed -n 425,445p lib/classes/PluginManager.test.js; sed -n 665,895p lib/classes/PluginManager.test.js; sed -n 1858,2000p lib/classes/PluginManager.test.js; sed -n 174,200p lib/classes/PluginManager.js; node -v
~~~

**Result 3**

~~~
exit code 0, 0.3s
'use strict';

/* eslint-disable no-unused-expressions */

const chai = require('chai');
const overrideEnv = require('process-utils/override-env');
let PluginManager = require('../../lib/classes/PluginManager');
const Serverless = require('../../lib/Serverless');
const CLI = require('../../lib/classes/CLI');
const Create = require('../../lib/plugins/create/create');

const _ = require('lodash');
const path = require('path');
const fs = require('fs');
const fse = require('fs-extra');
const mockRequire = require('mock-require');
const os = require('os');
const sinon = require('sinon');
const proxyquire = require('proxyquire');
const BbPromise = require('bluebird');
const getCacheFilePath = require('../utils/getCacheFilePath');
const { execSync } = require('child_process');
const { installPlugin } = require('../../tests/utils/plugins');
const { getTmpDirPath } = require('../../tests/utils/fs');

chai.use(require('chai-as-promised'));
chai.use(require('sinon-chai'));

const expect = chai.expect;

        'untouched:untouched': this.untouched,
      };
    }

    deprecated() { return; }

    untouched() { return; }
  }

  let restoreEnv;

  beforeEach(() => {
    ({ restoreEnv } = overrideEnv({ whitelist: ['APPDATA', 'PATH'] }));
    serverless = new Serverless();
    serverless.cli = new CLI();
    pluginManager = new PluginManager(serverless);
    pluginManager.serverless.config.servicePath = 'foo';
  });

  afterEach(() => restoreEnv());

      expect(pluginManager.plugins[0]).to.be.an.instanceOf(Plugin);
    });
  });

  describe('#loadPlugins()', () => {
    beforeEach(() => {
      mockRequire('ServicePluginMock1', ServicePluginMock1);
      mockRequire('BrokenPluginMock', BrokenPluginMock);
    });

    it('should throw an error when trying to load unknown plugin', () => {
      const servicePlugins = ['ServicePluginMock3', 'ServicePluginMock1'];

      expect(() => pluginManager.loadPlugins(servicePlugins))
        .to.throw(serverless.classes.Error);
    });

    it('should log a warning when trying to load unknown plugin with help flag', () => {
      const consoleLogStub = sinon.stub(pluginManager.serverless.cli, 'log').returns();
      const servicePlugins = ['ServicePluginMock3', 'ServicePluginMock1'];

      pluginManager.setCliOptions({ help: true });
      pluginManager.loadPlugins(servicePlugins);

      expect(pluginManager.plugins
        .some(plugin => plugin instanceof ServicePluginMock1)).to.equal(true);
      expect(consoleLogStub.calledOnce).to.equal(true);
    });

    it('should throw an error when trying to load a broken plugin (without SLS_DEBUG)', () => {
      const servicePlugins = ['BrokenPluginMock'];

      expect(() => pluginManager.loadPlugins(servicePlugins))
        .to.throw(serverless.classes.Error);
    });

    it('should forward any errors when trying to load a broken plugin (with SLS_DEBUG)', () => {
      const servicePlugins = ['BrokenPluginMock'];

      return BbPromise.try(() => {
        _.set(process.env, 'SLS_DEBUG', '*');
        expect(() => pluginManager.loadPlugins(servicePlugins))
          .to.throw(/Broken plugin/);
      });
    });

    it('should not throw error when running the plugin commands and given plugins does not exist',
    () => {
      const servicePlugins = ['ServicePluginMock3'];
      const cliCommandsMock = ['plugin'];
      pluginManager.setCliCommands(cliCommandsMock);

      expect(() => pluginManager.loadPlugins(servicePlugins))
        .to.not.throw(serverless.classes.Error);
    });

    afterEach(() => {
      mockRequire.stop('ServicePluginMock1');
    });
  });
  describe('#asyncPluginInit()', () => {
    it('should call async init on plugins that have it', () => {
      const plugin1 = new ServicePluginMock1();
      plugin1.asyncInit = sinon.stub().returns(BbPromise.resolve());
      pluginManager.plugins = [plugin1];
      return pluginManager.asyncPluginInit().then(() => {
        expect(plugin1.asyncInit.calledOnce).to.equal(true);
      });
    });
  });

  describe('#loadAllPlugins()', () => {
    beforeEach(function () { // eslint-disable-line prefer-arrow-callback
      mockRequire('ServicePluginMock1', ServicePluginMock1);
      mockRequire('ServicePluginMock2', ServicePluginMock2);
      mockRequire('@serverless/enterprise-plugin', EnterprisePluginMock);
    });

    it('should load only core plugins when no service plugins are given', () => {
      // Note: We need the Create plugin for this test to pass
      pluginManager.loadAllPlugins();

      // note: this test will be refactored as the Create plugin will be moved
      // to another directory
      expect(pluginManager.plugins.length).to.be.above(0);
    });

    it('should load all plugins when service plugins are given', () => {
      const servicePlugins = ['ServicePluginMock1', 'ServicePluginMock2'];
      pluginManager.loadAllPlugins(servicePlugins);

      expect(pluginManager.plugins
        .some(plugin => plugin instanceof ServicePluginMock1)).to.equal(true);
      expect(pluginManager.plugins
        .some(plugin => plugin instanceof ServicePluginMock2)).to.equal(true);
      expect(pluginManager.plugins
        .some(plugin => plugin instanceof EnterprisePluginMock)).to.equal(true);
      // note: this test will be refactored as the Create plugin will be moved
      // to another directory
      expect(pluginManager.plugins.length).to.be.above(2);
    });

    it('should load all plugins in the correct order', () => {
      const servicePlugins = ['ServicePluginMock1', 'ServicePluginMock2'];

      // we need to mock it so that tests won't break when more core plugins are added later on
      // because we access the plugins array with an index which will change every time a new core
      // plugin will be added
      const loadCorePluginsMock = () => {
        pluginManager.addPlugin(Create);
      };

      // This is the exact same functionality like loadCorePlugins()
      loadCorePluginsMock();
      pluginManager.loadServicePlugins(servicePlugins);
      pluginManager.loadEnterprisePlugin();

      expect(pluginManager.plugins[0]).to.be.instanceof(Create);
      expect(pluginManager.plugins[1]).to.be.instanceof(ServicePluginMock1);
      expect(pluginManager.plugins[2]).to.be.instanceof(ServicePluginMock2);
      expect(pluginManager.plugins[3]).to.be.instanceof(EnterprisePluginMock);
    });

    afterEach(function () { // eslint-disable-line prefer-arrow-callback
      mockRequire.stop('ServicePluginMock1');
      mockRequire.stop('ServicePluginMock2');
      mockRequire.stop('@serverless/enterprise-plugin');
    });
  });

  describe('#loadCorePlugins()', () => {
    it('should load the Serverless core plugins', () => {
      pluginManager.loadCorePlugins();

      expect(pluginManager.plugins.length).to.be.above(0);
    });
  });

  describe('#loadServicePlugins()', () => {
    beforeEach(function () { // eslint-disable-line prefer-arrow-callback
      mockRequire('ServicePluginMock1', ServicePluginMock1);
      mockRequire('ServicePluginMock2', ServicePluginMock2);
    });

    it('should load the service plugins', () => {
      const servicePlugins = ['ServicePluginMock1', 'ServicePluginMock2'];
      pluginManager.loadServicePlugins(servicePlugins);

      expect(pluginManager.plugins
        .some(plugin => plugin instanceof ServicePluginMock1)).to.equal(true);
      expect(pluginManager.plugins
        .some(plugin => plugin instanceof ServicePluginMock2)).to.equal(true);
    });

    it('should not error if plugins = null', () => {
      // Happens when `plugins` property exists but is empty
      const servicePlugins = null;
      pluginManager.loadServicePlugins(servicePlugins);
    });

    it('should not error if plugins = undefined', () => {
      // Happens when `plugins` property does not exist
      const servicePlugins = undefined;
      pluginManager.loadServicePlugins(servicePlugins);
    });

    afterEach(function () { // eslint-disable-line prefer-arrow-callback
      mockRequire.stop('ServicePluginMock1');
      mockRequire.stop('ServicePluginMock2');
    });
  });

  describe('#parsePluginsObject()', () => {
    const parsePluginsObjectAndVerifyResult = (servicePlugins, expectedResult) => {
      const result = pluginManager.parsePluginsObject(servicePlugins);
      expect(result).to.deep.equal(expectedResult);
    };

    it('should parse array object', () => {
      const servicePlugins = ['ServicePluginMock1', 'ServicePluginMock2'];

      parsePluginsObjectAndVerifyResult(servicePlugins, {
        modules: servicePlugins,
        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
      });
    });

    it('should parse plugins object', () => {
      const servicePlugins = {
        modules: ['ServicePluginMock1', 'ServicePluginMock2'],
        localPath: './myplugins',
      };

      parsePluginsObjectAndVerifyResult(servicePlugins, {
        modules: servicePlugins.modules,
        localPath: servicePlugins.localPath,
      });
    });

    it('should parse plugins object if format is not correct', () => {
      const servicePlugins = {};

      parsePluginsObjectAndVerifyResult(servicePlugins, {
        modules: [],
        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
      });
    });

    it('should parse plugins object if modules property is not an array', () => {
      const servicePlugins = { modules: {} };

      parsePluginsObjectAndVerifyResult(servicePlugins, {
        modules: [],
        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
      });
    });

    it('should parse plugins object if localPath is not correct', () => {
      const servicePlugins = {
        modules: ['ServicePluginMock1', 'ServicePluginMock2'],
        localPath: {},
      };

      parsePluginsObjectAndVerifyResult(servicePlugins, {
        modules: servicePlugins.modules,
        localPath: path.join(serverless.config.servicePath, '.serverless_plugins'),
      });
    });
  });

  describe('command aliases', () => {
  });

  describe('Plugin / Load local plugins', () => {
    const cwd = process.cwd();
    let serviceDir;
    let tmpDir;
    beforeEach(function () { // eslint-disable-line prefer-arrow-callback
      tmpDir = getTmpDirPath();
      serviceDir = path.join(tmpDir, 'service');
      fse.mkdirsSync(serviceDir);
      process.chdir(serviceDir);
      pluginManager.serverless.config.servicePath = serviceDir;
    });

    it('should load plugins from .serverless_plugins', () => {
      const localPluginDir = path.join(serviceDir, '.serverless_plugins', 'local-plugin');
      installPlugin(localPluginDir, SynchronousPluginMock);

      pluginManager.loadServicePlugins(['local-plugin']);
      expect(pluginManager.plugins).to.satisfy(plugins =>
        plugins.some(plugin => plugin.constructor.name === 'SynchronousPluginMock'));
    });

    it('should load plugins from custom folder', () => {
      const localPluginDir = path.join(serviceDir, 'serverless-plugins-custom', 'local-plugin');
      installPlugin(localPluginDir, SynchronousPluginMock);

      pluginManager.loadServicePlugins({
        localPath: path.join(serviceDir, 'serverless-plugins-custom'),
        modules: ['local-plugin'],
      });
      // Had to use contructor.name because the class will be loaded via
      // require and the reference will not match with SynchronousPluginMock
      expect(pluginManager.plugins).to.satisfy(plugins =>
        plugins.some(plugin => plugin.constructor.name === 'SynchronousPluginMock'));
    });

    it('should load plugins from custom folder outside of serviceDir', () => {
      serviceDir = path.join(tmpDir, 'serverless-plugins-custom');
      const localPluginDir = path.join(serviceDir, 'local-plugin');
      installPlugin(localPluginDir, SynchronousPluginMock);

      pluginManager.loadServicePlugins({
        localPath: serviceDir,
        modules: ['local-plugin'],
      });
      // Had to use contructor.name because the class will be loaded via
      // require and the reference will not match with SynchronousPluginMock
      expect(pluginManager.plugins).to.satisfy(plugins => plugins.some(plugin =>
        plugin.constructor.name === 'SynchronousPluginMock'));
    });

    afterEach(function () { // eslint-disable-line prefer-arrow-callback
      process.chdir(cwd);
      try {
        fse.removeSync(tmpDir);
      } catch (e) {
        // Couldn't delete temporary file
      }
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
      return serverlessInstance.init().then(() => {
        // Cannot rely on shebang in severless.js to invoke script using NodeJS on Windows.
        const execPrefix = os.platform() === 'win32' ? 'node ' : '';
        serverlessExec = execPrefix + path.join(serverlessInstance.config.serverlessPath,
                '..', 'bin', 'serverless');
        const tmpDir = getTmpDirPath();
        serviceDir = path.join(tmpDir, 'service');
        fse.mkdirsSync(serviceDir);
        process.chdir(serviceDir);

        try {
          execSync(`${serverlessExec} create --template aws-nodejs`);
        } catch (error) {
          // Expose process output in case of crash
          process.stdout.write(error.stdout);
          process.stderr.write(error.stderr);
          throw error;
        }
      });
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
      installPlugin(localPluginDir, SynchronousPluginMock);
      installPlugin(parentPluginDir, PromisePluginMock);

      fs.appendFileSync(path.join(serviceDir, 'serverless.yml'),
        'plugins:\n  - local-plugin\n  - parent-plugin');

      const output = execSync(serverlessExec);
      const stringifiedOutput = (new Buffer(output, 'base64').toString());
      expect(stringifiedOutput).to.contain('SynchronousPluginMock');
      expect(stringifiedOutput).to.contain('PromisePluginMock');
    });

    afterEach(function () { // eslint-disable-line prefer-arrow-callback
      process.chdir(cwd);
      try {
        fse.removeSync(serviceDir);
      } catch (e) {
        // Couldn't delete temporary file
      }
    });
  });
});
      }
    }
  }

  parsePluginsObject(servicePlugs) {
    let localPath = (this.serverless && this.serverless.config &&
      this.serverless.config.servicePath) &&
      path.join(this.serverless.config.servicePath, '.serverless_plugins');
    let modules = [];

    if (_.isArray(servicePlugs)) {
      modules = servicePlugs;
    } else if (servicePlugs) {
      localPath = servicePlugs.localPath &&
        _.isString(servicePlugs.localPath) ? servicePlugs.localPath : localPath;
      if (_.isArray(servicePlugs.modules)) {
        modules = servicePlugs.modules;
      }
    }

    return { modules, localPath };
  }

  createCommandAlias(alias, command) {
    // Deny self overrides
    if (_.startsWith(command, alias)) {
      throw new this.serverless.classes
v16.20.2

~~~

#### 4. bash

~~~
grep -rln "serverless_plugins\|localPath" docs; sed -n 1,110p docs/providers/aws/guide/plugins.md; sed -n 20,60p lib/plugins/package/lib/packageService.js; cat lib/Serverless.js | sed -n 40,110p; grep -n "servicePath" -r lib/classes/*.js lib/utils | grep -v test; git status --short; grep -n "plugins" -r lib/classes/Service.js lib/classes/Utils.js lib/classes/CLI.js
~~~

**Result 4**

~~~
exit code 0, 0.6s
docs/providers/aws/guide/plugins.md
docs/providers/aws/guide/packaging.md
docs/providers/azure/guide/plugins.md
docs/providers/openwhisk/guide/plugins.md
docs/providers/google/guide/plugins.md
<!--
title: Serverless Framework - AWS Lambda Guide - Plugins
menuText: Plugins
menuOrder: 14
description: How to install and create Plugins to extend or overwrite the functionality of the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/guide/plugins)
<!-- DOCS-SITE-LINK:END -->

# Plugins

A Plugin is custom Javascript code that creates new or extends existing commands within the Serverless Framework.  The Serverless Framework is merely a group of Plugins that are provided in the core.  If you or your organization have a specific workflow, install a pre-written Plugin or write a plugin to customize the Framework to your needs.  External Plugins are written exactly the same way as the core Plugins.

- [How to create serverless plugins - Part 1](https://serverless.com/blog/writing-serverless-plugins/)
- [How to create serverless plugins - Part 2](https://serverless.com/blog/writing-serverless-plugins-2/)

## Installing Plugins

External Plugins are added on a per service basis and are not applied globally.  Make sure you are in your Service's root directory, then install the corresponding Plugin with the help of NPM:

```
npm install --save custom-serverless-plugin
```

We need to tell Serverless that we want to use the plugin inside our service. We do this by adding the name of the Plugin to the `plugins` section in the `serverless.yml` file.

```yml
# serverless.yml file

plugins:
  - custom-serverless-plugin
```
The `plugins` section supports two formats:

Array object:
```yml
plugins:
  - plugin1
  - plugin2
```

Enhanced plugins object:
```yml
plugins:
  localPath: './custom_serverless_plugins'
  modules:
    - plugin1
    - plugin2
```

Plugins might want to add extra information which should be accessible to Serverless. The `custom` section in the `serverless.yml` file is the place where you can add necessary configurations for your plugins (the plugins author / documentation will tell you if you need to add anything there):

```yml
plugins:
  - custom-serverless-plugin

custom:
  customkey: customvalue
```

## Service local plugin

If you are working on a plugin or have a plugin that is just designed for one project they can be loaded from the local folder. Local plugins can be added in the `plugins` array in `serverless.yml`.

By default local plugins can be added to the `.serverless_plugins` directory at the root of your service, and in the `plugins` array in `serverless.yml`.
```yml
plugins:
  - custom-serverless-plugin
```

Local plugins folder can be changed by enhancing `plugins` object:
```yml
plugins:
  localPath: './custom_serverless_plugins'
  modules:
    - custom-serverless-plugin
```
The `custom-serverless-plugin` will be loaded from the `custom_serverless_plugins` directory at the root of your service. If the `localPath` is not provided or empty `.serverless_plugins` directory will be taken as the `localPath`.

The plugin will be loaded based on being named `custom-serverless-plugin.js` or `custom-serverless-plugin\index.js` in the root of `localPath` folder (`.serverless_plugins` by default).

### Load Order

Keep in mind that the order you define your plugins matters. When Serverless loads all the core plugins and then the custom plugins in the order you've defined them.

```yml
# serverless.yml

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

  getIncludes(include) {
    const packageIncludes = this.serverless.service.package.include || [];
    return _.union(packageIncludes, include);
  },

  getExcludes(exclude, excludeLayers) {
    return serverlessConfigFileUtils
      .getServerlessConfigFilePath(this.serverless)
      .then(configFilePath => {
        const packageExcludes = this.serverless.service.package.exclude || [];
        // add local service plugins Path
        const pluginsLocalPath = this.serverless.pluginManager
          .parsePluginsObject(this.serverless.service.plugins).localPath;
        const localPathExcludes = pluginsLocalPath ? [pluginsLocalPath] : [];
        // add layer paths
        const layerExcludes = excludeLayers ? this.serverless.service.getAllLayers().map(
          (layer) => `${this.serverless.service.getLayer(layer).path}/**`) : [];
        // add defaults for exclude

        const serverlessConfigFileExclude = configFilePath ? [path.basename(configFilePath)] : [];

        return _.union(
          this.defaultExcludes,
          serverlessConfigFileExclude,
          localPathExcludes,
          packageExcludes,
          layerExcludes,
          exclude
        );
      });
  },

  packageService() {
    this.serverless.cli.log('Packaging service...');
    let shouldPackageService = false;
    const allFunctions = this.serverless.service.getAllFunctions();
    let packagePromises = _.map(allFunctions, functionName => {
      const functionObject = this.serverless.service.getFunction(functionName);
      functionObject.package = functionObject.package || {};
      if (functionObject.package.disable) {
        this.serverless.cli.log(`Packaging disabled for function: "${functionName}"`);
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
    // create an instanceId (can be e.g. used when a predictable random value is needed)
    this.instanceId = (new Date()).getTime().toString();

    // create a new CLI instance
    this.cli = new this.classes.CLI(this);

    // get an array of commands and options that should be processed
    this.processedInput = this.cli.processInput();

    // load config file
    return this.pluginManager.loadConfigFile().then(() => {
      // set the options and commands which were processed by the CLI
      this.pluginManager.setCliOptions(this.processedInput.options);
      this.pluginManager.setCliCommands(this.processedInput.commands);

      // Check if update is available
      updateNotifier({ pkg }).notify();

      return this.service.load(this.processedInput.options);
    }).then(() => {
      // load all plugins
      this.pluginManager.loadAllPlugins(this.service.plugins);
      return this.pluginManager.asyncPluginInit();
    }).then(() => {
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
    this.cli.suppressLogIfPrintCommand(this.processedInput);

    // make sure the command exists before doing anything else
    this.pluginManager.validateCommand(this.processedInput.commands);

    // populate variables after --help, otherwise help may fail to print
    // (https://github.com/serverless/serverless/issues/2041)
    return this.variables.populateService(this.pluginManager.cliOptions)
    .then(() => {
      // merge arrays after variables have been populated
      // (https://github.com/serverless/serverless/issues/3511)
      this.service.mergeArrays();

      // populate function names after variables are loaded in case functions were externalized
      // (https://github.com/serverless/serverless/issues/2997)
      this.service.setFunctionNames(this.processedInput.options);

      // validate the service configuration, now that variables are loaded
      this.service.validate();

lib/classes/PluginManager.js:180:      this.serverless.config.servicePath) &&
lib/classes/PluginManager.js:181:      path.join(this.serverless.config.servicePath, '.serverless_plugins');
lib/classes/PluginManager.js:551:    const cacheFilePath = getCacheFilePath(this.serverless.config.servicePath);
lib/classes/Service.js:42:    const servicePath = this.serverless.config.servicePath;
lib/classes/Service.js:46:    if (!servicePath) {
lib/classes/Utils.js:110:    let servicePath = null;
lib/classes/Utils.js:114:        servicePath = process.cwd();
lib/classes/Utils.js:119:      servicePath = process.cwd();
lib/classes/Utils.js:121:      servicePath = process.cwd();
lib/classes/Utils.js:123:      servicePath = process.cwd();
lib/classes/Utils.js:125:      servicePath = process.cwd();
lib/classes/Utils.js:128:    return servicePath;
lib/classes/Utils.js:286:            isRunInService: (!!serverless.config.servicePath),
lib/classes/Variables.js:618:      path.join(this.serverless.config.servicePath, referencedFileRelativePath));
lib/utils/getCacheFile.js:7:const getCacheFile = function (servicePath) {
lib/utils/getCacheFile.js:8:  const cacheFilePath = getCacheFilePath(servicePath);
lib/utils/getServerlessConfigFile.js:10:  const servicePath = serverless.config.servicePath || process.cwd();
lib/utils/getServerlessConfigFile.js:13:    const customPath = path.join(servicePath, serverless.processedInput.options.config);
lib/utils/getServerlessConfigFile.js:17:  const jsonPath = path.join(servicePath, 'serverless.json');
lib/utils/getServerlessConfigFile.js:18:  const ymlPath = path.join(servicePath, 'serverless.yml');
lib/utils/getServerlessConfigFile.js:19:  const yamlPath = path.join(servicePath, 'serverless.yaml');
lib/utils/getServerlessConfigFile.js:20:  const jsPath = path.join(servicePath, 'serverless.js');
lib/utils/getServerlessConfigFile.js:71:    serverless.processedInput.options.config} - ${serverless.config.servicePath}`);
lib/utils/downloadTemplateFromRepo.js:197:  const servicePath = path.join(process.cwd(), dirName);
lib/utils/downloadTemplateFromRepo.js:216:      copyDirContentsSync(directory, servicePath);
lib/utils/downloadTemplateFromRepo.js:220:    if (renamed) renameService(dirName, servicePath);
lib/utils/getCacheFilePath.js:8:  const servicePath = srvcPath || process.cwd();
lib/utils/getCacheFilePath.js:9:  const servicePathHash = crypto.createHash('sha256').update(servicePath).digest('hex');
lib/utils/getCacheFilePath.js:10:  return path.join(homedir, '.serverless', 'cache', servicePathHash, 'autocomplete.json');
lib/utils/renameService.js:11:function renameService(name, servicePath) {
lib/utils/renameService.js:12:  const serviceFile = path.join(servicePath, 'serverless.yml');
lib/utils/renameService.js:13:  const packageFile = path.join(servicePath, 'package.json');
lib/utils/renameService.js:18:      ` ${servicePath}`,
lib/utils/autocomplete.js:43:  const servicePath = process.cwd();
lib/utils/autocomplete.js:44:  return getServerlessConfigFile({ processedInput: { options: {} }, config: { servicePath } })
lib/utils/autocomplete.js:45:    .then((serverlessConfigFile) => getCacheFile(servicePath)
lib/utils/autocomplete.js:49:          return serverless.init().then(() => getCacheFile(servicePath));
 M Dockerfile
 M package-lock.json
lib/classes/Service.js:15:    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/plugins/print/print.js ##
lib/classes/Service.js:28:    this.plugins = [];
lib/classes/Service.js:29:    this.pluginsData = {};
lib/classes/Service.js:83:    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/plugins/print/print.js ##
lib/classes/Service.js:108:    that.plugins = serverlessFile.plugins;
lib/classes/Service.js:251:    this.pluginsData = _.merge(this.pluginsData, data);
lib/classes/Utils.js:21:const awsArnRegExs = require('../plugins/aws/utils/arnRegularExpressions');
lib/classes/Utils.js:289:            numberOfCustomPlugins: _.size(service.plugins),
lib/classes/CLI.js:18:  setLoadedPlugins(plugins) {
lib/classes/CLI.js:19:    this.loadedPlugins = plugins;
lib/classes/CLI.js:218:    // print all the installed plugins
lib/classes/CLI.js:225:      this.consoleLog('No plugins added yet');
lib/classes/CLI.js:264:    // sort plugins alphabetically

~~~

**Assistant**

~~~
The gap is in `loadPlugins`: `require('./…')` resolves against `lib/classes` rather than the service directory. I'll write the tests first and look at the sibling docs in the same step.
~~~

#### 5. edit

~~~
{
 "path": "lib/classes/PluginManager.test.js",
 "old": "        plugin.constructor.name === 'SynchronousPluginMock'));\n    });\n\n    afterEach(function () { // eslint-disable-line prefer-arrow-callback\n      process.chdir(cwd);\n      try {\n        fse.removeSync(tmpDir);",
 "new": "        plugin.constructor.name === 'SynchronousPluginMock'));\n    });\n\n    const getPluginNames = () => pluginManager.plugins.map(plugin => plugin.constructor.name);\n\n    it('should load plugins from a path relative to the service, next to named plugins', () => {\n      installPlugin(path.join(serviceDir, 'node_modules', 'plugin1'), PromisePluginMock);\n      installPlugin(path.join(serviceDir, 'src', 'foo', 'bar', 'plugin3'), SynchronousPluginMock);\n\n      pluginManager.loadServicePlugins(['plugin1', './src/foo/bar/plugin3']);\n      expect(getPluginNames()).to.deep.equal(['PromisePluginMock', 'SynchronousPluginMock']);\n    });\n\n    it('should load plugins from a relative path which points to a file', () => {\n      fse.outputFileSync(path.join(serviceDir, 'src', 'plugin3.js'),\n        'module.exports = class FilePlugin {};');\n\n      pluginManager.loadServicePlugins(['./src/plugin3.js']);\n      expect(getPluginNames()).to.deep.equal(['FilePlugin']);\n    });\n\n    it('should load plugins from a relative path outside of the service', () => {\n      installPlugin(path.join(tmpDir, 'shared', 'plugin3'), SynchronousPluginMock);\n\n      pluginManager.loadServicePlugins(['../shared/plugin3']);\n      expect(getPluginNames()).to.deep.equal(['SynchronousPluginMock']);\n    });\n\n    it('should resolve relative paths against the service and not against localPath', () => {\n      const localPath = path.join(serviceDir, 'serverless-plugins-custom');\n      installPlugin(path.join(localPath, 'plugin1'), PromisePluginMock);\n      installPlugin(path.join(serviceDir, 'src', 'plugin3'), SynchronousPluginMock);\n\n      pluginManager.loadServicePlugins({ localPath, modules: ['plugin1', './src/plugin3'] });\n      expect(getPluginNames()).to.deep.equal(['PromisePluginMock', 'SynchronousPluginMock']);\n    });\n\n    it('should resolve relative paths against the service and not the working directory', () => {\n      installPlugin(path.join(serviceDir, 'src', 'plugin3'), SynchronousPluginMock);\n      process.chdir(tmpDir);\n\n      pluginManager.loadServicePlugins(['./src/plugin3']);\n      expect(getPluginNames()).to.deep.equal(['SynchronousPluginMock']);\n    });\n\n    it('should report a plugin missing at a relative path as not found', () => {\n      expect(() => pluginManager.loadServicePlugins(['./src/missing']))\n        .to.throw(serverless.classes.Error, 'Serverless plugin \"./src/missing\" not found.');\n    });\n\n    it('should not report a missing dependency of a relative path plugin as not found', () => {\n      fse.outputFileSync(path.join(serviceDir, 'src', 'broken.js'),\n        'require(\"missing-dependency\");');\n\n      expect(() => pluginManager.loadServicePlugins(['./src/broken']))\n        .to.throw(serverless.classes.Error,\n          'Serverless plugin \"./src/broken\" initialization errored');\n    });\n\n    afterEach(function () { // eslint-disable-line prefer-arrow-callback\n      process.chdir(cwd);\n      try {\n        fse.removeSync(tmpDir);"
}
~~~

**Result 5**

~~~
Edited lib/classes/PluginManager.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
for p in azure openwhisk google aws; do echo "== $p"; grep -n "Enhanced plugins object" -B8 -A10 docs/providers/$p/guide/plugins.md; grep -n "localPath" docs/providers/$p/guide/plugins.md; done; grep -n localPath -B3 -A3 docs/providers/aws/guide/packaging.md; ls docs/providers/*/guide/plugins.md
~~~

**Result 6**

~~~
exit code 0, 0.7s
== azure
46-
47-Array object:
48-```yml
49-plugins:
50-  - plugin1
51-  - plugin2
52-```
53-
54:Enhanced plugins object:
55-```yml
56-plugins:
57-  localPath: './custom_serverless_plugins'
58-  modules:
59-    - plugin1
60-    - plugin2
61-```
62-
63-Plugins might want to add extra information which should be accessible to Serverless. The `custom` section in the `serverless.yml` file is the place where you can add necessary configurations for your plugins (the plugins author / documentation will tell you if you need to add anything there):
64-
57:  localPath: './custom_serverless_plugins'
86:  localPath: './custom_serverless_plugins'
90:The `custom-serverless-plugin` will be loaded from the `custom_serverless_plugins` directory at the root of your service. If the `localPath` is not provided or empty `.serverless_plugins` directory will be taken as the `localPath`.
92:The plugin will be loaded based on being named `custom-serverless-plugin.js` or `custom-serverless-plugin\index.js` in the root of `localPath` folder (`.serverless_plugins` by default).
== openwhisk
37-
38-Array object:
39-```yml
40-plugins:
41-  - plugin1
42-  - plugin2
43-```
44-
45:Enhanced plugins object:
46-```yml
47-plugins:
48-  localPath: './custom_serverless_plugins'
49-  modules:
50-    - plugin1
51-    - plugin2
52-```
53-
54-Plugins might want to add extra information which should be accessible to Serverless. The `custom` section in the `serverless.yml` file is the place where you can add necessary configurations for your plugins (the plugins author / documentation will tell you if you need to add anything there):
55-
48:  localPath: './custom_serverless_plugins'
77:  localPath: './custom_serverless_plugins'
81:The `custom-serverless-plugin` will be loaded from the `custom_serverless_plugins` directory at the root of your service. If the `localPath` is not provided or empty `.serverless_plugins` directory will be taken as the `localPath`.
83:The plugin will be loaded based on being named `custom-serverless-plugin.js` or `custom-serverless-plugin\index.js` in the root of `localPath` folder (`.serverless_plugins` by default).
== google
37-
38-Array object:
39-```yml
40-plugins:
41-  - plugin1
42-  - plugin2
43-```
44-
45:Enhanced plugins object:
46-```yml
47-plugins:
48-  localPath: './custom_serverless_plugins'
49-  modules:
50-    - plugin1
51-    - plugin2
52-```
53-
54-Plugins might want to add extra information which should be accessible to Serverless. The `custom` section in the `serverless.yml` file is the place where you can add necessary configurations for your plugins (the plugins author / documentation will tell you if you need to add anything there):
55-
48:  localPath: './custom_serverless_plugins'
77:  localPath: './custom_serverless_plugins'
81:The `custom-serverless-plugin` will be loaded from the `custom_serverless_plugins` directory at the root of your service. If the `localPath` is not provided or empty `.serverless_plugins` directory will be taken as the `localPath`.
83:The plugin will be loaded based on being named `custom-serverless-plugin.js` or `custom-serverless-plugin\index.js` in the root of `localPath` folder (`.serverless_plugins` by default).
== aws
37-
38-Array object:
39-```yml
40-plugins:
41-  - plugin1
42-  - plugin2
43-```
44-
45:Enhanced plugins object:
46-```yml
47-plugins:
48-  localPath: './custom_serverless_plugins'
49-  modules:
50-    - plugin1
51-    - plugin2
52-```
53-
54-Plugins might want to add extra information which should be accessible to Serverless. The `custom` section in the `serverless.yml` file is the place where you can add necessary configurations for your plugins (the plugins author / documentation will tell you if you need to add anything there):
55-
48:  localPath: './custom_serverless_plugins'
77:  localPath: './custom_serverless_plugins'
81:The `custom-serverless-plugin` will be loaded from the `custom_serverless_plugins` directory at the root of your service. If the `localPath` is not provided or empty `.serverless_plugins` directory will be taken as the `localPath`.
83:The plugin will be loaded based on being named `custom-serverless-plugin.js` or `custom-serverless-plugin\index.js` in the root of `localPath` folder (`.serverless_plugins` by default).
docs/providers/aws/guide/plugins.md
docs/providers/azure/guide/plugins.md
docs/providers/google/guide/plugins.md
docs/providers/openwhisk/guide/plugins.md

~~~

#### 7. bash

~~~
npx mocha lib/classes/PluginManager.test.js -g "Load local plugins|loadPlugins|loadServicePlugins" 2>&1 | tail -150 | cut -c1-220
~~~

**Result 7**

~~~
exit code 0, 3.7s
      ✓ should not report a missing dependency of a relative path plugin as not found


  12 passing (158ms)
  6 failing

  1) PluginManager
       Plugin / Load local plugins
         should load plugins from a path relative to the service, next to named plugins:
     Serverless plugin "./src/foo/bar/plugin3" initialization errored: Cannot find module './src/foo/bar/plugin3'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/classes/PluginManager.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/lib/cli/cli.js
- /testbed/node_modules/mocha/lib/cli/index.js
- /testbed/node_modules/mocha/bin/_mocha
  ServerlessError: Serverless plugin "./src/foo/bar/plugin3" initialization errored: Cannot find module './src/foo/bar/plugin3'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/classes/PluginManager.test.js
      at /testbed/lib/classes/PluginManager.js:128:17
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:101:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:154:10)
      at Context.<anonymous> (lib/classes/PluginManager.test.js:1916:21)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  2) PluginManager
       Plugin / Load local plugins
         should load plugins from a relative path which points to a file:
     Serverless plugin "./src/plugin3.js" initialization errored: Cannot find module './src/plugin3.js'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/classes/PluginManager.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/lib/cli/cli.js
- /testbed/node_modules/mocha/lib/cli/index.js
- /testbed/node_modules/mocha/bin/_mocha
  ServerlessError: Serverless plugin "./src/plugin3.js" initialization errored: Cannot find module './src/plugin3.js'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/classes/PluginManager.test.js
      at /testbed/lib/classes/PluginManager.js:128:17
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:101:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:154:10)
      at Context.<anonymous> (lib/classes/PluginManager.test.js:1924:21)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  3) PluginManager
       Plugin / Load local plugins
         should load plugins from a relative path outside of the service:
     Serverless plugin "../shared/plugin3" initialization errored: Cannot find module '../shared/plugin3'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/classes/PluginManager.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/lib/cli/cli.js
- /testbed/node_modules/mocha/lib/cli/index.js
- /testbed/node_modules/mocha/bin/_mocha
  ServerlessError: Serverless plugin "../shared/plugin3" initialization errored: Cannot find module '../shared/plugin3'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/classes/PluginManager.test.js
      at /testbed/lib/classes/PluginManager.js:128:17
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:101:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:154:10)
      at Context.<anonymous> (lib/classes/PluginManager.test.js:1931:21)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  4) PluginManager
       Plugin / Load local plugins
         should resolve relative paths against the service and not against localPath:
     Serverless plugin "./src/plugin3" initialization errored: Cannot find module './src/plugin3'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/classes/PluginManager.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/lib/cli/cli.js
- /testbed/node_modules/mocha/lib/cli/index.js
- /testbed/node_modules/mocha/bin/_mocha
  ServerlessError: Serverless plugin "./src/plugin3" initialization errored: Cannot find module './src/plugin3'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/classes/PluginManager.test.js
      at /testbed/lib/classes/PluginManager.js:128:17
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:101:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:154:10)
      at Context.<anonymous> (lib/classes/PluginManager.test.js:1940:21)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  5) PluginManager
       Plugin / Load local plugins
         should resolve relative paths against the service and not the working directory:
     Serverless plugin "./src/plugin3" initialization errored: Cannot find module './src/plugin3'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/classes/PluginManager.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
- /testbed/node_modules/mocha/lib/cli/options.js
- /testbed/node_modules/mocha/lib/cli/cli.js
- /testbed/node_modules/mocha/lib/cli/index.js
- /testbed/node_modules/mocha/bin/_mocha
  ServerlessError: Serverless plugin "./src/plugin3" initialization errored: Cannot find module './src/plugin3'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/classes/PluginManager.test.js
      at /testbed/lib/classes/PluginManager.js:128:17
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:101:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:154:10)
      at Context.<anonymous> (lib/classes/PluginManager.test.js:1948:21)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  6) PluginManager
       Plugin / Load local plugins
         should report a plugin missing at a relative path as not found:

      expected [Function] to throw error including 'Serverless plugin "./src/missing" not found.' but got 'Serverless plugin "./src/missing" initialization errored: Cannot find module \'./src/missing\'\nRequire stack:\n-
      + expected - actual

      -Serverless plugin "./src/missing" initialization errored: Cannot find module './src/missing'
      -Require stack:
      -- /testbed/lib/classes/PluginManager.js
      -- /testbed/lib/classes/PluginManager.test.js
      -- /testbed/node_modules/mocha/lib/mocha.js
      -- /testbed/node_modules/mocha/lib/cli/one-and-dones.js
      -- /testbed/node_modules/mocha/lib/cli/options.js
      -- /testbed/node_modules/mocha/lib/cli/cli.js
      -- /testbed/node_modules/mocha/lib/cli/index.js
      -- /testbed/node_modules/mocha/bin/_mocha
      +Serverless plugin "./src/missing" not found.

      at Context.<anonymous> (lib/classes/PluginManager.test.js:1954:18)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)




~~~

**Solver note**

~~~
The six new cases fail as the issue predicts, though the "not found" case has a second cause: Node 12+ adds a `Require stack` suffix that defeats the `endsWith` check. Next I'll make the fix and update the docs.


~~~

#### 8. edit

~~~
{
 "path": "lib/classes/PluginManager.js",
 "old": "  loadPlugins(plugins) {\n    plugins.forEach((plugin) => {\n      try {\n        const Plugin = require(plugin); // eslint-disable-line global-require\n",
 "new": "  /**\n   * Relative plugin paths (e.g. \"./src/plugin\") are relative to the service directory,\n   * everything else is left to the Node.js module resolution.\n   */\n  resolvePluginPath(plugin) {\n    return /^\\.\\.?(\\/|$)/.test(plugin) ?\n      path.join(this.serverless.config.servicePath, plugin) : plugin;\n  }\n\n  loadPlugins(plugins) {\n    plugins.forEach((plugin) => {\n      const pluginPath = this.resolvePluginPath(plugin);\n      try {\n        const Plugin = require(pluginPath); // eslint-disable-line global-require\n"
}
~~~

**Result 8**

~~~
Edited lib/classes/PluginManager.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "lib/classes/PluginManager.js",
 "old": "        if (error && error.code === 'MODULE_NOT_FOUND' && error.message.endsWith(`'${plugin}'`)) {",
 "new": "        // Node.js >= 12 appends the require stack on further lines of the message\n        if (error && error.code === 'MODULE_NOT_FOUND' &&\n          error.message.split('\\n')[0].endsWith(`'${pluginPath}'`)) {"
}
~~~

**Result 9**

~~~
Edited lib/classes/PluginManager.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/providers/aws/guide/plugins.md",
 "old": "in the root of `localPath` folder (`.serverless_plugins` by default).\n",
 "new": "in the root of `localPath` folder (`.serverless_plugins` by default).\n\nIf you want to load a single plugin from a specific directory without changing the `localPath` of the other plugins, use a path which starts with `./` or `../`. It is resolved relative to the root of your service:\n```yml\nplugins:\n  - plugin1\n  - plugin2\n  - ./src/foo/bar/plugin3\n```\n"
}
~~~

**Result 10**

~~~
Edited docs/providers/aws/guide/plugins.md (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "docs/providers/azure/guide/plugins.md",
 "old": "in the root of `localPath` folder (`.serverless_plugins` by default).\n",
 "new": "in the root of `localPath` folder (`.serverless_plugins` by default).\n\nIf you want to load a single plugin from a specific directory without changing the `localPath` of the other plugins, use a path which starts with `./` or `../`. It is resolved relative to the root of your service:\n```yml\nplugins:\n  - plugin1\n  - plugin2\n  - ./src/foo/bar/plugin3\n```\n"
}
~~~

**Result 11**

~~~
Edited docs/providers/azure/guide/plugins.md (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "docs/providers/google/guide/plugins.md",
 "old": "in the root of `localPath` folder (`.serverless_plugins` by default).\n",
 "new": "in the root of `localPath` folder (`.serverless_plugins` by default).\n\nIf you want to load a single plugin from a specific directory without changing the `localPath` of the other plugins, use a path which starts with `./` or `../`. It is resolved relative to the root of your service:\n```yml\nplugins:\n  - plugin1\n  - plugin2\n  - ./src/foo/bar/plugin3\n```\n"
}
~~~

**Result 12**

~~~
Edited docs/providers/google/guide/plugins.md (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "docs/providers/openwhisk/guide/plugins.md",
 "old": "in the root of `localPath` folder (`.serverless_plugins` by default).\n",
 "new": "in the root of `localPath` folder (`.serverless_plugins` by default).\n\nIf you want to load a single plugin from a specific directory without changing the `localPath` of the other plugins, use a path which starts with `./` or `../`. It is resolved relative to the root of your service:\n```yml\nplugins:\n  - plugin1\n  - plugin2\n  - ./src/foo/bar/plugin3\n```\n"
}
~~~

**Result 13**

~~~
Edited docs/providers/openwhisk/guide/plugins.md (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "npx mocha lib/classes/PluginManager.test.js lib/Serverless.test.js \"lib/plugins/{plugin,package}/**/*.test.js\" 2>&1 | grep -A60 \"passing\"; npx eslint lib/classes/PluginManager.js lib/classes/PluginManager.test.js; git status --short\nd=$(mktemp -d); mkdir -p $d/src/foo/bar/plugin3; cd $d; echo 'module.exports = class P3 { constructor(){ this.commands={p3cmd:{usage:\"hi\",lifecycleEvents:[\"x\"]}}; this.hooks={\"p3cmd:x\":()=>console.log(\"P3 RAN\")}; } }' > src/foo/bar/plugin3/index.js\nprintf 'service: s\\nprovider:\\n  name: aws\\nplugins:\\n  - ./src/foo/bar/plugin3\\n' > serverless.yml; node /testbed/bin/serverless p3cmd 2>&1 | head -20",
 "timeout_s": 600
}
~~~

**Result 14**

~~~
exit code 0, 11.5s
  262 passing (5s)
  2 pending

(node:442) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:442) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:442) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
 M Dockerfile
 M docs/providers/aws/guide/plugins.md
 M docs/providers/azure/guide/plugins.md
 M docs/providers/google/guide/plugins.md
 M docs/providers/openwhisk/guide/plugins.md
 M lib/classes/PluginManager.js
 M lib/classes/PluginManager.test.js
 M package-lock.json
P3 RAN

~~~

**Assistant**

~~~
Plugins can now be listed by relative path, using the syntax the issue settled on:

```yaml
plugins:
  - plugin1
  - plugin2
  - ./src/foo/bar/plugin3
```

My new tests, the existing tests for plugin loading, packaging, plugin commands and `Serverless.js`, and the linter all pass. I didn't run the rest of the test suite. I also ran the real CLI on a service with `./src/foo/bar/plugin3`, and that plugin's command worked.

**How it works** (`lib/classes/PluginManager.js`)
- An entry starting with `./` or `../` is resolved from the service directory. It works in both the plain list and the `localPath`/`modules` form, and doesn't affect where other plugins are loaded from.
- All other names load as before. That includes `src/foo/bar/plugin3` without the leading `./`, as the issue's update specifies.

**Error message fix:** a missing plugin at a relative path is now reported as `Serverless plugin "./src/missing" not found.` On Node 12 and later that message never appeared for any missing plugin, because Node adds extra lines to its error, so I fixed that check too.

**Docs and tests:** I added the new syntax to the AWS, Azure, Google and OpenWhisk plugin guides. The new tests in `PluginManager.test.js` cover:
- the issue's example
- a path to a single file
- `../` paths
- use alongside `localPath`
- running from another directory
- missing plugins and plugins with a missing dependency

**Packaging:** the `localPath` folder is automatically left out of the deployment package, but plugins loaded by relative path are not. Anyone who wants them left out needs to add them to `package.exclude`.
~~~

Session completed.
