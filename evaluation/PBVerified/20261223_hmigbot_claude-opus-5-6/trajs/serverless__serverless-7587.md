# serverless__serverless-7587

Local evaluation result: unresolved.

Submitted patch SHA-256: `eef4fb8387167190c4fd2153e6547b334ac1e4f1930f7d52e376aa82162c29ca`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat lib/plugins/aws/info/getResourceCount.js; ls lib/plugins/aws/info; cat $(find lib test -path '*info/getResourceCount.test.js'); grep -rn "listStackResources\|NextToken\|nextToken" lib test --include=*.js | grep -v node_modules; grep -n '"test\|"lint\|mocha' package.json
~~~

**Result 1**

~~~
exit code 0, 0.2s
7479a9ae8 fix(AWS HTTP API): Support HTTP API name customization (#7434)
0480038f4 docs: Add documentation for dashboard log-based polling option (#7585)
80f1c798a chore: Release v1.67.3
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');

module.exports = {
  getResourceCount() {
    const stackName = this.provider.naming.getStackName();

    return this.provider
      .request('CloudFormation', 'listStackResources', { StackName: stackName })
      .then(result => {
        if (!_.isEmpty(result)) {
          this.gatheredData.info.resourceCount = result.StackResourceSummaries.length;
        }
        return BbPromise.resolve();
      });
  },
};
display.js
display.test.js
getApiKeyValues.js
getApiKeyValues.test.js
getResourceCount.js
getResourceCount.test.js
getStackInfo.js
getStackInfo.test.js
index.js
index.test.js
/usr/bin/find: 'test': No such file or directory
'use strict';

const chai = require('chai');
chai.use(require('chai-as-promised'));
const expect = require('chai').expect;
const sinon = require('sinon');
const AwsInfo = require('./index');
const AwsProvider = require('../provider/awsProvider');
const Serverless = require('../../../Serverless');

describe('#getResourceCount()', () => {
  let serverless;
  let awsInfo;
  let listStackResourcesStub;

  beforeEach(() => {
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless, options));
    serverless.service.service = 'my-service';
    serverless.service.functions = {
      hello: {},
      world: {},
    };
    awsInfo = new AwsInfo(serverless, options);

    listStackResourcesStub = sinon.stub(awsInfo.provider, 'request');
  });

  afterEach(() => {
    awsInfo.provider.request.restore();
  });

  it('attach resourceCount to this.gatheredData after listStackResources call', () => {
    const listStackResourcesResponse = {
      ResponseMetadata: { RequestId: '81386aed-258b-11e8-b3e8-a937105b7db3' },
      StackResourceSummaries: [
        {
          LogicalResourceId: 'ApiGatewayDeployment1520814106863',
          PhysicalResourceId: 'eoa2a2',
          ResourceType: 'AWS::ApiGateway::Deployment',
          LastUpdatedTimestamp: '2018-03-12T00:22:40.680Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'ApiGatewayMethodHelloGet',
          PhysicalResourceId: 'hello-ApiGa-11R27BUE48W38',
          ResourceType: 'AWS::ApiGateway::Method',
          LastUpdatedTimestamp: '2018-03-12T00:22:37.478Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'ApiGatewayResourceHello',
          PhysicalResourceId: 'az5f7l',
          ResourceType: 'AWS::ApiGateway::Resource',
          LastUpdatedTimestamp: '2018-03-12T00:22:22.916Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'ApiGatewayRestApi',
          PhysicalResourceId: 'n1uk4p7kl0',
          ResourceType: 'AWS::ApiGateway::RestApi',
          LastUpdatedTimestamp: '2018-03-12T00:22:19.768Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'HelloLambdaFunction',
          PhysicalResourceId: 'hello-world-2-dev-hello',
          ResourceType: 'AWS::Lambda::Function',
          LastUpdatedTimestamp: '2018-03-12T00:22:34.095Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'HelloLambdaPermissionApiGateway',
          PhysicalResourceId: 'hello-world-2-dev-HelloLambdaPermissionApiGateway-18KKZXJG1DPF5',
          ResourceType: 'AWS::Lambda::Permission',
          LastUpdatedTimestamp: '2018-03-12T00:22:46.950Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'HelloLambdaVersiongZDaMtQjEhvXacHdpTLnQ61zDCdI2IWVYCbuE50pj8',
          PhysicalResourceId:
            'arn:aws:lambda:us-east-1:111111111:function:hello-world-2-dev-hello:2',
          ResourceType: 'AWS::Lambda::Version',
          LastUpdatedTimestamp: '2018-03-12T00:22:37.256Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'HelloLogGroup',
          PhysicalResourceId: '/aws/lambda/hello-world-2-dev-hello',
          ResourceType: 'AWS::Logs::LogGroup',
          LastUpdatedTimestamp: '2018-03-12T00:22:20.095Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'IamRoleLambdaExecution',
          PhysicalResourceId: 'hello-world-2-dev-us-east-1-lambdaRole',
          ResourceType: 'AWS::IAM::Role',
          LastUpdatedTimestamp: '2018-03-12T00:22:30.995Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
        {
          LogicalResourceId: 'ServerlessDeploymentBucket',
          PhysicalResourceId: 'hello-world-2-dev-serverlessdeploymentbucket-1e3l68m8zaz7i',
          ResourceType: 'AWS::S3::Bucket',
          LastUpdatedTimestamp: '2018-03-12T00:22:11.380Z',
          ResourceStatus: 'CREATE_COMPLETE',
        },
      ],
    };

    listStackResourcesStub.resolves(listStackResourcesResponse);

    awsInfo.gatheredData = {
      info: {
        functions: [],
        endpoints: [],
        service: '',
        stage: '',
        region: '',
        stack: '',
      },
      outputs: [],
    };

    return expect(awsInfo.getResourceCount()).to.be.fulfilled.then(() => {
      expect(listStackResourcesStub.calledOnce).to.equal(true);
      expect(
        listStackResourcesStub.calledWithExactly('CloudFormation', 'listStackResources', {
          StackName: awsInfo.provider.naming.getStackName(),
        })
      ).to.equal(true);

      expect(awsInfo.gatheredData.info.resourceCount).to.equal(10);
    });
  });
});
/usr/bin/grep: test: No such file or directory
lib/plugins/aws/provider/awsProvider.js:658:    if (next) params.NextToken = next;
lib/plugins/aws/provider/awsProvider.js:660:    return this.request('CloudFormation', 'listStackResources', params).then(res => {
lib/plugins/aws/provider/awsProvider.js:662:      if (!res.NextToken) {
lib/plugins/aws/provider/awsProvider.js:665:      return this.getStackResources(res.NextToken, allResources);
lib/plugins/aws/logs/index.js:77:    if (this.options.nextToken) params.nextToken = this.options.nextToken;
lib/plugins/aws/logs/index.js:109:      if (results.nextToken) {
lib/plugins/aws/logs/index.js:110:        this.options.nextToken = results.nextToken;
lib/plugins/aws/logs/index.js:112:        delete this.options.nextToken;
lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js:37:  function recursiveFind(nextToken) {
lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js:38:    if (nextToken) params.NextToken = nextToken;
lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js:47:        if (result.NextToken) return recursiveFind(result.NextToken);
lib/plugins/aws/info/getResourceCount.js:11:      .request('CloudFormation', 'listStackResources', { StackName: stackName })
lib/plugins/aws/info/getResourceCount.test.js:14:  let listStackResourcesStub;
lib/plugins/aws/info/getResourceCount.test.js:30:    listStackResourcesStub = sinon.stub(awsInfo.provider, 'request');
lib/plugins/aws/info/getResourceCount.test.js:37:  it('attach resourceCount to this.gatheredData after listStackResources call', () => {
lib/plugins/aws/info/getResourceCount.test.js:38:    const listStackResourcesResponse = {
lib/plugins/aws/info/getResourceCount.test.js:115:    listStackResourcesStub.resolves(listStackResourcesResponse);
lib/plugins/aws/info/getResourceCount.test.js:130:      expect(listStackResourcesStub.calledOnce).to.equal(true);
lib/plugins/aws/info/getResourceCount.test.js:132:        listStackResourcesStub.calledWithExactly('CloudFormation', 'listStackResources', {
58:    "integration-test-run-all": "mocha-isolated --pass-through-aws-creds --skip-fs-cleanup-check --max-workers=20 tests/integration-all/**/tests.js",
59:    "integration-test-run-basic": "mocha tests/integration-basic/tests.js",
60:    "integration-test-run-package": "mocha-isolated --skip-fs-cleanup-check tests/integration-package/**/*.tests.js",
61:    "lint": "eslint . --cache",
62:    "lint:fix": "npm run lint -- --fix",
63:    "lint:updated": "pipe-git-updated --ext=js -- eslint --cache",
73:    "test": "mocha \"!(node_modules)/**/*.test.js\"",
74:    "test:ci": "npm run prettier-check:updated && npm run lint:updated && npm run test:isolated",
75:    "test:isolated": "mocha-isolated"
95:  "mocha": {
96:    "reporter": "./tests/mocha-reporter",
115:      "tests/**",
143:    "mocha": "^6.2.3",
144:    "mocha-lcov-reporter": "^1.3.0",

~~~

#### 2. bash

~~~
cd /testbed; grep -rn "resourceCount\|getResourceCount" lib test docs | head -40; git log --oneline -5 -- lib/plugins/aws/info/getResourceCount.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
/usr/bin/grep: test: No such file or directory
lib/plugins/aws/info/getResourceCount.js:7:  getResourceCount() {
lib/plugins/aws/info/getResourceCount.js:14:          this.gatheredData.info.resourceCount = result.StackResourceSummaries.length;
lib/plugins/aws/info/display.js:16:    message += `${chalk.yellow('resources:')} ${info.resourceCount}`;
lib/plugins/aws/info/display.js:18:    if (_.has(info, 'resourceCount') && info.resourceCount >= 150) {
lib/plugins/aws/info/display.js:20:      message += `  You have ${info.resourceCount} resources in your service.\n`;
lib/plugins/aws/info/index.js:6:const getResourceCount = require('./getResourceCount');
lib/plugins/aws/info/index.js:15:    Object.assign(this, validate, getStackInfo, getResourceCount, getApiKeyValues, display);
lib/plugins/aws/info/index.js:53:          .then(this.getResourceCount)
lib/plugins/aws/info/display.test.js:35:        resourceCount: 10,
lib/plugins/aws/info/display.test.js:75:    awsInfo.gatheredData.info.resourceCount = 150;
lib/plugins/aws/info/index.test.js:14:  let getResourceCountStub;
lib/plugins/aws/info/index.test.js:39:    getResourceCountStub = sinon.stub(awsInfo, 'getResourceCount').resolves();
lib/plugins/aws/info/index.test.js:52:    awsInfo.getResourceCount.restore();
lib/plugins/aws/info/index.test.js:77:        expect(getResourceCountStub.calledAfter(getStackInfoStub)).to.equal(true);
lib/plugins/aws/info/index.test.js:91:          expect(getResourceCountStub.calledAfter(getStackInfoStub)).to.equal(true);
lib/plugins/aws/info/getResourceCount.test.js:11:describe('#getResourceCount()', () => {
lib/plugins/aws/info/getResourceCount.test.js:37:  it('attach resourceCount to this.gatheredData after listStackResources call', () => {
lib/plugins/aws/info/getResourceCount.test.js:129:    return expect(awsInfo.getResourceCount()).to.be.fulfilled.then(() => {
lib/plugins/aws/info/getResourceCount.test.js:137:      expect(awsInfo.gatheredData.info.resourceCount).to.equal(10);
4944f471b Prettify
0f42d4ccb PR fixes
39b62d96b Add resource count and warning to info display

~~~

#### 3. bash

~~~
cd /testbed; sed -n 640,675p lib/plugins/aws/provider/awsProvider.js; cat lib/plugins/aws/info/index.js; tail -30 lib/plugins/aws/info/getStackInfo.js; grep -rn "getStackResources" lib --include=*.js; sed -n 1,35p lib/plugins/aws/info/display.js; sed -n 55,100p lib/plugins/aws/info/index.test.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
   */
  getApiGatewayWebsocketApiId() {
    if (
      this.serverless.service.provider.apiGateway &&
      this.serverless.service.provider.apiGateway.websocketApiId
    ) {
      return this.serverless.service.provider.apiGateway.websocketApiId;
    }

    return { Ref: this.naming.getWebsocketsApiLogicalId() };
  }

  getStackResources(next, resourcesParam) {
    let resources = resourcesParam;
    const params = {
      StackName: this.naming.getStackName(),
    };
    if (!resources) resources = [];
    if (next) params.NextToken = next;

    return this.request('CloudFormation', 'listStackResources', params).then(res => {
      const allResources = resources.concat(res.StackResourceSummaries);
      if (!res.NextToken) {
        return allResources;
      }
      return this.getStackResources(res.NextToken, allResources);
    });
  }
}

module.exports = AwsProvider;
'use strict';

const BbPromise = require('bluebird');
const validate = require('../lib/validate');
const getStackInfo = require('./getStackInfo');
const getResourceCount = require('./getResourceCount');
const getApiKeyValues = require('./getApiKeyValues');
const display = require('./display');

class AwsInfo {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
    this.options = options || {};
    Object.assign(this, validate, getStackInfo, getResourceCount, getApiKeyValues, display);

    this.commands = {
      aws: {
        type: 'entrypoint',
        commands: {
          info: {
            lifecycleEvents: [
              'validate',
              'gatherData',
              'displayServiceInfo',
              'displayApiKeys',
              'displayEndpoints',
              'displayFunctions',
              'displayLayers',
              'displayStackOutputs',
            ],
          },
        },
      },
    };

    this.hooks = {
      'info:info': () => this.serverless.pluginManager.spawn('aws:info'),

      'deploy:deploy': () =>
        BbPromise.bind(this).then(() => {
          if (this.options.noDeploy) {
            return BbPromise.resolve();
          }
          return this.serverless.pluginManager.spawn('aws:info');
        }),

      'aws:info:validate': () => BbPromise.bind(this).then(this.validate),

      'aws:info:gatherData': () =>
        BbPromise.bind(this)
          .then(this.getStackInfo)
          .then(this.getResourceCount)
          .then(this.getApiKeyValues),

      'aws:info:displayServiceInfo': () => BbPromise.bind(this).then(this.displayServiceInfo),

      'aws:info:displayApiKeys': () => BbPromise.bind(this).then(this.displayApiKeys),

      'aws:info:displayEndpoints': () => BbPromise.bind(this).then(this.displayEndpoints),

      'aws:info:displayFunctions': () => BbPromise.bind(this).then(this.displayFunctions),

      'aws:info:displayLayers': () => BbPromise.bind(this).then(this.displayLayers),

      'aws:info:displayStackOutputs': () => BbPromise.bind(this).then(this.displayStackOutputs),
    };
  }
}

module.exports = AwsInfo;
        );
        if (cloudFrontDomainName) {
          this.gatheredData.info.cloudFront = cloudFrontDomainName.OutputValue;
        }

        // Endpoints
        outputs
          .filter(x => x.OutputKey.match(serviceEndpointOutputRegex))
          .forEach(x => {
            if (x.OutputKey === 'HttpApiUrl') {
              this.gatheredData.info.endpoints.push(`httpApi: ${x.OutputValue}`);
            } else {
              this.gatheredData.info.endpoints.push(x.OutputValue);
            }
            if (
              this.serverless.service.deployment &&
              this.serverless.service.deployment.deploymentId
            ) {
              this.serverless.service.deployment.apiId = x.OutputValue.split('//')[1].split('.')[0];
            }
          });
      }
      if (stackData.externalHttpApiEndpoint) {
        this.gatheredData.info.endpoints.push(`httpApi: ${stackData.externalHttpApiEndpoint}`);
      }

      return BbPromise.resolve();
    });
  },
};
lib/plugins/aws/provider/awsProvider.js:652:  getStackResources(next, resourcesParam) {
lib/plugins/aws/provider/awsProvider.js:665:      return this.getStackResources(res.NextToken, allResources);
'use strict';

const chalk = require('chalk');
const _ = require('lodash');

module.exports = {
  displayServiceInfo() {
    const info = this.gatheredData.info;

    let message = '';
    message += `${chalk.yellow.underline('Service Information')}\n`;
    message += `${chalk.yellow('service:')} ${info.service}\n`;
    message += `${chalk.yellow('stage:')} ${info.stage}\n`;
    message += `${chalk.yellow('region:')} ${info.region}\n`;
    message += `${chalk.yellow('stack:')} ${info.stack}\n`;
    message += `${chalk.yellow('resources:')} ${info.resourceCount}`;

    if (_.has(info, 'resourceCount') && info.resourceCount >= 150) {
      message += `\n${chalk.red('WARNING:')}\n`;
      message += `  You have ${info.resourceCount} resources in your service.\n`;
      message += '  CloudFormation has a hard limit of 200 resources in a service.\n';
      message += '  For advice on avoiding this limit, check out this link: http://bit.ly/2IiYB38.';
    }

    this.serverless.cli.consoleLog(message);
    return message;
  },

  displayApiKeys() {
    const conceal = this.options.conceal;
    const info = this.gatheredData.info;
    let apiKeysMessage = `${chalk.yellow('api keys:')}`;

    if (info.apiKeys && info.apiKeys.length > 0) {
      info.apiKeys.forEach(apiKeyInfo => {
    awsInfo.displayApiKeys.restore();
    awsInfo.displayEndpoints.restore();
    awsInfo.displayFunctions.restore();
    awsInfo.displayStackOutputs.restore();
  });

  describe('#constructor()', () => {
    it('should have hooks', () => expect(awsInfo.hooks).to.be.not.empty);

    it('should set the provider variable to the AwsProvider instance', () =>
      expect(awsInfo.provider).to.be.instanceof(AwsProvider));

    it('should set an empty options object if no options are given', () => {
      const awsInfoWithEmptyOptions = new AwsInfo(serverless);

      expect(awsInfoWithEmptyOptions.options).to.deep.equal({});
    });

    it('should run promise chain in order for "info:info" hook', () =>
      awsInfo.hooks['info:info']().then(() => {
        expect(validateStub.calledOnce).to.equal(true);
        expect(getStackInfoStub.calledAfter(validateStub)).to.equal(true);
        expect(getResourceCountStub.calledAfter(getStackInfoStub)).to.equal(true);
        expect(displayServiceInfoStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
        expect(displayApiKeysStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
        expect(displayEndpointsStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
        expect(displayFunctionsStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
        expect(displayLayersStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
        expect(displayStackOutputsStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
      }));

    describe('when running "deploy:deploy" hook', () => {
      it('should run promise chain in order if no deploy is not set', () =>
        awsInfo.hooks['deploy:deploy']().then(() => {
          expect(validateStub.calledOnce).to.equal(true);
          expect(getStackInfoStub.calledAfter(validateStub)).to.equal(true);
          expect(getResourceCountStub.calledAfter(getStackInfoStub)).to.equal(true);
          expect(displayServiceInfoStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
          expect(displayApiKeysStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
          expect(displayEndpointsStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
          expect(displayFunctionsStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
          expect(displayLayersStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
          expect(displayStackOutputsStub.calledAfter(getApiKeyValuesStub)).to.equal(true);
        }));
    });
  });

~~~

**Solver note**

~~~
The paginated helper `getStackResources` exists but nothing calls it, and it would count an empty response as one resource. I'm writing tests for multi-page, single-page and empty responses next.


~~~

#### 4. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/info/getResourceCount.test.js",
 "old": "      expect(awsInfo.gatheredData.info.resourceCount).to.equal(10);\n    });\n  });\n",
 "new": "      expect(awsInfo.gatheredData.info.resourceCount).to.equal(10);\n    });\n  });\n\n  describe('pagination', () => {\n    const createPage = (size, NextToken) => {\n      const page = {\n        StackResourceSummaries: Array.from({ length: size }, (_, index) => ({\n          LogicalResourceId: `Resource${index}`,\n        })),\n      };\n      if (NextToken) page.NextToken = NextToken;\n      return page;\n    };\n\n    beforeEach(() => {\n      awsInfo.gatheredData = { info: {}, outputs: [] };\n    });\n\n    it('should count resources from all pages', () => {\n      listStackResourcesStub.onCall(0).resolves(createPage(100, 'token-1'));\n      listStackResourcesStub.onCall(1).resolves(createPage(100, 'token-2'));\n      listStackResourcesStub.onCall(2).resolves(createPage(23));\n\n      return awsInfo.getResourceCount().then(() => {\n        const StackName = awsInfo.provider.naming.getStackName();\n        expect(listStackResourcesStub.args).to.deep.equal([\n          ['CloudFormation', 'listStackResources', { StackName }],\n          ['CloudFormation', 'listStackResources', { StackName, NextToken: 'token-1' }],\n          ['CloudFormation', 'listStackResources', { StackName, NextToken: 'token-2' }],\n        ]);\n        expect(awsInfo.gatheredData.info.resourceCount).to.equal(223);\n      });\n    });\n\n    it('should not request another page when exactly one full page is returned', () => {\n      listStackResourcesStub.resolves(createPage(100));\n\n      return awsInfo.getResourceCount().then(() => {\n        expect(listStackResourcesStub.calledOnce).to.equal(true);\n        expect(awsInfo.gatheredData.info.resourceCount).to.equal(100);\n      });\n    });\n\n    it('should not set resourceCount on empty response', () => {\n      listStackResourcesStub.resolves({});\n\n      return awsInfo.getResourceCount().then(() => {\n        expect(listStackResourcesStub.calledOnce).to.equal(true);\n        expect(awsInfo.gatheredData.info).to.not.have.property('resourceCount');\n      });\n    });\n  });\n"
}
~~~

**Result 4**

~~~
Edited /testbed/lib/plugins/aws/info/getResourceCount.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
cd /testbed; npx mocha lib/plugins/aws/info/getResourceCount.test.js 2>&1 | tail -50
~~~

**Result 5**

~~~
exit code 0, 2.1s
  #getResourceCount()
(node:175) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
    ✓ attach resourceCount to this.gatheredData after listStackResources call
    pagination
      1) should count resources from all pages
      ✓ should not request another page when exactly one full page is returned
      ✓ should not set resourceCount on empty response


  3 passing (39ms)
  1 failing

  1) #getResourceCount()
       pagination
         should count resources from all pages:

      AssertionError: expected [ [ 'CloudFormation', …(2) ] ] to deeply equal [ [ 'CloudFormation', …(2) ], …(2) ]
      + expected - actual

           {
             "StackName": "my-service-dev"
           }
         ]
      +  [
      +    "CloudFormation"
      +    "listStackResources"
      +    {
      +      "NextToken": "token-1"
      +      "StackName": "my-service-dev"
      +    }
      +  ]
      +  [
      +    "CloudFormation"
      +    "listStackResources"
      +    {
      +      "NextToken": "token-2"
      +      "StackName": "my-service-dev"
      +    }
      +  ]
       ]

      at /testbed/lib/plugins/aws/info/getResourceCount.test.js:163:53




~~~

**Assistant**

~~~
The multi-page test fails for the reason in the issue, so now the fix.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/info/getResourceCount.js",
 "old": "    const stackName = this.provider.naming.getStackName();\n\n    return this.provider\n      .request('CloudFormation', 'listStackResources', { StackName: stackName })\n      .then(result => {\n        if (!_.isEmpty(result)) {\n          this.gatheredData.info.resourceCount = result.StackResourceSummaries.length;\n        }\n        return BbPromise.resolve();\n      });\n  },",
 "new": "    const stackName = this.provider.naming.getStackName();\n\n    // Response is paginated (max 100 resources per page)\n    const countResources = (nextToken, previousCount) => {\n      const params = { StackName: stackName };\n      if (nextToken) params.NextToken = nextToken;\n\n      return this.provider\n        .request('CloudFormation', 'listStackResources', params)\n        .then(result => {\n          if (_.isEmpty(result)) return BbPromise.resolve();\n\n          const resourceCount = previousCount + result.StackResourceSummaries.length;\n          if (result.NextToken) return countResources(result.NextToken, resourceCount);\n\n          this.gatheredData.info.resourceCount = resourceCount;\n          return BbPromise.resolve();\n        });\n    };\n\n    return countResources(null, 0);\n  },"
}
~~~

**Result 6**

~~~
Edited /testbed/lib/plugins/aws/info/getResourceCount.js (1 replacement(s)).
~~~

#### 7. bash

~~~
cd /testbed; npx mocha "lib/plugins/aws/info/*.test.js" 2>&1 | tail -40; npx eslint lib/plugins/aws/info; npx prettier --check "lib/plugins/aws/info/*.js"; npx prettier lib/plugins/aws/info/getResourceCount.js | diff lib/plugins/aws/info/getResourceCount.js -; git status --short
~~~

**Result 7**

~~~
exit code 0, 6.2s
    ✓ should support a mix of https and wss endpoints
    ✓ should not display any endpoint info if none is given
    ✓ should display cloudfront endpoint if given
    ✓ should display functions if given
    ✓ should display CloudFormation outputs when verbose output is requested

  #getApiKeyValues()
(node:224) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
    ✓ should add API Key values to this.gatheredData if API key names are available
    ✓ should resolve if AWS does not return API key values
    ✓ should resolve if API key names are not available

  #getResourceCount()
    ✓ attach resourceCount to this.gatheredData after listStackResources call
    pagination
      ✓ should count resources from all pages
      ✓ should not request another page when exactly one full page is returned
      ✓ should not set resourceCount on empty response

  #getStackInfo()
    ✓ attach info from describeStack call to this.gatheredData if result is available
    ✓ should resolve if result is empty

  AwsInfo
    #constructor()
      ✓ should have hooks
      ✓ should set the provider variable to the AwsProvider instance
      ✓ should set an empty options object if no options are given
      ✓ should run promise chain in order for "info:info" hook
      when running "deploy:deploy" hook
        ✓ should run promise chain in order if no deploy is not set


  25 passing (141ms)

Checking formatting...
lib/plugins/aws/info/getResourceCount.js
Code style issues found in the above file(s). Forgot to run Prettier?
15,18c15,16
<       return this.provider
<         .request('CloudFormation', 'listStackResources', params)
<         .then(result => {
<           if (_.isEmpty(result)) return BbPromise.resolve();
---
>       return this.provider.request('CloudFormation', 'listStackResources', params).then(result => {
>         if (_.isEmpty(result)) return BbPromise.resolve();
20,21c18,19
<           const resourceCount = previousCount + result.StackResourceSummaries.length;
<           if (result.NextToken) return countResources(result.NextToken, resourceCount);
---
>         const resourceCount = previousCount + result.StackResourceSummaries.length;
>         if (result.NextToken) return countResources(result.NextToken, resourceCount);
23,25c21,23
<           this.gatheredData.info.resourceCount = resourceCount;
<           return BbPromise.resolve();
<         });
---
>         this.gatheredData.info.resourceCount = resourceCount;
>         return BbPromise.resolve();
>       });
 M Dockerfile
 M lib/plugins/aws/info/getResourceCount.js
 M lib/plugins/aws/info/getResourceCount.test.js

~~~

#### 8. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/info/getResourceCount.js",
 "old": "      return this.provider\n        .request('CloudFormation', 'listStackResources', params)\n        .then(result => {\n          if (_.isEmpty(result)) return BbPromise.resolve();\n\n          const resourceCount = previousCount + result.StackResourceSummaries.length;\n          if (result.NextToken) return countResources(result.NextToken, resourceCount);\n\n          this.gatheredData.info.resourceCount = resourceCount;\n          return BbPromise.resolve();\n        });\n",
 "new": "      return this.provider.request('CloudFormation', 'listStackResources', params).then(result => {\n        if (_.isEmpty(result)) return BbPromise.resolve();\n\n        const resourceCount = previousCount + result.StackResourceSummaries.length;\n        if (result.NextToken) return countResources(result.NextToken, resourceCount);\n\n        this.gatheredData.info.resourceCount = resourceCount;\n        return BbPromise.resolve();\n      });\n"
}
~~~

**Result 8**

~~~
Edited /testbed/lib/plugins/aws/info/getResourceCount.js (1 replacement(s)).
~~~

#### 9. bash

~~~
cd /testbed; npx mocha "lib/plugins/aws/info/*.test.js" 2>&1 | grep -E "passing|failing"; npx eslint lib/plugins/aws/info; npx prettier --check "lib/plugins/aws/info/*.js"; git diff --stat
~~~

**Result 9**

~~~
exit code 0, 5.3s
  25 passing (131ms)
Checking formatting...
All matched files use Prettier code style!
 Dockerfile                                    | 17 +++------
 lib/plugins/aws/info/getResourceCount.js      | 21 +++++++----
 lib/plugins/aws/info/getResourceCount.test.js | 50 +++++++++++++++++++++++++++
 3 files changed, 69 insertions(+), 19 deletions(-)

~~~

**Assistant**

~~~
`sls info` now shows the full resource count for stacks with more than 100 resources. All the `info` plugin tests pass, as do ESLint and Prettier on that folder; I didn't run the rest of the test suite.

**Cause:** `getResourceCount` made a single `listStackResources` call. CloudFormation returns at most 100 resources per page, so anything after the first page was never counted.

**Fix:** in `lib/plugins/aws/info/getResourceCount.js`, it now keeps requesting pages while the response includes a `NextToken`, and adds up the totals. The first request is unchanged, and an empty response still leaves the count unset.

This also fixes the "You have N resources" warning in `sls info`. It only appears at 150 or more, so the 100 cap meant it could never show.

**Tests:** I added three cases to `getResourceCount.test.js`:
- a three-page stack (223 resources), which failed before the fix
- exactly one full page of 100, which makes no extra request
- an empty response

The provider already has a paginated helper, `getStackResources`, but I didn't use it because it would count an empty response as one resource.

`Dockerfile` also shows as modified in the working tree, but I didn't touch it.
~~~

Session completed.
