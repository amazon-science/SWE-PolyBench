# serverless__serverless-2842

Local evaluation result: unresolved.

Submitted patch SHA-256: `6fc9a95fc6fde164ce5f746da7820ed4fdad9858190558b9607250ea446a4d48`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; cat lib/classes/Service.js; grep -rn "resources" lib --include=*.js | grep -v "test.js" | grep -v "Resources\b" | head -60
~~~

**Result 1**

~~~
exit code 0, 0.5s
a949cd95 Merge pull request #2160 from serverless/init-command
29cdbd6d fix missing lifecycle updates
9fc5dc82 update lifecycle event
5ffd70ee Fix comment
0baf2ebc Update documentation to use the new „config credentials“ commands
 M npm-shrinkwrap.json
{
  "name": "serverless",
  "version": "1.2.1",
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
    "test": "istanbul cover -x '**/*.test.js' node_modules/mocha/bin/_mocha '!(node_modules)/**/*.test.js' -- -R spec --recursive",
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
          that.package.include = serverlessFile.package.include;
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
lib/plugins/aws/lib/naming.js:15: * be added to the name of resources.  These help to disambiguate attributes identifying or
lib/plugins/aws/deploy/compile/events/s3/index.js:130:    // and compile them to CF resources
lib/plugins/aws/info/index.js:80:        info.resources = [];
lib/plugins/remove/remove.js:9:        usage: 'Remove Serverless service and all resources',
lib/classes/Service.js:25:    this.resources = {};
lib/classes/Service.js:93:        that.resources = serverlessFile.resources;
lib/classes/Utils.js:267:      if ((serverless.service.resources &&
lib/classes/Utils.js:273:      // check if configuration in resources.Outputs is defined
lib/classes/Utils.js:274:      if ((serverless.service.resources &&
lib/classes/Utils.js:275:        serverless.service.resources.Outputs &&
lib/classes/Utils.js:276:        Object.keys(serverless.service.resources.Outputs).length)) {

~~~

#### 2. bash

~~~
cd /testbed; grep -rn "service\.resources\|\.resources\b" lib --include=*.js | grep -v "Template" | head -60; grep -rln "resources:" docs | head -30; cat lib/plugins/aws/package/lib/mergeCustomProviderResources.js; cat lib/classes/Service.test.js | head -420
~~~

**Result 2**

~~~
exit code 0, 0.3s
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js:35:      awsDeploy.serverless.service.resources.Resources = null;
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js:46:      awsDeploy.serverless.service.resources.Outputs = null;
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js:59:      awsDeploy.serverless.service.resources = customResourcesMock;
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js:80:      awsDeploy.serverless.service.resources = customResourcesMock;
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js:113:      awsDeploy.serverless.service.resources = customResourcesMock;
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js:137:      awsDeploy.serverless.service.resources = customResourcesMock;
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js:8:    if (this.serverless.service.resources && !this.serverless.service.resources.Resources) {
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js:9:      this.serverless.service.resources.Resources = {};
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js:11:    if (this.serverless.service.resources && !this.serverless.service.resources.Outputs) {
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js:12:      this.serverless.service.resources.Outputs = {};
lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js:17:      this.serverless.service.resources
lib/plugins/aws/info/index.js:80:        info.resources = [];
lib/classes/Variables.test.js:64:      serverless.service.resources = {
lib/classes/Variables.test.js:71:      expect(serverless.service.resources.foo).to.equal(fooValue);
lib/classes/Variables.test.js:72:      expect(serverless.service.resources.bar).to.equal(barValue);
lib/classes/Service.js:25:    this.resources = {};
lib/classes/Service.js:93:        that.resources = serverlessFile.resources;
lib/classes/PluginManager.test.js:112:        'before:deploy:onpremises:functions': this.resources.bind(this),
lib/classes/PluginManager.test.js:174:        'before:deploy:onpremises:functions': this.resources.bind(this),
lib/classes/Service.test.js:34:      expect(serviceInstance.resources).to.deep.equal({});
lib/classes/Service.test.js:70:      expect(serviceInstance.resources.aws).to.deep.equal({ resourcesProp: 'value' });
lib/classes/Service.test.js:71:      expect(serviceInstance.resources.azure).to.deep.equal({});
lib/classes/Service.test.js:72:      expect(serviceInstance.resources.google).to.deep.equal({});
lib/classes/Service.test.js:161:        expect(serviceInstance.resources.aws).to.deep.equal({ resourcesProp: 'value' });
lib/classes/Service.test.js:162:        expect(serviceInstance.resources.azure).to.deep.equal({});
lib/classes/Service.test.js:163:        expect(serviceInstance.resources.google).to.deep.equal({});
lib/classes/Utils.js:267:      if ((serverless.service.resources &&
lib/classes/Utils.js:268:        serverless.service.resources.Resources &&
lib/classes/Utils.js:269:        Object.keys(serverless.service.resources.Resources).length)) {
lib/classes/Utils.js:274:      if ((serverless.service.resources &&
lib/classes/Utils.js:275:        serverless.service.resources.Outputs &&
lib/classes/Utils.js:276:        Object.keys(serverless.service.resources.Outputs).length)) {
docs/providers/aws/guide/services.md
docs/providers/aws/guide/variables.md
docs/providers/aws/guide/serverless.yml.md
docs/providers/aws/guide/intro.md
docs/providers/aws/guide/resources.md
docs/providers/aws/guide/iam.md
docs/providers/aws/events/apigateway.md
/usr/bin/cat: lib/plugins/aws/package/lib/mergeCustomProviderResources.js: No such file or directory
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
          exclude: ['exclude-me'],
          include: ['include-me'],
          artifact: 'some/path/foo.zip',
        },
      };

      const serviceInstance = new Service(serverless, data);

      expect(serviceInstance.service).to.be.equal('testService');
      expect(serviceInstance.provider).to.be.equal('testProvider');
      expect(serviceInstance.custom).to.deep.equal({ customProp: 'value' });
      expect(serviceInstance.plugins).to.deep.equal(['testPlugin']);
      expect(serviceInstance.functions).to.dee
...[1562 characters omitted]...
vice = new Service(serverless);

      return noService.load();
    });

    it('should load from filesystem', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'new-service',
        provider: 'aws',
        defaults: {
          stage: 'dev',
          region: 'us-east-1',
          variableSyntax: '\\${{([\\s\\S]+?)}}',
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
          exclude: ['exclude-me'],
          include: ['include-me'],
          artifact: 'some/path/foo.zip',
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless();
      serverless.init();
      serverless.config.update({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        expect(serviceInstance.service).to.be.equal('new-service');
        expect(serviceInstance.provider.name).to.deep.equal('aws');
        expect(serviceInstance.defaults.variableSyntax).to.equal('\\${{([\\s\\S]+?)}}');
        expect(serviceInstance.plugins).to.deep.equal(['testPlugin']);
        expect(serviceInstance.resources.aws).to.deep.equal({ resourcesProp: 'value' });
        expect(serviceInstance.resources.azure).to.deep.equal({});
        expect(serviceInstance.resources.google).to.deep.equal({});
        expect(serviceInstance.package.exclude.length).to.equal(1);
        expect(serviceInstance.package.exclude[0]).to.equal('exclude-me');
        expect(serviceInstance.package.include.length).to.equal(1);
        expect(serviceInstance.package.include[0]).to.equal('include-me');
        expect(serviceInstance.package.artifact).to.equal('some/path/foo.zip');
      });
    });

    it('should make sure function name contains the default stage', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'new-service',
        provider: 'aws',
        defaults: {
          stage: 'dev',
          region: 'us-east-1',
          variableSyntax: '\\${{([\\s\\S]+?)}}',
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
          exclude: ['exclude-me'],
          include: ['include-me'],
          artifact: 'some/path/foo.zip',
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless();
      serverless.init();
      serverless.config.update({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        expect(serviceInstance.functions.functionA.name).to.be.equal('new-service-dev-functionA');
      });
    });

    it('should support Serverless file with a non-aws provider', () => {
      const SUtils = new Utils();
      const serverlessYaml = {
        service: 'my-service',
        provider: 'ibm',
        functions: {
          functionA: {
            name: 'customFunctionName',
          },
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yaml'),
        YAML.dump(serverlessYaml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        const expectedFunc = {
          functionA: {
            name: 'customFunctionName',
            events: [],
          },
        };
        expect(serviceInstance.service).to.be.equal('my-service');
        expect(serviceInstance.provider.name).to.deep.equal('ibm');
        expect(serviceInstance.functions).to.deep.equal(expectedFunc);
      });
    });

    it('should support Serverless file with a .yaml extension', () => {
      const SUtils = new Utils();
      const serverlessYaml = {
        service: 'my-service',
        provider: 'aws',
        functions: {
          functionA: {
            name: 'customFunctionName',
          },
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yaml'),
        YAML.dump(serverlessYaml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        const expectedFunc = {
          functionA: {
            name: 'customFunctionName',
            events: [],
          },
        };
        expect(serviceInstance.service).to.be.equal('my-service');
        expect(serviceInstance.provider.name).to.deep.equal('aws');
        expect(serviceInstance.functions).to.deep.equal(expectedFunc);
      });
    });

    it('should support Serverless file with a .yml extension', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'my-service',
        provider: 'aws',
        functions: {
          functionA: {},
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load({ stage: 'dev' }).then(() => {
        const expectedFunc = {
          functionA: {
            name: 'my-service-dev-functionA',
            events: [],
          },
        };
        expect(serviceInstance.service).to.be.equal('my-service');
        expect(serviceInstance.provider.name).to.deep.equal('aws');
        expect(serviceInstance.functions).to.deep.equal(expectedFunc);
      });
    });

    it('should throw error if service property is missing', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        provider: 'aws',
        functions: {},
      };
      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        // if we reach this, then no error was thrown as expected
        // so make assertion fail intentionally to let us know something is wrong
        expect(1).to.equal(2);
      }).catch(e => {
        expect(e.name).to.be.equal('ServerlessError');
      });
    });

    it('should throw error if provider property is missing', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'service-name',
        functions: {},
      };
      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        // if we reach this, then no error was thrown as expected
        // so make assertion fail intentionally to let us know something is wrong
        expect(1).to.equal(2);
      }).catch(e => {
        expect(e.name).to.be.equal('ServerlessError');
      });
    });

    it('should throw error if frameworkVersion is not satisfied', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'service-name',
        frameworkVersion: '=1.0.0',
        provider: 'aws',
        functions: {},
      };
      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      const getVersion = sinon.stub(serverless.utils, 'getVersion');
      getVersion.returns('1.0.2');
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        // if we reach this, then no error was thrown as expected
        // so make assertion fail intentionally to let us know something is wrong
        expect(1).to.equal(2);
      }).catch(e => {
        expect(e.name).to.be.equal('ServerlessError');
      });
    });

    it('should pass if frameworkVersion is satisfied', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'service-name',
        frameworkVersion: '>=1.0.0',
        provider: 'aws',
        functions: {},
      };
      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      const getVersion = sinon.stub(serverless.utils, 'getVersion');
      getVersion.returns('1.2.2');
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        // if this callbar is reached, then no error was thrown as expected
        expect(1).to.equal(1);
      });
    });

    it('should not throw error if functions property is missing', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'service-name',
        provider: 'aws',
      };
      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        expect(serverless.service.functions).to.deep.equal({});
      });
    });

    it("should throw error if a function's event is not an array", () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'service-name',
        provider: 'aws',
        functions: {
          functionA: {
            events: {},
          },
        },
      };

