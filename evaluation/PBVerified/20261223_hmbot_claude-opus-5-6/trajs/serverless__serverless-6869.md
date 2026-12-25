# serverless__serverless-6869

Local evaluation result: unresolved.

Submitted patch SHA-256: `e4a912b0d08debe07f33c81c7f517d12eb7b7361799c962eb555c1cc01e22ece`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; grep -rnE "accessLogging|executionLogging|fullExecutionData|logs\.|\.logs\b|\"boolean\"|'boolean'|=== 'true'|=== 'false'|isBoolean" lib --include=*.js | grep -v "test.js"
~~~

**Result 1**

~~~
exit code 0, 0.3s
18852ec34 Merge pull request #6837 from thomasmichaelwallace/fix-iot-integration-tests
2530de8bf Merge pull request #6861 from bytekast/gradle-upgrade-clojure
830c4c965 Merge pull request #6862 from bytekast/gradle-upgrade-groovy
5e2e1a366 Upgrade groovy/gradle versions and dependencies
5d60d6ae6 Upgrade gradle version and dependencies
 M Dockerfile
{
  "name": "serverless",
  "version": "1.54.0",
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
    "test": "mocha \"!(node_modules)/**/*.test.js\"",
    "test-ci": "npm run prettier-check-updated && npm run lint-updated && npm run test-isolated",
    "test-isolated": "mocha-isolated",
    "coverage": "nyc --reporter=lcov --reporter=html --reporter=text-summary npm test",
    "lint": "eslint . --cache",
    "lint:fix": "npm run lint -- --fix",
    "lint-updated": "pipe-git-updated --ext=js -- eslint --cache",
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:111:                  "logs.",
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:50:          const areLogsEnabled = provider.logs && provider.logs.restApi;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:194:  const logs = provider.logs && provider.logs.restApi;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:211:    if (logs.format) {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:212:      logFormat = logs.format;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:215:    const executionLogging = logs.executionLogging == null ? true : logs.executionLogging;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:218:    if (!executionLogging) {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:220:    } else if (logs.level) {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:221:      level = logs.level;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:224:          `provider.logs.restApi.level is set to an invalid value. Support values are ${Array.from(
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:231:    const accessLogging = logs.accessLogging == null ? true : logs.accessLogging;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:233:    if (accessLogging) {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:260:    const fullExecutionData = logs.fullExecutionData == null ? true : logs.fullExecutionData;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:264:      value: String(Boolean(fullExecutionData)),
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:342:  let accessLogging = provider.logs && provider.logs.restApi;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:344:  if (accessLogging) {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:345:    accessLogging = accessLogging.accessLogging == null ? true : accessLogging.accessLogging;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:351:  if (!accessLogging) {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js:19:    const logs = provider.logs && provider.logs.restApi;
lib/plugins/aws/package/compile/events/websockets/lib/stage.js:18:      const logsEnabled = provider.logs && provider.logs.websocket;
lib/plugins/aws/package/compile/functions/index.js:305:      if (typeof tracing === 'boolean' || typeof tracing === 'string') {
lib/plugins/aws/package/compile/functions/index.js:308:        if (typeof tracing === 'boolean') {
lib/plugins/aws/customResources/index.js:28:  const shouldWriteLogs = providerConfig.logs && providerConfig.logs.frameworkLambda;
lib/plugins/index.js:12:  require('./logs/logs.js'),
lib/classes/Variables.js:780:    const decrypt = groups[2] === 'true';

~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "coerce|toBool|ajv" lib --include=*.js package.json | head -40; grep -n -i "ssm" -r lib/classes/Variables.js; ls lib/classes lib/plugins/aws/package/compile/events/apiGateway/lib lib/configSchema* ; grep -rnE "accessLogging|executionLogging|fullExecutionData" docs lib -l; git log --oneline -8 -- lib/classes/Variables.js; git log --oneline -8 -- lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js
~~~

**Result 2**

~~~
exit code 0, 0.3s
22: *   `getValueFromCf`, `getValueFromS3`, and `getValueFromSsm`) to resolve the associated values.
57:    this.ssmRefSyntax = RegExp(/^(?:\${)?ssm:([a-zA-Z0-9_.\-/]+)[~]?(true|false|split)?/);
79:        regex: this.ssmRefSyntax,
80:        resolver: this.getValueFromSsm.bind(this),
82:        serviceName: 'SSM',
777:  getValueFromSsm(variableString) {
778:    const groups = variableString.match(this.ssmRefSyntax);
785:        'SSM',
811:            `Cannot split SSM parameter '${param}' of type '${type}'. Must be 'StringList'.`
921:      } else if (variableString.match(this.ssmRefSyntax)) {
922:        varType = 'SSM parameter';
/usr/bin/ls: cannot access 'lib/configSchema*': No such file or directory
lib/classes:
CLI.js
CLI.test.js
Config.js
Config.test.js
Error.js
Error.test.js
PluginManager.js
PluginManager.test.js
PromiseTracker.js
PromiseTracker.test.js
Service.js
Service.test.js
Utils.js
Utils.test.js
Variables.js
Variables.test.js
YamlParser.js
YamlParser.test.js

lib/plugins/aws/package/compile/events/apiGateway/lib:
apiKeys.js
apiKeys.test.js
authorizers.js
authorizers.test.js
cors.js
cors.test.js
deployment.js
deployment.test.js
hack
method
permissions.js
permissions.test.js
resources.js
resources.test.js
restApi.js
restApi.test.js
stage
usagePlan.js
usagePlan.test.js
usagePlanKeys.js
usagePlanKeys.test.js
validate.js
validate.test.js
docs/providers/aws/guide/serverless.yml.md
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js
0fe004e94 allow empty arrays in overrides
a231e0302 changes for @erikerikson's review
43076c0f2 Merge remote-tracking branch 'origin/master' into custom-variable-getters
15319b5be s/isDependentService/isDisabledAtPrepopulation
569623e15 s/method/resolver/
70921f421 moar lint
0ca9c2ed6 lint
7ccdde617 asfaf
1ad5e97bc Merge branch 'master' into gov-cloud
10d375481 Add regression test / Add support for log arns
c9b4f5d28 Add regression test / Prettify
1bc56036d Fixing prettify issue
7c98ef9ec Fixes hardcoding of aws partition name in apigateway resourceArn to allow for a govcloud partition name of aws-us-gov in the case where one is trying to deploy to AWS GovCloud -- without this adjustment, serverless template fails when trying to deploy apigateway to AWS GovCloud
9ba40e07a Fix API Gateway name not being resolved if the API Gateway resource is not in the main stack
377a7284a Resolve Rest API id from CloudFormation template
6cc63326f Improve var name

~~~

#### 3. bash

~~~
cd /testbed; cat lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js; cat lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js lib/plugins/aws/package/compile/events/websockets/lib/stage.js; cat lib/plugins/aws/customResources/index.js | head -60; ls lib/utils lib/plugins/aws/utils lib/plugins/aws/lib
~~~

**Result 3**

~~~
exit code 0, 0.2s
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const ServerlessError = require('../../../../../../../../classes/Error').ServerlessError;

const isRestApiId = RegExp.prototype.test.bind(/^[a-z0-9]{3,}$/);
const defaultApiGatewayLogFormat = [
  'requestId: $context.requestId',
  'ip: $context.identity.sourceIp',
  'caller: $context.identity.caller',
  'user: $context.identity.user',
  'requestTime: $context.requestTime',
  'httpMethod: $context.httpMethod',
  'resourcePath: $context.resourcePath',
  'status: $context.status',
  'protocol: $context.protocol',
  'responseLength: $context.responseLength',
].join(', ');
const defaultApiGatewayLogLevel = 'INFO';
const apiGatewayValidLogLevels = new Set(['INFO', 'ERROR']);

// NOTE --> Keep this file in sync with ../stage.js

// NOTE: This code was written since there are problem setting up dedicated CloudFormation
// Stage resource (see https://github.com/serverless/serverless/pull/5692#issuecomment-467849311 for more information).

module.exports = {
  defaultApiGatewayLogLevel,
  apiGatewayValidLogLevels,
  updateStage() {
    // this array is used to gather all the patch operations we need to
    // perform on the stage
    this.apiGatewayStagePatchOperations = [];
    this.apiGatewayTagResourceParams = [];
    this.apiGatewayUntagResourceParams = [];
    this.apiGatewayStageState = {};
    this.apiGatewayDeploymentId = null;
    this.apiGatewayRestApiId = null;

    return resolveAccountId
      .call(this)
      .then(resolveRestApiId.bind(this))
      .then(() => {
        if (!this.apiGatewayRestApiId) {
          // Could not resolve REST API id automatically

          const provider = this.state.service.provider;
          const isTracingEnabled = provider.tracing && provider.tracing.apiGateway;
          const areLogsEnabled = provider.logs && provider.logs.restApi;

          if (!isTracingEnabled && !areLogsEnabled) {
            // Do crash if there are no API Gateway customizations to apply
            return null;
          }

          const errorMessage = [
            'Rest API id could not be resolved.\n',
            'This might be caused by a custom API Gateway configuration.\n\n',
            'In given setup stage specific options such as ',
            '`tracing`, `logs` and `tags` are not supported.\n\n',
            'Please update your configuration (or open up an issue if you feel ',
            "that there's a way to support your setup).",
          ].join('');

          throw new ServerlessError(errorMessage);
        }
        return resolveStage
          .call(this)
          .then(resolveDeploymentId.bind(this))
          .then(ensureStage.bind(this))
          .then(handleTracing.bind(this))
          .then(handleLogs.bind(this))
          .then(handleTags.bind(this))
          .then(applyUpdates.bind(this))
          .then(addTags.bind(this))
          .then(removeTags.bind(this))
          .then(removeAccessLoggingLogGroup.bind(this));
      });
  },
};

function resolveAccountId() {
  // eslint-disable-next-line no-return-assign
  return this.provider.getAccountId().then(id => (this.accountId = id));
}

function resolveApiGatewayResource(resources) {
  if (resources.ApiGatewayRestApi) return resources.ApiGatewayRestApi;
  const apiGatewayResources = _.values(resources).filter(
    resource => resource.Type === 'AWS::ApiGateway::Resource'
  );
  if (apiGatewayResources.length === 1) return apiGatewayResources[0];
  // None, or more than one API Gateway found (currently there's no support for multiple APIGW's)
  return null;
}

function resolveRestApiId() {
  return new BbPromise(resolve => {
    const provider = this.state.service.provider;
    const externalRestApiId = provider.apiGateway && provider.apiGateway.restApiId;
    if (externalRestApiId) {
      resolve(isRestApiId(externalRestApiId) ? externalRestApiId : null);
      return;
    }
    const apiGatewayResource = resolveApiGatewayResource(
      this.serverless.service.provider.compiledCloudFormationTemplate.Resources
    );
    const apiName = apiGatewayResource
      ? apiGatewayResource.Properties.Name
      : provider.apiName || `${this.options.stage}-${this.state.service.service}`;
    const resolveFromAws = position =>
      this.provider.request('APIGateway', 'getRestApis', { position, limit: 500 }).then(result => {
        const restApi = result.items.find(api => api.name === apiName);
        if (restApi) return restApi.id;
        if (result.position) return resolveFromAws(result.position);
        return null;
      });
    resolve(resolveFromAws());
  }).then(restApiId => {
    this.apiGatewayRestApiId = restApiId;
  });
}

function resolveStage() {
  const restApiId = this.apiGatewayRestApiId;

  return this.provider
    .request('APIGateway', 'getStage', {
      restApiId,
      stageName: this.options.stage,
    })
    .then(res => {
      this.apiGatewayStageState = res;
    })
    .catch(() => {
      // fail silently...
    });
}

function resolveDeploymentId() {
  if (_.isEmpty(this.apiGatewayStageState)) {
    const restApiId = this.apiGatewayRestApiId;

    return this.provider
      .request('APIGateway', 'getDeployments', {
        restApiId,
        limit: 500,
      })
      .then(res => {
        if (res.items.length) {
          // there will ever only be 1 deployment associated
          const deployment = res.items.shift();
          return deployment.id;
        }
        return null;
      })
      .then(deploymentId => {
        this.apiGatewayDeploymentId = deploymentId;
      });
  }

  return BbPromise.resolve();
}

function ensureStage() {
  if (_.isEmpty(this.apiGatewayStageState)) {
    const restApiId = this.apiGatewayRestApiId;
    const deploymentId = this.apiGatewayDeploymentId;

    return this.provider.request('APIGateway', 'createStage', {
      deploymentId,
      restApiId,
      stageName: this.options.stage,
    });
  }

  return BbPromise.resolve();
}

function h
...[7166 characters omitted]...
/ We'll change this in the future so that users can
    // opt-in for other features as well
    if (logs || TracingEnabled || Tags.length > 0) {
      // --- currently commented out since this is done via the SDK in updateStage.js ---
      // const stageResource = {
      //   Type: 'AWS::ApiGateway::Stage',
      //   Properties: {
      //     DeploymentId: {
      //       Ref: deploymentId,
      //     },
      //     RestApiId: this.provider.getApiGatewayRestApiId(),
      //     StageName: this.provider.getStage(),
      //     TracingEnabled,
      //     Tags,
      //   },
      // };
      // --------------------------------------------------------------------------------

      // create log-specific resources
      if (logs) {
        // --- currently commented out since this is done via the SDK in updateStage.js ---
        // _.merge(stageResource.Properties, {
        //   AccessLogSetting: {
        //     DestinationArn: {
        //       'Fn::GetAtt': [
        //         logGroupLogicalId,
        //         'Arn',
        //       ],
        //     },
        //     // eslint-disable-next-line
        //     Format: 'requestId: $context.requestId, ip: $context.identity.sourceIp, caller: $context.identity.caller, user: $context.identity.user, requestTime: $context.requestTime, httpMethod: $context.httpMethod, resourcePath: $context.resourcePath, status: $context.status, protocol: $context.protocol, responseLength: $context.responseLength',
        //   },
        //   MethodSettings: [
        //     {
        //       DataTraceEnabled: true,
        //       HttpMethod: '*',
        //       ResourcePath: '/*',
        //       LoggingLevel: 'INFO',
        //     },
        //   ],
        // });
        // --------------------------------------------------------------------------------

        _.merge(cfTemplate.Resources, {
          [logGroupLogicalId]: getLogGroupResource(service, stage, this.provider),
        });

        return ensureApiGatewayCloudWatchRole(this.provider);
      }

      // --- currently commented out since this is done via the SDK in updateStage.js ---
      // _.merge(cfTemplate.Resources, { [this.apiGatewayStageLogicalId]: stageResource });

      // we need to remove the stage name from the Deployment resource
      // delete cfTemplate.Resources[deploymentId].Properties.StageName;
      // --------------------------------------------------------------------------------
    }

    return BbPromise.resolve();
  },
};

function getLogGroupResource(service, stage, provider) {
  const resource = {
    Type: 'AWS::Logs::LogGroup',
    Properties: {
      LogGroupName: `/aws/api-gateway/${service}-${stage}`,
    },
  };

  const logRetentionInDays = provider.getLogRetentionInDays();
  if (logRetentionInDays) {
    resource.Properties.RetentionInDays = logRetentionInDays;
  }

  return resource;
}
'use strict';

const BbPromise = require('bluebird');
const ensureApiGatewayCloudWatchRole = require('../../lib/ensureApiGatewayCloudWatchRole');

module.exports = {
  compileStage() {
    return BbPromise.try(() => {
      const { service, provider } = this.serverless.service;
      const stage = this.options.stage;
      const cfTemplate = provider.compiledCloudFormationTemplate;

      // immediately return if we're using an external websocket API id
      // stage will be updated as part of the AWS::ApiGatewayV2::Deployment for the websocket
      if (provider.apiGateway && provider.apiGateway.websocketApiId) return null;

      // logs
      const logsEnabled = provider.logs && provider.logs.websocket;

      const stageLogicalId = this.provider.naming.getWebsocketsStageLogicalId();
      const logGroupLogicalId = this.provider.naming.getWebsocketsLogGroupLogicalId();

      const stageResource = {
        Type: 'AWS::ApiGatewayV2::Stage',
        Properties: {
          ApiId: this.provider.getApiGatewayWebsocketApiId(),
          DeploymentId: {
            Ref: this.websocketsDeploymentLogicalId,
          },
          StageName: this.provider.getStage(),
          Description:
            this.serverless.service.provider.websocketsDescription || 'Serverless Websockets',
        },
      };

      Object.assign(cfTemplate.Resources, { [stageLogicalId]: stageResource });

      if (!logsEnabled) return null;

      // create log-specific resources
      Object.assign(stageResource.Properties, {
        AccessLogSettings: {
          DestinationArn: {
            'Fn::Sub': `arn:aws:logs:\${AWS::Region}:\${AWS::AccountId}:log-group:\${${logGroupLogicalId}}`,
          },
          Format: [
            '$context.identity.sourceIp',
            '$context.identity.caller',
            '$context.identity.user',
            '[$context.requestTime]',
            '"$context.eventType $context.routeKey $context.connectionId"',
            '$context.status',
            '$context.requestId',
          ].join(' '),
        },
        DefaultRouteSettings: {
          DataTraceEnabled: true,
          LoggingLevel: 'INFO',
        },
      });

      Object.assign(cfTemplate.Resources, {
        [logGroupLogicalId]: getLogGroupResource(service, stage, this.provider),
      });

      return ensureApiGatewayCloudWatchRole(this.provider);
    });
  },
};

function getLogGroupResource(service, stage, provider) {
  const resource = {
    Type: 'AWS::Logs::LogGroup',
    Properties: {
      LogGroupName: `/aws/websocket/${service}-${stage}`,
    },
  };
  const logRetentionInDays = provider.getLogRetentionInDays();
  if (logRetentionInDays) {
    resource.Properties.RetentionInDays = logRetentionInDays;
  }
  return resource;
}
'use strict';

const path = require('path');
const crypto = require('crypto');
const BbPromise = require('bluebird');
const fse = BbPromise.promisifyAll(require('fs-extra'));
const childProcess = BbPromise.promisifyAll(require('child_process'));
const getTmpDirPath = require('../../../utils/fs/getTmpDirPath');
const createZipFile = require('../../../utils/fs/createZipFile');

function copyCustomResources(srcDirPath, destDirPath) {
  return fse.ensureDirAsync(destDirPath).then(() => fse.copyAsync(srcDirPath, destDirPath));
}

function installDependencies(dirPath) {
  return childProcess.execAsync('npm install', { cwd: dirPath });
}

function addCustomResourceToService(awsProvider, resourceName, iamRoleStatements) {
  let functionName;
  let absoluteFunctionName;
  let Handler;
  let customResourceFunctionLogicalId;

  const { serverless } = awsProvider;
  const { cliOptions } = serverless.pluginManager;
  const providerConfig = serverless.service.provider;
  const shouldWriteLogs = providerConfig.logs && providerConfig.logs.frameworkLambda;
  const { Resources } = providerConfig.compiledCloudFormationTemplate;
  const customResourcesRoleLogicalId = awsProvider.naming.getCustomResourcesRoleLogicalId();
  const srcDirPath = path.join(__dirname, 'resources');
  const destDirPath = path.join(
    serverless.config.servicePath,
    '.serverless',
    awsProvider.naming.getCustomResourcesArtifactDirectoryName()
  );
  const tmpDirPath = path.join(getTmpDirPath(), 'resources');
  const funcPrefix = `${serverless.service.service}-${cliOptions.stage}`;
  const zipFilePath = `${destDirPath}.zip`;
  serverless.utils.writeFileDir(zipFilePath);

  // check which custom resource should be used
  if (resourceName === 's3') {
    functionName = awsProvider.naming.getCustomResourceS3HandlerFunctionName();
    Handler = 's3/handler.handler';
    customResourceFunctionLogicalId = awsProvider.naming.getCustomResourceS3HandlerFunctionLogicalId();
  } else if (resourceName === 'cognitoUserPool') {
    functionName = awsProvider.naming.getCustomResourceCognitoUserPoolHandlerFunctionName();
    Handler = 'cognitoUserPool/handler.handler';
    customResourceFunctionLogicalId = awsProvider.naming.getCustomResourceCognitoUserPoolHandlerFunctionLogicalId();
  } else if (resourceName === 'eventBridge') {
    functionName = awsProvider.naming.getCustomResourceEventBridgeHandlerFunctionName();
    Handler = 'eventBridge/handler.handler';
    customResourceFunctionLogicalId = awsProvider.naming.getCustomResourceEventBridgeHandlerFunctionLogicalId();
  } else if (resourceName === 'apiGatewayCloudWatchRole') {
    functionName = awsProvider.naming.getCustomResourceApiGatewayAccountCloudWatchRoleHandlerFunctionName();
    Handler = 'apiGatewayCloudWatchRole/handler.handler';
    customResourceFunctionLogicalId = awsProvider.naming.getCustomResourceApiGatewayAccountCloudWatchRoleHandlerFunctionLogicalId();
  } else {
    return BbPromise.reject(`No implementation found for Custom Resource "${resourceName}"`);
lib/plugins/aws/lib:
cloudformationSchema.js
cloudformationSchema.test.js
getServiceState.js
getServiceState.test.js
monitorStack.js
monitorStack.test.js
naming.js
naming.test.js
normalizeFiles.js
normalizeFiles.test.js
setBucketName.js
setBucketName.test.js
updateStack.js
updateStack.test.js
validate.js
validate.test.js
validateS3BucketName.js
validateS3BucketName.test.js

lib/plugins/aws/utils:
arnRegularExpressions.js
credentials.js
credentials.test.js
findAndGroupDeployments.js
findAndGroupDeployments.test.js
findReferences.js
findReferences.test.js
formatLambdaLogEvent.js
formatLambdaLogEvent.test.js
getS3EndpointForRegion.js
getS3EndpointForRegion.test.js
getS3ObjectsFromStacks.js
getS3ObjectsFromStacks.test.js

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
isTrackingDisabled.js
log
open.js
openBrowser.js
renameService.js
renameService.test.js
sentry.js
tabCompletion
tracking.js
tracking.test.js
userStats.js
userStatsValidation.js
yamlAstParser.js
yamlAstParser.test.js

~~~

#### 4. bash

~~~
cd /testbed; sed -n 40,110p lib/classes/Variables.js; sed -n 540,935p lib/classes/Variables.js; grep -n -i "tracing\|logs" -r lib/plugins/aws --include=*.js | grep -v "test.js\|cloudWatchLog\|/logs/\|invoke" ; cat docs/providers/aws/guide/variables.md | sed -n 20,420p
~~~

**Result 4**

~~~
exit code 0, 0.2s
class Variables {
  constructor(serverless) {
    this.serverless = serverless;
    this.service = this.serverless.service;
    this.tracker = new PromiseTracker();

    this.deep = [];
    this.deepRefSyntax = RegExp(/(\${)?deep:\d+(\.[^}]+)*()}?/);
    this.overwriteSyntax = RegExp(/\s*(?:,\s*)+/g);
    this.fileRefSyntax = RegExp(/^file\(([^?%*:|"<>]+?)\)/g);
    this.slsRefSyntax = RegExp(/^sls:/g);
    this.envRefSyntax = RegExp(/^env:/g);
    this.optRefSyntax = RegExp(/^opt:/g);
    this.selfRefSyntax = RegExp(/^self:/g);
    this.stringRefSyntax = RegExp(/(?:('|").*?\1)/g);
    this.cfRefSyntax = RegExp(/^(?:\${)?cf(\.[a-zA-Z0-9-]+)?:/g);
    this.s3RefSyntax = RegExp(/^(?:\${)?s3:(.+?)\/(.+)$/);
    this.ssmRefSyntax = RegExp(/^(?:\${)?ssm:([a-zA-Z0-9_.\-/]+)[~]?(true|false|split)?/);

    this.variableResolvers = [
      { regex: this.slsRefSyntax, resolver: this.getValueFromSls.bind(this) },
      { regex: this.envRefSyntax, resolver: this.getValueFromEnv.bind(this) },
      { regex: this.optRefSyntax, resolver: this.getValueFromOptions.bind(this) },
      { regex: this.selfRefSyntax, resolver: this.getValueFromSelf.bind(this) },
      { regex: this.fileRefSyntax, resolver: this.getValueFromFile.bind(this) },
      {
        regex: this.cfRefSyntax,
        resolver: this.getValueFromCf.bind(this),
        isDisabledAtPrepopulation: true,
        serviceName: 'CloudFormation',
      },
      {
        regex: this.s3RefSyntax,
        resolver: this.getValueFromS3.bind(this),
        isDisabledAtPrepopulation: true,
        serviceName: 'S3',
      },
      { regex: this.stringRefSyntax, resolver: this.getValueFromString.bind(this) },
      {
        regex: this.ssmRefSyntax,
        resolver: this.getValueFromSsm.bind(this),
        isDisabledAtPrepopulation: true,
        serviceName: 'SSM',
      },
      { regex: this.deepRefSyntax, resolver: this.getValueFromDeep.bind(this) },
    ];
  }

  loadVariableSyntax() {
    this.variableSyntax = RegExp(this.service.provider.variableSyntax, 'g');
  }

  initialCall(func) {
    this.deep = [];
    this.tracker.start();
    return func().finally(() => {
      this.tracker.stop();
      this.deep = [];
    });
  }

  // #############
  // ## SERVICE ##
  // #############
  disableDepedentServices(func) {
    const dependencyMessage = (configValue, serviceName) =>
      `Variable dependency failure: variable '${configValue}' references ${serviceName} but using that service requires a concrete value to be called.`;
    // replace and then restore the methods for obtaining values from dependent services.  the
    // replacement naturally rejects dependencies on these services that occur during prepopulation.
    // prepopulation is, of course, the process of obtaining the required configuration for using
    // these services.
            );
          }
        });
        return deepProperties > 0
          ? BbPromise.resolve(deepPropertyString) // return deep variable replacement of original
          : BbPromise.resolve(values.find(validValue)); // resolve first valid value, else undefined
      });
  }
  /**
   * Given any variable string, return the value it should be populated with.
   * @param variableString The variable string to retrieve a value for.
   * @returns {Promise.<TResult>|*} A promise resolving to the given variables value.
   */
  getValueFromSource(variableString, propertyString) {
    let ret;
    if (this.tracker.contains(variableString)) {
      ret = this.tracker.get(variableString, propertyString);
    } else {
      for (const { regex, resolver } of this.variableResolvers) {
        if (variableString.match(regex)) {
          ret = resolver(variableString);
          break;
        }
      }
      if (!ret) {
        const errorMessage = [
          `Invalid variable reference syntax for variable ${variableString}.`,
          ' You can only reference env vars, options, & files.',
          ' You can check our docs for more info.',
        ].join('');
        ret = BbPromise.reject(new this.serverless.classes.Error(errorMessage));
      }
      ret = this.tracker.add(variableString, ret, propertyString);
    }
    return ret;
  }

  getValueFromSls(variableString) {
    let valueToPopulate = {};
    const requestedSlsVar = variableString.split(':')[1];
    if (requestedSlsVar === 'instanceId') {
      valueToPopulate = this.serverless.instanceId;
    }
    return BbPromise.resolve(valueToPopulate);
  }

  getValueFromEnv(variableString) {
    // eslint-disable-line class-methods-use-this
    const requestedEnvVar = variableString.split(':')[1];
    let valueToPopulate;
    if (requestedEnvVar !== '' || '' in process.env) {
      valueToPopulate = process.env[requestedEnvVar];
    } else {
      valueToPopulate = process.env;
    }
    return BbPromise.resolve(valueToPopulate);
  }

  getValueFromString(variableString) {
    // eslint-disable-line class-methods-use-this
    const valueToPopulate = variableString.replace(/^['"]|['"]$/g, '');
    return BbPromise.resolve(valueToPopulate);
  }

  getValueFromOptions(variableString) {
    const requestedOption = variableString.split(':')[1];
    let valueToPopulate;
    if (requestedOption !== '' || '' in this.options) {
      valueToPopulate = this.options[requestedOption];
    } else {
      valueToPopulate = this.options;
    }
    return BbPromise.resolve(valueToPopulate);
  }

  getValueFromSelf(variableString) {
    const selfServiceRex = /self:service\./;
    let variable = variableString;
    // ###################################################################
    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/classes/Service.js ##
    // ##   there, see `loadServiceFileParam`                           ##
    // ###################################################################
    // The loaded service is altered during load in ~/lib/classes/Service (see loadServiceFileParam)
    // Account for these so that user's reference to their file populate
...[26358 characters omitted]...
r: handler.world
    events:
      - schedule: ${self:custom.globalSchedule}
resources:
  Outputs:
    NewServiceExport:
      Value: 'A Value To Export'
      Export:
        Name: ${self:custom.exportName}
```

In the above example you're setting a global schedule for all functions by referencing the `globalSchedule` property in the same `serverless.yml` file. This way, you can easily change the schedule for all functions whenever you like.

## Referencing Serverless Core Variables

Serverless initializes core variables which are used internally by the Framework itself. Those values are exposed via the Serverless Variables system and can be re-used with the `{sls:}` variable prefix.

The following variables are available:

**instanceId**

A random id which will be generated whenever the Serverless CLI is run. This value can be used when predictable random variables are required.

```yml
service: new-service
provider: aws

functions:
  func1:
    name: function-1
    handler: handler.func1
    environment:
      APIG_DEPLOYMENT_ID: ApiGatewayDeployment${sls:instanceId}
```

## Referencing Environment Variables

To reference environment variables, use the `${env:SOME_VAR}` syntax in your `serverless.yml` configuration file. It is valid to use the empty string in place of `SOME_VAR`. This looks like "`${env:}`" and the result of declaring this in your `serverless.yml` is to embed the complete `process.env` object (i.e. all the variables defined in your environment).

**Note:**

Keep in mind that sensitive information which is provided through environment variables can be written into less protected or publicly accessible build logs, CloudFormation templates, et cetera.

```yml
service: new-service
provider: aws
functions:
  hello:
    name: ${env:FUNC_PREFIX}-hello
    handler: handler.hello
  world:
    name: ${env:FUNC_PREFIX}-world
    handler: handler.world
```

In the above example you're dynamically adding a prefix to the function names by referencing the `FUNC_PREFIX` env var. So you can easily change that prefix for all functions by changing the `FUNC_PREFIX` env var.

## Referencing CLI Options

To reference CLI options that you passed, use the `${opt:some_option}` syntax in your `serverless.yml` configuration file. It is valid to use the empty string in place of `some_option`. This looks like "`${opt:}`" and the result of declaring this in your `serverless.yml` is to embed the complete `options` object (i.e. all the command line options from your `serverless` command).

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

## Reference CloudFormation Outputs

You can reference CloudFormation stack output values as the source of your variables to use in your service with the `cf:stackName.outputKey` syntax. For example:

```yml
service: new-service
provider: aws
functions:
  hello:
    name: ${cf:another-service-dev.functionPrefix}-hello
    handler: handler.hello
  world:
    name: ${cf:another-stack.functionPrefix}-world
    handler: handler.world
```

In that case, the framework will fetch the values of those `functionPrefix` outputs from the provided stack names and populate your variables. There are many use cases for this functionality and it allows your service to communicate with other services/stacks.

You can add such custom output to CloudFormation stack. For example:

```yml
service: another-service
provider:
  name: aws
  runtime: nodejs10.x
  region: ap-northeast-1
  memorySize: 512
functions:
  hello:
    name: ${self:custom.functionPrefix}hello
    handler: handler.hello
custom:
  functionPrefix: 'my-prefix-'
resources:
  Outputs:
    functionPrefix:
      Value: ${self:custom.functionPrefix}
      Export:
        Name: functionPrefix
    memorySize:
      Value: ${self:provider.memorySize}
      Export:
        Name: memorySize
```

You can also reference CloudFormation stack in another regions with the `cf.REGION:stackName.outputKey` syntax. For example:

```yml
service: new-service
provider: aws
functions:
  hello:
    name: ${cf.us-west-2:another-service-dev.functionPrefix}-hello
    handler: handler.hello
  world:
    name: ${cf.ap-northeast-1:another-stack.functionPrefix}-world
    handler: handler.world
```

You can reference [CloudFormation stack outputs export values](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) as well. For example:

```yml
# Make sure you set export value in StackA.

  Outputs:
    DynamoDbTable:
      Value:
        "Ref": DynamoDbTable
      Export:
        Name: DynamoDbTable-${self:custom.stage}

# Then you can reference the export name in StackB

provider:
  environment:
    Table:
        'Fn::ImportValue': 'DynamoDbTable-${self:custom.stage}'
```

## Referencing S3 Objects

You can reference S3 values as the source of your variables to use in your service with the `s3:bucketName/key` syntax. For example:

```yml
service: new-service
provider: aws
functions:
  hello:
    name: ${s3:myBucket/myKey}-hello
    handler: handler.hello
```

In the above example, the value for `myKey` in the `myBucket` S3 bucket will be looked up and used to populate the variable.

## Reference Variables using the SSM Parameter Store

You can reference SSM Parameters as the source of your variables with the `ssm:/path/to/param` syntax. For example:

```yml
service: ${ssm:/path/to/service/id}-service
provider:
  name: aws
functions:
  hello:
    name: ${ssm:/path/to/service/myParam}-hello
    handler: handler.hello
```

In the above example, the value for the SSM Parameters will be looked up and used to populate the variables.

You can also reference encrypted SSM Parameters, of type SecureString, using the extended syntax, `ssm:/path/to/secureparam~true`.

```yml
service: new-service
provider: aws
functions:
  hello:
    name: hello
    handler: handler.hello
custom:
  supersecret: ${ssm:/path/to/secureparam~true}
```

In this example, the serverless variable will contain the decrypted value of the SecureString.

For StringList type parameters, you can optionally split the resolved variable into an array using the extended syntax, `ssm:/path/to/stringlistparam~split`.

```yml
service: new-service
provider: aws
functions:
  hello:
    name: hello
    handler: handler.hello
custom:
  myArrayVar: ${ssm:/path/to/stringlistparam~split}
```

## Reference Variables using AWS Secrets Manager

Variables in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) can be referenced [using SSM](https://docs.aws.amazon.com/systems-manager/latest/userguide/integration-ps-secretsmanager.html). Use the `ssm:/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager~true` syntax(note `~true` as secrets are always encrypted). For example:

```yml
service: new-service
provider: aws
functions:
  hello:
    name: hello
    handler: handler.hello
custom:
  supersecret: ${ssm:/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager~true}
```

In this example, the serverless variable will contain the decrypted value of the secret.

Variables can also be object, since AWS Secrets Manager can store secrets not only in plain text but also in JSON.

If the above secret `secret_ID_in_Secrets_Manager` is something like below,

```json
{
  "num": 1,
  "str": "secret",
  "arr": [true, false]
}
```

variables will be resolved like

```yml
service: new-service
provider: aws
functions:
  hello:
    name: hello
    handler: handler.hello
custom:
  supersecret:
    num: 1
    str: secret
    arr:
      - true
      - false
```

## Reference Variables in Other Files

You can reference variables in other YAML or JSON files. To reference variables in other YAML files use the `${file(./myFile.yml):someProperty}` syntax in your `serverless.yml` configuration file. To reference variables in other JSON files use the `${file(./myFile.json):someProperty}` syntax. It is important that the file you are referencing has the correct suffix, or file extension, for its file type (`.yml` for YAML or `.json` for JSON) in order for it to be interpreted correctly. Here's an example:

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

In the above example, you're referencing the entire `myCustomFile.yml` file in the `custom` property. You need to pass the path relative to your service directory. You can also request specific properties in that file as shown in the `schedule` property. It's completely recursive and you can go as deep as you want. Additionally you can request properties that contain arrays from either YAML or JSON reference files. Here's a YAML example for an events array:

```yml
myevents:
  - schedule:
      rate: rate(1 minute)
```

and for JSON:

```json
{
  "myevents": [
    {
      "schedule": {
        "rate": "rate(1 minute)"
      }
    }
  ]
}
```

In your `serverless.yml`, depending on the type of your source file, either have the following syntax for YAML:

```yml
functions:
  hello:
    handler: handler.hello
    events: ${file(./myCustomFile.yml):myevents}
```

or for a JSON reference file use this sytax:

```yml
functions:
  hello:
    handler: handler.hello
    events: ${file(./myCustomFile.json):myevents}
```

~~~

#### 5. bash

~~~
cd /testbed; cat lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js; grep -n "SSM\|Ssm" lib/classes/Variables.test.js; grep -n -B5 -A25 "accessLogging" docs/providers/aws/guide/serverless.yml.md; grep -n -A30 -i "^## logs\|^### logs\|logs:" docs/providers/aws/events/apigateway.md docs/providers/aws/events/websocket.md
~~~

**Result 5**

~~~
exit code 0, 0.2s
'use strict';

/* eslint-disable max-len */
/* eslint-disable no-unused-expressions */

const chai = require('chai');
const sinon = require('sinon');
const _ = require('lodash');
const Serverless = require('../../../../../../../../Serverless');
const AwsProvider = require('../../../../../../provider/awsProvider');
const {
  updateStage,
  apiGatewayValidLogLevels,
  defaultApiGatewayLogLevel,
} = require('./updateStage');

chai.use(require('sinon-chai'));
chai.use(require('chai-as-promised'));

const { expect } = chai;

describe('#updateStage()', () => {
  let serverless;
  let options;
  let awsProvider;
  let providerGetAccountIdStub;
  let providerRequestStub;
  let context;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.service.service = 'my-service';
    options = { stage: 'dev', region: 'us-east-1' };
    awsProvider = new AwsProvider(serverless, options);
    serverless.setProvider('aws', awsProvider);
    providerGetAccountIdStub = sinon.stub(awsProvider, 'getAccountId').resolves(123456);
    providerRequestStub = sinon.stub(awsProvider, 'request');
    serverless.service.provider.compiledCloudFormationTemplate = {
      Resources: {
        ApiGatewayRestApi: {
          Type: 'AWS::ApiGateway::Resource',
          Properties: {
            Name: 'dev-my-service',
          },
        },
      },
    };

    context = {
      serverless,
      options,
      state: _.cloneDeep(serverless),
      provider: awsProvider,
    };

    providerRequestStub
      .withArgs('APIGateway', 'getRestApis', {
        limit: 500,
        position: undefined,
      })
      .resolves({
        items: [
          { name: 'dev-my-service', id: 'devRestApiId' },
          { name: 'prod-my-service', id: 'prodRestApiId' },
        ],
      });
    providerRequestStub
      .withArgs('APIGateway', 'getStage', {
        restApiId: 'devRestApiId',
        stageName: 'dev',
      })
      .resolves({
        tags: {
          old: 'tag',
        },
      });
    providerRequestStub
      .withArgs('APIGateway', 'getStage', {
        restApiId: 'prodRestApiId',
        stageName: 'prod',
      })
      .resolves({
        tags: {
          old: 'tag',
        },
      });

    providerRequestStub
      .withArgs('CloudWatchLogs', 'deleteLogGroup', {
        logGroupName: '/aws/api-gateway/my-service-dev',
      })
      .resolves();
    providerRequestStub
      .withArgs('CloudWatchLogs', 'deleteLogGroup', {
        logGroupName: '/aws/api-gateway/my-service-prod',
      })
      .resolves();
  });

  afterEach(() => {
    awsProvider.getAccountId.restore();
    awsProvider.request.restore();
  });

  it('should update the stage based on the serverless file configuration', () => {
    context.state.service.provider.tags = {
      'Containing Space': 'bar',
      'bar': 'high-priority',
    };
    context.state.service.provider.stackTags = {
      bar: 'low-priority',
      num: 123,
    };
    context.state.service.provider.tracing = {
      apiGateway: true,
    };
    context.state.service.provider.logs = {
      restApi: true,
    };

    return updateStage.call(context).then(() => {
      const patchOperations = [
        { op: 'replace', path: '/tracingEnabled', value: 'true' },
        {
          op: 'replace',
          path: '/accessLogSettings/destinationArn',
          value: 'arn:aws:logs:us-east-1:123456:log-group:/aws/api-gateway/my-service-dev',
        },
        {
          op: 'replace',
          path: '/accessLogSettings/format',
          value:
            'requestId: $context.requestId, ip: $context.identity.sourceIp, caller: $context.identity.caller, user: $context.identity.user, requestTime: $context.requestTime, httpMethod: $context.httpMethod, resourcePath: $context.resourcePath, status: $context.status, protocol: $context.protocol, responseLength: $context.responseLength',
        },
        { op: 'replace', path: '/*/*/logging/dataTrace', value: 'true' },
        { op: 'replace', path: '/*/*/logging/loglevel', value: 'INFO' },
      ];

      expect(providerGetAccountIdStub).to.be.calledOnce;
      expect(providerRequestStub.args).to.have.length(5);
      expect(providerRequestStub.args[0][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[0][1]).to.equal('getRestApis');
      expect(providerRequestStub.args[0][2]).to.deep.equal({
        limit: 500,
        position: undefined,
      });
      expect(providerRequestStub.args[1][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[1][1]).to.equal('getStage');
      expect(providerRequestStub.args[1][2]).to.deep.equal({
        restApiId: 'devRestApiId',
        stageName: 'dev',
      });
      expect(providerRequestStub.args[2][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[2][1]).to.equal('updateStage');
      expect(providerRequestStub.args[2][2]).to.deep.equal({
        restApiId: 'devRestApiId',
        stageName: 'dev',
        patchOperations,
      });
      expect(providerRequestStub.args[3][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[3][1]).to.equal('tagResource');
      expect(providerRequestStub.args[3][2]).to.deep.equal({
        resourceArn: 'arn:aws:apigateway:us-east-1::/restapis/devRestApiId/stages/dev',
        tags: {
          'Containing Space': 'bar',
          'bar': 'high-priority',
          'num': '123',
        },
      });
      expect(providerRequestStub.args[4][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[4][1]).to.equal('untagResource');
      expect(providerRequestStub.args[4][2]).to.deep.equal({
        resourceArn: 'arn:aws:apigateway:us-east-1::/restapis/devRestApiId/stages/dev',
        tagKeys: ['old'],
      });
    });
  });

  it('should support gov regions', () => {
    options.region = 'us-gov-east-1';
    context.state.service.provider.tags = {
      'Containing Space': 'bar',
      'bar': 'high-priority',
    };
    context.state.service.provider.stackTags = {
      ba
...[14811 characters omitted]...
set to false', () => {
    context.state.service.provider.logs = {
      restApi: {
        accessLogging: false,
      },
    };

    return updateStage.call(context).then(() => {
      expect(providerRequestStub.args[4][0]).to.equal('CloudWatchLogs');
      expect(providerRequestStub.args[4][1]).to.equal('deleteLogGroup');
      expect(providerRequestStub.args[4][2]).to.deep.equal({
        logGroupName: '/aws/api-gateway/my-service-dev',
      });
    });
  });

  function checkDataTrace(value) {
    context.state.service.provider.logs = {
      restApi: {
        fullExecutionData: value,
      },
    };

    return updateStage.call(context).then(() => {
      const patchOperation = {
        op: 'replace',
        path: '/*/*/logging/dataTrace',
        value: value.toString(),
      };
      expectPatchOperation(patchOperation);
    });
  }

  it('should disable tracing if fullExecutionData is set to false', () => {
    return checkDataTrace(false);
  });

  it('should enable tracing if fullExecutionData is set to true', () => {
    return checkDataTrace(true);
  });
});
345:        { value: '${ssm:/path/param}', name: 'SSM' },
379:            { name: 'getValueFromSsm', original: serverless.variables.getValueFromSsm },
1195:    it('should warn if an SSM parameter does not exist', () => {
1223:    it('should throw an Error if the SSM request fails', () => {
1455:    let getValueFromSsmStub;
1479:      getValueFromSsmStub = sinon
1558:    it('should call getValueFromSsm if referencing variable in SSM', () =>
1563:          expect(getValueFromSsmStub).to.have.been.called;
1564:          expect(getValueFromSsmStub).to.have.been.calledWith('ssm:/test/path/to/param');
1591:          function: 'getValueFromSsm',
2080:  describe('#getValueFromSsm()', () => {
2098:    it('should get variable from Ssm using regular-style param', () => {
2103:        .getValueFromSsm(`ssm:${param}`)
2108:            'SSM',
2119:    it('should get variable from Ssm using path-style param', () => {
2124:        .getValueFromSsm(`ssm:${param}`)
2129:            'SSM',
2140:    it('should get encrypted variable from Ssm using extended syntax', () => {
2145:        .getValueFromSsm(`ssm:${param}~true`)
2150:            'SSM',
2161:    it('should get unencrypted variable from Ssm using extended syntax', () => {
2166:        .getValueFromSsm(`ssm:${param}~false`)
2171:            'SSM',
2187:        .getValueFromSsm(`ssm:${param}~badvalue`)
2192:            'SSM',
2203:    it('should get split StringList variable from Ssm using extended syntax', () => {
2216:        .getValueFromSsm(`ssm:${param}~split`)
2221:            'SSM',
2232:    it('should get unsplit StringList variable from Ssm by default', () => {
2244:        .getValueFromSsm(`ssm:${param}`)
2249:            'SSM',
2260:    it('should warn when attempting to split a non-StringList Ssm variable', () => {
2275:        .getValueFromSsm(`ssm:${param}~split`)
2280:            'SSM',
2289:            `Cannot split SSM parameter '${param}' of type 'String'. Must be 'StringList'.`
2311:          .getValueFromSsm(`ssm:${secretParam}~true`)
2332:          .getValueFromSsm(`ssm:${secretParam}~true`)
2349:          .getValueFromSsm(`ssm:${secretParam}~true`)
2355:    it('should return undefined if SSM parameter does not exist', () => {
2361:        .getValueFromSsm(`ssm:${param}`)
2367:    it('should reject if SSM request returns unexpected error', () => {
2375:        .getValueFromSsm(`ssm:${param}`)
135-  tracing:
136-    apiGateway: true
137-    lambda: true # Optional, can be true (true equals 'Active'), 'Active' or 'PassThrough'
138-  logs:
139-    restApi: # Optional configuration which specifies if API Gateway logs are used. This can either be set to true to use defaults, or configured via subproperties.
140:      accessLogging: true # Optional configuration which enables or disables access logging. Defaults to true.
141-      format: 'requestId: $context.requestId' # Optional configuration which specifies the log format to use for access logging.
142-      executionLogging: true # Optional configuration which enables or disables execution logging. Defaults to true.
143-      level: INFO # Optional configuration which specifies the log level to use for execution logging. May be set to either INFO or ERROR.
144-      fullExecutionData: true # Optional configuration which specifies whether or not to log full requests/responses for execution logging. Defaults to true.
145-    websocket: true # Optional configuration which specifies if Websockets logs are used
146-    frameworkLambda: true # Optional, whether to write CloudWatch logs for custom resource lambdas as added by the framework
147-
148-package: # Optional deployment packaging configuration
149-  include: # Specify the directories and files which should be included in the deployment package
150-    - src/**
151-    - handler.js
152-  exclude: # Specify the directories and files which should be excluded in the deployment package
153-    - .git/**
154-    - .travis.yml
155-  excludeDevDependencies: false # Config if Serverless should automatically exclude dev dependencies in the deployment package. Defaults to true
156-  artifact: path/to/my-artifact.zip # Own package that should be used. You must provide this file.
157-  individually: true # Enables individual packaging for each function. If true you must provide package for each function. Defaults to false
158-
159-functions:
160-  usersCreate: # A Function
161-    handler: users.create # The file and module for this specific function.
162-    name: ${self:provider.stage}-lambdaName # optional, Deployed Lambda name
163-    description: My function # The description of your function.
164-    memorySize: 512 # memorySize for this specific function.
165-    reservedConcurrency: 5 # optional, reserved concurrency limit for this function. By default, AWS uses account concurrency limit
docs/providers/aws/events/apigateway.md:1480:## Logs
docs/providers/aws/events/apigateway.md-1481-
docs/providers/aws/events/apigateway.md:1482:Use the following configuration to enable API Gateway logs:
docs/providers/aws/events/apigateway.md-1483-
docs/providers/aws/events/apigateway.md-1484-```yml
docs/providers/aws/events/apigateway.md-1485-# serverless.yml
docs/providers/aws/events/apigateway.md-1486-provider:
docs/providers/aws/events/apigateway.md-1487-  name: aws
docs/providers/aws/events/apigateway.md:1488:  logs:
docs/providers/aws/events/apigateway.md-1489-    restApi: true
docs/providers/aws/events/apigateway.md-1490-```
docs/providers/aws/events/apigateway.md-1491-
docs/providers/aws/events/apigateway.md-1492-The log streams will be generated in a dedicated log group which follows the naming schema `/aws/api-gateway/{service}-{stage}`.
docs/providers/aws/events/apigateway.md-1493-
docs/providers/aws/events/apigateway.md-1494-By default, API Gateway access logs will use the following format:
docs/providers/aws/events/apigateway.md-1495-
docs/providers/aws/events/apigateway.md-1496-```
docs/providers/aws/events/apigateway.md-1497-'requestId: $context.requestId, ip: $context.identity.sourceIp, caller: $context.identity.caller, user: $context.identity.user, requestTime: $context.requestTime, httpMethod: $context.httpMethod, resourcePath: $context.resourcePath, status: $context.status, protocol: $context.protocol, responseLength: $context.responseLength'
docs/providers/aws/events/apigateway.md-1498-```
docs/providers/aws/events/apigateway.md-1499-
docs/providers/aws/events/apigateway.md-1500-You can specify your own [format for API Gateway Access Logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html#apigateway-cloudwatch-log-formats) by including your preferred string in the `format` property:
docs/providers/aws/events/apigateway.md-1501-
docs/providers/aws/events/apigateway.md-1502-```yml
docs/providers/aws/events/apigateway.md-1503-# serverless.yml
docs/providers/aws/events/apigateway.md-1504-provider:
docs/providers/aws/events/apigateway.md-1505-  name: aws
docs/providers/aws/events/apigateway.md:1506:  logs:
docs/providers/aws/events/apigateway.md-1507-    restApi:
docs/providers/aws/events/apigateway.md-1508-      format: '{ "requestId":"$context.requestId",   "ip": "$context.identity.sourceIp" }'
docs/providers/aws/events/apigateway.md-1509-```
docs/providers/aws/events/apigateway.md-1510-
docs/providers/aws/events/apigateway.md-1511-The default API Gateway log level will be INFO. You can change this to error with the following:
docs/providers/aws/events/apigateway.md-1512-
docs/providers/aws/events/apigateway.md-1513-```yml
docs/providers/aws/events/apigateway.md-1514-# serverless.yml
docs/providers/aws/events/apigateway.md-1515-provider:
docs/providers/aws/events/apigateway.md-1516-  name: aws
docs/providers/aws/events/apigateway.md:1517:  logs:
docs/providers/aws/events/apigateway.md-1518-    restApi:
docs/providers/aws/events/apigateway.md-1519-      level: ERROR
docs/providers/aws/events/apigateway.md-1520-```
docs/providers/aws/events/apigateway.md-1521-
docs/providers/aws/events/apigateway.md-1522-Valid values are INFO, ERROR.
--
docs/providers/aws/events/websocket.md:202:## Logs
docs/providers/aws/events/websocket.md-203-
docs/providers/aws/events/websocket.md:204:Use the following configuration to enable Websocket logs:
docs/providers/aws/events/websocket.md-205-
docs/providers/aws/events/websocket.md-206-```yml
docs/providers/aws/events/websocket.md-207-# serverless.yml
docs/providers/aws/events/websocket.md-208-provider:
docs/providers/aws/events/websocket.md-209-  name: aws
docs/providers/aws/events/websocket.md:210:  logs:
docs/providers/aws/events/websocket.md-211-    websocket: true
docs/providers/aws/events/websocket.md-212-```
docs/providers/aws/events/websocket.md-213-
docs/providers/aws/events/websocket.md-214-The log streams will be generated in a dedicated log group which follows the naming schema `/aws/websocket/{service}-{stage}`.

~~~

#### 6. bash

~~~
cd /testbed; sed -n 165,390p lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js; sed -n 1,40p lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js
~~~

**Result 6**

~~~
exit code 0, 0.1s

function ensureStage() {
  if (_.isEmpty(this.apiGatewayStageState)) {
    const restApiId = this.apiGatewayRestApiId;
    const deploymentId = this.apiGatewayDeploymentId;

    return this.provider.request('APIGateway', 'createStage', {
      deploymentId,
      restApiId,
      stageName: this.options.stage,
    });
  }

  return BbPromise.resolve();
}

function handleTracing() {
  const tracing = this.state.service.provider.tracing;
  const tracingEnabled = tracing && tracing.apiGateway;

  let operation = { op: 'replace', path: '/tracingEnabled', value: 'false' };
  if (tracingEnabled) {
    operation = { op: 'replace', path: '/tracingEnabled', value: 'true' };
  }
  this.apiGatewayStagePatchOperations.push(operation);
}

function handleLogs() {
  const provider = this.state.service.provider;
  const logs = provider.logs && provider.logs.restApi;
  const ops = this.apiGatewayStagePatchOperations;

  let operations = [
    { op: 'replace', path: '/*/*/logging/dataTrace', value: 'false' },
    { op: 'replace', path: '/*/*/logging/loglevel', value: 'OFF' },
  ];

  if (logs) {
    const service = this.state.service.service;
    const stage = this.options.stage;
    const region = this.options.region;
    const logGroupName = `/aws/api-gateway/${service}-${stage}`;

    operations = [];

    let logFormat = defaultApiGatewayLogFormat;
    if (logs.format) {
      logFormat = logs.format;
    }

    const executionLogging = logs.executionLogging == null ? true : logs.executionLogging;

    let level = defaultApiGatewayLogLevel;
    if (!executionLogging) {
      level = 'OFF';
    } else if (logs.level) {
      level = logs.level;
      if (!apiGatewayValidLogLevels.has(level)) {
        throw new ServerlessError(
          `provider.logs.restApi.level is set to an invalid value. Support values are ${Array.from(
            apiGatewayValidLogLevels
          ).join(', ')}, got ${level}.`
        );
      }
    }

    const accessLogging = logs.accessLogging == null ? true : logs.accessLogging;

    if (accessLogging) {
      let resourceArn;
      if (region.includes('gov')) {
        resourceArn = `arn:aws-us-gov:logs:${region}:${this.accountId}:log-group:${logGroupName}`;
      } else {
        resourceArn = `arn:aws:logs:${region}:${this.accountId}:log-group:${logGroupName}`;
      }
      const destinationArn = {
        op: 'replace',
        path: '/accessLogSettings/destinationArn',
        value: resourceArn,
      };
      const format = {
        op: 'replace',
        path: '/accessLogSettings/format',
        value: logFormat,
      };

      operations.push(destinationArn, format);
    } else {
      // this is required to remove any existing log setting
      operations.push({
        op: 'remove',
        path: '/accessLogSettings',
      });
    }

    const fullExecutionData = logs.fullExecutionData == null ? true : logs.fullExecutionData;
    operations.push({
      op: 'replace',
      path: '/*/*/logging/dataTrace',
      value: String(Boolean(fullExecutionData)),
    });

    operations.push({ op: 'replace', path: '/*/*/logging/loglevel', value: level });
  }

  ops.push.apply(ops, operations); // eslint-disable-line prefer-spread
}

function handleTags() {
  const provider = this.state.service.provider;
  const tagsMerged = _.mapValues(Object.assign({}, provider.stackTags, provider.tags), v =>
    String(v)
  );
  const currentTags = this.apiGatewayStageState.tags || {};
  const tagKeysToBeRemoved = Object.keys(currentTags).filter(
    currentKey => !_.isString(tagsMerged[currentKey])
  );

  const restApiId = this.apiGatewayRestApiId;
  const stageName = this.options.stage;
  const region = this.options.region;
  let resourceArn;
  if (region.includes('gov')) {
    resourceArn = `arn:aws-us-gov:apigateway:${region}::/restapis/${restApiId}/stages/${stageName}`;
  } else {
    resourceArn = `arn:aws:apigateway:${region}::/restapis/${restApiId}/stages/${stageName}`;
  }

  if (tagKeysToBeRemoved.length > 0) {
    this.apiGatewayUntagResourceParams.push({
      resourceArn,
      tagKeys: tagKeysToBeRemoved,
    });
  }
  if (!_.isEqual(currentTags, tagsMerged) && _.size(tagsMerged) > 0) {
    this.apiGatewayTagResourceParams.push({
      resourceArn,
      tags: tagsMerged,
    });
  }
}

function addTags() {
  const requests = this.apiGatewayTagResourceParams.map(tagResourceParam =>
    this.provider.request('APIGateway', 'tagResource', tagResourceParam)
  );
  return BbPromise.all(requests);
}

function removeTags() {
  const requests = this.apiGatewayUntagResourceParams.map(untagResourceParam =>
    this.provider.request('APIGateway', 'untagResource', untagResourceParam)
  );
  return BbPromise.all(requests);
}

function applyUpdates() {
  const restApiId = this.apiGatewayRestApiId;
  const patchOperations = this.apiGatewayStagePatchOperations;

  if (patchOperations.length) {
    return this.provider.request('APIGateway', 'updateStage', {
      restApiId,
      stageName: this.options.stage,
      patchOperations,
    });
  }

  return BbPromise.resolve();
}

function removeAccessLoggingLogGroup() {
  const service = this.state.service.service;
  const provider = this.state.service.provider;
  const stage = this.options.stage;
  const logGroupName = `/aws/api-gateway/${service}-${stage}`;

  let accessLogging = provider.logs && provider.logs.restApi;

  if (accessLogging) {
    accessLogging = accessLogging.accessLogging == null ? true : accessLogging.accessLogging;
  }

  // if there are no logs setup (or the user has disabled them) we need to
  // ensure that the log group is removed. Otherwise we'll run into duplicate
  // log group name issues when logs are enabled again
  if (!accessLogging) {
    return this.provider
      .request('CloudWatchLogs', 'deleteLogGroup', {
        logGroupName,
      })
      .catch(() => {
        // fail silently...
      });
  }

  return BbPromise.resolve();
}
'use strict';

/* eslint-disable max-len */

// NOTE: --> Keep this file in sync with ./hack/updateStage.js

const _ = require('lodash');
const BbPromise = require('bluebird');
const ensureApiGatewayCloudWatchRole = require('../../../lib/ensureApiGatewayCloudWatchRole');

module.exports = {
  compileStage() {
    const service = this.serverless.service.service;
    const stage = this.options.stage;
    const provider = this.serverless.service.provider;
    const cfTemplate = this.serverless.service.provider.compiledCloudFormationTemplate;

    // logs
    const logs = provider.logs && provider.logs.restApi;

    // TracingEnabled
    const tracing = provider.tracing;
    const TracingEnabled = !_.isEmpty(tracing) && tracing.apiGateway;

    // Tags
    const tagsMerged = Object.assign({}, provider.stackTags, provider.tags);
    const Tags = _.entriesIn(tagsMerged).map(pair => ({
      Key: pair[0],
      Value: pair[1],
    }));

    // NOTE: the DeploymentId is random, therefore we rely on prior usage here
    // --- currently commented out since this is done via the SDK in updateStage.js ---
    // const deploymentId = this.apiGatewayDeploymentLogicalId;
    // --------------------------------------------------------------------------------
    const logGroupLogicalId = this.provider.naming.getApiGatewayLogGroupLogicalId();

    this.apiGatewayStageLogicalId = this.provider.naming.getStageLogicalId();

    // NOTE: right now we're only using a dedicated Stage resource

~~~

#### 7. bash

~~~
cd /testbed; sed -n 770,850p lib/classes/Variables.js; grep -n -i "tracing" -r lib/plugins/aws --include=*.js | grep -v "test.js"; sed -n 285,350p lib/plugins/aws/package/compile/functions/index.js; sed -n 60,140p lib/plugins/aws/customResources/index.js; grep -n -i "provider.tracing\|describe\|  it(" lib/plugins/aws/customResources/*.test.js lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js lib/plugins/aws/package/compile/events/apiGateway/lib/stage/*.test.js
~~~

**Result 7**

~~~
exit code 0, 0.2s
      .then(response => BbPromise.resolve(response.Body.toString()))
      .catch(err => {
        const errorMessage = `Error getting value for ${variableString}. ${err.message}`;
        return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
      });
  }

  getValueFromSsm(variableString) {
    const groups = variableString.match(this.ssmRefSyntax);
    const param = groups[1];
    const decrypt = groups[2] === 'true';
    const split = groups[2] === 'split';
    return this.serverless
      .getProvider('aws')
      .request(
        'SSM',
        'getParameter',
        {
          Name: param,
          WithDecryption: decrypt,
        },
        { useCache: true }
      ) // Use request cache
      .then(response => {
        const plainText = response.Parameter.Value;
        const type = response.Parameter.Type;
        // Only if Secrets Manager. Parameter Store does not support JSON.
        // We cannot parse StringList types, so don't try
        if (type !== 'StringList' && param.startsWith('/aws/reference/secretsmanager')) {
          try {
            const json = JSON.parse(plainText);
            return BbPromise.resolve(json);
          } catch (err) {
            // return as plain text if value is not JSON
          }
        }
        if (split) {
          if (type === 'StringList') {
            return BbPromise.resolve(plainText.split(','));
          }
          logWarning(
            `Cannot split SSM parameter '${param}' of type '${type}'. Must be 'StringList'.`
          );
        }
        return BbPromise.resolve(plainText);
      })
      .catch(err => {
        if (err.statusCode !== 400) {
          return BbPromise.reject(new this.serverless.classes.Error(err.message));
        }

        return BbPromise.resolve(undefined);
      });
  }

  getDeepIndex(variableString) {
    const deepIndexReplace = RegExp(/^deep:|(\.[^}]+)*$/g);
    return variableString.replace(deepIndexReplace, '');
  }
  getVariableFromDeep(variableString) {
    const index = this.getDeepIndex(variableString);
    return this.deep[index];
  }
  getValueFromDeep(variableString) {
    const deepPrefixReplace = RegExp(/(?:^deep:)\d+\.?/g);
    const variable = this.getVariableFromDeep(variableString);
    const deepRef = variableString.replace(deepPrefixReplace, '');
    let ret = this.populateValue(variable);
    if (deepRef.length) {
      // if there is a deep reference remaining
      ret = ret.then(result => {
        if (_.isString(result) && result.match(this.variableSyntax)) {
          const deepVariable = this.makeDeepVariable(result);
          return BbPromise.resolve(this.appendDeepVariable(deepVariable, deepRef));
        }
        return this.getDeeperValue(deepRef.split('.'), result);
      });
    }
    return ret;
  }

lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:49:          const isTracingEnabled = provider.tracing && provider.tracing.apiGateway;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:52:          if (!isTracingEnabled && !areLogsEnabled) {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:61:            '`tracing`, `logs` and `tags` are not supported.\n\n',
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:72:          .then(handleTracing.bind(this))
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:181:function handleTracing() {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:182:  const tracing = this.state.service.provider.tracing;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:183:  const tracingEnabled = tracing && tracing.apiGateway;
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:185:  let operation = { op: 'replace', path: '/tracingEnabled', value: 'false' };
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:186:  if (tracingEnabled) {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:187:    operation = { op: 'replace', path: '/tracingEnabled', value: 'true' };
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js:21:    // TracingEnabled
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js:22:    const tracing = provider.tracing;
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js:23:    const TracingEnabled = !_.isEmpty(tracing) && tracing.apiGateway;
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js:41:    // - if AWS X-Ray tracing is enabled
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js:46:    if (logs || TracingEnabled || Tags.length > 0) {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js:56:      //     TracingEnabled,
lib/plugins/aws/package/compile/functions/index.js:300:    const tracing =
lib/plugins/aws/package/compile/functions/index.js:301:      functionObject.tracing ||
lib/plugins/aws/package/compile/functions/index.js:302:      (this.serverless.service.provider.tracing && this.serverless.service.provider.tracing.lambda);
lib/plugins/aws/package/compile/functions/index.js:304:    if (tracing) {
lib/plugins/aws/package/compile/functions/index.js:305:      if (typeof tracing === 'boolean' || typeof tracing === 'string') {
lib/plugins/aws/package/compile/functions/index.js:306:        let mode = tracing;
lib/plugins/aws/package/compile/functions/index.js:308:        if (typeof tracing === 'boolean') {
lib/plugins/aws/package/compile/functions/index.js:315:        newFunction.Properties.TracingConfig = {
lib/plugins/aws/package/compile/functions/index.js:334:        const errorMessage = 'tracing requires a boolean value or the "mode" provided as a string';
              iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement,
              [stmt],
              _.isEqual
            );
          }
        } else {
          const errorMessage = 'awsKmsKeyArn config must be a KMS key arn';
          return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
        }
      } else {
        const errorMessage = 'awsKmsKeyArn config must be provided as a string';
        return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
      }
    }

    const tracing =
      functionObject.tracing ||
      (this.serverless.service.provider.tracing && this.serverless.service.provider.tracing.lambda);

    if (tracing) {
      if (typeof tracing === 'boolean' || typeof tracing === 'string') {
        let mode = tracing;

        if (typeof tracing === 'boolean') {
          mode = 'Active';
        }

        const iamRoleLambdaExecution = this.serverless.service.provider
          .compiledCloudFormationTemplate.Resources.IamRoleLambdaExecution;

        newFunction.Properties.TracingConfig = {
          Mode: mode,
        };

        const stmt = {
          Effect: 'Allow',
          Action: ['xray:PutTraceSegments', 'xray:PutTelemetryRecords'],
          Resource: ['*'],
        };

        // update the PolicyDocument statements (if default policy is used)
        if (iamRoleLambdaExecution) {
          iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement = _.unionWith(
            iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement,
            [stmt],
            _.isEqual
          );
        }
      } else {
        const errorMessage = 'tracing requires a boolean value or the "mode" provided as a string';
        throw new this.serverless.classes.Error(errorMessage);
      }
    }

    if (functionObject.environment || this.serverless.service.provider.environment) {
      newFunction.Properties.Environment = {};
      newFunction.Properties.Environment.Variables = Object.assign(
        {},
        this.serverless.service.provider.environment,
        functionObject.environment
      );

      let invalidEnvVar = null;
      _.forEach(_.keys(newFunction.Properties.Environment.Variables), key => {
        // taken from the bash man pages
        if (!key.match(/^[A-Za-z_][a-zA-Z0-9_]*$/)) {
    return BbPromise.reject(`No implementation found for Custom Resource "${resourceName}"`);
  }
  absoluteFunctionName = `${funcPrefix}-${functionName}`;
  if (absoluteFunctionName.length > 64) {
    // Function names cannot be longer than 64.
    // Temporary solution until we have https://github.com/serverless/serverless/issues/6598
    // (which doesn't change names of already deployed functions)
    absoluteFunctionName = `${absoluteFunctionName.slice(0, 32)}${crypto
      .createHash('md5')
      .update(absoluteFunctionName)
      .digest('hex')}`;
  }

  // TODO: check every once in a while if external packages are still necessary
  serverless.cli.log('Installing dependencies for custom CloudFormation resources...');
  return copyCustomResources(srcDirPath, tmpDirPath)
    .then(() => installDependencies(tmpDirPath))
    .then(() => createZipFile(tmpDirPath, zipFilePath))
    .then(outputFilePath => {
      let S3Bucket = {
        Ref: awsProvider.naming.getDeploymentBucketLogicalId(),
      };
      if (serverless.service.package.deploymentBucket) {
        S3Bucket = serverless.service.package.deploymentBucket;
      }
      const s3Folder = serverless.service.package.artifactDirectoryName;
      const s3FileName = outputFilePath.split(path.sep).pop();
      const S3Key = `${s3Folder}/${s3FileName}`;

      let customResourceRole = Resources[customResourcesRoleLogicalId];
      if (!customResourceRole) {
        customResourceRole = {
          Type: 'AWS::IAM::Role',
          Properties: {
            AssumeRolePolicyDocument: {
              Version: '2012-10-17',
              Statement: [
                {
                  Effect: 'Allow',
                  Principal: {
                    Service: ['lambda.amazonaws.com'],
                  },
                  Action: ['sts:AssumeRole'],
                },
              ],
            },
            Policies: [
              {
                PolicyName: {
                  'Fn::Join': [
                    '-',
                    [
                      awsProvider.getStage(),
                      awsProvider.serverless.service.service,
                      'custom-resources-lambda',
                    ],
                  ],
                },
                PolicyDocument: {
                  Version: '2012-10-17',
                  Statement: [],
                },
              },
            ],
          },
        };

        if (shouldWriteLogs) {
          const logGroupsPrefix = awsProvider.naming.getLogGroupName(funcPrefix);
          customResourceRole.Properties.Policies[0].PolicyDocument.Statement.push(
            {
              Effect: 'Allow',
              Action: ['logs:CreateLogStream'],
              Resource: [
                {
                  'Fn::Sub':
                    'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
                    `:log-group:${logGroupsPrefix}*:*`,
                },
              ],
            },
lib/plugins/aws/customResources/index.test.js:21:describe('#addCustomResourceToService()', () => {
lib/plugins/aws/customResources/index.test.js:59:  it('should add one IAM role and the custom resources to the service', () => {
lib/plugins/aws/customResources/index.test.js:79:              'cognito-idp:DescribeUserPool',
lib/plugins/aws/customResources/index.test.js:201:            'cognito-idp:DescribeUserPool',
lib/plugins/aws/customResources/index.test.js:224:  it('should setup CloudWatch Logs when logs.frameworkLambda is true', () => {
lib/plugins/aws/customResources/index.test.js:244:            'cognito-idp:DescribeUserPool',
lib/plugins/aws/customResources/index.test.js:313:  it('should throw when an unknown custom resource is used', () => {
lib/plugins/aws/customResources/index.test.js:319:  it("should ensure function name doesn't extend maximum length", () => {
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:12:describe('#compileStage()', () => {
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:38:  it('should create a stage resource if no websocketApiId specified', () =>
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:59:  it('should not create a stage resource if a websocketApiId is specified', () => {
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:73:  describe('logs', () => {
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:83:    it('should create a dedicated stage resource if logs are configured', () =>
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:123:    it('should create a Log Group resource', () =>
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:137:    it('should set a RetentionInDays in a Log Group if provider has logRetentionInDays', () => {
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:155:    it('should ensure ClousWatch role custom resource', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:12:describe('#compileStage()', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:53:  describe('tracing', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:56:      awsCompileApigEvents.serverless.service.provider.tracing = {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:86:    it('should NOT create a dedicated stage resource if tracing is not enabled', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:87:      awsCompileApigEvents.serverless.service.provider.tracing = {};
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:105:  describe('tags', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:200:  describe('logs', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:251:    it('should create a Log Group resource', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:265:    it('should set log retention if provider.logRetentionInDays is set', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:282:    it('should ensure ClousWatch role custom resource', () => {

~~~

#### 8. bash

~~~
cd /testbed; sed -n 440,640p lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js; grep -n "  it(" lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js
~~~

**Result 8**

~~~
exit code 0, 0.2s
      });
    providerRequestStub
      .withArgs('APIGateway', 'getRestApis', {
        limit: 500,
        position: 'foobarfoo1',
      })
      .resolves({
        items: [{ name: 'dev-my-service', id: 'devRestApiId' }],
      });

    return updateStage.call(context).then(() => {
      expect(context.apiGatewayRestApiId).to.equal('devRestApiId');
    });
  });

  it(
    'should not apply hack when restApiId could not be resolved and ' +
      'no custom settings are applied',
    () => {
      context.state.service.provider.apiGateway = {
        restApiId: { 'Fn::ImportValue': 'RestApiId-${self:custom.stage}' },
      };
      return updateStage.call(context).then(() => {
        expect(providerRequestStub.callCount).to.equal(0);
      });
    }
  );

  it('should update the stage with a custom APIGW log format if given', () => {
    context.state.service.provider.logs = {
      restApi: {
        format: 'requestId: $context.requestId',
      },
    };

    return updateStage.call(context).then(() => {
      const patchOperations = [
        { op: 'replace', path: '/tracingEnabled', value: 'false' },
        {
          op: 'replace',
          path: '/accessLogSettings/destinationArn',
          value: 'arn:aws:logs:us-east-1:123456:log-group:/aws/api-gateway/my-service-dev',
        },
        {
          op: 'replace',
          path: '/accessLogSettings/format',
          value: 'requestId: $context.requestId',
        },
        { op: 'replace', path: '/*/*/logging/dataTrace', value: 'true' },
        { op: 'replace', path: '/*/*/logging/loglevel', value: 'INFO' },
      ];

      expect(providerGetAccountIdStub).to.be.calledOnce;
      expect(providerRequestStub.args).to.have.length(4);
      expect(providerRequestStub.args[0][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[0][1]).to.equal('getRestApis');
      expect(providerRequestStub.args[0][2]).to.deep.equal({
        limit: 500,
        position: undefined,
      });
      expect(providerRequestStub.args[1][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[1][1]).to.equal('getStage');
      expect(providerRequestStub.args[1][2]).to.deep.equal({
        restApiId: 'devRestApiId',
        stageName: 'dev',
      });
      expect(providerRequestStub.args[2][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[2][1]).to.equal('updateStage');
      expect(providerRequestStub.args[2][2]).to.deep.equal({
        restApiId: 'devRestApiId',
        stageName: 'dev',
        patchOperations,
      });
      expect(providerRequestStub.args[3][0]).to.equal('APIGateway');
      expect(providerRequestStub.args[3][1]).to.equal('untagResource');
      expect(providerRequestStub.args[3][2]).to.deep.equal({
        resourceArn: 'arn:aws:apigateway:us-east-1::/restapis/devRestApiId/stages/dev',
        tagKeys: ['old'],
      });
    });
  });

  function expectPatchOperation(patchOperation) {
    const patchOperations = providerRequestStub.args[2][2].patchOperations;
    expect(patchOperations).to.include.deep.members([patchOperation]);
  }

  function checkLogLevel(setLevel, expectedLevel) {
    if (setLevel) {
      context.state.service.provider.logs = {
        restApi: {
          level: setLevel,
        },
      };
    } else {
      context.state.service.provider.logs = {
        restApi: true,
      };
    }

    return updateStage.call(context).then(() => {
      const patchOperation = { op: 'replace', path: '/*/*/logging/loglevel', value: expectedLevel };
      expectPatchOperation(patchOperation);
    });
  }

  it('should use the default log level if no log level is given', () => {
    return checkLogLevel(null, defaultApiGatewayLogLevel);
  });

  apiGatewayValidLogLevels.forEach(logLevel => {
    it(`should update the stage with a custom APIGW log level if given ${logLevel}`, () => {
      return checkLogLevel(logLevel, logLevel);
    });
  });

  it('should disable execution logging when executionLogging is set to false', () => {
    context.state.service.provider.logs = {
      restApi: {
        executionLogging: false,
      },
    };
    return updateStage.call(context).then(() => {
      const patchOperation = { op: 'replace', path: '/*/*/logging/loglevel', value: 'OFF' };
      expectPatchOperation(patchOperation);
    });
  });

  it('should reject a custom APIGW log level if value is invalid', () => {
    context.state.service.provider.logs = {
      restApi: {
        level: 'INVALID',
      },
    };

    return expect(updateStage.call(context)).to.be.rejectedWith('invalid value');
  });

  it('should disable existing access log settings when accessLogging is set to false', () => {
    context.state.service.provider.logs = {
      restApi: {
        accessLogging: false,
      },
    };

    return updateStage.call(context).then(() => {
      const removeOperation = { op: 'remove', path: '/accessLogSettings' };
      expectPatchOperation(removeOperation);
    });
  });

  it('should delete any existing CloudWatch LogGroup when accessLogging is set to false', () => {
    context.state.service.provider.logs = {
      restApi: {
        accessLogging: false,
      },
    };

    return updateStage.call(context).then(() => {
      expect(providerRequestStub.args[4][0]).to.equal('CloudWatchLogs');
      expect(providerRequestStub.args[4][1]).to.equal('deleteLogGroup');
      expect(providerRequestStub.args[4][2]).to.deep.equal({
        logGroupName: '/aws/api-gateway/my-service-dev',
      });
    });
  });

  function checkDataTrace(value) {
    context.state.service.provider.logs = {
      restApi: {
        fullExecutionData: value,
      },
    };

    return updateStage.call(context).then(() => {
      const patchOperation = {
        op: 'replace',
        path: '/*/*/logging/dataTrace',
        value: value.toString(),
      };
      expectPatchOperation(patchOperation);
    });
  }

  it('should disable tracing if fullExecutionData is set to false', () => {
    return checkDataTrace(false);
  });

  it('should enable tracing if fullExecutionData is set to true', () => {
    return checkDataTrace(true);
  });
});
105:  it('should update the stage based on the serverless file configuration', () => {
179:  it('should support gov regions', () => {
255:  it('should perform default actions if settings are not configure', () => {
295:  it('should create a new stage and proceed as usual if none can be found', () => {
369:  it('should resolve custom restApiId', () => {
386:  it('should resolve custom APIGateway name', () => {
413:  it('should resolve custom APIGateway resource', () => {
422:  it('should resolve with a default api name if the AWS::ApiGateway::Resource is not present', () => {
431:  it('should resolve expected restApiId when beyond 500 APIs are deployed', () => {
455:  it(
468:  it('should update the stage with a custom APIGW log format if given', () => {
546:  it('should use the default log level if no log level is given', () => {
551:    it(`should update the stage with a custom APIGW log level if given ${logLevel}`, () => {
556:  it('should disable execution logging when executionLogging is set to false', () => {
568:  it('should reject a custom APIGW log level if value is invalid', () => {
578:  it('should disable existing access log settings when accessLogging is set to false', () => {
591:  it('should delete any existing CloudWatch LogGroup when accessLogging is set to false', () => {
624:  it('should disable tracing if fullExecutionData is set to false', () => {
628:  it('should enable tracing if fullExecutionData is set to true', () => {

~~~

#### 9. bash

~~~
cd /testbed; sed -n 1,60p lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js; sed -n 73,175p lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js; echo =======; sed -n 12,104p lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js; sed -n 200,310p lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js
~~~

**Result 9**

~~~
exit code 0, 0.2s
'use strict';

const expect = require('chai').expect;
const sinon = require('sinon');
const BbPromise = require('bluebird');
const _ = require('lodash');
const childProcess = BbPromise.promisifyAll(require('child_process'));
const AwsCompileWebsocketsEvents = require('../index');
const Serverless = require('../../../../../../../Serverless');
const AwsProvider = require('../../../../../provider/awsProvider');

describe('#compileStage()', () => {
  let awsCompileWebsocketsEvents;
  let stageLogicalId;
  let logGroupLogicalId;

  beforeEach(() => {
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    const serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless));
    serverless.service.service = 'my-service';
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.config.servicePath = 'my-service';
    serverless.cli = { log: () => {} };

    awsCompileWebsocketsEvents = new AwsCompileWebsocketsEvents(serverless, options);
    stageLogicalId = awsCompileWebsocketsEvents.provider.naming.getWebsocketsStageLogicalId();
    logGroupLogicalId = awsCompileWebsocketsEvents.provider.naming.getWebsocketsLogGroupLogicalId();
    awsCompileWebsocketsEvents.websocketsApiLogicalId = awsCompileWebsocketsEvents.provider.naming.getWebsocketsApiLogicalId();
    awsCompileWebsocketsEvents.websocketsDeploymentLogicalId = awsCompileWebsocketsEvents.provider.naming.getWebsocketsDeploymentLogicalId(
      1234
    );
  });

  it('should create a stage resource if no websocketApiId specified', () =>
    awsCompileWebsocketsEvents.compileStage().then(() => {
      const resources =
        awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources;
      const resourceKeys = Object.keys(resources);

      expect(resourceKeys[0]).to.equal(stageLogicalId);
      expect(resources.WebsocketsDeploymentStage.Type).to.equal('AWS::ApiGatewayV2::Stage');
      expect(resources.WebsocketsDeploymentStage.Properties.ApiId).to.deep.equal({
        Ref: awsCompileWebsocketsEvents.websocketsApiLogicalId,
      });
      expect(resources.WebsocketsDeploymentStage.Properties.DeploymentId).to.deep.equal({
        Ref: awsCompileWebsocketsEvents.websocketsDeploymentLogicalId,
      });
      expect(resources.WebsocketsDeploymentStage.Properties.StageName).to.equal('dev');
      expect(resources.WebsocketsDeploymentStage.Properties.Description).to.equal(
        'Serverless Websockets'
      );
    }));

  it('should not create a stage resource if a websocketApiId is specified', () => {
    awsCompileWebsocketsEvents.serverless.service.provider.apiGateway = {
  describe('logs', () => {
    before(() => sinon.stub(childProcess, 'execAsync'));
    after(() => childProcess.execAsync.restore());
    beforeEach(() => {
      // setting up Websocket logs
      awsCompileWebsocketsEvents.serverless.service.provider.logs = {
        websocket: true,
      };
    });

    it('should create a dedicated stage resource if logs are configured', () =>
      awsCompileWebsocketsEvents.compileStage().then(() => {
        const resources =
          awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
            .Resources;

        expect(resources[stageLogicalId]).to.deep.equal({
          Type: 'AWS::ApiGatewayV2::Stage',
          Properties: {
            ApiId: {
              Ref: awsCompileWebsocketsEvents.websocketsApiLogicalId,
            },
            DeploymentId: {
              Ref: awsCompileWebsocketsEvents.websocketsDeploymentLogicalId,
            },
            StageName: 'dev',
            Description: 'Serverless Websockets',
            AccessLogSettings: {
              DestinationArn: {
                'Fn::Sub':
                  'arn:aws:logs:${AWS::Region}:${AWS::AccountId}:log-group:${WebsocketsLogGroup}',
              },
              Format: [
                '$context.identity.sourceIp',
                '$context.identity.caller',
                '$context.identity.user',
                '[$context.requestTime]',
                '"$context.eventType $context.routeKey $context.connectionId"',
                '$context.status',
                '$context.requestId',
              ].join(' '),
            },
            DefaultRouteSettings: {
              DataTraceEnabled: true,
              LoggingLevel: 'INFO',
            },
          },
        });
      }));

    it('should create a Log Group resource', () =>
      awsCompileWebsocketsEvents.compileStage().then(() => {
        const resources =
          awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
            .Resources;

        expect(resources[logGroupLogicalId]).to.deep.equal({
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: '/aws/websocket/my-service-dev',
          },
        });
      }));

    it('should set a RetentionInDays in a Log Group if provider has logRetentionInDays', () => {
      awsCompileWebsocketsEvents.serverless.service.provider.logRetentionInDays = 42;

      return awsCompileWebsocketsEvents.compileStage().then(() => {
        const resources =
          awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
            .Resources;

        expect(resources[logGroupLogicalId]).to.deep.equal({
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: '/aws/websocket/my-service-dev',
            RetentionInDays: 42,
          },
        });
      });
    });

    it('should ensure ClousWatch role custom resource', () => {
      return awsCompileWebsocketsEvents.compileStage().then(() => {
        const resources =
          awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
            .Resources;

        expect(
          _.isObject(
            resources[
              awsCompileWebsocketsEvents.provider.naming.getCustomResourceApiGatewayAccountCloudWatchRoleResourceLogicalId()
            ]
          )
        ).to.equal(true);
      });
    });
  });
});
 =======
describe('#compileStage()', () => {
  let serverless;
  let provider;
  let awsCompileApigEvents;
  let stage;
  let stageLogicalId;
  let logGroupLogicalId;

  beforeEach(() => {
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    serverless = new Serverless();
    provider = new AwsProvider(serverless, options);
    serverless.setProvider('aws', provider);
    serverless.service.service = 'my-service';
    serverless.service.provider.compiledCloudFormationTemplate = {
      Resources: {},
      Outputs: {},
    };
    serverless.config.servicePath = 'my-service';
    serverless.cli = { log: () => {} };
    awsCompileApigEvents = new AwsCompileApigEvents(serverless, options);
    awsCompileApigEvents.apiGatewayRestApiLogicalId = 'ApiGatewayRestApi';
    awsCompileApigEvents.apiGatewayDeploymentLogicalId = 'ApiGatewayDeploymentTest';
    awsCompileApigEvents.provider = provider;
    stage = awsCompileApigEvents.provider.getStage();
    stageLogicalId = awsCompileApigEvents.provider.naming.getStageLogicalId();
    logGroupLogicalId = awsCompileApigEvents.provider.naming.getApiGatewayLogGroupLogicalId();
    // mocking the result of a Deployment resource since we remove the stage name
    // when using the Stage resource
    awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources[
      awsCompileApigEvents.apiGatewayDeploymentLogicalId
    ] = {
      Properties: {
        StageName: stage,
      },
    };
  });

  describe('tracing', () => {
    beforeEach(() => {
      // setting up AWS X-Ray tracing
      awsCompileApigEvents.serverless.service.provider.tracing = {
        apiGateway: true,
      };
    });

    it.skip('should create a dedicated stage resource if tracing is configured', () =>
      awsCompileApigEvents.compileStage().then(() => {
        const resources =
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;

        expect(resources[stageLogicalId]).to.deep.equal({
          Type: 'AWS::ApiGateway::Stage',
          Properties: {
            RestApiId: {
              Ref: awsCompileApigEvents.apiGatewayRestApiLogicalId,
            },
            DeploymentId: {
              Ref: awsCompileApigEvents.apiGatewayDeploymentLogicalId,
            },
            StageName: 'dev',
            Tags: [],
            TracingEnabled: true,
          },
        });

        expect(resources[awsCompileApigEvents.apiGatewayDeploymentLogicalId]).to.deep.equal({
          Properties: {},
        });
      }));

    it('should NOT create a dedicated stage resource if tracing is not enabled', () => {
      awsCompileApigEvents.serverless.service.provider.tracing = {};

      return awsCompileApigEvents.compileStage().then(() => {
        const resources =
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;

        // eslint-disable-next-line
        expect(resources[stageLogicalId]).not.to.exist;

        expect(resources[awsCompileApigEvents.apiGatewayDeploymentLogicalId]).to.deep.equal({
          Properties: {
            StageName: stage,
          },
        });
      });
    });
  });

  describe('logs', () => {
    before(() => sinon.stub(childProcess, 'execAsync'));
    after(() => childProcess.execAsync.restore());
    beforeEach(() => {
      // setting up API Gateway logs
      awsCompileApigEvents.serverless.service.provider.logs = {
        restApi: true,
      };
    });

    it.skip('should create a dedicated stage resource if logs are configured', () =>
      awsCompileApigEvents.compileStage().then(() => {
        const resources =
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;

        expect(resources[stageLogicalId]).to.deep.equal({
          Type: 'AWS::ApiGateway::Stage',
          Properties: {
            RestApiId: {
              Ref: awsCompileApigEvents.apiGatewayRestApiLogicalId,
            },
            DeploymentId: {
              Ref: awsCompileApigEvents.apiGatewayDeploymentLogicalId,
            },
            StageName: 'dev',
            Tags: [],
            TracingEnabled: false,
            MethodSettings: [
              {
                DataTraceEnabled: true,
                HttpMethod: '*',
                LoggingLevel: 'INFO',
                ResourcePath: '/*',
              },
            ],
            AccessLogSetting: {
              DestinationArn: {
                'Fn::GetAtt': [logGroupLogicalId, 'Arn'],
              },
              // eslint-disable-next-line
              Format:
                'requestId: $context.requestId, ip: $context.identity.sourceIp, caller: $context.identity.caller, user: $context.identity.user, requestTime: $context.requestTime, httpMethod: $context.httpMethod, resourcePath: $context.resourcePath, status: $context.status, protocol: $context.protocol, responseLength: $context.responseLength',
            },
          },
        });

        expect(resources[awsCompileApigEvents.apiGatewayDeploymentLogicalId]).to.deep.equal({
          Properties: {},
        });
      }));

    it('should create a Log Group resource', () => {
      return awsCompileApigEvents.compileStage().then(() => {
        const resources =
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;

        expect(resources[logGroupLogicalId]).to.deep.equal({
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: '/aws/api-gateway/my-service-dev',
          },
        });
      });
    });

    it('should set log retention if provider.logRetentionInDays is set', () => {
      serverless.service.provider.logRetentionInDays = 30;

      return awsCompileApigEvents.compileStage().then(() => {
        const resources =
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;

        expect(resources[logGroupLogicalId]).to.deep.equal({
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: '/aws/api-gateway/my-service-dev',
            RetentionInDays: serverless.service.provider.logRetentionInDays,
          },
        });
      });
    });

    it('should ensure ClousWatch role custom resource', () => {
      return awsCompileApigEvents.compileStage().then(() => {
        const resources =
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;

        expect(
          _.isObject(
            resources[
              awsCompileApigEvents.provider.naming.getCustomResourceApiGatewayAccountCloudWatchRoleResourceLogicalId()
            ]
          )
        ).to.equal(true);
      });
    });
  });
});

~~~

#### 10. bash

~~~
cd /testbed; sed -n 20,60p lib/plugins/aws/customResources/index.test.js; sed -n 220,325p lib/plugins/aws/customResources/index.test.js; echo ======; grep -n -i "tracing" lib/plugins/aws/package/compile/functions/index.test.js; cat lib/utils/isTrackingDisabled.js; grep -n "X-Ray\|tracing" -r docs/providers/aws | head -30
~~~

**Result 10**

~~~
exit code 0, 0.2s

describe('#addCustomResourceToService()', () => {
  let tmpDirPath;
  let serverless;
  let provider;
  let execAsyncStub;
  const serviceName = 'some-service';
  const iamRoleStatements = [
    {
      Effect: 'Allow',
      Resource: 'arn:aws:lambda:*:*:function:custom-resource-func',
      Action: ['lambda:AddPermission', 'lambda:RemovePermission'],
    },
  ];

  beforeEach(() => {
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    tmpDirPath = createTmpDir();
    execAsyncStub = sinon.stub(childProcess, 'execAsync').resolves();
    serverless = new Serverless();
    serverless.cli = new CLI();
    serverless.pluginManager.cliOptions = options;
    provider = new AwsProvider(serverless, options);
    serverless.setProvider('aws', provider);
    serverless.service.service = serviceName;
    serverless.service.provider.compiledCloudFormationTemplate = {
      Resources: {},
    };
    serverless.config.servicePath = tmpDirPath;
    serverless.service.package.artifactDirectoryName = 'artifact-dir-name';
  });

  afterEach(() => {
    childProcess.execAsync.restore();
  });

  it('should add one IAM role and the custom resources to the service', () => {
    return expect(
      ]);
    });
  });

  it('should setup CloudWatch Logs when logs.frameworkLambda is true', () => {
    serverless.service.provider.logs = { frameworkLambda: true };
    return BbPromise.all([
      // add the custom S3 resource
      addCustomResourceToService(provider, 's3', [
        ...iamRoleStatements,
        {
          Effect: 'Allow',
          Resource: 'arn:aws:s3:::some-bucket',
          Action: ['s3:PutBucketNotification', 's3:GetBucketNotification'],
        },
      ]),
      // add the custom Cognito User Pool resource
      addCustomResourceToService(provider, 'cognitoUserPool', [
        ...iamRoleStatements,
        {
          Effect: 'Allow',
          Resource: '*',
          Action: [
            'cognito-idp:ListUserPools',
            'cognito-idp:DescribeUserPool',
            'cognito-idp:UpdateUserPool',
          ],
        },
      ]),
      // add the custom Event Bridge resource
      addCustomResourceToService(provider, 'eventBridge', [
        ...iamRoleStatements,
        {
          Effect: 'Allow',
          Resource: 'arn:aws:events:*:*:rule/some-rule',
          Action: [
            'events:PutRule',
            'events:RemoveTargets',
            'events:PutTargets',
            'events:DeleteRule',
          ],
        },
        {
          Action: ['events:CreateEventBus', 'events:DeleteEventBus'],
          Effect: 'Allow',
          Resource: 'arn:aws:events:*:*:event-bus/some-event-bus',
        },
      ]),
    ]).then(() => {
      const { Resources } = serverless.service.provider.compiledCloudFormationTemplate;

      // S3 Lambda Function
      expect(Resources.CustomDashresourceDashexistingDashs3LambdaFunction.DependsOn).to.include(
        'CustomDashresourceDashexistingDashs3LogGroup'
      );
      // Cognito User Pool Lambda Function
      expect(Resources.CustomDashresourceDashexistingDashcupLambdaFunction.DependsOn).to.include(
        'CustomDashresourceDashexistingDashcupLogGroup'
      );
      // Event Bridge Lambda Function
      expect(Resources.CustomDashresourceDasheventDashbridgeLambdaFunction.DependsOn).to.include(
        'CustomDashresourceDasheventDashbridgeLogGroup'
      );
      // Iam Role
      const RoleProps = Resources.IamRoleCustomResourcesLambdaExecution.Properties;

      expect(RoleProps.Policies[0].PolicyDocument.Statement).to.include.deep.members([
        {
          Effect: 'Allow',
          Action: ['logs:CreateLogStream'],
          Resource: [
            {
              'Fn::Sub':
                'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
                ':log-group:/aws/lambda/some-service-dev*:*',
            },
          ],
        },
        {
          Effect: 'Allow',
          Action: ['logs:PutLogEvents'],
          Resource: [
            {
              'Fn::Sub':
                'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
                ':log-group:/aws/lambda/some-service-dev*:*:*',
            },
          ],
        },
      ]);
    });
  });

  it('should throw when an unknown custom resource is used', () => {
    return expect(addCustomResourceToService(provider, 'unknown', [])).to.be.rejectedWith(
      'No implementation found'
    );
  });

  it("should ensure function name doesn't extend maximum length", () => {
    serverless.service.service = 'some-unexpectedly-long-service-name';
    return expect(
      BbPromise.all([
        // add the custom S3 resource
        addCustomResourceToService(provider, 's3', [
          ...iamRoleStatements,
======
1322:    describe('when using tracing config', () => {
1336:            tracing: 123,
1343:      it('should use a the provider wide tracing config if provided', () => {
1345:          tracing: {
1371:            TracingConfig: {
1385:      it('should prefer a function tracing config over a provider config', () => {
1387:          tracing: {
1396:            tracing: 'Active',
1418:            TracingConfig: {
1438:            TracingConfig: {
1471:        it('should create necessary resources if a tracing config is provided', () => {
1476:              tracing: 'Active',
1494:              TracingConfig: {
1522:        it('should create necessary resources if a tracing config is provided', () => {
1527:              tracing: 'PassThrough',
1545:              TracingConfig: {
'use strict';

const configUtils = require('./config');

module.exports = configUtils.get('trackingDisabled');
docs/providers/aws/guide/functions.md:33:  tracing:
docs/providers/aws/guide/functions.md:34:    lambda: true # optional, enables tracing for all functions (can be true (true equals 'Active') 'Active' or 'PassThrough')
docs/providers/aws/guide/functions.md:45:    tracing: PassThrough # optional, overwrite, can be 'Active' or 'PassThrough'
docs/providers/aws/guide/functions.md:437:## AWS X-Ray Tracing
docs/providers/aws/guide/functions.md:439:You can enable [AWS X-Ray Tracing](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) on your Lambda functions through the optional `tracing` config variable:
docs/providers/aws/guide/functions.md:447:  tracing:
docs/providers/aws/guide/functions.md:457:    tracing: Active
docs/providers/aws/guide/functions.md:460:    tracing: PassThrough
docs/providers/aws/guide/serverless.yml.md:135:  tracing:
docs/providers/aws/guide/serverless.yml.md:193:    tracing: Active # optional, can be 'Active' or 'PassThrough' (overwrites the one defined on the provider level)
docs/providers/aws/events/apigateway.md:53:  - [AWS X-Ray Tracing](#aws-x-ray-tracing)
docs/providers/aws/events/apigateway.md:1452:## AWS X-Ray Tracing
docs/providers/aws/events/apigateway.md:1454:API Gateway supports a form of out of the box distributed tracing via [AWS X-Ray](https://aws.amazon.com/xray/) though enabling [active tracing](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-xray.html). To enable this feature for your serverless application's API Gateway add the following to your `serverless.yml`
docs/providers/aws/events/apigateway.md:1461:  tracing:

~~~

#### 11. bash

~~~
cd /testbed; sed -n 1318,1470p lib/plugins/aws/package/compile/functions/index.test.js
~~~

**Result 11**

~~~
exit code 0, 0.1s
        });
      });
    });

    describe('when using tracing config', () => {
      let s3Folder;
      let s3FileName;

      beforeEach(() => {
        s3Folder = awsCompileFunctions.serverless.service.package.artifactDirectoryName;
        s3FileName = awsCompileFunctions.serverless.service.package.artifact.split(path.sep).pop();
      });

      it('should throw an error if config paramter is not a string', () => {
        awsCompileFunctions.serverless.service.functions = {
          func: {
            handler: 'func.function.handler',
            name: 'new-service-dev-func',
            tracing: 123,
          },
        };

        return expect(awsCompileFunctions.compileFunctions()).to.be.rejectedWith('as a string');
      });

      it('should use a the provider wide tracing config if provided', () => {
        Object.assign(awsCompileFunctions.serverless.service.provider, {
          tracing: {
            lambda: true,
          },
        });

        awsCompileFunctions.serverless.service.functions = {
          func: {
            handler: 'func.function.handler',
            name: 'new-service-dev-func',
          },
        };

        const compiledFunction = {
          Type: 'AWS::Lambda::Function',
          DependsOn: ['FuncLogGroup', 'IamRoleLambdaExecution'],
          Properties: {
            Code: {
              S3Key: `${s3Folder}/${s3FileName}`,
              S3Bucket: { Ref: 'ServerlessDeploymentBucket' },
            },
            FunctionName: 'new-service-dev-func',
            Handler: 'func.function.handler',
            MemorySize: 1024,
            Role: { 'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'] },
            Runtime: 'nodejs10.x',
            Timeout: 6,
            TracingConfig: {
              Mode: 'Active',
            },
          },
        };

        return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
          const compiledCfTemplate =
            awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate;
          const functionResource = compiledCfTemplate.Resources.FuncLambdaFunction;
          expect(functionResource).to.deep.equal(compiledFunction);
        });
      });

      it('should prefer a function tracing config over a provider config', () => {
        Object.assign(awsCompileFunctions.serverless.service.provider, {
          tracing: {
            lambda: 'PassThrough',
          },
        });

        awsCompileFunctions.serverless.service.functions = {
          func1: {
            handler: 'func1.function.handler',
            name: 'new-service-dev-func1',
            tracing: 'Active',
          },
          func2: {
            handler: 'func2.function.handler',
            name: 'new-service-dev-func2',
          },
        };

        const compiledFunction1 = {
          Type: 'AWS::Lambda::Function',
          DependsOn: ['Func1LogGroup', 'IamRoleLambdaExecution'],
          Properties: {
            Code: {
              S3Key: `${s3Folder}/${s3FileName}`,
              S3Bucket: { Ref: 'ServerlessDeploymentBucket' },
            },
            FunctionName: 'new-service-dev-func1',
            Handler: 'func1.function.handler',
            MemorySize: 1024,
            Role: { 'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'] },
            Runtime: 'nodejs10.x',
            Timeout: 6,
            TracingConfig: {
              Mode: 'Active',
            },
          },
        };

        const compiledFunction2 = {
          Type: 'AWS::Lambda::Function',
          DependsOn: ['Func2LogGroup', 'IamRoleLambdaExecution'],
          Properties: {
            Code: {
              S3Key: `${s3Folder}/${s3FileName}`,
              S3Bucket: { Ref: 'ServerlessDeploymentBucket' },
            },
            FunctionName: 'new-service-dev-func2',
            Handler: 'func2.function.handler',
            MemorySize: 1024,
            Role: { 'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'] },
            Runtime: 'nodejs10.x',
            Timeout: 6,
            TracingConfig: {
              Mode: 'PassThrough',
            },
          },
        };

        return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
          const compiledCfTemplate =
            awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate;

          const function1Resource = compiledCfTemplate.Resources.Func1LambdaFunction;
          const function2Resource = compiledCfTemplate.Resources.Func2LambdaFunction;
          expect(function1Resource).to.deep.equal(compiledFunction1);
          expect(function2Resource).to.deep.equal(compiledFunction2);
        });
      });

      describe('when IamRoleLambdaExecution is used', () => {
        beforeEach(() => {
          // pretend that the IamRoleLambdaExecution is used
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources.IamRoleLambdaExecution = {
            Properties: {
              Policies: [
                {
                  PolicyDocument: {
                    Statement: [],
                  },
                },
              ],
            },
          };
        });


~~~

#### 12. bash

~~~
cd /testbed; sed -n 1445,1535p docs/providers/aws/events/apigateway.md; ls lib/utils/*.test.js; head -20 lib/utils/getCommandSuggestion.js
~~~

**Result 12**

~~~
exit code 0, 0.2s
  apiGateway:
    binaryMediaTypes:
      - '*/*'
```

In your Lambda function you need to ensure that the correct `content-type` header is set. Furthermore you might want to return the response body in base64 format.

## AWS X-Ray Tracing

API Gateway supports a form of out of the box distributed tracing via [AWS X-Ray](https://aws.amazon.com/xray/) though enabling [active tracing](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-xray.html). To enable this feature for your serverless application's API Gateway add the following to your `serverless.yml`

```yml
# serverless.yml

provider:
  name: aws
  tracing:
    apiGateway: true
```

## Tags / Stack Tags

API Gateway stages will be tagged with the `tags` and `stackTags` values defined at the `provider` level:

```yml
# serverless.yml

provider:
  name: aws
  stackTags:
    stackTagKey: stackTagValue
  tags:
    tagKey: tagValue
```

## Logs

Use the following configuration to enable API Gateway logs:

```yml
# serverless.yml
provider:
  name: aws
  logs:
    restApi: true
```

The log streams will be generated in a dedicated log group which follows the naming schema `/aws/api-gateway/{service}-{stage}`.

By default, API Gateway access logs will use the following format:

```
'requestId: $context.requestId, ip: $context.identity.sourceIp, caller: $context.identity.caller, user: $context.identity.user, requestTime: $context.requestTime, httpMethod: $context.httpMethod, resourcePath: $context.resourcePath, status: $context.status, protocol: $context.protocol, responseLength: $context.responseLength'
```

You can specify your own [format for API Gateway Access Logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html#apigateway-cloudwatch-log-formats) by including your preferred string in the `format` property:

```yml
# serverless.yml
provider:
  name: aws
  logs:
    restApi:
      format: '{ "requestId":"$context.requestId",   "ip": "$context.identity.sourceIp" }'
```

The default API Gateway log level will be INFO. You can change this to error with the following:

```yml
# serverless.yml
provider:
  name: aws
  logs:
    restApi:
      level: ERROR
```

Valid values are INFO, ERROR.
lib/utils/createFromTemplate.test.js
lib/utils/downloadTemplateFromRepo.test.js
lib/utils/getCommandSuggestion.test.js
lib/utils/getServerlessConfigFile.test.js
lib/utils/renameService.test.js
lib/utils/tracking.test.js
lib/utils/yamlAstParser.test.js
'use strict';
const _ = require('lodash');
const levenshtein = require('fast-levenshtein');

const getCollectCommandWords = (commandObject, commandWordsArray) => {
  let wordsArray =
    _.isArray(commandWordsArray) && !_.isEmpty(commandWordsArray) ? commandWordsArray : [];
  _.forEach(commandObject, (commandChildObject, commandChildName) => {
    wordsArray.push(commandChildName);
    if (commandChildObject.commands) {
      wordsArray = getCollectCommandWords(commandChildObject.commands, wordsArray);
    }
  });
  return _.uniq(wordsArray);
};

const getCommandSuggestion = (inputCommand, allCommandsObject) => {
  let suggestion;
  const commandWordsArray = getCollectCommandWords(allCommandsObject);
  let minValue = 0;

~~~

**Assistant**

~~~
Tests first. The issue's config comes first, then the sibling flags that take the same kind of value.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js",
 "old": "  it('should enable tracing if fullExecutionData is set to true', () => {\n    return checkDataTrace(true);\n  });\n",
 "new": "  it('should enable tracing if fullExecutionData is set to true', () => {\n    return checkDataTrace(true);\n  });\n\n  describe('when flags are resolved to strings (e.g. from SSM parameters)', () => {\n    const getPatchOperations = () =>\n      providerRequestStub.args.find(args => args[1] === 'updateStage')[2].patchOperations;\n    const isLogGroupRemoved = () =>\n      providerRequestStub.args.some(args => args[1] === 'deleteLogGroup');\n    const resolveSsmVariables = value => {\n      providerRequestStub\n        .withArgs('SSM', 'getParameter')\n        .resolves({ Parameter: { Type: 'String', Value: value } });\n      serverless.service.provider.env = 'dev';\n      serverless.service.provider.variableSyntax =\n        '\\\\${([^{}:]+?(?:\\\\(|:)(?:[^:{}][^{}]*?)?)}';\n      serverless.service.provider.logs = {\n        restApi: {\n          accessLogging: '${ssm:/${self:provider.env}/API_GW_LOGS}',\n          executionLogging: '${ssm:/${self:provider.env}/API_GW_LOGS}',\n          fullExecutionData: '${ssm:/${self:provider.env}/API_GW_LOGS}',\n        },\n      };\n      return serverless.variables.populateService(options).then(() => {\n        context.state.service.provider.logs = _.cloneDeep(serverless.service.provider.logs);\n      });\n    };\n\n    it('should disable logs if the SSM parameter is \"false\"', () =>\n      resolveSsmVariables('false')\n        .then(() => updateStage.call(context))\n        .then(() => {\n          expect(getPatchOperations()).to.deep.equal([\n            { op: 'replace', path: '/tracingEnabled', value: 'false' },\n            { op: 'remove', path: '/accessLogSettings' },\n            { op: 'replace', path: '/*/*/logging/dataTrace', value: 'false' },\n            { op: 'replace', path: '/*/*/logging/loglevel', value: 'OFF' },\n          ]);\n          expect(isLogGroupRemoved()).to.equal(true);\n        }));\n\n    it('should enable logs if the SSM parameter is \"true\"', () =>\n      resolveSsmVariables('true')\n        .then(() => updateStage.call(context))\n        .then(() => {\n          expect(_.map(getPatchOperations(), 'path')).to.include('/accessLogSettings/format');\n          expect(getPatchOperations()).to.deep.include.members([\n            { op: 'replace', path: '/*/*/logging/dataTrace', value: 'true' },\n            { op: 'replace', path: '/*/*/logging/loglevel', value: 'INFO' },\n          ]);\n          expect(isLogGroupRemoved()).to.equal(false);\n        }));\n\n    it('should disable all logs if restApi is \"false\"', () => {\n      context.state.service.provider.logs = { restApi: 'false' };\n      return updateStage.call(context).then(() => {\n        expect(getPatchOperations()).to.deep.equal([\n          { op: 'replace', path: '/tracingEnabled', value: 'false' },\n          { op: 'replace', path: '/*/*/logging/dataTrace', value: 'false' },\n          { op: 'replace', path: '/*/*/logging/loglevel', value: 'OFF' },\n        ]);\n        expect(isLogGroupRemoved()).to.equal(true);\n      });\n    });\n\n    it('should enable all logs if restApi is \"true\"', () => {\n      context.state.service.provider.logs = { restApi: 'true' };\n      return updateStage.call(context).then(() => {\n        expect(_.map(getPatchOperations(), 'path')).to.include('/accessLogSettings/format');\n        expect(isLogGroupRemoved()).to.equal(false);\n      });\n    });\n\n    ['true', 'false'].forEach(value => {\n      it(`should respect tracing.apiGateway set to \"${value}\"`, () => {\n        context.state.service.provider.tracing = { apiGateway: value };\n        return updateStage.call(context).then(() => {\n          expect(getPatchOperations()[0]).to.deep.equal({\n            op: 'replace',\n            path: '/tracingEnabled',\n            value,\n          });\n        });\n      });\n    });\n\n    it('should not fail on an unresolvable restApiId if all customizations are \"false\"', () => {\n      context.state.service.provider.apiGateway = {\n        restApiId: { 'Fn::ImportValue': 'RestApiId-dev' },\n      };\n      context.state.service.provider.tracing = { apiGateway: 'false' };\n      context.state.service.provider.logs = { restApi: 'false' };\n      return updateStage.call(context).then(() => {\n        expect(providerRequestStub.callCount).to.equal(0);\n      });\n    });\n  });\n"
}
~~~

**Result 13**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js",
 "old": "    it('should set log retention if provider.logRetentionInDays is set', () => {",
 "new": "    it('should not create a Log Group resource if restApi is the string \"false\"', () => {\n      serverless.service.provider.logs = { restApi: 'false' };\n\n      return awsCompileApigEvents.compileStage().then(() => {\n        expect(\n          serverless.service.provider.compiledCloudFormationTemplate.Resources\n        ).to.not.have.property(logGroupLogicalId);\n      });\n    });\n\n    it('should create a Log Group resource if restApi is the string \"true\"', () => {\n      serverless.service.provider.logs = { restApi: 'true' };\n\n      return awsCompileApigEvents.compileStage().then(() => {\n        expect(\n          serverless.service.provider.compiledCloudFormationTemplate.Resources\n        ).to.have.property(logGroupLogicalId);\n      });\n    });\n\n    it('should set log retention if provider.logRetentionInDays is set', () => {"
}
~~~

**Result 14**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js",
 "old": "    it('should set a RetentionInDays in a Log Group if provider has logRetentionInDays', () => {",
 "new": "    it('should not configure logs if websocket is the string \"false\"', () => {\n      const { provider } = awsCompileWebsocketsEvents.serverless.service;\n      provider.logs = { websocket: 'false' };\n\n      return awsCompileWebsocketsEvents.compileStage().then(() => {\n        const resources = provider.compiledCloudFormationTemplate.Resources;\n        expect(Object.keys(resources)).to.deep.equal([stageLogicalId]);\n        expect(resources[stageLogicalId].Properties).to.not.have.property('AccessLogSettings');\n      });\n    });\n\n    it('should configure logs if websocket is the string \"true\"', () => {\n      const { provider } = awsCompileWebsocketsEvents.serverless.service;\n      provider.logs = { websocket: 'true' };\n\n      return awsCompileWebsocketsEvents.compileStage().then(() => {\n        const resources = provider.compiledCloudFormationTemplate.Resources;\n        expect(resources).to.have.property(logGroupLogicalId);\n      });\n    });\n\n    it('should set a RetentionInDays in a Log Group if provider has logRetentionInDays', () => {"
}
~~~

**Result 15**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/customResources/index.test.js",
 "old": "  it('should throw when an unknown custom resource is used', () => {",
 "new": "  ['true', 'false'].forEach(value => {\n    it(`should respect logs.frameworkLambda set to the string \"${value}\"`, () => {\n      serverless.service.provider.logs = { frameworkLambda: value };\n      return addCustomResourceToService(provider, 's3', iamRoleStatements).then(() => {\n        const { Resources } = serverless.service.provider.compiledCloudFormationTemplate;\n        expect('CustomDashresourceDashexistingDashs3LogGroup' in Resources).to.equal(\n          value === 'true'\n        );\n      });\n    });\n  });\n\n  it('should throw when an unknown custom resource is used', () => {"
}
~~~

**Result 16**

~~~
Edited /testbed/lib/plugins/aws/customResources/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/functions/index.test.js",
 "old": "      it('should prefer a function tracing config over a provider config', () => {",
 "new": "      [\n        { provider: 'true', expected: { Mode: 'Active' } },\n        { provider: 'false', expected: undefined },\n        { func: 'true', expected: { Mode: 'Active' } },\n        { func: 'false', expected: undefined },\n        { provider: 'false', func: 'PassThrough', expected: { Mode: 'PassThrough' } },\n      ].forEach(({ provider, func, expected }) => {\n        it(`should treat boolean strings as booleans (provider: ${provider}, function: ${func})`, () => {\n          awsCompileFunctions.serverless.service.provider.tracing = { lambda: provider };\n          awsCompileFunctions.serverless.service.functions = {\n            func: {\n              handler: 'func.function.handler',\n              name: 'new-service-dev-func',\n              tracing: func,\n            },\n          };\n\n          return awsCompileFunctions.compileFunctions().then(() => {\n            const { Resources } =\n              awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate;\n            expect(Resources.FuncLambdaFunction.Properties.TracingConfig).to.deep.equal(expected);\n          });\n        });\n      });\n\n      it('should prefer a function tracing config over a provider config', () => {"
}
~~~

**Result 17**

~~~
Edited /testbed/lib/plugins/aws/package/compile/functions/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npx mocha lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js lib/plugins/aws/customResources/index.test.js lib/plugins/aws/package/compile/functions/index.test.js 2>&1 | grep -A150 \"passing\" | cut -c1-160",
 "timeout_s": 300
}
~~~

**Result 18**

~~~
exit code 0, 3.1s
  124 passing (973ms)
  5 pending
  11 failing

  1) #updateStage()
       when flags are resolved to strings (e.g. from SSM parameters)
         should disable logs if the SSM parameter is "false":

      AssertionError: expected [ { op: 'replace', …(2) }, …(4) ] to deeply equal [ { op: 'replace', …(2) }, …(3) ]
      + expected - actual

           "path": "/tracingEnabled"
           "value": "false"
         }
         {
      -    "op": "replace"
      -    "path": "/accessLogSettings/destinationArn"
      -    "value": "arn:aws:logs:us-east-1:123456:log-group:/aws/api-gateway/my-service-dev"
      +    "op": "remove"
      +    "path": "/accessLogSettings"
         }
         {
           "op": "replace"
      -    "path": "/accessLogSettings/format"
      -    "value": "requestId: $context.requestId, ip: $context.identity.sourceIp, caller: $context.identity.caller, user: $context.identity.user, requestTime:
      -  }
      -  {
      -    "op": "replace"
           "path": "/*/*/logging/dataTrace"
      -    "value": "true"
      +    "value": "false"
         }
         {
           "op": "replace"
           "path": "/*/*/logging/loglevel"
      -    "value": "INFO"
      +    "value": "OFF"
         }
       ]

      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js:660:48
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

  2) #updateStage()
       when flags are resolved to strings (e.g. from SSM parameters)
         should disable all logs if restApi is "false":

      AssertionError: expected [ { op: 'replace', …(2) }, …(4) ] to deeply equal [ { op: 'replace', …(2) }, …(2) ]
      + expected - actual

           "value": "false"
         }
         {
           "op": "replace"
      -    "path": "/accessLogSettings/destinationArn"
      -    "value": "arn:aws:logs:us-east-1:123456:log-group:/aws/api-gateway/my-service-dev"
      -  }
      -  {
      -    "op": "replace"
      -    "path": "/accessLogSettings/format"
      -    "value": "requestId: $context.requestId, ip: $context.identity.sourceIp, caller: $context.identity.caller, user: $context.identity.user, requestTime:
      -  }
      -  {
      -    "op": "replace"
           "path": "/*/*/logging/dataTrace"
      -    "value": "true"
      +    "value": "false"
         }
         {
           "op": "replace"
           "path": "/*/*/logging/loglevel"
      -    "value": "INFO"
      +    "value": "OFF"
         }
       ]

      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js:684:46

  3) #updateStage()
       when flags are resolved to strings (e.g. from SSM parameters)
         should respect tracing.apiGateway set to "false":

      AssertionError: expected { op: 'replace', …(2) } to deeply equal { op: 'replace', …(2) }
      + expected - actual

       {
         "op": "replace"
         "path": "/tracingEnabled"
      -  "value": "true"
      +  "value": "false"
       }

      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js:705:51

  4) #updateStage()
       when flags are resolved to strings (e.g. from SSM parameters)
         should not fail on an unresolvable restApiId if all customizations are "false":
     ServerlessError: Rest API id could not be resolved.
This might be caused by a custom API Gateway configuration.

In given setup stage specific options such as `tracing`, `logs` and `tags` are not supported.

Please update your configuration (or open up an issue if you feel that there's a way to support your setup).
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:66:17

  5) #compileStage()
       logs
         should not create a Log Group resource if restApi is the string "false":
     AssertionError: expected { …(5) } to not have property 'ApiGatewayLogGroup'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js:271:23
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

  6) #compileStage()
       logs
         should not configure logs if websocket is the string "false":

      AssertionError: expected [ 'WebsocketsDeploymentStage', …(4) ] to deeply equal [ 'WebsocketsDeploymentStage' ]
      + expected - actual

       [
         "WebsocketsDeploymentStage"
      -  "WebsocketsLogGroup"
      -  "CustomApiGatewayAccountCloudWatchRole"
      -  "CustomDashresourceDashapigwDashcwDashroleLambdaFunction"
      -  "IamRoleCustomResourcesLambdaExecution"
       ]

      at /testbed/lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:143:48
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)

~~~

**Assistant**

~~~
The new cases fail for the issue's reason: the string `"false"` is truthy. Next I'll add one shared conversion and use it wherever these flags are read.
~~~

#### 19. create

~~~
{
 "path": "/testbed/lib/plugins/aws/utils/normalizeBoolean.js",
 "content": "'use strict';\n\n/**\n * Variable sources as SSM parameters, environment variables or CloudFormation outputs can only\n * provide strings. Turn \"true\" and \"false\" into the booleans they stand for, so that \"false\" is not\n * mistaken for a truthy value. Any other value is returned untouched.\n */\nmodule.exports = value => {\n  if (typeof value !== 'string') return value;\n  switch (value.trim().toLowerCase()) {\n    case 'true':\n      return true;\n    case 'false':\n      return false;\n    default:\n      return value;\n  }\n};\n"
}
~~~

**Result 19**

~~~
Created /testbed/lib/plugins/aws/utils/normalizeBoolean.js.
~~~

#### 20. create

~~~
{
 "path": "/testbed/lib/plugins/aws/utils/normalizeBoolean.test.js",
 "content": "'use strict';\n\nconst { expect } = require('chai');\nconst normalizeBoolean = require('./normalizeBoolean');\n\ndescribe('#normalizeBoolean()', () => {\n  it('should convert boolean strings', () => {\n    expect(normalizeBoolean('true')).to.equal(true);\n    expect(normalizeBoolean('false')).to.equal(false);\n    expect(normalizeBoolean('True')).to.equal(true);\n    expect(normalizeBoolean('FALSE\\n')).to.equal(false);\n  });\n\n  it('should return any other value untouched', () => {\n    const object = { accessLogging: 'false' };\n    [true, false, undefined, null, '', 'Active', 'falsey', 0, 1, object].forEach(value =>\n      expect(normalizeBoolean(value)).to.equal(value)\n    );\n  });\n});\n"
}
~~~

**Result 20**

~~~
Created /testbed/lib/plugins/aws/utils/normalizeBoolean.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
cd /testbed; sed -n 1,20p lib/plugins/aws/package/compile/functions/index.js; ls lib/plugins/aws/package/compile/events/apiGateway/lib/hack
~~~

**Result 21**

~~~
exit code 0, 0.2s
'use strict';

const AWS = require('aws-sdk');
const BbPromise = require('bluebird');
const crypto = require('crypto');
const fs = require('fs');
const _ = require('lodash');
const path = require('path');

class AwsCompileFunctions {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    const servicePath = this.serverless.config.servicePath || '';
    this.packagePath =
      this.serverless.service.package.path || path.join(servicePath || '.', '.serverless');

    this.provider = this.serverless.getProvider('aws');

    if (
README.md
disassociateUsagePlan.js
disassociateUsagePlan.test.js
updateStage.js
updateStage.test.js

~~~

#### 22. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "const ServerlessError = require('../../../../../../../../classes/Error').ServerlessError;\n",
 "new": "const ServerlessError = require('../../../../../../../../classes/Error').ServerlessError;\nconst normalizeBoolean = require('../../../../../../utils/normalizeBoolean');\n"
}
~~~

**Result 22**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "          const isTracingEnabled = provider.tracing && provider.tracing.apiGateway;\n          const areLogsEnabled = provider.logs && provider.logs.restApi;",
 "new": "          const isTracingEnabled =\n            provider.tracing && normalizeBoolean(provider.tracing.apiGateway);\n          const areLogsEnabled = provider.logs && normalizeBoolean(provider.logs.restApi);"
}
~~~

**Result 23**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "  const tracingEnabled = tracing && tracing.apiGateway;",
 "new": "  const tracingEnabled = tracing && normalizeBoolean(tracing.apiGateway);"
}
~~~

**Result 24**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "function handleLogs() {\n  const provider = this.state.service.provider;\n  const logs = provider.logs && provider.logs.restApi;",
 "new": "// log settings are enabled unless they're explicitly turned off\nfunction isLogSettingEnabled(value) {\n  return value == null ? true : Boolean(normalizeBoolean(value));\n}\n\nfunction handleLogs() {\n  const provider = this.state.service.provider;\n  const logs = provider.logs && normalizeBoolean(provider.logs.restApi);"
}
~~~

**Result 25**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "    const executionLogging = logs.executionLogging == null ? true : logs.executionLogging;\n\n    let level = defaultApiGatewayLogLevel;\n    if (!executionLogging) {",
 "new": "    let level = defaultApiGatewayLogLevel;\n    if (!isLogSettingEnabled(logs.executionLogging)) {"
}
~~~

**Result 26**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "    const accessLogging = logs.accessLogging == null ? true : logs.accessLogging;\n\n    if (accessLogging) {",
 "new": "    if (isLogSettingEnabled(logs.accessLogging)) {"
}
~~~

**Result 27**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "    const fullExecutionData = logs.fullExecutionData == null ? true : logs.fullExecutionData;\n    operations.push({\n      op: 'replace',\n      path: '/*/*/logging/dataTrace',\n      value: String(Boolean(fullExecutionData)),\n    });",
 "new": "    operations.push({\n      op: 'replace',\n      path: '/*/*/logging/dataTrace',\n      value: String(isLogSettingEnabled(logs.fullExecutionData)),\n    });"
}
~~~

**Result 28**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js",
 "old": "  let accessLogging = provider.logs && provider.logs.restApi;\n\n  if (accessLogging) {\n    accessLogging = accessLogging.accessLogging == null ? true : accessLogging.accessLogging;\n  }\n",
 "new": "  const logs = provider.logs && normalizeBoolean(provider.logs.restApi);\n  const accessLogging = logs && isLogSettingEnabled(logs.accessLogging);\n"
}
~~~

**Result 29**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js",
 "old": "const ensureApiGatewayCloudWatchRole = require('../../../lib/ensureApiGatewayCloudWatchRole');\n",
 "new": "const ensureApiGatewayCloudWatchRole = require('../../../lib/ensureApiGatewayCloudWatchRole');\nconst normalizeBoolean = require('../../../../../../utils/normalizeBoolean');\n"
}
~~~

**Result 30**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js",
 "old": "    const logs = provider.logs && provider.logs.restApi;",
 "new": "    const logs = provider.logs && normalizeBoolean(provider.logs.restApi);"
}
~~~

**Result 31**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js",
 "old": "!_.isEmpty(tracing) && tracing.apiGateway;",
 "new": "!_.isEmpty(tracing) && normalizeBoolean(tracing.apiGateway);"
}
~~~

**Result 32**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/websockets/lib/stage.js",
 "old": "const ensureApiGatewayCloudWatchRole = require('../../lib/ensureApiGatewayCloudWatchRole');\n",
 "new": "const ensureApiGatewayCloudWatchRole = require('../../lib/ensureApiGatewayCloudWatchRole');\nconst normalizeBoolean = require('../../../../../utils/normalizeBoolean');\n"
}
~~~

**Result 33**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/websockets/lib/stage.js (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/websockets/lib/stage.js",
 "old": "provider.logs && provider.logs.websocket;",
 "new": "provider.logs && normalizeBoolean(provider.logs.websocket);"
}
~~~

**Result 34**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/websockets/lib/stage.js (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/customResources/index.js",
 "old": "const createZipFile = require('../../../utils/fs/createZipFile');\n",
 "new": "const createZipFile = require('../../../utils/fs/createZipFile');\nconst normalizeBoolean = require('../utils/normalizeBoolean');\n"
}
~~~

**Result 35**

~~~
Edited /testbed/lib/plugins/aws/customResources/index.js (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/customResources/index.js",
 "old": "  const shouldWriteLogs = providerConfig.logs && providerConfig.logs.frameworkLambda;",
 "new": "  const shouldWriteLogs =\n    providerConfig.logs && normalizeBoolean(providerConfig.logs.frameworkLambda);"
}
~~~

**Result 36**

~~~
Edited /testbed/lib/plugins/aws/customResources/index.js (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/functions/index.js",
 "old": "      functionObject.tracing ||\n      (this.serverless.service.provider.tracing && this.serverless.service.provider.tracing.lambda);",
 "new": "      normalizeBoolean(functionObject.tracing) ||\n      (this.serverless.service.provider.tracing &&\n        normalizeBoolean(this.serverless.service.provider.tracing.lambda));"
}
~~~

**Result 37**

~~~
Edited /testbed/lib/plugins/aws/package/compile/functions/index.js (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/docs/providers/aws/events/apigateway.md",
 "old": "The log streams will be generated in a dedicated log group which follows the naming schema `/aws/api-gateway/{service}-{stage}`.\n",
 "new": "The log streams will be generated in a dedicated log group which follows the naming schema `/aws/api-gateway/{service}-{stage}`.\n\nLog settings which are resolved from variables that can only hold strings (e.g. `${ssm:/path/to/param}` or `${env:SOME_VAR}`) may be set to `\"true\"` or `\"false\"`. Such values are treated like the respective boolean.\n"
}
~~~

**Result 38**

~~~
Edited /testbed/docs/providers/aws/events/apigateway.md (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/functions/index.js",
 "old": "const path = require('path');\n\nclass",
 "new": "const path = require('path');\nconst normalizeBoolean = require('../../../utils/normalizeBoolean');\n\nclass"
}
~~~

**Result 39**

~~~
Edited /testbed/lib/plugins/aws/package/compile/functions/index.js (1 replacement(s)).
~~~

#### 40. bash

~~~
{
 "command": "cd /testbed; F=$(git status --short | awk '{print $2}' | grep '\\.\\(js\\|md\\)$'); npx eslint $(echo \"$F\" | grep js$); npx prettier -l $F; npm test 2>&1 | grep -A80 \"passing\" | cut -c1-160; git status --short; git diff -- lib ':!*.test.js'",
 "timeout_s": 900
}
~~~

**Result 40**

~~~
exit code 0, 30.7s
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js
lib/plugins/aws/package/compile/functions/index.test.js
  2187 passing (24s)
  11 pending

 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: calling a class method: should execute (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed


 M Dockerfile
 M docs/providers/aws/events/apigateway.md
 M lib/plugins/aws/customResources/index.js
 M lib/plugins/aws/customResources/index.test.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js
 M lib/plugins/aws/package/compile/events/websockets/lib/stage.js
 M lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js
 M lib/plugins/aws/package/compile/functions/index.js
 M lib/plugins/aws/package/compile/functions/index.test.js
?? lib/plugins/aws/utils/normalizeBoolean.js
?? lib/plugins/aws/utils/normalizeBoolean.test.js
diff --git a/lib/plugins/aws/customResources/index.js b/lib/plugins/aws/customResources/index.js
index b3b9b4f99..0c156bb48 100644
--- a/lib/plugins/aws/customResources/index.js
+++ b/lib/plugins/aws/customResources/index.js
@@ -7,6 +7,7 @@ const fse = BbPromise.promisifyAll(require('fs-extra'));
 const childProcess = BbPromise.promisifyAll(require('child_process'));
 const getTmpDirPath = require('../../../utils/fs/getTmpDirPath');
 const createZipFile = require('../../../utils/fs/createZipFile');
+const normalizeBoolean = require('../utils/normalizeBoolean');

 function copyCustomResources(srcDirPath, destDirPath) {
   return fse.ensureDirAsync(destDirPath).then(() => fse.copyAsync(srcDirPath, destDirPath));
@@ -25,7 +26,8 @@ function addCustomResourceToService(awsProvider, resourceName, iamRoleStatements
   const { serverless } = awsProvider;
   const { cliOptions } = serverless.pluginManager;
   const providerConfig = serverless.service.provider;
-  const shouldWriteLogs = providerConfig.logs && providerConfig.logs.frameworkLambda;
+  const shouldWriteLogs =
+    providerConfig.logs && normalizeBoolean(providerConfig.logs.frameworkLambda);
   const { Resources } = providerConfig.compiledCloudFormationTemplate;
   const customResourcesRoleLogicalId = awsProvider.naming.getCustomResourcesRoleLogicalId();
   const srcDirPath = path.join(__dirname, 'resources');
diff --git a/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js b/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js
index a4c5da743..1e40359cf 100644
--- a/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js
+++ b/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js
@@ -3,6 +3,7 @@
 const _ = require('lodash');
 const BbPromise = require('bluebird');
 const ServerlessError = require('../../../../../../../../classes/Error').ServerlessError;
+const normalizeBoolean = require('../../../../../../utils/normalizeBoolean');

 const isRestApiId = RegExp.prototype.test.bind(/^[a-z0-9]{3,}$/);
 const defaultApiGatewayLogFormat = [
@@ -46,8 +47,9 @@ module.exports = {
           // Could not resolve REST API id automatically

           const provider = this.state.service.provider;
-          const isTracingEnabled = provider.tracing && provider.tracing.apiGateway;
-          const areLogsEnabled = provider.logs && provider.logs.restApi;
+          const isTracingEnabled =
+            provider.tracing && normalizeBoolean(provider.tracing.apiGateway);
+          const areLogsEnabled = provider.logs && normalizeBoolean(provider.logs.restApi);

           if (!isTracingEnabled && !areLogsEnabled) {
             // Do crash if there are no API Gateway customizations to apply
@@ -180,7 +182,7 @@ function ensureStage() {

 function handleTracing() {
   const tracing = this.state.service.provider.tracing;
-  const tracingEnabled = tracing && tracing.apiGateway;
+  const tracingEnabled = tracing && normalizeBoolean(tracing.apiGateway);

   let operation = { op: 'replace', path: '/tracingEnabled', value: 'false' };
   if (tracingEnabled) {
@@ -189,9 +191,14 @@ function handleTracing() {
   this.apiGatewayStagePatchOperations.push(operation);
 }

+// log settings are enabled unless they're explicitly turned off
+function isLogSettingEnabled(value) {
+  return value == null ? true : Boolean(normalizeBoolean(value));
+}
+
 function handleLogs() {
   const provider = this.state.service.provider;
-  const logs = provider.logs && provider.logs.restApi;
+  const logs = provider.logs && normalizeBoolean(provider.logs.restApi);
   const ops = this.apiGatewayStagePatchOperations;

   let operations = [
@@ -212,10 +219,8 @@ function handleLogs() {
       logFormat = logs.format;
     }

-    const executionLogging = logs.executionLogging == null ? true : logs.executionLogging;
-
     let level = defaultApiGatewayLogLevel;
-    if (!executionLogging) {
+    if (!isLogSettingEnabled(logs.executionLogging)) {
       level = 'OFF';
     } else if (logs.level) {
       level = logs.level;
@@ -228,9 +233,7 @@ function handleLogs() {
       }
     }

-    const accessLogging = logs.accessLogging == null ? true : logs.accessLogging;
-
-    if (accessLogging) {
+    if (isLogSettingEnabled(logs.accessLogging)) {
       let resourceArn;
       if (region.includes('gov')) {
         resourceArn = `arn:aws-us-gov:logs:${region}:${this.accountId}:log-group:${logGroupName}`;
@@ -257,11 +260,10 @@ function handleLogs() {
       });
     }

-    const fullExecutionData = logs.fullExecutionData == null ? true : logs.fullExecutionData;
     operations.push({
       op: 'replace',
       path: '/*/*/logging/dataTrace',
-      value: String(Boolean(fullExecutionData)),
+      value: String(isLogSettingEnabled(logs.fullExecutionData)),
     });

     operations.push({ op: 'replace', path: '/*/*/logging/loglevel', value: level });
@@ -339,11 +341,8 @@ function removeAccessLoggingLogGroup() {
   const stage = this.options.stage;
   const logGroupName = `/aws/api-gateway/${service}-${stage}`;

-  let accessLogging = provider.logs && provider.logs.restApi;
-
-  if (accessLogging) {
-    accessLogging = accessLogging.accessLogging == null ? true : accessLogging.accessLogging;
-  }
+  const logs = provider.logs && normalizeBoolean(provider.logs.restApi);
+  const accessLogging = logs && isLogSettingEnabled(logs.accessLogging);

   // if there are no logs setup (or the user has disabled them) we need to
   // ensure that the log group is removed. Otherwise we'll run into duplicate
diff --git a/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js b/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js
index 34cdde9b6..97978685f 100644
--- a/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js
+++ b/lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.js
@@ -7,6 +7,7 @@
 const _ = require('lodash');
 const BbPromise = require('bluebird');
 const ensureApiGatewayCloudWatchRole = require('../../../lib/ensureApiGatewayCloudWatchRole');
+const normalizeBoolean = require('../../../../../../utils/normalizeBoolean');

 module.exports = {
   compileStage() {
@@ -16,11 +17,11 @@ module.exports = {
     const cfTemplate = this.serverless.service.provider.compiledCloudFormationTemplate;

     // logs
-    const logs = provider.logs && provider.logs.restApi;
+    const logs = provider.logs && normalizeBoolean(provider.logs.restApi);

     // TracingEnabled
     const tracing = provider.tracing;
-    const TracingEnabled = !_.isEmpty(tracing) && tracing.apiGateway;
+    const TracingEnabled = !_.isEmpty(tracing) && normalizeBoolean(tracing.apiGateway);

     // Tags
     const tagsMerged = Object.assign({}, provider.stackTags, provider.tags);
diff --git a/lib/plugins/aws/package/compile/events/websockets/lib/stage.js b/lib/plugins/aws/package/compile/events/websockets/lib/stage.js
index c959d6b30..227658e67 100644
--- a/lib/plugins/aws/package/compile/events/websockets/lib/stage.js
+++ b/lib/plugins/aws/package/compile/events/websockets/lib/stage.js
@@ -2,6 +2,7 @@

 const BbPromise = require('bluebird');
 const ensureApiGatewayCloudWatchRole = require('../../lib/ensureApiGatewayCloudWatchRole');
+const normalizeBoolean = require('../../../../../utils/normalizeBoolean');

 module.exports = {
   compileStage() {
@@ -15,7 +16,7 @@ module.exports = {
       if (provider.apiGateway && provider.apiGateway.websocketApiId) return null;

       // logs
-      const logsEnabled = provider.logs && provider.logs.websocket;
+      const logsEnabled = provider.logs && normalizeBoolean(provider.logs.websocket);

       const stageLogicalId = this.provider.naming.getWebsocketsStageLogicalId();
       const logGroupLogicalId = this.provider.naming.getWebsocketsLogGroupLogicalId();
diff --git a/lib/plugins/aws/package/compile/functions/index.js b/lib/plugins/aws/package/compile/functions/index.js
index ee38dc221..9239c1ce4 100644
--- a/lib/plugins/aws/package/compile/functions/index.js
+++ b/lib/plugins/aws/package/compile/functions/index.js
@@ -6,6 +6,7 @@ const crypto = require('crypto');
 const fs = require('fs');
 const _ = require('lodash');
 const path = require('path');
+const normalizeBoolean = require('../../../utils/normalizeBoolean');

 class AwsCompileFunctions {
   constructor(serverless, options) {
@@ -298,8 +299,9 @@ class AwsCompileFunctions {
     }

     const tracing =
-      functionObject.tracing ||
-      (this.serverless.service.provider.tracing && this.serverless.service.provider.tracing.lambda);
+      normalizeBoolean(functionObject.tracing) ||
+      (this.serverless.service.provider.tracing &&
+        normalizeBoolean(this.serverless.service.provider.tracing.lambda));

     if (tracing) {
       if (typeof tracing === 'boolean' || typeof tracing === 'string') {

~~~

**Assistant**

~~~
All tests pass. Prettier flags two of my test edits, so I'll check those.
~~~

#### 41. bash

~~~
cd /testbed; for f in lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js lib/plugins/aws/package/compile/functions/index.test.js; do npx prettier $f | diff $f -; done
~~~

**Result 41**

~~~
exit code 1, 3.5s
642,643c642
<       serverless.service.provider.variableSyntax =
<         '\\${([^{}:]+?(?:\\(|:)(?:[^:{}][^{}]*?)?)}';
---
>       serverless.service.provider.variableSyntax = '\\${([^{}:]+?(?:\\(|:)(?:[^:{}][^{}]*?)?)}';
649c649,652
<           Tags: [{ Key: 'foo', Value: 'bar' }, { Key: 'baz', Value: 'qux' }],
---
>           Tags: [
>             { Key: 'foo', Value: 'bar' },
>             { Key: 'baz', Value: 'qux' },
>           ],
691c694,697
<           Tags: [{ Key: 'foo', Value: 'bar' }, { Key: 'baz', Value: 'qux' }],
---
>           Tags: [
>             { Key: 'foo', Value: 'bar' },
>             { Key: 'baz', Value: 'qux' },
>           ],
1403,1404c1409,1411
<             const { Resources } =
<               awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate;
---
>             const {
>               Resources,
>             } = awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate;

~~~

#### 42. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js",
 "old": "variableSyntax =\n        '",
 "new": "variableSyntax = '"
}
~~~

**Result 42**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 43. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/functions/index.test.js",
 "old": "            const { Resources } =\n              awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate;\n            expect(Resources",
 "new": "            const compiledCfTemplate =\n              awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate;\n            expect(compiledCfTemplate.Resources"
}
~~~

**Result 43**

~~~
Edited /testbed/lib/plugins/aws/package/compile/functions/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 44. bash

~~~
cd /testbed; F="lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js lib/plugins/aws/package/compile/functions/index.test.js"; npx eslint $F; npx mocha $F 2>&1 | grep -A10 passing
~~~

**Result 44**

~~~
exit code 0, 4.2s
  115 passing (487ms)


~~~

**Assistant**

~~~
With the config from the issue, API Gateway logs are now off when the SSM value is `false` and on when it is `true`. The full test suite passes, including new tests that resolve the issue's own `${ssm:/${self:provider.env}/API_GW_LOGS}` settings through a stubbed SSM call. I haven't run it against a real AWS account.

**Cause:** SSM parameters always come back as strings, and the code only checked whether each setting was truthy. The string `"false"` therefore counted as enabled.

**Fix:** a small helper, `lib/plugins/aws/utils/normalizeBoolean.js`, turns `"true"` and `"false"` (any letter case) into real booleans and leaves every other value alone. It is used where these settings are read:
- **REST API logs:** `accessLogging`, `executionLogging`, `fullExecutionData`, and `logs.restApi` itself. This also covers creating and removing the log group.
- **Other settings with the same bug:** `logs.websocket`, `logs.frameworkLambda`, `tracing.apiGateway`, `tracing.lambda` and per-function `tracing`. Modes such as `Active` and `PassThrough` still work as before.

The fix also works for strings from `${env:...}`, `${cf:...}` and other sources. I added a short note about this to the API Gateway logs docs.

**Why not convert in the SSM lookup:** the same parameter can be used where a string is needed, such as Lambda environment variables, so converting every SSM value could break existing services.

**Not covered:** other true/false options outside logs and tracing still treat `"false"` as enabled. Values like `"0"` or `"no"` aren't converted either.
~~~

Session completed.