~~~

#### 3. bash

~~~
cd /testbed; cat lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js; cat lib/Serverless.js lib/classes/Variables.js; sed -n 240,300p lib/classes/Utils.js; ls tests tests/integration/* | head -60
~~~

**Result 3**

~~~
exit code 0, 0.3s
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  mergeCustomProviderResources() {
    if (this.serverless.service.resources && !this.serverless.service.resources.Resources) {
      this.serverless.service.resources.Resources = {};
    }
    if (this.serverless.service.resources && !this.serverless.service.resources.Outputs) {
      this.serverless.service.resources.Outputs = {};
    }

    _.merge(
      this.serverless.service.provider.compiledCloudFormationTemplate,
      this.serverless.service.resources
    );

    return BbPromise.resolve();
  },
};
'use strict';

const path = require('path');
const expect = require('chai').expect;
const AwsDeploy = require('../index');
const Serverless = require('../../../../Serverless');

describe('mergeCustomProviderResources', () => {
  let serverless;
  let awsDeploy;
  let coreCloudFormationTemplate;

  beforeEach(() => {
    serverless = new Serverless();
    awsDeploy = new AwsDeploy(serverless);

    coreCloudFormationTemplate = awsDeploy
      .serverless.utils.readFileSync(
        path.join(
          __dirname,
          '..',
          'lib',
          'core-cloudformation-template.json'
        )
      );

    awsDeploy.serverless.service.provider
      .compiledCloudFormationTemplate = coreCloudFormationTemplate;
  });

  describe('#mergeCustomProviderResources()', () => {
    it('should set an empty resources.Resources object if it is not present', () => {
      awsDeploy.serverless.service.provider
        .compiledCloudFormationTemplate.Resources = {}; // reset the core CloudFormation template
      awsDeploy.serverless.service.resources.Resources = null;

      return awsDeploy.mergeCustomProviderResources().then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate.Resources)
          .to.deep.equal({});
      });
    });

    it('should set an empty resources.Outputs object if it is not present', () => {
      awsDeploy.serverless.service.provider
        .compiledCloudFormationTemplate.Outputs = {}; // reset the core CloudFormation template
      awsDeploy.serverless.service.resources.Outputs = null;

      return awsDeploy.mergeCustomProviderResources().then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate.Outputs)
          .to.deep.equal({});
      });
    });

    it('should be able to overwrite existing string properties', () => {
      const customResourcesMock = {
        Description: 'Some shiny new description',
      };

      awsDeploy.serverless.service.resources = customResourcesMock;

      return awsDeploy.mergeCustomProviderResources().then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate.Description)
          .to.equal(customResourcesMock.Description);
      });
    });

    it('should be able to overwrite existing object properties', () => {
      const customResourcesMock = {
        Resources: {
          ServerlessDeploymentBucket: {
            Type: 'Some::New::Type',
            FakeResource1: 'FakePropValue',
            FakeResource2: {
              FakePropKey: 'FakePropValue',
            },
          },
        },
      };

      awsDeploy.serverless.service.resources = customResourcesMock;

      return awsDeploy.mergeCustomProviderResources().then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ServerlessDeploymentBucket
        ).to.deep.equal(customResourcesMock.Resources.ServerlessDeploymentBucket);
      });
    });

    it('should be able to merge in new object property definitions', () => {
      // make sure that the promise will resolve
      const customResourcesMock = {
        Resources: {
          FakeResource1: {
            FakePropKey: 'FakePropValue',
          },
          FakeResource2: {
            FakePropKey: 'FakePropValue',
          },
        },
        Outputs: {
          FakeOutput1: {
            Value: 'FakeValue',
          },
          FakeOutput2: {
            Value: 'FakeValue',
          },
        },
        CustomDefinition: {
          Foo: 'Bar',
        },
      };

      awsDeploy.serverless.service.resources = customResourcesMock;

      return awsDeploy.mergeCustomProviderResources().then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FakeResource1).to.deep.equal(customResourcesMock.Resources.FakeResource1);
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FakeResource2).to.deep.equal(customResourcesMock.Resources.FakeResource2);
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Outputs.FakeOutput1).to.deep.equal(customResourcesMock.Outputs.FakeOutput1);
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Outputs.FakeOutput2).to.deep.equal(customResourcesMock.Outputs.FakeOutput2);
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .CustomDefinition).to.deep.equal(customResourcesMock.CustomDefinition);
      });
    });

    it('should keep the core template definitions when merging custom resources', () => {
      const customResourcesMock = {
        NewStringProp: 'New string prop',
        NewObjectProp: {
          newObjectPropKey: 'New object prop value',
        },
      };

      awsDeploy.serverless.service.resources = customResourcesMock;

      return awsDeploy.mergeCustomProviderResources().then(() => {
        expect(
          awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
            .AWSTemplateFormatVersion
        ).to.equal(
          coreCloudFormationTemplate.AWSTemplateFormatVersion
        );

        expect(
          awsDeploy.serverless.service.provider.compiledCloudFormationTemplate.Description
        ).to.equa
...[4277 characters omitted]...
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
    let fileExtension = referencedFileRelativePath.split('.');
    fileExtension = fileExtension[fileExtension.length - 1];

    // Validate file exists
    if (!this.serverless.utils.fileExistsSync(referencedFileFullPath)) {
      return undefined;
    }

    let valueToPopulate;

    // Process JS files
    if (fileExtension === 'js') {
      const jsFile = require(referencedFileFullPath); // eslint-disable-line global-require
      let jsModule = variableString.split(':')[1];
      jsModule = jsModule.split('.')[0];
      valueToPopulate = jsFile[jsModule]();
      let deepProperties = variableString.replace(matchedFileRefString, '');
      deepProperties = deepProperties.slice(1).split('.');
      deepProperties.splice(0, 1);
      valueToPopulate = this.getDeepValue(deepProperties, valueToPopulate);

      if (typeof valueToPopulate === 'undefined') {
        const errorMessage = [
          'Invalid variable syntax when referencing',
          ` file "${referencedFileRelativePath}".`,
          ' Check if your javascript is returning the correct data.',
        ].join('');
        throw new this.serverless.classes
          .Error(errorMessage);
      }
    }

    // Process everything except JS
    if (fileExtension !== 'js') {
      valueToPopulate = this.serverless.utils.readFileSync(referencedFileFullPath);
      if (matchedFileRefString !== variableString) {
        let deepProperties = variableString
          .replace(matchedFileRefString, '');
        if (deepProperties.substring(0, 1) !== ':') {
          const errorMessage = [
            'Invalid variable syntax when referencing',
            ` file "${referencedFileRelativePath}" sub properties`,
            ' Please use ":" to reference sub properties.',
          ].join('');
          throw new this.serverless.classes
            .Error(errorMessage);
        }
        deepProperties = deepProperties.slice(1).split('.');
        valueToPopulate = this.getDeepValue(deepProperties, valueToPopulate);
      }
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
tests/integration/all.js
tests/integration/simple-integration-test.js

tests:
integration
templates
utils

tests/integration/aws:
api-gateway
general
s3
schedule
sns

tests/integration/general:
custom-plugins
local-plugins

~~~

#### 4. bash

~~~
cd /testbed; cat docs/providers/aws/guide/resources.md; cat docs/providers/aws/guide/variables.md; grep -n "resources" -A12 docs/providers/aws/guide/serverless.yml.md; head -30 CHANGELOG.md; sed -n 420,620p lib/classes/Service.test.js; cat lib/Serverless.test.js | head -230; git log --oneline -8 -- lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js lib/classes/Service.js
~~~

**Result 4**

~~~
exit code 0, 0.4s
<!--
title: Serverless Framework - AWS Lambda Guide - AWS Infrastructure Resources
menuText: Resources
menuOrder: 7
description: How to deploy and manage AWS infrastructure to use with your AWS Lambda functions with the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/guide/resources)
<!-- DOCS-SITE-LINK:END -->

# Resources

If you are using AWS as a provider for your Service, all *Resources* are other AWS infrastructure resources which the AWS Lambda functions in your *Service* depend on, like AWS DynamoDB or AWS S3.

Using the Serverless Framework, you can define the infrastructure resources you need in `serverless.yml`, and easily deploy them.

## Configuration

Every `serverless.yml` using the `aws` provider is a single AWS CloudFormation stack.  This is where your AWS Lambda functions and their event configurations are defined and it's how they are deployed.  When you add `resources` those resources are added into your CloudFormation stack upon `serverless deploy`.

Define your AWS resources in a property titled `resources`.  What goes in this property is raw CloudFormation template syntax, in YAML, like this:

```yml
# serverless.yml

service: usersCrud
provider: aws
functions:

resources:  // CloudFormation template syntax
  Resources:
    usersTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: usersTable
        AttributeDefinitions:
          - AttributeName: email
            AttributeType: S
        KeySchema:
          - AttributeName: email
            KeyType: HASH
        ProvisionedThroughput:
          ReadCapacityUnits: 1
          WriteCapacityUnits: 1
```

You can overwrite/attach any kind of resource to your CloudFormation stack. You can add `Resources`, `Outputs` or even overwrite the `Description`. You can also use [Serverless Variables](./variables.md) for sensitive data or reusable configuration in your resources templates.  Please be cautious as overwriting existing parts of your CloudFormation stack might introduce unexpected behavior.

## AWS CloudFormation Resource Reference

To have consistent naming in the Cloudformation Templates that get deployed we use a standard pattern:

`{Function Name}{Cloud Formation Resource Type}{ResourceName}{SequentialID or Random String}`

* `Function Name` - This is optional for Resources that should be recreated when the function name gets changed. Those resources are also called *function bound*
* `Cloud Formation Resource Type` - E.g., S3Bucket
* `Resource Name` - An identifier for the specific resource, e.g. for an S3 Bucket the configured bucket name.
* `SequentialID or Random String` - For a few resources we need to add an optional sequential id or random string to identify them

All resource names that are deployed by Serverless have to follow this naming scheme. The only exception (for backwards compatibility reasons) is the S3 Bucket that is used to upload artifacts so they can be deployed to your function.

We're also using the term `normalizedName` or similar terms in this guide. This means dropping any characters that aren't allowed in resources names, e.g. special characters.

| AWS Resource          |  Name Template                                          | Example                       |
|---                    |---                                                      | ---                           |
| S3::Bucket            | S3Bucket{normalizedBucketName}                          | S3BucketMybucket              |
|IAM::Role              | IamRoleLambdaExecution                                  | IamRoleLambdaExecution        |
|IAM::Policy            | IamPolicyLambdaExecution                                | IamPolicyLambdaExecution      |
|Lambda::Function       | {normalizedFunctionName}LambdaFunction                  | HelloLambdaFunction           |
|Lambda::Version        | {normalizedFunctionName}LambdaVersion{sha256}                           | HelloLambdaVersionr3pgoTvv1xT4E4NiCL6JG02fl6vIyi7OS1aW0FwAI |
|Logs::LogGroup         | {normalizedFunctionName}LogGroup                        | HelloLogGroup                 |
|Lambda::Permission     | <ul><li>**Schedule**: {normalizedFunctionName}LambdaPermissionEventsRuleSchedule{index} </li><li>**S3**: {normalizedFunctionName}LambdaPermission{normalizedBucketName}S3</li><li>**APIG**: {normalizedFunctionName}LambdaPermissionApiGateway</li><li>**SNS**: {normalizedFunctionName}LambdaPermission{normalizedTopicName}SNS</li> | <ul><li>**Schedule**: HelloLambdaPermissionEventsRuleSchedule1 </li><li>**S3**: HelloLambdaPermissionBucketS3</li><li>**APIG**: HelloLambdaPermissionApiGateway</li><li>**SNS**: HelloLambdaPermissionTopicSNS</li> |
|Events::Rule           | {normalizedFuntionName}EventsRuleSchedule{SequentialID} | HelloEventsRuleSchedule1      |
|ApiGateway::RestApi    | ApiGatewayRestApi                                       | ApiGatewayRestApi             |
|ApiGateway::Resource   | ApiGatewayResource{normalizedPath}                      | ApiGatewayResourceUsers       |
|ApiGateway::Method     | ApiGatewayResource{normalizedPath}{normalizedMethod}    | ApiGatewayResourceUsersGet    |
|ApiGateway::Authorizer | {normalizedFunctionName}ApiGatewayAuthorizer            | HelloApiGatewayAuthorizer     |
|ApiGateway::Deployment | ApiGatewayDeployment{randomNumber}                      | ApiGatewayDeployment12356789  |
|ApiGateway::ApiKey     | ApiGatewayApiKey{SequentialID}                          | ApiGatewayApiKey1             |
|SNS::Topic             | SNSTopic{normalizedTopicName}                           | SNSTopicSometopic             |
|AWS::Lambda::EventSourceMapping | <ul><li>**DynamoDB:** {normalizedFunctionName}EventSourceMappingDynamodb{tableName}</li><li>**Kinesis:** {normalizedFunctionName}EventSourceMappingKinesis{streamName}</li></ul> | <ul><li>**DynamoDB:** HelloLambda
...[15373 characters omitted]...
ance = new Service(serverless);
      serviceInstance.functions = {
        create: {
          handler: 'users.create',
        },
        list: {
          handler: 'users.list',
        },
      };
      expect(serviceInstance.getAllFunctions()).to.deep.equal(['create', 'list']);
    });
  });

  describe('#getEventInFunction()', () => {
    let serviceInstance;
    before(() => {
      const serverless = new Serverless();
      serviceInstance = new Service(serverless);
      serviceInstance.functions = {
        create: {
          events: {
            schedule: 'rate(5 minutes)',
          },
        },
      };
    });

    it('should return an event object based on provided function', () => {
      expect(serviceInstance.getEventInFunction('schedule', 'create'))
        .to.be.equal('rate(5 minutes)');
    });

    it('should throw error if function does not exist in service', () => {
      expect(() => {
        serviceInstance.getEventInFunction(null, 'list');
      }).to.throw(Error);
    });

    it('should throw error if event doesnt exist in function', () => {
      expect(() => {
        serviceInstance.getEventInFunction('randomEvent', 'create');
      })
        .to.throw(Error);
    });
  });

  describe('#getAllEventsInFunction()', () => {
    it('should return an array of events in a specified function', () => {
      const serverless = new Serverless();
      const serviceInstance = new Service(serverless);
      serviceInstance.functions = {
        create: {
          events: {
            schedule: 'rate(5 minutes)',
            bucket: 'my_bucket',
          },
        },
      };

      expect(serviceInstance.getAllEventsInFunction('create'))
        .to.deep.equal(['schedule', 'bucket']);
    });
  });
});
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
          exclude: ['exclude-me'],
          include: ['include-me'],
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
74a3f004 Bring back include configuration for an easier packaging control
fca214c1 add version check tests and refactoring
f47b9025 add semver check
e8248b5e Merge branch 'master' into version-lock
fd1545d8 Allow services with no functions #2267
9ec317aa implement version check
9ebf2967 Merge pull request #2194 from craftship/globs-exclude
d7f9b162 remove package include from classes

~~~

#### 5. bash

~~~
cd /testbed; sed -n 40,420p lib/classes/Variables.test.js; grep -n "Resources\|logStat" lib/classes/Utils.test.js; ls lib/plugins/aws/deploy/lib; grep -rn "Resources" lib/plugins --include=index.js -l | head -40
~~~

**Result 5**

~~~
exit code 0, 0.3s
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
      expect(populateVariableStub.called).to.equal(true);
      expect(newProperty).to.equal('my stage is dev');

      serverless.variables.overwrite.restore();
      serverless.variables.populateVariable.restore();
    });

    it('should call getValueFromSource if no overwrite syntax provided', () => {
      const serverless = new Serverless();
      const property = 'my stage is ${opt:stage}';

      serverless.variables.loadVariableSyntax();

      const getValueFromSourceStub = sinon
        .stub(serverless.variables, 'getValueFromSource').returns('prod');
      const populateVariableStub = sinon
        .stub(serverless.variables, 'populateVariable').returns('my stage is prod');

      const newProperty = serverless.variables
        .populateProperty(property);
      expect(getValueFromSourceStub.called).to.equal(true);
      expect(populateVariableStub.called).to.equal(true);
      expect(newProperty).to.equal('my stage is prod');

      serverless.variables.getValueFromSource.restore();
      serverless.variables.populateVariable.restore();
    });

    it('should run recursively if nested variables provided', () => {
      const serverless = new Serverless();
      const property = 'my stage is ${env:${opt.name}}';

      serverless.variables.loadVariableSyntax();

      const getValueFromSourceStub = sinon
        .stub(serverless.variables, 'getValueFromSource');
      const populateVariableStub = sinon
        .stub(serverless.variables, 'populateVariable');

      getValueFromSourceStub.onCall(0).returns('stage');
      getValueFromSourceStub.onCall(1).returns('dev');
      populateVariableStub.onCall(0).returns('my stage is ${env:stage}');
      populateVariableStub.onCall(1).returns('my stage is dev');

      const newProperty = serverless.variables
        .populateProperty(property);
      expect(getValueFromSourceStub.callCount).to.equal(2);
      expect(populateVariableStub.callCount).to.equal(2);
      expect(newProperty).to.equal('my stage is dev');

      serverless.variables.getValueFromSource.restore();
      serverless.variables.populateVariable.restore();
    });
  });

  describe('#populateVariable()', () => {
    it('should populate string variables as sub string', () => {
      const serverless = new Serverless();
      const valueToPopulate = 'dev';
      const matchedString = '${opt:stage}';
      const property = 'my stage is ${opt:stage}';

      const newProperty = serverless.variables
        .populateVariable(property, matchedString, valueToPopulate);
      expect(newProperty).to.equal('my stage is dev');
    });

    it('should populate number variables as sub string', () => {
      const serverless = new Serverless();
      const valueToPopulate = 5;
      const matchedString = '${opt:number}';
      const property = 'your account number is ${opt:number}';

      const newProperty = serverless.variables
        .populateVariable(property, matchedString, valueToPopulate);
      expect(newProperty).to.equal('your account number is 5');
    });

    it('should populate non string variables', () => {
      const serverless = new Serverless();
      const valueToPopulate = 5;
      const matchedString = '${opt:number}';
      const property = '${opt:number}';

      const newProperty = serverless.variables
        .populateVariable(property, matchedString, valueToPopulate);
      expect(newProperty).to.equal(5);
    });

    it('should throw error if populating non string or non number variable as sub string', () => {
      const serverless = new Serverless();
      const valueToPopulate = {};
      const matchedString = '${opt:object}';
      const property = 'your account number is ${opt:object}';
      expect(() => serverless.variables
        .populateVariable(property, matchedString, valueToPopulate))
        .to.throw(Error);
    });
  });

  describe('#overwrite()', () => {
    it('should overwrite undefined and null values', () => {
      const serverless = new Serverless();
      const getValueFromSourceStub = sinon
        .stub(serverless.variables, 'getValueFromSource');

      getValueFromSourceStub.onCall(0).returns(undefined);
      getValueFromSourceStub.onCall(1).returns(null);
      getValueFromSourceStub.onCall(2).returns('variableValue');

      const valueToPopulate = serverless.
...[104 characters omitted]...
o.equal('variableValue');
      expect(getValueFromSourceStub.callCount).to.equal(3);
      serverless.variables.getValueFromSource.restore();
    });

    it('should overwrite empty object values', () => {
      const serverless = new Serverless();
      const getValueFromSourceStub = sinon
        .stub(serverless.variables, 'getValueFromSource');

      getValueFromSourceStub.onCall(0).returns({});
      getValueFromSourceStub.onCall(1).returns('variableValue');

      const valueToPopulate = serverless.variables
        .overwrite('opt:stage,env:stage');
      expect(valueToPopulate).to.equal('variableValue');
      expect(getValueFromSourceStub.callCount).to.equal(2);
      serverless.variables.getValueFromSource.restore();
    });

    it('should not overwrite 0 values', () => {
      const serverless = new Serverless();
      const getValueFromSourceStub = sinon
        .stub(serverless.variables, 'getValueFromSource');

      getValueFromSourceStub.onCall(0).returns(0);
      getValueFromSourceStub.onCall(1).returns('variableValue');
      getValueFromSourceStub.onCall(2).returns('variableValue2');

      const valueToPopulate = serverless.variables
        .overwrite('opt:stage,env:stage,self:provider.stage');
      expect(valueToPopulate).to.equal(0);
      expect(getValueFromSourceStub.callCount).to.equal(1);
      serverless.variables.getValueFromSource.restore();
    });

    it('should not overwrite false values', () => {
      const serverless = new Serverless();
      const getValueFromSourceStub = sinon
        .stub(serverless.variables, 'getValueFromSource');

      getValueFromSourceStub.onCall(0).returns(false);
      getValueFromSourceStub.onCall(1).returns('variableValue');
      getValueFromSourceStub.onCall(2).returns('variableValue2');

      const valueToPopulate = serverless.variables
        .overwrite('opt:stage,env:stage,self:provider.stage');
      expect(valueToPopulate).to.equal(false);
      expect(getValueFromSourceStub.callCount).to.equal(1);
      serverless.variables.getValueFromSource.restore();
    });

    it('should skip getting values once a value has been found', () => {
      const serverless = new Serverless();
      const getValueFromSourceStub = sinon
        .stub(serverless.variables, 'getValueFromSource');

      getValueFromSourceStub.onCall(0).returns(undefined);
      getValueFromSourceStub.onCall(1).returns('variableValue');
      getValueFromSourceStub.onCall(2).returns('variableValue2');

      const valueToPopulate = serverless.variables
        .overwrite('opt:stage,env:stage,self:provider.stage');
      expect(valueToPopulate).to.equal('variableValue');
      expect(getValueFromSourceStub.callCount).to.equal(2);
      serverless.variables.getValueFromSource.restore();
    });
  });

  describe('#getValueFromSource()', () => {
    it('should call getValueFromEnv if referencing env var', () => {
      const serverless = new Serverless();
      const getValueFromEnvStub = sinon
        .stub(serverless.variables, 'getValueFromEnv').returns('variableValue');

      const valueToPopulate = serverless.variables.getValueFromSource('env:TEST_VAR');
      expect(valueToPopulate).to.equal('variableValue');
      expect(getValueFromEnvStub.called).to.equal(true);
      expect(getValueFromEnvStub.calledWith('env:TEST_VAR')).to.equal(true);
      serverless.variables.getValueFromEnv.restore();
    });

    it('should call getValueFromOptions if referencing an option', () => {
      const serverless = new Serverless();
      const getValueFromOptionsStub = sinon
        .stub(serverless.variables, 'getValueFromOptions').returns('variableValue');

      const valueToPopulate = serverless.variables.getValueFromSource('opt:stage');
      expect(valueToPopulate).to.equal('variableValue');
      expect(getValueFromOptionsStub.called).to.equal(true);
      expect(getValueFromOptionsStub.calledWith('opt:stage')).to.equal(true);
      serverless.variables.getValueFromOptions.restore();
    });

    it('should call getValueFromSelf if referencing from self', () => {
      const serverless = new Serverless();
      const getValueFromSelfStub = sinon
        .stub(serverless.variables, 'getValueFromSelf').returns('variableValue');

      const valueToPopulate = serverless.variables.getValueFromSource('self:provider');
      expect(valueToPopulate).to.equal('variableValue');
      expect(getValueFromSelfStub.called).to.equal(true);
      expect(getValueFromSelfStub.calledWith('self:provider')).to.equal(true);
      serverless.variables.getValueFromSelf.restore();
    });

    it('should call getValueFromFile if referencing from another file', () => {
      const serverless = new Serverless();
      const getValueFromFileStub = sinon
        .stub(serverless.variables, 'getValueFromFile').returns('variableValue');

      const valueToPopulate = serverless.variables.getValueFromSource('file(./config.yml)');
      expect(valueToPopulate).to.equal('variableValue');
      expect(getValueFromFileStub.called).to.equal(true);
      expect(getValueFromFileStub.calledWith('file(./config.yml)')).to.equal(true);
      serverless.variables.getValueFromFile.restore();
    });

    it('should throw error if referencing an invalid source', () => {
      const serverless = new Serverless();
      expect(() => serverless.variables.getValueFromSource('weird:source'))
        .to.throw(Error);
    });
  });

  describe('#getValueFromEnv()', () => {
    it('should get variable from environment variables', () => {
      const serverless = new Serverless();
      process.env.TEST_VAR = 'someValue';
      const valueToPopulate = serverless.variables.getValueFromEnv('env:TEST_VAR');
      expect(valueToPopulate).to.be.equal('someValue');
      delete process.env.TEST_VAR;
    });
  });

  describe('#getValueFromOptions()', () => {
    it('should get variable from options', () => {
      const serverless = new Serverless();
      serverless.variables.options = {
        stage: 'prod',
      };
      const valueToPopulate = serverless.variables.getValueFromOptions('opt:stage');
      expect(valueToPopulate).to.be.equal('prod');
    });
  });

  describe('#getValueFromSelf()', () => {
    it('should get variable from self serverless.yml file', () => {
      const serverless = new Serverless();
      serverless.variables.service = {
        service: 'testService',
        provider: 'testProvider',
        defaults: serverless.service.defaults,
      };

      serverless.variables.loadVariableSyntax();

      const valueToPopulate = serverless.variables.getValueFromSelf('self:provider');
      expect(valueToPopulate).to.be.equal('testProvider');
    });
  });

  describe('#getValueFromFile()', () => {
    it('should populate an entire variable file', () => {
      const serverless = new Serverless();
      const SUtils = new Utils();
      const tmpDirPath = testUtils.getTmpDirPath();
      const configYml = {
        test: 1,
        test2: 'test2',
        testObj: {
          sub: 2,
          prob: 'prob',
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'config.yml'),
        YAML.dump(configYml));

      serverless.config.update({ servicePath: tmpDirPath });

      const valueToPopulate = serverless.variables.getValueFromFile('file(./config.yml)');
      expect(valueToPopulate).to.deep.equal(configYml);
    });

    it('should get undefined if non existing file and the second argument is true', () => {
      const serverless = new Serverless();
      const tmpDirPath = testUtils.getTmpDirPath();

      serverless.config.update({ servicePath: tmpDirPath });

      const valueToPopulate = serverless.variables.getValueFromFile('file(./config.yml)');
      expect(valueToPopulate).to.be.equal(undefined);
    });

    it('should populate non json/yml files', () => {
      const serverless = new Serverless();
      const SUtils = new Utils();
      const tmpDirPath = testUtils.getTmpDirPath();

      SUtils.writeFileSync(path.join(tmpDirPath, 'someFile'),
        'hello world');

      serverless.config.update({ servicePath: tmpDirPath });

      const valueToPopulate = serverless.variables.getValueFromFile('file(./someFile)');
      expect(valueToPopulate).to.equal('hello world');
    });

    it('should trim trailing whitespace and new line character', () => {
      const serverless = new Serverless();
      const SUtils = new Utils();
      const tmpDirPath = testUtils.getTmpDirPath();

      SUtils.writeFileSync(path.join(tmpDirPath, 'someFile'),
        'hello world \n');

      serverless.config.update({ servicePath: tmpDirPath });
295:  describe('#logStat()', () => {
326:      return utils.logStat(serverless).then(() => {
334:      return serverless.utils.logStat(serverless).then(() => {
347:      return serverless.utils.logStat(serverless).then(() => {
361:      return utils.logStat(serverless).then(() => {
415:          Resources: {
421:      return utils.logStat(serverless).then(() => {
439:        expect(parsedBody.properties.service.hasCustomResourcesDefined).to.equal(true);
cleanupS3Bucket.js
cleanupS3Bucket.test.js
configureStack.js
configureStack.test.js
core-cloudformation-template.json
createStack.js
createStack.test.js
generateArtifactDirectoryName.js
generateArtifactDirectoryName.test.js
iam-policy-lambda-execution-template.json
iam-role-lambda-execution-template.json
mergeCustomProviderResources.js
mergeCustomProviderResources.test.js
mergeIamTemplates.js
mergeIamTemplates.test.js
uploadArtifacts.js
uploadArtifacts.test.js
lib/plugins/aws/deploy/index.js
lib/plugins/aws/deploy/compile/events/schedule/index.js
lib/plugins/aws/deploy/compile/events/stream/index.js
lib/plugins/aws/deploy/compile/events/s3/index.js
lib/plugins/aws/deploy/compile/events/apiGateway/index.js
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js
lib/plugins/aws/deploy/compile/events/sns/index.js
lib/plugins/aws/deploy/compile/functions/index.js
lib/plugins/aws/info/index.js

~~~

#### 6. bash

~~~
cd /testbed; cat lib/Serverless.js; cat bin/serverless; sed -n 1,40p lib/classes/Variables.js; sed -n 1,40p lib/classes/Variables.test.js; grep -rn "populateService" lib --include=*.js
~~~

**Result 6**

~~~
exit code 0, 0.4s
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
'use strict';

const path = require('path');
const YAML = require('js-yaml');
const expect = require('chai').expect;
const Variables = require('../../lib/classes/Variables');
const Utils = require('../../lib/classes/Utils');
const Serverless = require('../../lib/Serverless');
const sinon = require('sinon');
const testUtils = require('../../tests/utils');

describe('Variables', () => {
  describe('#constructor()', () => {
    const serverless = new Serverless();

    it('should attach serverless instance', () => {
      const variablesInstance = new Variables(serverless);
      expect(typeof variablesInstance.serverless.version).to.be.equal('string');
    });

    it('should not set variableSyntax in constructor', () => {
      const variablesInstance = new Variables(serverless);
      expect(variablesInstance.variableSyntax).to.be.equal(undefined);
    });
  });

  describe('#loadVariableSyntax()', () => {
    it('should set variableSyntax', () => {
      const serverless = new Serverless();

      serverless.service.defaults.variableSyntax = '\\${{([\\s\\S]+?)}}';

      serverless.variables.loadVariableSyntax();
      expect(serverless.variables.variableSyntax).to.be.a('RegExp');
    });
  });

  describe('#populateService()', () => {
    it('should call populateProperty method', () => {
      const serverless = new Serverless();
lib/Serverless.js:85:    this.variables.populateService(this.pluginManager.cliOptions);
lib/classes/Variables.test.js:38:  describe('#populateService()', () => {
lib/classes/Variables.test.js:45:      serverless.variables.populateService();
lib/classes/Variables.test.js:69:      serverless.variables.populateService();
lib/classes/Variables.js:25:  populateService(processedOptions) {

~~~

#### 7. bash

~~~
cd /testbed; grep -n "" docs/providers/aws/guide/variables.md | sed -n 20,330p
~~~

**Result 7**

~~~
exit code 0, 0.2s
20:- Recursively reference properties of any type from other YAML/JSON files
21:- Recursively nest variable references within each other for ultimate flexibility
22:- Combine multiple variable references to overwrite each other
23:
24:## Reference Properties In serverless.yml
25:To self-reference properties in `serverless.yml`, use the `${self:someProperty}` syntax in your `serverless.yml`. This functionality is recursive, so you can go as deep in the object tree as you want.
26:
27:```yml
28:service: new-service
29:provider: aws
30:custom:
31:  globalSchedule: rate(10 minutes)
32:
33:functions:
34:  hello:
35:      handler: handler.hello
36:      events:
37:        - schedule: ${self:custom.globalSchedule}
38:  world:
39:      handler: handler.world
40:      events:
41:        - schedule: ${self:custom.globalSchedule}
42:```
43:
44:In the above example you're setting a global schedule for all functions by referencing the `globalSchedule` property in the same `serverless.yml` file. This way, you can easily change the schedule for all functions whenever you like.
45:
46:## Referencing Environment Variables
47:To reference environment variables, use the `${env:SOME_VAR}` syntax in your `serverless.yml` configuration file.
48:
49:```yml
50:service: new-service
51:provider: aws
52:functions:
53:  hello:
54:      name: ${env:FUNC_PREFIX}-hello
55:      handler: handler.hello
56:  world:
57:      name: ${env:FUNC_PREFIX}-world
58:      handler: handler.world
59:```
60:
61:In the above example you're dynamically adding a prefix to the function names by referencing the `FUNC_PREFIX` env var. So you can easily change that prefix for all functions by changing the `FUNC_PREFIX` env var.
62:
63:## Referencing CLI Options
64:To reference CLI options that you passed, use the `${opt:some_option}` syntax in your `serverless.yml` configuration file.
65:
66:```yml
67:service: new-service
68:provider: aws
69:functions:
70:  hello:
71:      name: ${opt:stage}-hello
72:      handler: handler.hello
73:  world:
74:      name: ${opt:stage}-world
75:      handler: handler.world
76:```
77:
78:In the above example, you're dynamically adding a prefix to the function names by referencing the `stage` option that you pass in the CLI when you run `serverless deploy --stage dev`. So when you deploy, the function name will always include the stage you're deploying to.
79:
80:## Reference Variables in Other Files
81:To reference variables in other YAML or JSON files, use the `${file(./myFile.yml):someProperty}` syntax in your `serverless.yml` configuration file. This functionality is recursive, so you can go as deep in that file as you want. Here's an example:
82:
83:```yml
84:# myCustomFile.yml
85:globalSchedule: rate(10 minutes)
86:```
87:
88:```yml
89:# serverless.yml
90:service: new-service
91:provider: aws
92:custom: ${file(./myCustomFile.yml)} # You can reference the entire file
93:functions:
94:  hello:
95:      handler: handler.hello
96:      events:
97:        - schedule: ${file(./myCustomFile.yml):globalSchedule} # Or you can reference a specific property
98:  world:
99:      handler: handler.world
100:      events:
101:        - schedule: ${self:custom.globalSchedule} # This would also work in this case
102:```
103:
104:In the above example, you're referencing the entire `myCustomFile.yml` file in the `custom` property. You need to pass the path relative to your service directory. You can also request specific properties in that file as shown in the `schedule` property. It's completely recursive and you can go as deep as you want.
105:
106:## Reference Variables in Javascript Files
107:To add dynamic data into your variables, reference javascript files by putting `${file(./myFile.js):someModule}` syntax in your `serverless.yml`.  Here's an example:
108:
109:```js
110:# myCustomFile.js
111:module.exports.hello = function() {
112:   // Code that generates dynamic data
113:   return 'rate (10 minutes)';
114:}
115:```
116:
117:```yml
118:# serverless.yml
119:service: new-service
120:provider: aws
121:functions:
122:  hello:
123:      handler: handler.hello
124:      events:
125:        - schedule: ${file(./myCustomFile.js):hello} # Reference a specific module
126:```
127:
128:You can also return an object and reference a specific property.  Just make sure you are returning a valid object and referencing a valid property:
129:
130:```yml
131:# serverless.yml
132:service: new-service
133:provider: aws
134:functions:
135:  scheduledFunction:
136:      handler: handler.scheduledFunction
137:      events:
138:        - schedule: ${file(./myCustomFile.js):schedule.ten}
139:```
140:
141:```js
142:# myCustomFile.js
143:module.exports.schedule = function() {
144:   // Code that generates dynamic data
145:   return {
146:     ten: 'rate(10 minutes)',
147:     twenty: 'rate(20 minutes)',
148:     thirty: 'rate(30 minutes)'
149:   };
150:}
151:```
152:
153:## Multiple Configuration Files
154:
155:Adding many custom resources to your `serverless.yml` file could bloat the whole file, so you can use the Serverless Variable syntax to split this up.
156:
157:```yml
158:resources:
159:  Resources: ${file(cloudformation-resources.json)}
160:```
161:
162:The corresponding resources which are defined inside the `cloudformation-resources.json` file will be resolved and loaded into the `Resources` section.
163:
164:## Nesting Variable References
165:The Serverless variable system allows you to nest variable references within each other for ultimate flexibility. So you can reference certain variables based on other variables. Here's an example:
166:
167:```yml
168:service: new-service
169:provider: aws
170:custom:
171:  myFlexibleArn: ${env:${opt:stage}_arn}
172:
173:functions:
174:  hello:
175:      handler: handler.hello
176:```
177:
178:In the above example, if you pass `dev` as a stage option, the framework will look for the `dev_arn` environment variable. If you pass `production`, the framework will look for `production_arn`, and so on. This allows you to creatively use multiple variables by using a certain naming pattern without having to update the values of these variables constantly. You can go as deep as you want in your nesting, and can reference variables at any level of nesting from any source (env, opt, self or file).
179:
180:## Overwriting Variables
181:The Serverless framework gives you an intuitive way to reference multiple variables as a fallback strategy in case one of the variables is missing. This way you'll be able to use a default value from a certain source, if the variable from another source is missing.
182:
183:For example, if you want to reference the stage you're deploying to, but you don't want to keep on providing the `stage` option in the CLI. What you can do in `serverless.yml` is:
184:
185:```yml
186:service: new-service
187:provider:
188:  name: aws
189:  stage: dev
190:custom:
191:  myStage: ${opt:stage, self:provider.stage}
192:
193:functions:
194:  hello:
195:      handler: handler.hello
196:```
197:
198:What this says is to use the `stage` CLI option if it exists, if not, use the default stage (which lives in `provider.stage`). So during development you can safely deploy with `serverless deploy`, but during production you can do `serverless deploy --stage production` and the stage will be picked up for you without having to make any changes to `serverless.yml`.
199:
200:You can have as many variable references as you want, from any source you want, and each of them can be of different type and different name.
201:
202:## Migrating serverless.env.yml
203:Previously we used the `serverless.env.yml` file to track Serverless Variables. It was a completely different system with different concepts. To migrate your variables from `serverless.env.yml`, you'll need to decide where you want to store your variables.
204:
205:**Using a config file:** You can still use `serverless.env.yml`, but the difference now is that you can structure the file however you want, and you'll need to reference each variable/property correctly in `serverless.yml`. For more info, you can check the file reference section above.
206:
207:**Using the same `serverless.yml` file:** You can store your variables in `serverless.yml` if they don't contain sensitive data, and then reference them elsewhere in the file using `self:someProperty`. For more info, you can check the self reference section above.
208:
209:**Using environment variables:** You can instead store your variables in environment variables and reference them with `env.someEnvVar`. For more info, you can check the environment variable reference section above.
210:
211:**Making your variables stage/region specific:** `serverless.env.yml` allowed you to have different values for the same variable based on the stage/region you're deploying to. You can achieve the same result by using the nesting functionality of the new variable system. For example, if you have two different ARNs, one for `dev` stage and the other for `prod` stage, you can do the following: `${env:${opt:stage}_arn}`. This will make sure the correct env var is referenced based on the stage provided as an option. Of course you'll need to export both `dev_arn` and `prod_arn` env vars on your local system.
212:
213:Now you don't need `serverless.env.yml` at all, but you can still use it if you want. It's just not required anymore. Migrating to the new variable system is easy and you just need to know how the new system works and make small adjustments to how you store & reference your variables.

~~~

#### 8. bash

~~~
cd /testbed; grep -n "^resources" -B3 -A25 docs/providers/aws/guide/serverless.yml.md; sed -n 1,15p CHANGELOG.md; sed -n 408,480p lib/classes/Service.test.js; tail -45 lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js; cat tests/utils/index.js | head -80; grep -n -A5 "getDeepValue\|deep" lib/plugins/aws/deploy/index.js; sed -n 20,90p lib/plugins/aws/deploy/index.js; sed -n 395,445p lib/classes/Utils.test.js
~~~

**Result 8**

~~~
exit code 0, 0.4s
107-          enabled: false
108-
109-# The "Resources" your "Functions" use.  Raw AWS CloudFormation goes in here.
110:resources:
111-  Resources:
112-    usersTable:
113-      Type: AWS::DynamoDB::Table
114-      Properties:
115-        TableName: usersTable
116-        AttributeDefinitions:
117-          - AttributeName: email
118-            AttributeType: S
119-        KeySchema:
120-          - AttributeName: email
121-            KeyType: HASH
122-        ProvisionedThroughput:
123-          ReadCapacityUnits: 1
124-          WriteCapacityUnits: 1
125-```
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
    });

    it("should throw error if a function's event is not an array", () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'service-name',
        provider: 'aws',
        functions: {
          functionA: {
            events: {},
          },
        },
      };
      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        // if we reach this, then no error was thrown as expected
        // so make assertion fail intentionally to let us know something is wrong
        expect(1).to.equal(2);
      }).catch(e => {
        expect(e.name).to.be.equal('ServerlessError');
      });
    });

    it('should throw error if provider property is invalid', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'service-name',
        provider: 'invalid',
        functions: {},
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return serviceInstance.load().then(() => {
        // if we reach this, then no error was thrown as expected
        // so make assertion fail intentionally to let us know something is wrong
        expect(1).to.equal(2);
      }).catch(e => {
        expect(e.name).to.be.equal('ServerlessError');
      });
    });
  });

  describe('#update()', () => {
    it('should update service instance data', () => {
      const serverless = new Serverless();
      const serviceInstance = new Service(serverless);
      const newData = { service: 'newName' };
      const updatedInstance = serviceInstance.update(newData);
      expect(updatedInstance.service).to.be.equal('newName');
    });
  });

  describe('#getFunction()', () => {
    let serviceInstance;
    before(() => {
      const serverless = new Serverless();
      serviceInstance = new Service(serverless);
      serviceInstance.functions = {
        create: {
          handler: 'users.create',
        },
      };
    });
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .CustomDefinition).to.deep.equal(customResourcesMock.CustomDefinition);
      });
    });

    it('should keep the core template definitions when merging custom resources', () => {
      const customResourcesMock = {
        NewStringProp: 'New string prop',
        NewObjectProp: {
          newObjectPropKey: 'New object prop value',
        },
      };

      awsDeploy.serverless.service.resources = customResourcesMock;

      return awsDeploy.mergeCustomProviderResources().then(() => {
        expect(
          awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
            .AWSTemplateFormatVersion
        ).to.equal(
          coreCloudFormationTemplate.AWSTemplateFormatVersion
        );

        expect(
          awsDeploy.serverless.service.provider.compiledCloudFormationTemplate.Description
        ).to.equal(
          coreCloudFormationTemplate.Description
        );

        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ServerlessDeploymentBucket
        ).to.deep.equal(
          coreCloudFormationTemplate.Resources.ServerlessDeploymentBucket
        );

        expect(
          awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
            .Outputs.ServerlessDeploymentBucketName
        ).to.deep.equal(
          coreCloudFormationTemplate.Outputs.ServerlessDeploymentBucketName
        );
      });
    });
  });
});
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
    process.env.BUCKET_1 = `${serviceName}-1`;
    process.env.BUCKET_2 = `${serviceName}-2`;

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

    return S3.putObjectPromised(params)
      .then(() => {
        delete params.Body;
        return S3.deleteObjectPromised(params);
      });
  },

  publishSnsMessage(topicName, message) {
    const SNS = new AWS.SNS({ region: 'us-east-1' });
    BbPromise.promisifyAll(SNS, { suffix: 'Promised' });

    return SNS.listTopicsPromised()
      .then(data => {
        const topicArn = data.Topics.find(topic => RegExp(topicName, 'g')
          .test(topic.TopicArn)).TopicArn;

        const params = {
    this.provider = this.serverless.getProvider('aws');

    Object.assign(
      this,
      validate,
      createStack,
      generateArtifactDirectoryName,
      mergeCustomProviderResources,
      setBucketName,
      cleanupS3Bucket,
      uploadArtifacts,
      updateStack,
      monitorStack,
      configureStack,
      mergeIamTemplates
    );

    this.hooks = {
      'before:deploy:initialize': () => BbPromise.bind(this)
        .then(this.validate),

      'deploy:initialize': () => BbPromise.bind(this)
        .then(this.configureStack),

      'deploy:setupProviderConfiguration': () => BbPromise.bind(this)
        .then(this.createStack)
        .then(this.mergeIamTemplates),

      'before:deploy:compileFunctions': () => BbPromise.bind(this)
        .then(this.generateArtifactDirectoryName),

      'deploy:deploy': () => BbPromise.bind(this)
        .then(this.mergeCustomProviderResources)
        .then(this.setBucketName)
        .then(this.uploadArtifacts)
        .then(this.updateStack)
        .then(this.cleanupS3Bucket)
        .then(() => {
          if (this.options.noDeploy) this.serverless.cli.log('Did not deploy due to --noDeploy');
        }),
    };
  }
}

module.exports = AwsDeploy;
              },
              {
                s3: 'my.bucket',
              },
            ],
          },
          functionTwo: {
            memorySize: 16,
            timeout: 200,
            events: [
              {
                http: 'GET bar',
              },
              {
                sns: 'my-topic-name',
              },
            ],
          },
        },
        resources: {
          Resources: {
            foo: 'bar',
          },
        },
      };

      return utils.logStat(serverless).then(() => {
        expect(fetchStub.calledOnce).to.equal(true);
        expect(fetchStub.args[0][0]).to.equal('https://api.segment.io/v1/track');
        expect(fetchStub.args[0][1].method).to.equal('POST');
        expect(fetchStub.args[0][1].timeout).to.equal('1000');

        const parsedBody = JSON.parse(fetchStub.args[0][1].body);

        expect(parsedBody.userId.length).to.be.at.least(1);
        // command property
        expect(parsedBody.properties.command.name)
          .to.equal('');
        expect(parsedBody.properties.command
          .isRunInService).to.equal(false); // false because CWD is not a service
        expect(parsedBody.properties.command.filteredOptions)
          .to.deep.equal({});
        // service property
        expect(parsedBody.properties.service.numberOfCustomPlugins).to.equal(0);
        expect(parsedBody.properties.service.hasCustomResourcesDefined).to.equal(true);
        expect(parsedBody.properties.service.hasVariablesInCustomSectionDefined).to.equal(false);
        expect(parsedBody.properties.service.hasCustomVariableSyntaxDefined).to.equal(true);
        // functions property
        expect(parsedBody.properties.functions.numberOfFunctions).to.equal(2);
        expect(parsedBody.properties.functions.memorySizeAndTimeoutPerFunction[0]
          .memorySize).to.equal(1024);

~~~

**Assistant**

~~~
Merging has to happen after the variables resolve, so that every consumer, plugins included, sees plain objects. I'm writing the tests first: the issue's example end to end, then the related forms.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/lib/classes/Service.test.js",
 "old": "  describe('#getFunction()', () => {",
 "new": "  describe('#mergeResourceArrays()', () => {\n    let serviceInstance;\n\n    beforeEach(() => {\n      serviceInstance = new Service(new Serverless());\n    });\n\n    const mapSections = [\n      'Metadata', 'Parameters', 'Mappings', 'Conditions', 'Resources', 'Outputs',\n    ];\n    mapSections.forEach((section) => {\n      it(`should merge resources.${section} given as an array`, () => {\n        serviceInstance.resources = {\n          Description: 'desc',\n          [section]: [{ first: { a: 1 } }, { second: { b: [1, 2] } }],\n        };\n\n        serviceInstance.mergeResourceArrays();\n\n        expect(serviceInstance.resources).to.deep.equal({\n          Description: 'desc',\n          [section]: { first: { a: 1 }, second: { b: [1, 2] } },\n        });\n      });\n    });\n\n    it('should merge resources given as an array', () => {\n      serviceInstance.resources = [\n        { Resources: { first: { Type: 'A' } }, Outputs: { out: { Value: 1 } } },\n        { Resources: { second: { Type: 'B' } } },\n      ];\n\n      serviceInstance.mergeResourceArrays();\n\n      expect(serviceInstance.resources).to.deep.equal({\n        Resources: { first: { Type: 'A' }, second: { Type: 'B' } },\n        Outputs: { out: { Value: 1 } },\n      });\n    });\n\n    it('should merge arrays nested in other arrays', () => {\n      serviceInstance.resources = [\n        { Resources: [{ first: 1 }, [{ second: 2 }]] },\n        [{ Resources: { third: 3 } }],\n      ];\n\n      serviceInstance.mergeResourceArrays();\n\n      expect(serviceInstance.resources).to.deep.equal({\n        Resources: { first: 1, second: 2, third: 3 },\n      });\n    });\n\n    it('should let later entries overwrite earlier ones', () => {\n      serviceInstance.resources = {\n        Resources: [{ foo: { Type: 'A', Keep: true } }, { foo: { Type: 'B' } }],\n      };\n\n      serviceInstance.mergeResourceArrays();\n\n      expect(serviceInstance.resources.Resources).to.deep.equal({\n        foo: { Type: 'B', Keep: true },\n      });\n    });\n\n    it('should ignore empty entries', () => {\n      serviceInstance.resources = { Resources: ['', null, undefined, {}, { foo: 'bar' }] };\n      serviceInstance.mergeResourceArrays();\n      expect(serviceInstance.resources).to.deep.equal({ Resources: { foo: 'bar' } });\n\n      serviceInstance.resources = ['', null, undefined, { Resources: { foo: 'bar' } }];\n      serviceInstance.mergeResourceArrays();\n      expect(serviceInstance.resources).to.deep.equal({ Resources: { foo: 'bar' } });\n    });\n\n    it('should turn empty arrays into empty objects', () => {\n      serviceInstance.resources = { Resources: [] };\n      serviceInstance.mergeResourceArrays();\n      expect(serviceInstance.resources).to.deep.equal({ Resources: {} });\n\n      serviceInstance.resources = [];\n      serviceInstance.mergeResourceArrays();\n      expect(serviceInstance.resources).to.deep.equal({});\n    });\n\n    it('should not change resources without mergeable arrays', () => {\n      const resources = {\n        Transform: ['MacroA', 'MacroB'],\n        Resources: { foo: { Properties: { List: [{ a: 1 }, { b: 2 }] } } },\n        Outputs: null,\n      };\n      serviceInstance.resources = resources;\n      serviceInstance.mergeResourceArrays();\n      expect(serviceInstance.resources).to.equal(resources);\n      expect(serviceInstance.resources).to.deep.equal({\n        Transform: ['MacroA', 'MacroB'],\n        Resources: { foo: { Properties: { List: [{ a: 1 }, { b: 2 }] } } },\n        Outputs: null,\n      });\n    });\n\n    it('should tolerate missing resources', () => {\n      [undefined, null].forEach((value) => {\n        serviceInstance.resources = value;\n        serviceInstance.mergeResourceArrays();\n        expect(serviceInstance.resources).to.equal(value);\n      });\n    });\n\n    it('should throw if an array contains a non-object value', () => {\n      ['string', 42, true].forEach((value) => {\n        serviceInstance.resources = [value];\n        expect(() => serviceInstance.mergeResourceArrays()).to.throw(Error, /\"resources\"/);\n\n        serviceInstance.resources = { Resources: [value] };\n        expect(() => serviceInstance.mergeResourceArrays())\n          .to.throw(Error, /\"resources.Resources\"/);\n      });\n    });\n  });\n\n  describe('#getFunction()', () => {"
}
~~~

**Result 9**

~~~
Edited /testbed/lib/classes/Service.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/lib/Serverless.test.js",
 "old": "      serverless.run().then(() => done());\n    });\n",
 "new": "      serverless.run().then(() => done());\n    });\n\n    describe('when including multiple resource files', () => {\n      const runWithResources = (resourcesYml, files) => {\n        const SUtils = new Utils();\n        const tmpDirPath = testUtils.getTmpDirPath();\n        SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),\n          `service: new-service\\nprovider: aws\\n${resourcesYml}`);\n        Object.keys(files).forEach(name => SUtils\n          .writeFileSync(path.join(tmpDirPath, name), YAML.dump(files[name])));\n\n        const instance = new Serverless({ servicePath: tmpDirPath });\n        return instance.init().then(() => {\n          instance.processedInput = { commands: ['deploy'], options: {} };\n          sinon.stub(instance.utils, 'logStat').returns(BbPromise.resolve());\n          sinon.stub(instance.pluginManager, 'validateCommand');\n          sinon.stub(instance.pluginManager, 'run').returns(BbPromise.resolve());\n          return instance.run();\n        }).then(() => instance.service.resources);\n      };\n\n      it('should merge the files listed in resources.Resources', () => runWithResources([\n        'resources:',\n        '  Resources:',\n        '    - ${file(resources/first-cf-resources.yml)}',\n        '    - ${file(resources/second-cf-resources.yml)}',\n        '    - ${file(resources/missing.yml)}',\n      ].join('\\n'), {\n        'resources/first-cf-resources.yml': { first: { Type: 'AWS::S3::Bucket' } },\n        'resources/second-cf-resources.yml': {\n          second: { Type: 'AWS::SNS::Topic', Properties: { TopicName: '${self:service}' } },\n        },\n      }).then(resources => {\n        expect(resources).to.deep.equal({\n          Resources: {\n            first: { Type: 'AWS::S3::Bucket' },\n            second: { Type: 'AWS::SNS::Topic', Properties: { TopicName: 'new-service' } },\n          },\n        });\n      }));\n\n      it('should merge the files listed in resources', () => runWithResources([\n        'resources:',\n        '  - ${file(first.yml)}',\n        '  - ${file(second.yml)}',\n      ].join('\\n'), {\n        'first.yml': { Resources: { first: { Type: 'AWS::S3::Bucket' } } },\n        'second.yml': { Resources: { second: { Type: 'AWS::SNS::Topic' } } },\n      }).then(resources => {\n        expect(resources).to.deep.equal({\n          Resources: {\n            first: { Type: 'AWS::S3::Bucket' },\n            second: { Type: 'AWS::SNS::Topic' },\n          },\n        });\n      }));\n    });\n"
}
~~~

**Result 10**

~~~
Edited /testbed/lib/Serverless.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/lib/Serverless.test.js",
 "old": "const YAML = require('js-yaml');\n",
 "new": "const YAML = require('js-yaml');\nconst sinon = require('sinon');\nconst BbPromise = require('bluebird');\n"
}
~~~

**Result 11**

~~~
Edited /testbed/lib/Serverless.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js",
 "old": "    it('should keep the core template definitions when merging custom resources', () => {",
 "new": "    it('should merge custom resources which are given as arrays', () => {\n      awsDeploy.serverless.service.resources = {\n        Resources: [{ FakeResource1: { Foo: 'Bar' } }, { FakeResource2: { Foo: 'Baz' } }],\n      };\n\n      return awsDeploy.mergeCustomProviderResources().then(() => {\n        const template = awsDeploy.serverless.service.provider.compiledCloudFormationTemplate;\n        expect(template.Resources).to.have.all.keys(\n          'ServerlessDeploymentBucket', 'FakeResource1', 'FakeResource2');\n        expect(template.Resources.FakeResource1).to.deep.equal({ Foo: 'Bar' });\n        expect(template.Resources.FakeResource2).to.deep.equal({ Foo: 'Baz' });\n      });\n    });\n\n    it('should keep the core template definitions when merging custom resources', () => {"
}
~~~

**Result 12**

~~~
Edited /testbed/lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; node_modules/.bin/mocha lib/classes/Service.test.js lib/Serverless.test.js lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js 2>&1 | grep -A200 "passing" | cut -c1-200 | head -120
~~~

**Result 13**

~~~
exit code 0, 2.2s
  54 passing (418ms)
  16 failing

  1) Service #mergeResourceArrays() should merge resources.Metadata given as an array:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:487:25)
      at processImmediate (node:internal/timers:466:21)

  2) Service #mergeResourceArrays() should merge resources.Parameters given as an array:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:487:25)
      at processImmediate (node:internal/timers:466:21)

  3) Service #mergeResourceArrays() should merge resources.Mappings given as an array:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:487:25)
      at processImmediate (node:internal/timers:466:21)

  4) Service #mergeResourceArrays() should merge resources.Conditions given as an array:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:487:25)
      at processImmediate (node:internal/timers:466:21)

  5) Service #mergeResourceArrays() should merge resources.Resources given as an array:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:487:25)
      at processImmediate (node:internal/timers:466:21)

  6) Service #mergeResourceArrays() should merge resources.Outputs given as an array:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:487:25)
      at processImmediate (node:internal/timers:466:21)

  7) Service #mergeResourceArrays() should merge resources given as an array:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:502:23)
      at processImmediate (node:internal/timers:466:21)

  8) Service #mergeResourceArrays() should merge arrays nested in other arrays:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:516:23)
      at processImmediate (node:internal/timers:466:21)

  9) Service #mergeResourceArrays() should let later entries overwrite earlier ones:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:528:23)
      at processImmediate (node:internal/timers:466:21)

  10) Service #mergeResourceArrays() should ignore empty entries:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:537:23)
      at processImmediate (node:internal/timers:466:21)

  11) Service #mergeResourceArrays() should turn empty arrays into empty objects:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:547:23)
      at processImmediate (node:internal/timers:466:21)

  12) Service #mergeResourceArrays() should not change resources without mergeable arrays:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at Context.<anonymous> (lib/classes/Service.test.js:562:23)
      at processImmediate (node:internal/timers:466:21)

  13) Service #mergeResourceArrays() should tolerate missing resources:
     TypeError: serviceInstance.mergeResourceArrays is not a function
      at lib/classes/Service.test.js:574:25
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (lib/classes/Service.test.js:572:25)
      at processImmediate (node:internal/timers:466:21)

  14) Service #mergeResourceArrays() should throw if an array contains a non-object value:
     AssertionError: expected [Function] to throw error matching /"resources"/ but got 'serviceInstance.mergeResourceArrays is not a function'
      at lib/classes/Service.test.js:582:69
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (lib/classes/Service.test.js:580:28)
      at processImmediate (node:internal/timers:466:21)

  15) Serverless #run() should resolve if help is displayed or no commands are entered:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/lib/classes/Service.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/Serverless.js
  - /testbed/lib/classes/Service.test.js
      at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
      at Function.Module._load (node:internal/modules/cjs/loader:873:27)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at lib/classes/PluginManager.js:59:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:58:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:86:10)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:54:10)
      at lib/Serverless.js:64:28
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  16) Serverless #run() "before each" hook for "should set the provider object in the provider object":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
The first 14 fail because the feature is missing. 15 and 16 look like an existing test leaking an unreturned promise, so I'll check those against HEAD. Next, the source and docs.
~~~

#### 14. edit

~~~
{
 "path": "/testbed/lib/classes/Service.js",
 "old": "  getAllFunctions() {",
 "new": "  // merges \"resources\", or any of its sections, into a single object if given as an array\n  // NOTE: the variables need to be populated beforehand\n  mergeResourceArrays() {\n    // sections which are maps in CloudFormation (others, e.g. \"Transform\", can be real lists)\n    const mapSections = [\n      'Metadata',\n      'Parameters',\n      'Mappings',\n      'Conditions',\n      'Resources',\n      'Outputs',\n    ];\n\n    const mergeArray = (array, propertyPath) => _.flattenDeep(array).reduce((memo, value) => {\n      // e.g. a reference to an empty or a non existing file\n      if (_.isNil(value) || value === '') return memo;\n\n      if (!_.isPlainObject(value)) {\n        throw new SError(`\"${propertyPath}\" must only contain objects when` +\n                         ` it is an array, but it contains \"${value}\"`);\n      }\n      return _.merge(memo, value);\n    }, {});\n\n    const mergeSections = (resources) => {\n      mapSections.forEach((section) => {\n        if (_.isPlainObject(resources) && _.isArray(resources[section])) {\n          resources[section] = // eslint-disable-line no-param-reassign\n            mergeArray(resources[section], `resources.${section}`);\n        }\n      });\n      return resources;\n    };\n\n    this.resources = _.isArray(this.resources)\n      ? mergeArray(_.flattenDeep(this.resources).map(mergeSections), 'resources')\n      : mergeSections(this.resources);\n  }\n\n  getAllFunctions() {"
}
~~~

**Result 14**

~~~
Edited /testbed/lib/classes/Service.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/lib/Serverless.js",
 "old": "    this.variables.populateService(this.pluginManager.cliOptions);\n",
 "new": "    this.variables.populateService(this.pluginManager.cliOptions);\n\n    // merge resources given as arrays (e.g. multiple resource files), so that\n    // all plugins can rely on them being objects\n    this.service.mergeResourceArrays();\n"
}
~~~

**Result 15**

~~~
Edited /testbed/lib/Serverless.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js",
 "old": "  mergeCustomProviderResources() {\n",
 "new": "  mergeCustomProviderResources() {\n    // plugins might have changed the resources since the service was loaded\n    this.serverless.service.mergeResourceArrays();\n\n"
}
~~~

**Result 16**

~~~
Edited /testbed/lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/docs/providers/aws/guide/variables.md",
 "old": "will be resolved and loaded into the `Resources` section.\n",
 "new": "will be resolved and loaded into the `Resources` section.\n\nYou can also split your resources into multiple files by using an array. The files are merged in the given order, so if the same property is defined more than once the last definition wins:\n\n```yml\nresources:\n  Resources:\n    - ${file(resources/first-cf-resources.yml)}\n    - ${file(resources/second-cf-resources.yml)}\n```\n\n```yml\n# resources/first-cf-resources.yml\nusersBucket:\n  Type: AWS::S3::Bucket\n```\n\nThis works for the `Metadata`, `Parameters`, `Mappings`, `Conditions`, `Resources` and `Outputs` sections.\n\nIf your files should define more than one section, use an array for `resources` itself. In this case each file has to include the section names:\n\n```yml\nresources:\n  - ${file(resources/first-cf-resources.yml)}\n  - ${file(resources/second-cf-resources.yml)}\n```\n\n```yml\n# resources/first-cf-resources.yml\nResources:\n  usersBucket:\n    Type: AWS::S3::Bucket\nOutputs:\n  usersBucketName:\n    Value:\n      Ref: usersBucket\n```\n"
}
~~~

**Result 17**

~~~
Edited /testbed/docs/providers/aws/guide/variables.md (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/docs/providers/aws/guide/resources.md",
 "old": "might introduce unexpected behavior.\n",
 "new": "might introduce unexpected behavior.\n\nIf your resources get too large for a single file, you can [split them into multiple files](./variables.md#multiple-configuration-files).\n"
}
~~~

**Result 18**

~~~
Edited /testbed/docs/providers/aws/guide/resources.md (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; node_modules/.bin/eslint lib; node_modules/.bin/mocha lib/classes/Service.test.js lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js 2>&1 | grep -A60 \"passing\"\necho ---- Serverless; node_modules/.bin/mocha lib/Serverless.test.js -g \"multiple resource\" 2>&1 | tail -30\necho ---- full; node_modules/.bin/_mocha '!(node_modules)/**/*.test.js' --recursive -R dot 2>&1 | grep -A60 passing | cut -c1-180\nrm -rf /tmp/base; mkdir /tmp/base; git archive HEAD | tar x -C /tmp/base; ln -s /testbed/node_modules /tmp/base/node_modules\ncd /tmp/base; echo ---- base; node_modules/.bin/_mocha '!(node_modules)/**/*.test.js' --recursive -R dot 2>&1 | grep -A60 passing | cut -c1-180; rm -rf /tmp/base; cd /testbed; git status --short",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 25.8s
(node:397) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:397) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:397) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  47 passing (201ms)

---- Serverless


  Serverless
    #run()
      when including multiple resource files
        ✓ should merge the files listed in resources.Resources (63ms)
        ✓ should merge the files listed in resources


  2 passing (207ms)

---- full
  739 passing (8s)
  3 failing

  1) Utils "before each" hook:
     Uncaught ServerlessError: Provider "invalid" is not supported. Valid values for provider are: aws, azure, google, ibm. Please provide one of those values to the "provider" pro
      at lib/classes/Service.js:86:17

  2) Serverless #run() should resolve if help is displayed or no commands are entered:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/lib/classes/CLI.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/Serverless.js
  - /testbed/lib/classes/CLI.test.js
      at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
      at Function.Module._load (node:internal/modules/cjs/loader:873:27)
      at Function.Module._load (node_modules/mock-require/index.js:14:22)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at lib/classes/PluginManager.js:59:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:58:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:86:10)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:54:10)
      at lib/Serverless.js:64:28
      at runMicrotasks (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  3) Serverless #run() "before each" hook for "should set the provider object in the provider object":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)



---- base
  722 passing (9s)
  3 failing

  1) Utils "before each" hook:
     Uncaught ServerlessError: Provider "invalid" is not supported. Valid values for provider are: aws, azure, google, ibm. Please provide one of those values to the "provider" pro
      at lib/classes/Service.js:86:17

  2) Serverless #run() should resolve if help is displayed or no commands are entered:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /tmp/base/lib/classes/PluginManager.js
- /tmp/base/lib/Serverless.js
- /tmp/base/lib/classes/CLI.test.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /tmp/base/lib/classes/PluginManager.js
  - /tmp/base/lib/Serverless.js
  - /tmp/base/lib/classes/CLI.test.js
      at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
      at Function.Module._load (node:internal/modules/cjs/loader:873:27)
      at Function.Module._load (/testbed/node_modules/mock-require/index.js:14:22)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at lib/classes/PluginManager.js:59:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:58:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:86:10)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:54:10)
      at lib/Serverless.js:64:28
      at runMicrotasks (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  3) Serverless #getProvider() should return the provider object:
     AssertionError: expected false to deeply equal undefined
      at Assertion.assertEqual (/testbed/node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> [as equal] (/testbed/node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/Serverless.test.js:226:40)
      at processImmediate (node:internal/timers:466:21)



 M docs/providers/aws/guide/resources.md
 M docs/providers/aws/guide/variables.md
 M lib/Serverless.js
 M lib/Serverless.test.js
 M lib/classes/Service.js
 M lib/classes/Service.test.js
 M lib/plugins/aws/deploy/lib/mergeCustomProviderResources.js
 M lib/plugins/aws/deploy/lib/mergeCustomProviderResources.test.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
You can now split `resources` across several files using an array, exactly as the issue shows. The new tests and lint pass. The full suite still has 3 failures, and an untouched checkout also has 3. They come from existing tests that leave promises running, so errors like `Cannot find module 'testPlugin'` land on whichever test is running at that moment.

**What works now**
- **Issue syntax:** `resources.Resources` can be a list of files, each holding a map of resources. The same works for `Metadata`, `Parameters`, `Mappings`, `Conditions` and `Outputs`.
- **Whole-file lists:** `resources` itself can be a list, where each file includes its own section names (`Resources:`, `Outputs:` and so on).
- **Conflicts:** files merge in order, and the later definition wins.
- **Missing or empty files:** these are skipped silently, as a missing `Resources: ${file(...)}` already is.
- **Invalid entries:** a string or number in the list gives a clear error naming the section.
- **Unchanged:** other lists are left alone, such as `Transform`, which can be a real list in CloudFormation.

**How it's done**
- A new `mergeResourceArrays()` in `lib/classes/Service.js` does the merging.
- `lib/Serverless.js` calls it right after variables are resolved, so plugins see plain objects.
- The AWS deploy step calls it again in case a plugin has changed `resources` since then.

I documented both forms in `variables.md` and linked to them from `resources.md`.

**Limitation:** variables are resolved before the merge, so something like `${self:resources.Resources.myTable}` won't find a resource defined inside a list.
~~~

Session completed.
