# serverless__serverless-7102

Local evaluation result: unresolved.

Submitted patch SHA-256: `5d8030e19f72364b7b231cb3a219d1306559dc8c8fd41114493fd384cb450d56`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; grep -n '"version"\|"test\|"lint\|mocha' package.json; grep -rnil "provisionedConcurrency\|provisioned" lib docs | head -30; grep -rnE "FunctionArn|getLambdaLogicalId|Fn::GetAtt.*Arn|resolveLambdaTarget" lib/plugins/aws --include=*.js -l
~~~

**Result 1**

~~~
exit code 0, 0.5s
0618e0d89 chore: Register 'Plugins' commit message scope
906a425a0 chore: Release v1.60.1
10ba8cbc4 fix: Fix support for relative plugins.localPath
891f6ccd0 chore: Register 'Plugins' commit message scope
5c6de5c3a fix: Ensure necessary IAM role for handling existing cognito pools
 M Dockerfile
3:  "version": "1.60.1",
58:    "integration-test-run-all": "mocha-isolated --pass-through-aws-creds --skip-fs-cleanup-check --max-workers=20 tests/integration-all/**/tests.js",
59:    "integration-test-run-basic": "mocha tests/integration-basic/tests.js",
60:    "integration-test-run-package": "mocha-isolated --skip-fs-cleanup-check tests/integration-package/**/*.tests.js",
61:    "lint": "eslint . --cache",
62:    "lint:fix": "npm run lint -- --fix",
63:    "lint:updated": "pipe-git-updated --ext=js -- eslint --cache",
72:    "test": "mocha \"!(node_modules)/**/*.test.js\"",
73:    "test:ci": "npm run prettier-check:updated && npm run lint:updated && npm run test:isolated",
74:    "test:isolated": "mocha-isolated"
94:  "mocha": {
95:    "reporter": "./tests/mocha-reporter",
114:      "tests/**",
143:    "mocha": "^6.2.2",
144:    "mocha-lcov-reporter": "^1.3.0",
lib/plugins/aws/package/compile/functions/index.js
lib/plugins/aws/package/compile/functions/index.test.js
docs/dashboard/safeguards/README.md
docs/providers/aws/guide/functions.md
docs/providers/aws/guide/services.md
docs/providers/aws/guide/serverless.yml.md
docs/providers/aws/guide/resources.md
docs/providers/openwhisk/events/messagehub.md
docs/providers/openwhisk/events/cloudant.md
lib/plugins/aws/deployFunction/index.test.js
lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js
lib/plugins/aws/package/compile/events/eventBridge/index.js
lib/plugins/aws/package/compile/events/eventBridge/index.test.js
lib/plugins/aws/package/compile/events/schedule/index.js
lib/plugins/aws/package/compile/events/alexaSmartHome/index.js
lib/plugins/aws/package/compile/events/alexaSmartHome/index.test.js
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
lib/plugins/aws/package/compile/events/cloudFront/index.js
lib/plugins/aws/package/compile/events/alb/lib/permissions.js
lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js
lib/plugins/aws/package/compile/events/alb/lib/targetGroups.test.js
lib/plugins/aws/package/compile/events/alb/lib/permissions.test.js
lib/plugins/aws/package/compile/events/stream/index.js
lib/plugins/aws/package/compile/events/stream/index.test.js
lib/plugins/aws/package/compile/events/lib/ensureApiGatewayCloudWatchRole.js
lib/plugins/aws/package/compile/events/lib/ensureApiGatewayCloudWatchRole.test.js
lib/plugins/aws/package/compile/events/sqs/index.js
lib/plugins/aws/package/compile/events/sqs/index.test.js
lib/plugins/aws/package/compile/events/alexaSkill/index.js
lib/plugins/aws/package/compile/events/alexaSkill/index.test.js
lib/plugins/aws/package/compile/events/iot/index.js
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js
lib/plugins/aws/package/compile/events/s3/index.js
lib/plugins/aws/package/compile/events/s3/index.test.js
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js
lib/plugins/aws/package/compile/events/apiGateway/lib/stage/index.test.js
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.test.js
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.test.js
lib/plugins/aws/package/compile/events/sns/index.js
lib/plugins/aws/package/compile/events/sns/index.test.js
lib/plugins/aws/package/compile/events/websockets/lib/validate.js
lib/plugins/aws/package/compile/events/websockets/lib/integrations.js
lib/plugins/aws/package/compile/events/websockets/lib/integrations.test.js
lib/plugins/aws/package/compile/events/websockets/lib/permissions.js
lib/plugins/aws/package/compile/events/websockets/lib/validate.test.js
lib/plugins/aws/package/compile/events/websockets/lib/authorizers.test.js
lib/plugins/aws/package/compile/events/websockets/lib/permissions.test.js
lib/plugins/aws/package/compile/functions/index.js
lib/plugins/aws/package/compile/functions/index.test.js
lib/plugins/aws/lib/naming.js
lib/plugins/aws/lib/naming.test.js
lib/plugins/aws/customResources/index.js
lib/plugins/aws/customResources/index.test.js
lib/plugins/aws/customResources/resources/utils.js
lib/plugins/aws/customResources/resources/s3/lib/bucket.js
lib/plugins/aws/customResources/resources/utils.test.js
lib/plugins/aws/info/display.test.js

~~~

#### 2. bash

~~~
cat lib/plugins/aws/package/compile/functions/index.js; cat lib/plugins/aws/lib/naming.js | sed -n 100,220p
~~~

**Result 2**

~~~
exit code 0, 0.1s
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
      this.serverless.service.provider.versionFunctions === undefined ||
      this.serverless.service.provider.versionFunctions === null
    ) {
      this.serverless.service.provider.versionFunctions = true;
    }

    this.hooks = {
      'package:compileFunctions': () =>
        BbPromise.bind(this)
          .then(this.downloadPackageArtifacts)
          .then(this.compileFunctions),
    };
  }

  compileRole(newFunction, role) {
    const compiledFunction = newFunction;
    const unsupportedRoleError = new this.serverless.classes.Error(
      `Unsupported role provided: "${JSON.stringify(role)}"`
    );

    switch (typeof role) {
      case 'object':
        if ('Fn::GetAtt' in role) {
          // role is an "Fn::GetAtt" object
          compiledFunction.Properties.Role = role;
          compiledFunction.DependsOn = (compiledFunction.DependsOn || []).concat(
            role['Fn::GetAtt'][0]
          );
        } else if ('Fn::ImportValue' in role) {
          // role is an "Fn::ImportValue" object
          compiledFunction.Properties.Role = role;
        } else {
          throw unsupportedRoleError;
        }
        break;
      case 'string':
        if (role.startsWith('arn:aws')) {
          // role is a statically defined iam arn
          compiledFunction.Properties.Role = role;
        } else if (role === 'IamRoleLambdaExecution') {
          // role is the default role generated by the framework
          compiledFunction.Properties.Role = { 'Fn::GetAtt': [role, 'Arn'] };
          compiledFunction.DependsOn = (compiledFunction.DependsOn || []).concat(
            'IamRoleLambdaExecution'
          );
        } else {
          // role is a Logical Role Name
          compiledFunction.Properties.Role = { 'Fn::GetAtt': [role, 'Arn'] };
          compiledFunction.DependsOn = (compiledFunction.DependsOn || []).concat(role);
        }
        break;
      default:
        throw unsupportedRoleError;
    }
  }

  downloadPackageArtifact(functionName) {
    const { region } = this.options;
    const S3 = new AWS.S3({ region });

    const functionObject = this.serverless.service.getFunction(functionName);
    const artifactFilePath =
      _.get(functionObject, 'package.artifact') ||
      _.get(this, 'serverless.service.package.artifact');

    const regex = new RegExp('s3\\.amazonaws\\.com/(.+)/(.+)');
    const match = artifactFilePath.match(regex);

    if (match) {
      return new BbPromise((resolve, reject) => {
        const tmpDir = this.serverless.utils.getTmpDirPath();
        const filePath = path.join(tmpDir, match[2]);

        const readStream = S3.getObject({
          Bucket: match[1],
          Key: match[2],
        }).createReadStream();

        const writeStream = fs.createWriteStream(filePath);

        readStream.on('error', error => reject(error));
        readStream
          .pipe(writeStream)
          .on('error', reject)
          .on('close', () => {
            if (functionObject.package.artifact) {
              functionObject.package.artifact = filePath;
            } else {
              this.serverless.service.package.artifact = filePath;
            }
            return resolve(filePath);
          });
      });
    }

    return BbPromise.resolve();
  }

  compileFunction(functionName) {
    return BbPromise.try(() => {
      const newFunction = this.cfLambdaFunctionTemplate();
      const functionObject = this.serverless.service.getFunction(functionName);
      functionObject.package = functionObject.package || {};

      const serviceArtifactFileName = this.provider.naming.getServiceArtifactName();
      const functionArtifactFileName = this.provider.naming.getFunctionArtifactName(functionName);

      let artifactFilePath =
        functionObject.package.artifact || this.serverless.service.package.artifact;

      if (
        !artifactFilePath ||
        (this.serverless.service.artifact && !functionObject.package.artifact)
      ) {
        let artifactFileName = serviceArtifactFileName;
        if (this.serverless.service.package.individually || functionObject.package.individually) {
          artifactFileName = functionArtifactFileName;
        }

        artifactFilePath = path.join(
          this.serverless.config.servicePath,
          '.serverless',
          artifactFileName
        );
      }

      if (this.serverless.service.package.deploymentBucket) {
        newFunction.Properties.Code.S3Bucket = this.serverless.service.package.deploymentBucket;
      }

      const s3Folder = this.serverless.service.package.artifactDirectoryName;
      const s3FileName = artifactFilePath.split(path.sep).pop();
      newFunction.Properties.Code.S3Key = `${s3Folder}/${s3FileName}`;

      if (!functionObject.handler) {
        const errorMessage = [
          `Missing "handler" property in function "${functionName}".`,
          ' Please make sure you point to the correct lambda handler.',
          ' For example: handler.hello.',
          ' Please check the docs for more info',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      const Handler = functionObject.handler;
      const FunctionName = functionObject.name;
      const MemorySize =
        Number(functionObject.memorySize) ||
        Number(this.serverless.service.provider.memorySize) ||
        1024;
      const Timeout =
        Number(functionObject.timeout)
...[10182 characters omitted]...
_.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        newFunctionObject
      );

      const versionFunction =
        functionObject.versionFunction != null
          ? functionObject.versionFunction
          : this.serverless.service.provider.versionFunctions;

      if (functionObject.provisionedConcurrency) {
        if (versionFunction) {
          const errorMessage = [
            'Sorry, at this point,provisioned conncurrency for ' +
              `${newFunction.Properties.FunctionName}\n`,
            'cannot be setup together with lambda versioning enabled.\n\n',
            'If you want to take advantage of provisioned concurrency, please turn off lambda versioning.\n\n',
            "We're working on improving that experience, stay tuned for upcoming updates.",
          ].join('');
          throw new this.serverless.classes.Error(errorMessage);
        }

        const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);

        if (!_.isInteger(provisionedConcurrency)) {
          throw new this.serverless.classes.Error(
            'You should use integer as provisionedConcurrency value on function: ' +
              `${newFunction.Properties.FunctionName}`
          );
        }

        this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          this.provider.naming.getLambdaOnlyVersionLogicalId(functionName)
        ] = {
          Type: 'AWS::Lambda::Version',
          Properties: {
            FunctionName: { Ref: functionLogicalId },
            ProvisionedConcurrencyConfig: {
              ProvisionedConcurrentExecutions: provisionedConcurrency,
            },
          },
        };
      }

      if (!versionFunction) return null;

      // Create hashes for the artifact and the logical id of the version resource
      // The one for the version resource must include the function configuration
      // to make sure that a new version is created on configuration changes and
      // not only on source changes.
      const fileHash = crypto.createHash('sha256');
      const versionHash = crypto.createHash('sha256');
      fileHash.setEncoding('base64');
      versionHash.setEncoding('base64');

      // Read the file in chunks and add them to the hash (saves memory and performance)
      return BbPromise.fromCallback(cb => {
        const readStream = fs.createReadStream(artifactFilePath);

        readStream
          .on('data', chunk => {
            fileHash.write(chunk);
            versionHash.write(chunk);
          })
          .on('close', () => {
            cb();
          })
          .on('error', error => {
            cb(error);
          });
      }).then(() => {
        // Include function configuration in version id hash (without the Code part)
        const properties = _.omit(_.get(newFunction, 'Properties', {}), 'Code');
        _.forOwn(properties, value => {
          const hashedValue = _.isObject(value) ? JSON.stringify(value) : _.toString(value);
          versionHash.write(hashedValue);
        });

        // Finalize hashes
        fileHash.end();
        versionHash.end();

        const fileDigest = fileHash.read();
        const versionDigest = versionHash.read();

        const newVersion = this.cfLambdaVersionTemplate();

        newVersion.Properties.CodeSha256 = fileDigest;
        newVersion.Properties.FunctionName = { Ref: functionLogicalId };
        if (functionObject.description) {
          newVersion.Properties.Description = functionObject.description;
        }

        // use the version SHA in the logical resource ID of the version because
        // AWS::Lambda::Version resource will not support updates
        const versionLogicalId = this.provider.naming.getLambdaVersionLogicalId(
          functionName,
          versionDigest
        );
        const newVersionObject = {
          [versionLogicalId]: newVersion,
        };

        _.merge(
          this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
          newVersionObject
        );

        // Add function versions to Outputs section
        const functionVersionOutputLogicalId = this.provider.naming.getLambdaVersionOutputLogicalId(
          functionName
        );
        const newVersionOutput = this.cfOutputLatestVersionTemplate();

        newVersionOutput.Value = { Ref: versionLogicalId };

        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Outputs, {
          [functionVersionOutputLogicalId]: newVersionOutput,
        });
      });
    });
  }

  downloadPackageArtifacts() {
    const allFunctions = this.serverless.service.getAllFunctions();
    return BbPromise.each(allFunctions, functionName => this.downloadPackageArtifact(functionName));
  }

  compileFunctions() {
    const allFunctions = this.serverless.service.getAllFunctions();
    return BbPromise.each(allFunctions, functionName => this.compileFunction(functionName));
  }

  // helper functions
  isArnRefGetAttOrImportValue(arn) {
    return (
      typeof arn === 'object' &&
      _.some(_.keys(arn), k => _.includes(['Ref', 'Fn::GetAtt', 'Fn::ImportValue'], k))
    );
  }

  cfLambdaFunctionTemplate() {
    return {
      Type: 'AWS::Lambda::Function',
      Properties: {
        Code: {
          S3Bucket: {
            Ref: 'ServerlessDeploymentBucket',
          },
          S3Key: 'S3Key',
        },
        FunctionName: 'FunctionName',
        Handler: 'Handler',
        MemorySize: 'MemorySize',
        Role: 'Role',
        Runtime: 'Runtime',
        Timeout: 'Timeout',
      },
    };
  }

  cfLambdaVersionTemplate() {
    return {
      Type: 'AWS::Lambda::Version',
      // Retain old versions even though they will not be in future
      // CloudFormation stacks. On stack delete, these will be removed when
      // their associated function is removed.
      DeletionPolicy: 'Retain',
      Properties: {
        FunctionName: 'FunctionName',
        CodeSha256: 'CodeSha256',
      },
    };
  }

  cfOutputLatestVersionTemplate() {
    return {
      Description: 'Current Lambda function version',
      Value: 'Value',
    };
  }
}

module.exports = AwsCompileFunctions;
      ],
    };
  },
  getRoleLogicalId() {
    return 'IamRoleLambdaExecution';
  },

  // Policy
  getPolicyName() {
    return {
      // TODO should probably have name ordered and altered as above - see AWS docs
      'Fn::Join': [
        '-',
        [
          this.provider.getStage(),
          // TODO is it a bug here in that the role is not specific to the region?
          this.provider.serverless.service.service,
          'lambda',
        ],
      ],
    };
  },

  // Log Group
  getLogGroupLogicalId(functionName) {
    return `${this.getNormalizedFunctionName(functionName)}LogGroup`;
  },
  getLogGroupName(functionName) {
    return `/aws/lambda/${functionName}`;
  },

  // Lambda
  getNormalizedFunctionName(functionName) {
    return this.normalizeName(functionName.replace(/-/g, 'Dash').replace(/_/g, 'Underscore'));
  },
  extractLambdaNameFromArn(functionArn) {
    return functionArn.substring(functionArn.lastIndexOf(':') + 1);
  },
  extractAuthorizerNameFromArn(functionArn) {
    const splitArn = functionArn.split(':');
    // TODO the following two lines assumes default function naming?  Is there a better way?
    // TODO (see ~/lib/classes/Service.js:~155)
    const splitName = splitArn[splitArn.length - 1].split('-');
    return splitName[splitName.length - 1];
  },
  getLambdaLogicalId(functionName) {
    return `${this.getNormalizedFunctionName(functionName)}LambdaFunction`;
  },
  getLambdaLayerLogicalId(layerName) {
    return `${this.getNormalizedFunctionName(layerName)}LambdaLayer`;
  },
  getLambdaLayerPermissionLogicalId(layerName, account) {
    return `${this.getNormalizedFunctionName(layerName)}${account.replace(
      '*',
      'Wild'
    )}LambdaLayerPermission`;
  },
  getLambdaLogicalIdRegex() {
    return /LambdaFunction$/;
  },
  getLambdaVersionLogicalId(functionName, sha) {
    return `${this.getNormalizedFunctionName(functionName)}LambdaVersion${sha.replace(
      /[^0-9a-z]/gi,
      ''
    )}`;
  },
  getLambdaOnlyVersionLogicalId(functionName) {
    return `${this.getNormalizedFunctionName(functionName)}LambdaVersion`;
  },
  getLambdaVersionOutputLogicalId(functionName) {
    return `${this.getLambdaLogicalId(functionName)}QualifiedArn`;
  },
  getLambdaLayerOutputLogicalId(layerName) {
    return `${this.getLambdaLayerLogicalId(layerName)}QualifiedArn`;
  },

  // Websockets API
  getWebsocketsApiName() {
    if (
      this.provider.serverless.service.provider.websocketsApiName &&
      _.isString(this.provider.serverless.service.provider.websocketsApiName)
    ) {
      return `${this.provider.serverless.service.provider.websocketsApiName}`;
    }
    return `${this.provider.getStage()}-${this.provider.serverless.service.service}-websockets`;
  },
  getWebsocketsApiLogicalId() {
    return 'WebsocketsApi';
  },
  getWebsocketsIntegrationLogicalId(functionName) {
    return `${this.getNormalizedFunctionName(functionName)}WebsocketsIntegration`;
  },

  getLambdaWebsocketsPermissionLogicalId(functionName) {
    return `${this.getNormalizedFunctionName(functionName)}LambdaPermissionWebsockets`;
  },

  getNormalizedWebsocketsRouteKey(route) {
    return route
      .replace('$', 'S') // dollar sign
      .replace('/', 'Slash')
      .replace('-', 'Dash')
      .replace('_', 'Underscore')
      .replace('.', 'Period');
  },

  getWebsocketsRouteLogicalId(route) {
    return `${this.getNormalizedWebsocketsRouteKey(route)}WebsocketsRoute`;
  },

  getWebsocketsDeploymentLogicalId(id) {
    return `WebsocketsDeployment${id}`;
  },

  getWebsocketsStageLogicalId() {
    return 'WebsocketsDeploymentStage';
  },

  getWebsocketsAuthorizerLogicalId(functionName) {
    return `${this.getNormalizedAuthorizerName(functionName)}WebsocketsAuthorizer`;
  },

~~~

#### 3. bash

~~~
grep -rnE "getLambdaLogicalId|getLambdaVersion|getLambdaAlias|resolveLambdaTarget|lambda:InvokeFunction" lib --include=*.js | grep -v "test.js"; git log --oneline -S provisionedConcurrency | head; ls tests tests/*
~~~

**Result 3**

~~~
exit code 0, 1.9s
lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js:80:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js:115:                  "Action": "lambda:InvokeFunction",
lib/plugins/aws/package/compile/events/eventBridge/index.js:43:              const eventFunctionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/schedule/index.js:102:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/schedule/index.js:137:                  "Action": "lambda:InvokeFunction",
lib/plugins/aws/package/compile/events/alexaSmartHome/index.js:40:                  ? 'lambda:InvokeFunction'
lib/plugins/aws/package/compile/events/alexaSmartHome/index.js:44:              Action = 'lambda:InvokeFunction';
lib/plugins/aws/package/compile/events/alexaSmartHome/index.js:53:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:71:              const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:81:                  Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:145:            const eventFunctionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:314:        const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(value.functionName);
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:330:      this.provider.naming.getLambdaLogicalId(value.functionName)
lib/plugins/aws/package/compile/events/cloudFront/index.js:170:                  Ref: this.provider.naming.getLambdaLogicalId(functionName),
lib/plugins/aws/package/compile/events/cloudFront/index.js:259:              Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/alb/lib/permissions.js:10:      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/alb/lib/permissions.js:29:          Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js:13:      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/stream/index.js:130:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/sqs/index.js:91:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/alexaSkill/index.js:57:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/alexaSkill/index.js:65:                Action: enabled ? 'lambda:InvokeFunction' : 'lambda:DisableInvokeFunction',
lib/plugins/aws/package/compile/events/iot/index.js:47:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/iot/index.js:88:                  "Action": "lambda:InvokeFunction",
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:73:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:108:                "Action": "lambda:InvokeFunction",
lib/plugins/aws/package/compile/events/s3/index.js:87:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/s3/index.js:166:      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
lib/plugins/aws/package/compile/events/s3/index.js:175:          Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/s3/index.js:244:            const eventFunctionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:548:    const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(name);
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js:21:            Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js:64:              Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:39:      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);
lib/plugins/aws/package/compile/events/sns/index.js:125:            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/events/sns/index.js:215:                  Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:59:                const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:105:                const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
lib/plugins/aws/package/compile/events/websockets/lib/integrations.js:13:      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);
lib/plugins/aws/package/compile/events/websockets/lib/permissions.js:10:      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);
lib/plugins/aws/package/compile/events/websockets/lib/permissions.js:27:            Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/events/websockets/lib/permissions.js:43:              Action: 'lambda:InvokeFunction',
lib/plugins/aws/package/compile/functions/index.js:432:      const functionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
lib/plugins/aws/package/compile/functions/index.js:532:        const versionLogicalId = this.provider.naming.getLambdaVersionLogicalId(
lib/plugins/aws/package/compile/functions/index.js:546:        const functionVersionOutputLogicalId = this.provider.naming.getLambdaVersionOutputLogicalId(
lib/plugins/aws/lib/naming.js:145:  getLambdaLogicalId(functionName) {
lib/plugins/aws/lib/naming.js:157:  getLambdaLogicalIdRegex() {
lib/plugins/aws/lib/naming.js:160:  getLambdaVersionLogicalId(functionName, sha) {
lib/plugins/aws/lib/naming.js:169:  getLambdaVersionOutputLogicalId(functionName) {
lib/plugins/aws/lib/naming.js:170:    return `${this.getLambdaLogicalId(functionName)}QualifiedArn`;
lib/plugins/aws/lib/naming.js:470:    return this.getLambdaLogicalId(
lib/plugins/aws/lib/naming.js:485:    return this.getLambdaLogicalId(
lib/plugins/aws/lib/naming.js:503:    return this.getLambdaLogicalId(
lib/plugins/aws/lib/naming.js:516:    return this.getLambdaLogicalId(
lib/plugins/aws/lib/naming.js:534:    return `${this.getLambdaLogicalId(functionName)}InvokePermission`;
lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js:24:    Action: 'lambda:InvokeFunction',
lib/plugins/aws/customResources/resources/cognitoUserPool/lib/permissions.js:18:    Action: 'lambda:InvokeFunction',
lib/plugins/aws/customResources/resources/s3/lib/permissions.js:18:    Action: 'lambda:InvokeFunction',
3195e5e98 fix: Fix provisioned concurrency support
1cf29ff56 Fix handling of provisionedConcurrency handling
4a0228aa4 Support provisioned concurrency setting
tests/mocha-reporter.js
tests/serverless-binary.js

tests:
integration-all
integration-basic
integration-package
mocha-reporter.js
serverless-binary.js
templates
utils

tests/integration-all:
api-gateway
cognito-user-pool
event-bridge
iot
s3
schedule
shared
sns
sqs
stream
websocket

tests/integration-basic:
tests.js

tests/integration-package:
cloudformation.tests.js
fixtures
lambda-files.tests.js

tests/templates:
integration-test-template
test-all-templates

tests/utils:
api-gateway
aws-cleanup.js
child-process.js
cloudformation
cloudwatch
cognito
dynamodb
eventBridge
fs
integration.js
iot
kinesis
misc
plugins
run-serverless.js
s3
sns
sqs
websocket

~~~

#### 4. bash

~~~
git show 3195e5e98 --stat; git show 3195e5e98 1cf29ff56 4a0228aa4 -- docs lib tests | head -500; grep -rn -i "provisioned" docs lib README.md CHANGELOG.md | grep -v openwhisk
~~~

**Result 4**

~~~
exit code 0, 0.3s
commit 3195e5e98fc98dbb0b463f612f0f270569cbf17b
Author: [author removed]
Date:   Fri Dec 6 17:24:22 2019 +0100

    fix: Fix provisioned concurrency support

    So it doesn't leave outdated versions with configured concurrency

    Fixes #7059

 lib/plugins/aws/lib/naming.js                      |  3 +
 lib/plugins/aws/package/compile/functions/index.js | 68 +++++++++++++---------
 .../aws/package/compile/functions/index.test.js    |  9 +--
 3 files changed, 45 insertions(+), 35 deletions(-)
commit 3195e5e98fc98dbb0b463f612f0f270569cbf17b
Author: [author removed]
Date:   Fri Dec 6 17:24:22 2019 +0100

    fix: Fix provisioned concurrency support

    So it doesn't leave outdated versions with configured concurrency

    Fixes #7059

diff --git a/lib/plugins/aws/lib/naming.js b/lib/plugins/aws/lib/naming.js
index 39f200b8d..2c1f5dfdc 100644
--- a/lib/plugins/aws/lib/naming.js
+++ b/lib/plugins/aws/lib/naming.js
@@ -163,6 +163,9 @@ module.exports = {
       ''
     )}`;
   },
+  getLambdaOnlyVersionLogicalId(functionName) {
+    return `${this.getNormalizedFunctionName(functionName)}LambdaVersion`;
+  },
   getLambdaVersionOutputLogicalId(functionName) {
     return `${this.getLambdaLogicalId(functionName)}QualifiedArn`;
   },
diff --git a/lib/plugins/aws/package/compile/functions/index.js b/lib/plugins/aws/package/compile/functions/index.js
index edb88cd14..906023d55 100644
--- a/lib/plugins/aws/package/compile/functions/index.js
+++ b/lib/plugins/aws/package/compile/functions/index.js
@@ -409,20 +409,6 @@ class AwsCompileFunctions {
       }
     }

-    const versionFunction =
-      functionObject.versionFunction != null
-        ? functionObject.versionFunction
-        : this.serverless.service.provider.versionFunctions;
-
-    if (functionObject.provisionedConcurrency && !versionFunction) {
-      return BbPromise.reject(
-        new this.serverless.classes.Error(
-          'Cannot setup provisioned conncurrency with lambda versioning disabled on function: ' +
-            `${newFunction.Properties.FunctionName}`
-        )
-      );
-    }
-
     newFunction.DependsOn = [this.provider.naming.getLogGroupLogicalId(functionName)].concat(
       newFunction.DependsOn || []
     );
@@ -446,6 +432,45 @@ class AwsCompileFunctions {
       newFunctionObject
     );

+    const versionFunction =
+      functionObject.versionFunction != null
+        ? functionObject.versionFunction
+        : this.serverless.service.provider.versionFunctions;
+
+    if (functionObject.provisionedConcurrency) {
+      if (versionFunction) {
+        const errorMessage = [
+          'Sorry, at this point,provisioned conncurrency for ' +
+            `${newFunction.Properties.FunctionName}\n`,
+          'cannot be setup together with lambda versioning enabled.\n\n',
+          'If you want to take advantage of provisioned concurrency, please turn off lambda versioning.\n\n',
+          "We're working on improving that experience, stay tuned for upcoming updates.",
+        ].join('');
+        return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
+      }
+
+      const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);
+
+      if (!_.isInteger(provisionedConcurrency)) {
+        throw new this.serverless.classes.Error(
+          'You should use integer as provisionedConcurrency value on function: ' +
+            `${newFunction.Properties.FunctionName}`
+        );
+      }
+
+      this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
+        this.provider.naming.getLambdaOnlyVersionLogicalId(functionName)
+      ] = {
+        Type: 'AWS::Lambda::Version',
+        Properties: {
+          FunctionName: { Ref: functionLogicalId },
+          ProvisionedConcurrencyConfig: {
+            ProvisionedConcurrentExecutions: provisionedConcurrency,
+          },
+        },
+      };
+    }
+
     if (!versionFunction) return BbPromise.resolve();

     // Create hashes for the artifact and the logical id of the version resource
@@ -495,21 +520,6 @@ class AwsCompileFunctions {
         newVersion.Properties.Description = functionObject.description;
       }

-      if (functionObject.provisionedConcurrency) {
-        const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);
-
-        if (!_.isInteger(provisionedConcurrency)) {
-          throw new this.serverless.classes.Error(
-            'You should use integer as provisionedConcurrency value on function: ' +
-              `${newFunction.Properties.FunctionName}`
-          );
-        }
-
-        newVersion.Properties.ProvisionedConcurrencyConfig = {
-          ProvisionedConcurrentExecutions: provisionedConcurrency,
-        };
-      }
-
       // use the version SHA in the logical resource ID of the version because
       // AWS::Lambda::Version resource will not support updates
       const versionLogicalId = this.provider.naming.getLambdaVersionLogicalId(
diff --git a/lib/plugins/aws/package/compile/functions/index.test.js b/lib/plugins/aws/package/compile/functions/index.test.js
index 45c27e335..e9f094d8e 100644
--- a/lib/plugins/aws/package/compile/functions/index.test.js
+++ b/lib/plugins/aws/package/compile/functions/index.test.js
@@ -2206,17 +2206,14 @@ describe('AwsCompileFunctions', () => {
           handler: 'func.function.handler',
           name: 'new-service-dev-func',
           provisionedConcurrency: 5,
+          versionFunction: false,
         },
       };

       return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
-        const resourceId =
-          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Outputs
-            .FuncLambdaFunctionQualifiedArn.Value.Ref;
         expect(
-          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources[
-            resourceId
-          ].Pro
...[2847 characters omitted]...
ider.naming.getLambdaVersionLogicalId(
diff --git a/lib/plugins/aws/package/compile/functions/index.test.js b/lib/plugins/aws/package/compile/functions/index.test.js
index 7cb70e3c5..45c27e335 100644
--- a/lib/plugins/aws/package/compile/functions/index.test.js
+++ b/lib/plugins/aws/package/compile/functions/index.test.js
@@ -2201,10 +2201,6 @@ describe('AwsCompileFunctions', () => {
     });

     it('should set function declared provisioned concurrency limit', () => {
-      const s3Folder = awsCompileFunctions.serverless.service.package.artifactDirectoryName;
-      const s3FileName = awsCompileFunctions.serverless.service.package.artifact
-        .split(path.sep)
-        .pop();
       awsCompileFunctions.serverless.service.functions = {
         func: {
           handler: 'func.function.handler',
@@ -2212,29 +2208,16 @@ describe('AwsCompileFunctions', () => {
           provisionedConcurrency: 5,
         },
       };
-      const compiledFunction = {
-        Type: 'AWS::Lambda::Function',
-        DependsOn: ['FuncLogGroup', 'IamRoleLambdaExecution'],
-        Properties: {
-          Code: {
-            S3Key: `${s3Folder}/${s3FileName}`,
-            S3Bucket: { Ref: 'ServerlessDeploymentBucket' },
-          },
-          FunctionName: 'new-service-dev-func',
-          Handler: 'func.function.handler',
-          MemorySize: 1024,
-          ProvisionedConcurrencyConfig: { ProvisionedConcurrentExecutions: 5 },
-          Role: { 'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'] },
-          Runtime: 'nodejs12.x',
-          Timeout: 6,
-        },
-      };

       return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
+        const resourceId =
+          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Outputs
+            .FuncLambdaFunctionQualifiedArn.Value.Ref;
         expect(
-          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources
-            .FuncLambdaFunction
-        ).to.deep.equal(compiledFunction);
+          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources[
+            resourceId
+          ].Properties.ProvisionedConcurrencyConfig
+        ).to.deep.equal({ ProvisionedConcurrentExecutions: 5 });
       });
     });


commit 4a0228aa47b13092d9637009ac65c7e74d009912
Author: [author removed]
Date:   Fri Nov 22 12:42:41 2019 +0100

    Support provisioned concurrency setting

diff --git a/docs/providers/aws/guide/functions.md b/docs/providers/aws/guide/functions.md
index 25870dcce..02b14c9f6 100644
--- a/docs/providers/aws/guide/functions.md
+++ b/docs/providers/aws/guide/functions.md
@@ -41,6 +41,7 @@ functions:
     runtime: python2.7 # optional overwrite, default is provider runtime
     memorySize: 512 # optional, in MB, default is 1024
     timeout: 10 # optional, in seconds, default is 6
+    provisionedConcurrency: 3 # optional, Count of provisioned lambda instances
     reservedConcurrency: 5 # optional, reserved concurrency limit for this function. By default, AWS uses account concurrency limit
     tracing: PassThrough # optional, overwrite, can be 'Active' or 'PassThrough'
 ```
diff --git a/docs/providers/aws/guide/serverless.yml.md b/docs/providers/aws/guide/serverless.yml.md
index 03d5ae5f5..10b6d2121 100644
--- a/docs/providers/aws/guide/serverless.yml.md
+++ b/docs/providers/aws/guide/serverless.yml.md
@@ -164,6 +164,7 @@ functions:
     description: My function # The description of your function.
     memorySize: 512 # memorySize for this specific function.
     reservedConcurrency: 5 # optional, reserved concurrency limit for this function. By default, AWS uses account concurrency limit
+    provisionedConcurrency: 3 # optional, Count of provisioned lambda instances
     runtime: nodejs12.x # Runtime for this specific function. Overrides the default which is set on the provider level
     timeout: 10 # Timeout for this specific function.  Overrides the default set above.
     role: arn:aws:iam::XXXXXX:role/role # IAM role which will be used for this function
diff --git a/lib/plugins/aws/package/compile/functions/index.js b/lib/plugins/aws/package/compile/functions/index.js
index bc842445c..5f50eacea 100644
--- a/lib/plugins/aws/package/compile/functions/index.js
+++ b/lib/plugins/aws/package/compile/functions/index.js
@@ -409,6 +409,21 @@ class AwsCompileFunctions {
       }
     }

+    if (functionObject.provisionedConcurrency) {
+      const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);
+
+      if (_.isInteger(provisionedConcurrency)) {
+        newFunction.Properties.ProvisionedConcurrentExecutions = provisionedConcurrency;
+      } else {
+        return BbPromise.reject(
+          new this.serverless.classes.Error(
+            'You should use integer as provisionedConcurrency value on function: ' +
+              `${newFunction.Properties.FunctionName}`
+          )
+        );
+      }
+    }
+
     newFunction.DependsOn = [this.provider.naming.getLogGroupLogicalId(functionName)].concat(
       newFunction.DependsOn || []
     );
diff --git a/lib/plugins/aws/package/compile/functions/index.test.js b/lib/plugins/aws/package/compile/functions/index.test.js
index ce4e6f8ff..b4f190f9c 100644
--- a/lib/plugins/aws/package/compile/functions/index.test.js
+++ b/lib/plugins/aws/package/compile/functions/index.test.js
@@ -2200,6 +2200,44 @@ describe('AwsCompileFunctions', () => {
       });
     });

+    it('should set function declared provisioned concurrency limit', () => {
+      const s3Folder = awsCompileFunctions.serverless.service.package.artifactDirectoryName;
+      const s3FileName = awsCompileFunctions.serverless.service.package.artifact
+        .split(path.sep)
+        .pop();
+      awsCompileFunctions.serverless.service.functions = {
+        func: {
+          handler: 'func.function.handler',
+          name: 'new-service-dev-func',
+          provisionedConcurrency: 5,
+        },
+      };
+      const compiledFunction = {
+        Type: 'AWS::Lambda::Function',
+        DependsOn: ['FuncLogGroup', 'IamRoleLambdaExecution'],
+        Properties: {
+          Code: {
+            S3Key: `${s3Folder}/${s3FileName}`,
+            S3Bucket: { Ref: 'ServerlessDeploymentBucket' },
+          },
+          FunctionName: 'new-service-dev-func',
+          Handler: 'func.function.handler',
+          MemorySize: 1024,
+          ProvisionedConcurrentExecutions: 5,
+          Role: { 'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'] },
+          Runtime: 'nodejs12.x',
+          Timeout: 6,
+        },
+      };
+
+      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
+        expect(
+          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources
+            .FuncLambdaFunction
+        ).to.deep.equal(compiledFunction);
+      });
+    });
+
     it('should set function declared reserved concurrency limit even if it is zero', () => {
       const s3Folder = awsCompileFunctions.serverless.service.package.artifactDirectoryName;
       const s3FileName = awsCompileFunctions.serverless.service.package.artifact
docs/dashboard/safeguards/README.md:20:Safeguard policies are managed in the [Serverless Framework Dashboard](https://dashboard.serverless.com/). When you run `serverless deploy`, the CLI obtains the latest list of Safeguard policies and performs the checks before any resources are provisioned or deployed.
docs/providers/aws/guide/functions.md:44:    provisionedConcurrency: 3 # optional, Count of provisioned lambda instances
docs/providers/aws/guide/services.md:162:        ProvisionedThroughput:
docs/providers/aws/guide/serverless.yml.md:168:    provisionedConcurrency: 3 # optional, Count of provisioned lambda instances
docs/providers/aws/guide/serverless.yml.md:389:        ProvisionedThroughput:
docs/providers/aws/guide/resources.md:46:        ProvisionedThroughput:
lib/plugins/aws/package/compile/functions/index.js:447:      if (functionObject.provisionedConcurrency) {
lib/plugins/aws/package/compile/functions/index.js:450:            'Sorry, at this point,provisioned conncurrency for ' +
lib/plugins/aws/package/compile/functions/index.js:453:            'If you want to take advantage of provisioned concurrency, please turn off lambda versioning.\n\n',
lib/plugins/aws/package/compile/functions/index.js:459:        const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);
lib/plugins/aws/package/compile/functions/index.js:461:        if (!_.isInteger(provisionedConcurrency)) {
lib/plugins/aws/package/compile/functions/index.js:463:            'You should use integer as provisionedConcurrency value on function: ' +
lib/plugins/aws/package/compile/functions/index.js:474:            ProvisionedConcurrencyConfig: {
lib/plugins/aws/package/compile/functions/index.js:475:              ProvisionedConcurrentExecutions: provisionedConcurrency,
lib/plugins/aws/package/compile/functions/index.test.js:2314:    it('should set function declared provisioned concurrency limit', () => {
lib/plugins/aws/package/compile/functions/index.test.js:2319:          provisionedConcurrency: 5,
lib/plugins/aws/package/compile/functions/index.test.js:2327:            .FuncLambdaVersion.Properties.ProvisionedConcurrencyConfig
lib/plugins/aws/package/compile/functions/index.test.js:2328:        ).to.deep.equal({ ProvisionedConcurrentExecutions: 5 });
CHANGELOG.md:44:- Fix provisioned concurrency support ([be0ebb7](https://github.com/serverless/serverless/commit/be0ebb76e7d3860587a986c9da48209870e7990d)), closes [#7059](https://github.com/serverless/serverless/issues/7059)
CHANGELOG.md:82:- [Support lambda provisioned concurrency](https://github.com/serverless/serverless/pull/7043)
CHANGELOG.md:84:- [Fix lambda provisioned concurrency setup](https://github.com/serverless/serverless/pull/7045)

~~~

#### 5. bash

~~~
cd lib/plugins/aws/package/compile/events/apiGateway/lib; cat permissions.js method/index.js method/integration.js; sed -n 60,420p validate.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');

module.exports = {
  compilePermissions() {
    this.permissionMapping.forEach(singlePermissionMapping => {
      const lambdaPermissionLogicalId = this.provider.naming.getLambdaApiGatewayPermissionLogicalId(
        singlePermissionMapping.event.functionName
      );

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [lambdaPermissionLogicalId]: {
          Type: 'AWS::Lambda::Permission',
          Properties: {
            FunctionName: {
              'Fn::GetAtt': [singlePermissionMapping.lambdaLogicalId, 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
            SourceArn: {
              'Fn::Join': [
                '',
                [
                  'arn:',
                  { Ref: 'AWS::Partition' },
                  ':execute-api:',
                  { Ref: 'AWS::Region' },
                  ':',
                  { Ref: 'AWS::AccountId' },
                  ':',
                  this.provider.getApiGatewayRestApiId(),
                  '/*/*',
                ],
              ],
            },
          },
        },
      });

      if (
        singlePermissionMapping.event.http.authorizer &&
        singlePermissionMapping.event.http.authorizer.arn
      ) {
        const authorizer = singlePermissionMapping.event.http.authorizer;
        const authorizerPermissionLogicalId = this.provider.naming.getLambdaApiGatewayPermissionLogicalId(
          authorizer.name
        );

        if (
          typeof authorizer.arn === 'string' &&
          awsArnRegExs.cognitoIdpArnExpr.test(authorizer.arn)
        ) {
          return;
        }

        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
          [authorizerPermissionLogicalId]: {
            Type: 'AWS::Lambda::Permission',
            Properties: {
              FunctionName: authorizer.arn,
              Action: 'lambda:InvokeFunction',
              Principal: 'apigateway.amazonaws.com',
            },
          },
        });
      }
    });

    return BbPromise.resolve();
  },
};
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');

module.exports = {
  compileMethods() {
    this.permissionMapping = [];

    this.validated.events.forEach(event => {
      const resourceId = this.getResourceId(event.http.path);
      const resourceName = this.getResourceName(event.http.path);
      const requestParameters = (event.http.request && event.http.request.parameters) || {};

      const template = {
        Type: 'AWS::ApiGateway::Method',
        Properties: {
          HttpMethod: event.http.method.toUpperCase(),
          RequestParameters: requestParameters,
          ResourceId: resourceId,
          RestApiId: this.provider.getApiGatewayRestApiId(),
        },
      };

      if (event.http.private) {
        template.Properties.ApiKeyRequired = true;
      } else {
        template.Properties.ApiKeyRequired = false;
      }

      const methodLogicalId = this.provider.naming.getMethodLogicalId(
        resourceName,
        event.http.method
      );
      const validatorLogicalId = this.provider.naming.getValidatorLogicalId(
        resourceName,
        event.http.method
      );
      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);

      const singlePermissionMapping = { resourceName, lambdaLogicalId, event };
      this.permissionMapping.push(singlePermissionMapping);

      _.merge(
        template,
        this.getMethodAuthorization(event.http),
        this.getMethodIntegration(event.http, lambdaLogicalId, methodLogicalId),
        this.getMethodResponses(event.http)
      );

      let extraCognitoPoolClaims;
      if (event.http.authorizer) {
        const claims = event.http.authorizer.claims || [];
        extraCognitoPoolClaims = _.map(claims, claim => {
          if (typeof claim === 'string') {
            const colonIndex = claim.indexOf(':');
            if (colonIndex !== -1) {
              const subClaim = claim.substring(colonIndex + 1);
              return `"${subClaim}": "$context.authorizer.claims['${claim}']"`;
            }
          }
          return `"${claim}": "$context.authorizer.claims.${claim}"`;
        });
      }
      const requestTemplates = template.Properties.Integration.RequestTemplates;
      _.forEach(requestTemplates, (value, key) => {
        let claimsString = '';
        if (extraCognitoPoolClaims && extraCognitoPoolClaims.length > 0) {
          claimsString = extraCognitoPoolClaims.join(',').concat(',');
        }
        requestTemplates[key] = value.replace('extraCognitoPoolClaims', claimsString);
      });

      this.apiGatewayMethodLogicalIds.push(methodLogicalId);

      if (event.http.request && event.http.request.schema) {
        for (const requestSchema of _.entries(event.http.request.schema)) {
          const contentType = requestSchema[0];
          const schema = requestSchema[1];

          const modelLogicalId = this.provider.naming.getModelLogicalId(
            resourceName,
            event.http.method,
            contentType
          );

          template.Properties.RequestValidatorId = { Ref: validatorLogicalId };
          template.Properties.RequestModels = template.Properties.RequestModels || {};
          template.Properties.RequestModels[contentType] = { Ref: modelLogicalId };

          _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
            [modelLogicalId]: {
              Type: 'AWS::ApiGateway::Model',
              Properties: {
                RestApiId: this.provider.getApiGatewayRestApiId(),
                ContentType: contentType,
                Schema: schema,
              },
            },

...[10213 characters omitted]...
     const requestWarningMessage = [
                  `Warning! You're using the ${http.integration} in combination with a request`,
                  ` configuration in your function "${functionName}". Only the `,
                  _.map(allowedKeys, value => `request.${value}`).join(', '),
                  ` configs are available in conjunction with ${http.integration}.`,
                  ' Serverless will remove this configuration automatically',
                  ' before deployment.',
                ].join('');
                this.serverless.cli.log(requestWarningMessage);
                for (const key of keys) {
                  if (!_.includes(allowedKeys, key)) {
                    delete http.request[key];
                  }
                }
              }
              if (Object.keys(http.request).length === 0) {
                // No keys left, delete the request object
                delete http.request;
              } else {
                http.request = this.getRequest(http);
              }
            }
            if (http.response) {
              const warningMessage = [
                `Warning! You're using the ${http.integration} in combination with response`,
                ` configuration in your function "${functionName}".`,
                ' Serverless will remove this configuration automatically before deployment.',
              ].join('');
              this.serverless.cli.log(warningMessage);

              delete http.response;
            }
          }

          events.push({
            functionName,
            http,
          });
        }
      });
    });

    return {
      events,
      corsPreflight,
    };
  },

  getHttp(event, functionName) {
    if (typeof event.http === 'object') {
      return event.http;
    } else if (typeof event.http === 'string') {
      return {
        method: event.http.split(' ')[0],
        path: event.http.split(' ')[1],
      };
    }
    const errorMessage = [
      `Invalid http event in function "${functionName}"`,
      ' in serverless.yml.',
      ' If you define an http event, make sure you pass a valid value for it,',
      ' either as string syntax, or object syntax.',
      ' Please check the docs for more options.',
    ].join('');
    throw new this.serverless.classes.Error(errorMessage);
  },

  getHttpPath(http, functionName) {
    if (http && typeof http.path === 'string') {
      return http.path.replace(/^\//, '').replace(/\/$/, '');
    }
    const errorMessage = [
      `Missing or invalid "path" property in function "${functionName}"`,
      ' for http event in serverless.yml.',
      ' If you define an http event, make sure you pass a valid value for it,',
      ' either as string syntax, or object syntax.',
      ' Please check the indentation of your config values if you use the object syntax.',
      ' Please check the docs for more options.',
    ].join('');
    throw new this.serverless.classes.Error(errorMessage);
  },

  getHttpMethod(http, functionName) {
    if (typeof http.method === 'string') {
      const method = http.method.toLowerCase();

      const allowedMethods = ['get', 'post', 'put', 'patch', 'options', 'head', 'delete', 'any'];
      if (allowedMethods.indexOf(method) === -1) {
        const errorMessage = [
          `Invalid APIG method "${http.method}" in function "${functionName}".`,
          ` AWS supported methods are: ${allowedMethods.join(', ')}.`,
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      return method;
    }
    const errorMessage = [
      `Missing or invalid "method" property in function "${functionName}"`,
      ' for http event in serverless.yml.',
      ' If you define an http event, make sure you pass a valid value for it,',
      ' either as string syntax, or object syntax.',
      ' Please check the docs for more options.',
    ].join('');
    throw new this.serverless.classes.Error(errorMessage);
  },

  getAuthorizer(http, functionName) {
    const authorizer = http.authorizer;

    let type;
    let name;
    let arn;
    let identitySource;
    let resultTtlInSeconds;
    let identityValidationExpression;
    let claims;
    let authorizerId;
    let scopes;

    if (typeof authorizer === 'string') {
      if (authorizer.toUpperCase() === 'AWS_IAM') {
        type = 'AWS_IAM';
      } else if (authorizer.indexOf(':') === -1) {
        name = authorizer;
        arn = this.getLambdaArn(authorizer);
      } else {
        arn = authorizer;
        name = this.provider.naming.extractAuthorizerNameFromArn(arn);
      }
    } else if (typeof authorizer === 'object') {
      if (authorizer.type && authorizer.authorizerId) {
        type = authorizer.type;
        authorizerId = authorizer.authorizerId;
      } else if (authorizer.type && authorizer.type.toUpperCase() === 'AWS_IAM') {
        type = 'AWS_IAM';
      } else if (authorizer.arn) {
        arn = authorizer.arn;
        if (_.isString(authorizer.name)) {
          name = authorizer.name;
        } else {
          name = this.provider.naming.extractAuthorizerNameFromArn(arn);
        }
      } else if (authorizer.name) {
        name = authorizer.name;
        arn = this.getLambdaArn(name);
      } else {
        throw new this.serverless.classes.Error('Please provide either an authorizer name or ARN');
      }

      if (!type) {
        type = authorizer.type;
      }

      resultTtlInSeconds = Number.parseInt(authorizer.resultTtlInSeconds, 10);
      resultTtlInSeconds = Number.isNaN(resultTtlInSeconds) ? 300 : resultTtlInSeconds;
      claims = authorizer.claims || [];
      scopes = authorizer.scopes;

      identitySource = authorizer.identitySource;
      identityValidationExpression = authorizer.identityValidationExpression;
    } else {
      const errorMessage = [
        `authorizer property in function ${functionName} is not an object nor a string.`,
        ' The correct format is: authorizer: functionName',
        ' OR an object containing a name property.',
        ' Please check the docs for more info.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }

    if (typeof identitySource === 'undefined') {
      identitySource = 'method.request.header.Authorization';
    }

    const integration = this.getIntegration(http);
    if (
      integration === 'AWS_PROXY' &&
      typeof arn === 'string' &&
      awsArnRegExs.cognitoIdpArnExpr.test(arn) &&
      claims &&
      claims.length > 0
    ) {
      const errorMessage = [
        'Cognito claims can only be filtered when using the lambda integration type',
      ];
      throw new this.serverless.classes.Error(errorMessage);
    }

    return {
      type,
      name,
      arn,
      authorizerId,
      resultTtlInSeconds,
      identitySource,
      identityValidationExpression,
      claims,
      scopes,
    };
  },

  getCors(http) {
    const headers = [
      'Content-Type',
      'X-Amz-Date',
      'Authorization',
      'X-Api-Key',
      'X-Amz-Security-Token',
      'X-Amz-User-Agent',
    ];

    let cors = {
      origins: ['*'],
      origin: '*',
      methods: ['OPTIONS'],
      headers,
      allowCredentials: false,
    };

    if (typeof http.cors === 'object') {
      cors = http.cors;
      cors.methods = cors.methods || [];
      cors.allowCredentials = Boolean(cors.allowCredentials);

      if (cors.origins && cors.origin) {
        const errorMessage = [
          'You can only use "origin" or "origins",',
          ' but not both at the same time to configure CORS.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      if (cors.headers) {
        if (!Array.isArray(cors.headers)) {
          const errorMessage = [
            'CORS header values must be provided as an array.',
            ' Please check the docs for more info.',
          ].join('');
          throw new this.serverless.classes.Error(errorMessage);
        }
      } else {
        cors.headers = headers;
      }

      if (cors.methods.indexOf('OPTIONS') === NOT_FOUND) {
        cors.methods.push('OPTIONS');
      }

      if (cors.methods.indexOf(http.method.toUpperCase()) === NOT_FOUND) {
        cors.methods.push(http.method.toUpperCase());
      }
      if (_.has(cors, 'maxAge')) {
        if (!_.isInteger(cors.maxAge) || cors.maxAge < 1) {
          const errorMessage = 'maxAge should be an integer over 0';
          throw new this.serverless.classes.Error(errorMessage);
        }
      }
    } else {
      cors.methods.push(http.method.toUpperCase());
    }
    return cors;
  },

  getIntegration(http, functionName) {
    if (http.integration) {
      // normalize the integration for further processing
      const normalizedIntegration = http.integration.toUpperCase().replace('-', '_');
      const allowedIntegrations = [
        'LAMBDA_PROXY',
        'LAMBDA',
        'AWS',
        'AWS_PROXY',
        'HTTP',
        'HTTP_PROXY',
        'MOCK',
      ];
      // check if the user has entered a non-valid integration
      if (allowedIntegrations.indexOf(normalizedIntegration) === NOT_FOUND) {
        const errorMessage = [
          `Invalid APIG integration "${http.integration}"`,
          ` in function "${functionName}".`,
          ' Supported integrations are:',
          ' lambda, lambda-proxy, aws, aws-proxy, http, http-proxy, mock.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      if (normalizedIntegration === 'LAMBDA') {
        return 'AWS';
      } else if (normalizedIntegration === 'LAMBDA_PROXY') {
        return 'AWS_PROXY';
      }
      return normalizedIntegration;
    }

    if (http.async) {
      return 'AWS';
    }

    return 'AWS_PROXY';
  },

  getConnectionType(http, functionName) {
    if (http.connectionType) {
      // normalize the connection type for further processing

~~~

#### 6. bash

~~~
cd lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 420,600p validate.js; cat authorizers.js; cd ../../websockets/lib; cat validate.js integrations.js permissions.js authorizers.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
      // normalize the connection type for further processing
      const normalizedConnectionType = http.connectionType.toUpperCase().replace('-', '_');
      const allowedConnectionTypes = ['VPC_LINK'];
      // check if the user has entered a non-valid connection type
      if (allowedConnectionTypes.indexOf(normalizedConnectionType) === NOT_FOUND) {
        const errorMessage = [
          `Invalid APIG connectionType "${http.connectionType}"`,
          ` in function "${functionName}".`,
          ' Supported connectionTyps are:',
          ' vpc-link.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      return normalizedConnectionType;
    }

    return null;
  },

  getRequest(http) {
    if (http.request) {
      const request = http.request;

      if (typeof http.request !== 'object') {
        const errorMessage = [
          'Request config must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      if (http.request.template && typeof http.request.template !== 'object') {
        const errorMessage = [
          'Template config must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      if (request.parameters) {
        request.parameters = this.getRequestParameters(request);
      }

      return request;
    }

    return {};
  },

  getRequestParameters(httpRequest) {
    const parameters = {};
    // only these locations are currently supported
    const locations = ['querystrings', 'paths', 'headers'];
    _.each(locations, location => {
      // strip the plural s
      const singular = location.substring(0, location.length - 1);
      _.each(httpRequest.parameters[location], (value, key) => {
        parameters[`method.request.${singular}.${key}`] = value;
      });
    });
    return parameters;
  },

  getRequestPassThrough(http) {
    const requestPassThroughBehaviors = ['NEVER', 'WHEN_NO_MATCH', 'WHEN_NO_TEMPLATES'];

    if (http.request.passThrough) {
      if (requestPassThroughBehaviors.indexOf(http.request.passThrough) === -1) {
        const errorMessage = [
          'Request passThrough "',
          http.request.passThrough,
          '" is not one of ',
          requestPassThroughBehaviors.join(', '),
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      return http.request.passThrough;
    }

    // Validate() sets the passThrough default to NEVER. This is inappropriate
    // for HTTP and MOCK integrations, where there is no default request template defined.
    const type = http.integration || 'AWS_PROXY';
    if (type === 'AWS') {
      return requestPassThroughBehaviors[0];
    } else if (type === 'HTTP' || type === 'MOCK') {
      return undefined;
    }

    return 'WHEN_NO_MATCH';
  },

  getResponse(http) {
    if (http.response) {
      const response = http.response;

      if (typeof response !== 'object') {
        const errorMessage = [
          'Response config must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      if (response.headers && typeof response.headers !== 'object') {
        const errorMessage = [
          'Response headers must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      if (response.statusCodes) {
        response.statusCodes = _.assign({}, response.statusCodes);

        if (!_.some(response.statusCodes, code => code.pattern === '')) {
          response.statusCodes['200'] = DEFAULT_STATUS_CODES['200'];
        }
      } else {
        response.statusCodes = DEFAULT_STATUS_CODES;
      }

      return response;
    }

    return {};
  },

  getLambdaArn(name) {
    this.serverless.service.getFunction(name);
    const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(name);
    return { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] };
  },

  getLambdaName(arn) {
    const splitArn = arn.split(':');
    const splitLambdaName = splitArn[splitArn.length - 1].split('-');
    return splitLambdaName[splitLambdaName.length - 1];
  },
};
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');
const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');

module.exports = {
  compileAuthorizers() {
    this.validated.events.forEach(event => {
      if (event.http.authorizer && event.http.authorizer.arn) {
        const authorizer = event.http.authorizer;
        const authorizerProperties = {
          AuthorizerResultTtlInSeconds: authorizer.resultTtlInSeconds,
          IdentitySource: authorizer.identitySource,
          Name: authorizer.name,
          RestApiId: this.provider.getApiGatewayRestApiId(),
        };

        if (typeof authorizer.identityValidationExpression === 'string') {
          _.assign(authorizerProperties, {
            IdentityValidationExpression: authorizer.identityValidationExpression,
          });
        }

        const authorizerLogicalId = this.provider.naming.getAuthorizerLogicalId(authorizer.name);

        if (
          typeof authorizer.arn === 'string' &&
          awsArnRegExs.cognitoIdpArnExpr.test(authorizer.arn)
        ) {
          authorizerProperties.Type = 'COGNITO_USER_POOLS';
          authorizerProperties.ProviderARNs = [authorizer.arn];
        } else {
          authorizerProperties.AuthorizerUri = {
            'Fn::Join': [
              '',
              [
                'arn:',
                { Ref: 'AWS::Partition' },
                ':apigateway:',
                { Ref: 'AWS::Region' },
                ':lambda:path/2015-03-31/functions/',

...[897 characters omitted]...
 // check if we have both, `http` and `websocket` events which is not supported
        if (_.has(event, 'websocket') && _.has(event, 'http')) {
          const errorMessage = 'The event type can either be "http" or "websocket" but not both.';
          throw new this.serverless.classes.Error(errorMessage);
        }
        if (_.has(event, 'websocket')) {
          // dealing with the extended object definition
          if (_.isObject(event.websocket)) {
            if (!event.websocket.route) {
              const errorMessage = 'You need to set the "route" when using the websocket event.';
              throw new this.serverless.classes.Error(errorMessage);
            }

            const websocketObj = {
              functionName,
              route: event.websocket.route,
            };

            // authorizers
            if (_.isString(event.websocket.authorizer)) {
              if (event.websocket.authorizer.includes(':')) {
                // arn
                websocketObj.authorizer = {
                  name: getAuthorizerNameFromArn(event.websocket.authorizer),
                  uri: {
                    'Fn::Join': [
                      '',
                      [
                        'arn:',
                        { Ref: 'AWS::Partition' },
                        ':apigateway:',
                        { Ref: 'AWS::Region' },
                        ':lambda:path/2015-03-31/functions/',
                        event.websocket.authorizer,
                        '/invocations',
                      ],
                    ],
                  },
                  identitySource: ['route.request.header.Auth'],
                  permission: event.websocket.authorizer,
                };
              } else {
                // reference function
                const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
                  event.websocket.authorizer
                );
                websocketObj.authorizer = {
                  name: event.websocket.authorizer,
                  uri: {
                    'Fn::Join': [
                      '',
                      [
                        'arn:',
                        { Ref: 'AWS::Partition' },
                        ':apigateway:',
                        { Ref: 'AWS::Region' },
                        ':lambda:path/2015-03-31/functions/',
                        { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },
                        '/invocations',
                      ],
                    ],
                  },
                  identitySource: ['route.request.header.Auth'],
                  permission: lambdaLogicalId,
                };
              }
            } else if (_.isObject(event.websocket.authorizer)) {
              websocketObj.authorizer = {};
              if (event.websocket.authorizer.arn) {
                websocketObj.authorizer.name = getAuthorizerNameFromArn(
                  event.websocket.authorizer.arn
                );
                websocketObj.authorizer.uri = {
                  'Fn::Join': [
                    '',
                    [
                      'arn:',
                      { Ref: 'AWS::Partition' },
                      ':apigateway:',
                      { Ref: 'AWS::Region' },
                      ':lambda:path/2015-03-31/functions/',
                      event.websocket.authorizer.arn,
                      '/invocations',
                    ],
                  ],
                };
                websocketObj.authorizer.permission = event.websocket.authorizer.arn;
              } else if (event.websocket.authorizer.name) {
                websocketObj.authorizer.name = event.websocket.authorizer.name;
                const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
                  event.websocket.authorizer.name
                );
                websocketObj.authorizer.uri = {
                  'Fn::Join': [
                    '',
                    [
                      'arn:',
                      { Ref: 'AWS::Partition' },
                      ':apigateway:',
                      { Ref: 'AWS::Region' },
                      ':lambda:path/2015-03-31/functions/',
                      { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },
                      '/invocations',
                    ],
                  ],
                };
                websocketObj.authorizer.permission = lambdaLogicalId;
              } else {
                const errorMessage =
                  'You must specify name or arn properties when using a websocket authorizer';
                throw new this.serverless.classes.Error(errorMessage);
              }

              if (!event.websocket.authorizer.identitySource) {
                websocketObj.authorizer.identitySource = ['route.request.header.Auth'];
              } else {
                websocketObj.authorizer.identitySource = event.websocket.authorizer.identitySource;
              }
            }
            events.push(websocketObj);
            // dealing with the simplified string representation
          } else if (_.isString(event.websocket)) {
            events.push({
              functionName,
              route: event.websocket,
            });
          }
        }
      });
    });

    return {
      events,
    };
  },
};
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  compileIntegrations() {
    this.validated.events.forEach(event => {
      const websocketsIntegrationLogicalId = this.provider.naming.getWebsocketsIntegrationLogicalId(
        event.functionName
      );

      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);
      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [websocketsIntegrationLogicalId]: {
          Type: 'AWS::ApiGatewayV2::Integration',
          Properties: {
            ApiId: this.provider.getApiGatewayWebsocketApiId(),
            IntegrationType: 'AWS_PROXY',
            IntegrationUri: {
              'Fn::Join': [
                '',
                [
                  'arn:',
                  { Ref: 'AWS::Partition' },
                  ':apigateway:',
                  { Ref: 'AWS::Region' },
                  ':lambda:path/2015-03-31/functions/',
                  { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },
                  '/invocations',
                ],
              ],
            },
          },
        },
      });
    });

    return BbPromise.resolve();
  },
};
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  compilePermissions() {
    this.validated.events.forEach(event => {
      const websocketApiId = this.provider.getApiGatewayWebsocketApiId();
      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);

      const websocketsPermissionLogicalId = this.provider.naming.getLambdaWebsocketsPermissionLogicalId(
        event.functionName
      );

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [websocketsPermissionLogicalId]: {
          Type: 'AWS::Lambda::Permission',
          DependsOn:
            websocketApiId.Ref !== undefined
              ? [websocketApiId.Ref, lambdaLogicalId]
              : [lambdaLogicalId],
          Properties: {
            FunctionName: {
              'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
          },
        },
      });

      if (event.authorizer) {
        const websocketsAuthorizerPermissionLogicalId = this.provider.naming.getLambdaWebsocketsPermissionLogicalId(
          event.authorizer.name
        );

        const authorizerPermissionTemplate = {
          [websocketsAuthorizerPermissionLogicalId]: {
            Type: 'AWS::Lambda::Permission',
            DependsOn: websocketApiId.Ref !== undefined ? [websocketApiId.Ref] : [],
            Properties: {
              Action: 'lambda:InvokeFunction',
              Principal: 'apigateway.amazonaws.com',
            },
          },
        };

        if (event.authorizer.permission.includes(':')) {
          authorizerPermissionTemplate[
            websocketsAuthorizerPermissionLogicalId
          ].Properties.FunctionName = event.authorizer.permission;
        } else {
          authorizerPermissionTemplate[
            websocketsAuthorizerPermissionLogicalId
          ].Properties.FunctionName = {
            'Fn::GetAtt': [event.authorizer.permission, 'Arn'],
          };

          authorizerPermissionTemplate[websocketsAuthorizerPermissionLogicalId].DependsOn.push(
            event.authorizer.permission
          );
        }

        _.merge(
          this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
          authorizerPermissionTemplate
        );
      }
    });

    return BbPromise.resolve();
  },
};
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  compileAuthorizers() {
    this.validated.events.forEach(event => {
      if (!event.authorizer) {
        return;
      }
      const websocketsAuthorizerLogicalId = this.provider.naming.getWebsocketsAuthorizerLogicalId(
        event.authorizer.name
      );

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [websocketsAuthorizerLogicalId]: {
          Type: 'AWS::ApiGatewayV2::Authorizer',
          Properties: {
            ApiId: this.provider.getApiGatewayWebsocketApiId(),
            Name: event.authorizer.name,
            AuthorizerType: 'REQUEST',
            AuthorizerUri: event.authorizer.uri,
            IdentitySource: event.authorizer.identitySource,
          },
        },
      });
    });

    return BbPromise.resolve();
  },
};

~~~

#### 7. bash

~~~
cd lib/plugins/aws/package/compile/events/; cat alb/lib/permissions.js alb/lib/targetGroups.js; sed -n 15,200p cloudWatchEvent/index.js; cat eventBridge/index.js; sed -n 60,200p schedule/index.js
~~~

**Result 7**

~~~
exit code 0, 0.2s
'use strict';

const _ = require('lodash');

module.exports = {
  compilePermissions() {
    this.validated.events.forEach(event => {
      const { functionName, albId, multiValueHeaders } = event;

      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
      const albPermissionLogicalId = this.provider.naming.getLambdaAlbPermissionLogicalId(
        functionName
      );
      const registerTargetPermissionLogicalId = this.provider.naming.getLambdaRegisterTargetPermissionLogicalId(
        functionName
      );
      const targetGroupLogicalId = this.provider.naming.getAlbTargetGroupLogicalId(
        functionName,
        albId,
        multiValueHeaders
      );

      const albInvokePermission = {
        Type: 'AWS::Lambda::Permission',
        Properties: {
          FunctionName: {
            'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
          },
          Action: 'lambda:InvokeFunction',
          Principal: 'elasticloadbalancing.amazonaws.com',
        },
      };

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [albPermissionLogicalId]: _.merge({}, albInvokePermission, {
          Properties: {
            SourceArn: {
              Ref: targetGroupLogicalId,
            },
          },
        }),
        [registerTargetPermissionLogicalId]: albInvokePermission,
      });
    });
  },
};
'use strict';

module.exports = {
  compileTargetGroups() {
    this.validated.events.forEach(event => {
      const { functionName, albId, multiValueHeaders = false } = event;

      const targetGroupLogicalId = this.provider.naming.getAlbTargetGroupLogicalId(
        functionName,
        albId,
        multiValueHeaders
      );
      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
      const registerTargetPermissionLogicalId = this.provider.naming.getLambdaRegisterTargetPermissionLogicalId(
        functionName
      );

      const TargetGroup = {
        Type: 'AWS::ElasticLoadBalancingV2::TargetGroup',
        Properties: {
          TargetType: 'lambda',
          Targets: [
            {
              Id: {
                'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
              },
            },
          ],
          Name: this.provider.naming.getAlbTargetGroupName(functionName, albId, multiValueHeaders),
          Tags: [
            {
              Key: 'Name',
              Value: this.provider.naming.getAlbTargetGroupNameTagValue(functionName, albId),
            },
          ],
          TargetGroupAttributes: [
            {
              Key: 'lambda.multi_value_headers.enabled',
              Value: multiValueHeaders,
            },
          ],
        },
        DependsOn: [registerTargetPermissionLogicalId],
      };
      Object.assign(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [targetGroupLogicalId]: TargetGroup,
      });
    });
  },
};
  compileCloudWatchEventEvents() {
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);
      let cloudWatchEventNumberInFunction = 0;

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.cloudwatchEvent) {
            cloudWatchEventNumberInFunction++;
            let EventPattern;
            let State;
            let Input;
            let InputPath;
            let InputTransformer;
            let Description;
            let Name;

            if (typeof event.cloudwatchEvent === 'object') {
              if (!event.cloudwatchEvent.event) {
                const errorMessage = [
                  `Missing "event" property for cloudwatch event in function ${functionName}`,
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              EventPattern = JSON.stringify(event.cloudwatchEvent.event);
              State = 'ENABLED';
              if (event.cloudwatchEvent.enabled === false) {
                State = 'DISABLED';
              }
              Input = event.cloudwatchEvent.input;
              InputPath = event.cloudwatchEvent.inputPath;
              InputTransformer = event.cloudwatchEvent.inputTransformer;
              Description = event.cloudwatchEvent.description;
              Name = event.cloudwatchEvent.name;

              const inputOptions = [Input, InputPath, InputTransformer].filter(i => i);
              if (inputOptions.length > 1) {
                const errorMessage = [
                  'You can only set one of input, inputPath, or inputTransformer ',
                  'properties at the same time for cloudwatch events. ',
                  'Please check the AWS docs for more info',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              if (Input && typeof Input === 'object') {
                Input = JSON.stringify(Input);
              }
              if (Input && typeof Input === 'string') {
                // escape quotes to favor JSON.parse
                Input = Input.replace(/\"/g, '\\"'); // eslint-disable-line
              }
              if (InputTransformer) {
                InputTransformer = this.formatInputTransformer(InputTransformer);
              }
            } else {
              const errorMessage = [
                `CloudWatch event of function "${functionName}" is not an object`,
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const cloudWatchLogicalId = this.provider.naming.getCloudWatchEventLogicalId(
              functionName,
              cloudWatchEventNumberInFunct
...[5243 characters omitted]...
can only set one of input, inputPath, or inputTransformer ',
                  'properties for eventBridge events.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              if (InputTransformer) {
                const config = Object.assign({}, InputTransformer);
                InputTransformer = {};
                if (!config.inputTemplate) {
                  throw new this.serverless.classes.Error(
                    'The inputTemplate key is required when specifying an ' +
                      'inputTransformer for an eventBridge event'
                  );
                }
                InputTransformer.InputTemplate = config.inputTemplate;
                if (config.inputPathsMap) {
                  InputTransformer.InputPathsMap = config.inputPathsMap;
                }
              }

              const customEventBridge = {
                [customEventBridgeResourceLogicalId]: {
                  Type: 'Custom::EventBridge',
                  Version: 1.0,
                  DependsOn: [eventFunctionLogicalId, customResourceFunctionLogicalId],
                  Properties: {
                    ServiceToken: {
                      'Fn::GetAtt': [customResourceFunctionLogicalId, 'Arn'],
                    },
                    FunctionName,
                    EventBridgeConfig: {
                      RuleName,
                      EventBus,
                      Schedule,
                      Pattern,
                      Input,
                      InputPath,
                      InputTransformer,
                    },
                  },
                },
              };

              _.merge(compiledCloudFormationTemplate.Resources, customEventBridge);

              let eventBusResource;
              let ruleResource = {
                'Fn::Join': [
                  ':',
                  [
                    'arn',
                    { Ref: 'AWS::Partition' },
                    'events',
                    { Ref: 'AWS::Region' },
                    { Ref: 'AWS::AccountId' },
                    `rule/${RuleName}`,
                  ],
                ],
              };
              if (EventBus) {
                let eventBusName = EventBus;
                if (EventBus.startsWith('arn')) {
                  eventBusName = EventBus.slice(EventBus.indexOf('/') + 1);
                }
                eventBusResource = {
                  'Fn::Join': [
                    ':',
                    [
                      'arn',
                      { Ref: 'AWS::Partition' },
                      'events',
                      { Ref: 'AWS::Region' },
                      { Ref: 'AWS::AccountId' },
                      `event-bus/${eventBusName}`,
                    ],
                  ],
                };
                ruleResource = {
                  'Fn::Join': [
                    ':',
                    [
                      'arn',
                      { Ref: 'AWS::Partition' },
                      'events',
                      { Ref: 'AWS::Region' },
                      { Ref: 'AWS::AccountId' },
                      `rule/${eventBusName}/${RuleName}`,
                    ],
                  ],
                };
                iamRoleStatements.push({
                  Effect: 'Allow',
                  Resource: eventBusResource,
                  Action: ['events:CreateEventBus', 'events:DeleteEventBus'],
                });
              }

              iamRoleStatements.push({
                Effect: 'Allow',
                Resource: ruleResource,
                Action: [
                  'events:PutRule',
                  'events:RemoveTargets',
                  'events:PutTargets',
                  'events:DeleteRule',
                ],
              });
            } else {
              const errorMessage = [
                `Event Bridge event of function "${functionName}" is not an object`,
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }
          }
        });
      }

      if (funcUsesEventBridge) {
        iamRoleStatements.push({
          Effect: 'Allow',
          Resource: {
            'Fn::Join': [
              ':',
              [
                'arn',
                { Ref: 'AWS::Partition' },
                'lambda',
                { Ref: 'AWS::Region' },
                { Ref: 'AWS::AccountId' },
                'function',
                FunctionName,
              ],
            ],
          },
          Action: ['lambda:AddPermission', 'lambda:RemovePermission'],
        });
      }
    });

    if (iamRoleStatements.length) {
      return addCustomResourceToService(this.provider, 'eventBridge', iamRoleStatements);
    }

    return null;
  }
}

module.exports = AwsCompileEventBridgeEvents;

              const inputOptions = [Input, InputPath, InputTransformer].filter(i => i);
              if (inputOptions.length > 1) {
                const errorMessage = [
                  'You can only set one of input, inputPath, or inputTransformer ',
                  'properties at the same time for schedule events. ',
                  'Please check the AWS docs for more info',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              if (Input && typeof Input === 'object') {
                if (_.has(Input, 'body') && typeof Input.body === 'string') {
                  try {
                    Input.body = JSON.parse(Input.body);
                  } catch (error) {
                    const errorMessage = [
                      'The body of the schedule event associated with',
                      ` ${functionName} was passed as a string`,
                      ' but it failed to parse to a JSON object.',
                      ' Please check the docs for more info.',
                    ].join('');
                    throw new this.serverless.classes.Error(errorMessage);
                  }
                }
                Input = JSON.stringify(Input);
              }
              if (Input && typeof Input === 'string') {
                // escape quotes to favor JSON.parse
                Input = Input.replace(/\"/g, '\\"'); // eslint-disable-line
              }
              if (InputTransformer) {
                InputTransformer = this.formatInputTransformer(InputTransformer);
              }
            } else if (this.validateScheduleSyntax(event.schedule)) {
              ScheduleExpression = event.schedule;
              State = 'ENABLED';
            } else {
              const errorMessage = this.buildValidationErrorMessage(functionName);
              throw new this.serverless.classes.Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const scheduleLogicalId = this.provider.naming.getScheduleLogicalId(
              functionName,
              scheduleNumberInFunction
            );
            const lambdaPermissionLogicalId = this.provider.naming.getLambdaSchedulePermissionLogicalId(
              functionName,
              scheduleNumberInFunction
            );
            const scheduleId = this.provider.naming.getScheduleId(functionName);

            const scheduleTemplate = `
              {
                "Type": "AWS::Events::Rule",
                "Properties": {
                  "ScheduleExpression": "${ScheduleExpression}",
                  "State": "${State}",
                  ${Name ? `"Name": "${Name}",` : ''}
                  ${Description ? `"Description": "${Description}",` : ''}
                  "Targets": [{
                    ${Input ? `"Input": "${Input}",` : ''}
                    ${InputPath ? `"InputPath": "${InputPath}",` : ''}
                    ${InputTransformer ? `"InputTransformer": ${InputTransformer},` : ''}
                    "Arn": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                    "Id": "${scheduleId}"
                  }]
                }
              }
            `;

            const permissionTemplate = `
              {
                "Type": "AWS::Lambda::Permission",
                "Properties": {
                  "FunctionName": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                  "Action": "lambda:InvokeFunction",
                  "Principal": "events.amazonaws.com",
                  "SourceArn": { "Fn::GetAtt": ["${scheduleLogicalId}", "Arn"] }
                }
              }
            `;

            const newScheduleObject = {
              [scheduleLogicalId]: JSON.parse(scheduleTemplate),
            };

            const newPermissionObject = {
              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newScheduleObject,
              newPermissionObject
            );
          }
        });
      }
    });
  }

  validateScheduleSyntax(input) {
    return (
      typeof input === 'string' && (rateSyntaxPattern.test(input) || cronSyntaxPattern.test(input))
    );
  }

  formatInputTransformer(inputTransformer) {
    if (!inputTransformer.inputTemplate) {
      throw new this.serverless.classes.Error(
        'The inputTemplate key is required when specifying an ' +
          'inputTransformer for a schedule event'
      );
    }
    const cfmOutput = {
      // InputTemplate is required
      InputTemplate: inputTransformer.inputTemplate,
    };
    // InputPathsMap is optional
    if (inputTransformer.inputPathsMap) {
      cfmOutput.InputPathsMap = inputTransformer.inputPathsMap;
    }
    return JSON.stringify(cfmOutput);
  }
}

module.exports = AwsCompileScheduledEvents;

~~~

#### 8. bash

~~~
cd lib/plugins/aws/package/compile/events/; sed -n 20,110p alexaSmartHome/index.js;  sed -n 40,120p alexaSkill/index.js; cat cognitoUserPool/index.js
~~~

**Result 8**

~~~
exit code 0, 0.2s
      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.alexaSmartHome) {
            alexaSmartHomeNumberInFunction++;
            let EventSourceToken;
            let Action;

            if (typeof event.alexaSmartHome === 'object') {
              if (!event.alexaSmartHome.appId) {
                const errorMessage = [
                  `Missing "appId" property for alexaSmartHome event in function ${functionName}`,
                  ' The correct syntax is: appId: amzn1.ask.skill.xxxx-xxxx',
                  ' OR an object with "appId" property.',
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }
              EventSourceToken = event.alexaSmartHome.appId;
              Action =
                event.alexaSmartHome.enabled !== false
                  ? 'lambda:InvokeFunction'
                  : 'lambda:DisableInvokeFunction';
            } else if (typeof event.alexaSmartHome === 'string') {
              EventSourceToken = event.alexaSmartHome;
              Action = 'lambda:InvokeFunction';
            } else {
              const errorMessage = [
                `Alexa Smart Home event of function "${functionName}" is not an object or string.`,
                ' The correct syntax is: alexaSmartHome.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }
            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);

            const permissionTemplate = {
              Type: 'AWS::Lambda::Permission',
              Properties: {
                FunctionName: {
                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
                },
                Action: Action.replace(/\\n|\\r/g, ''),
                Principal: 'alexa-connectedhome.amazon.com',
                EventSourceToken: EventSourceToken.replace(/\\n|\\r/g, ''),
              },
            };

            const lambdaPermissionLogicalId = this.provider.naming.getLambdaAlexaSmartHomePermissionLogicalId(
              functionName,
              alexaSmartHomeNumberInFunction
            );

            const permissionCloudFormationResource = {
              [lambdaPermissionLogicalId]: permissionTemplate,
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              permissionCloudFormationResource
            );
          }
        });
      }
    });
  }
}

module.exports = AwsCompileAlexaSmartHomeEvents;
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }
              appId = event.alexaSkill.appId;
              // Parameter `enabled` is optional, hence the explicit non-equal check for false.
              enabled = event.alexaSkill.enabled !== false;
            } else {
              const errorMessage = [
                `Alexa Skill event of function "${functionName}" is not an object or string.`,
                ' The correct syntax is: alexaSkill.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }
            alexaSkillNumberInFunction++;

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);

            const permissionTemplate = {
              Type: 'AWS::Lambda::Permission',
              Properties: {
                FunctionName: {
                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
                },
                Action: enabled ? 'lambda:InvokeFunction' : 'lambda:DisableInvokeFunction',
                Principal: 'alexa-appkit.amazon.com',
              },
            };

            if (appId) {
              permissionTemplate.Properties.EventSourceToken = appId.replace(/\\n|\\r/g, '');
            }

            const lambdaPermissionLogicalId = this.provider.naming.getLambdaAlexaSkillPermissionLogicalId(
              functionName,
              alexaSkillNumberInFunction
            );

            const permissionCloudForamtionResource = {
              [lambdaPermissionLogicalId]: permissionTemplate,
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              permissionCloudForamtionResource
            );
          }
        });
      }
    });
  }
}

module.exports = AwsCompileAlexaSkillEvents;
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const { addCustomResourceToService } = require('../../../../customResources');

const validTriggerSources = [
  'PreSignUp',
  'PostConfirmation',
  'PreAuthentication',
  'PostAuthentication',
  'PreTokenGeneration',
  'CustomMessage',
  'DefineAuthChallenge',
  'CreateAuthChallenge',
  'VerifyAuthChallengeResponse',
  'UserMigration',
];

class AwsCompileCognitoUserPoolEvents {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'package:compileEvents': () => {
        return BbPromise.bind(this)
          .then(this.newCognitoUserPools)
          .then(this.existingCognitoUserPools);
      },
      'after:package:finalize': this.mergeWithCustomResources.bind(this),
    };
  }

  newCognitoUserPools() {
    const { service } = this.serverless;
    service.getAllFunctions().forEach(functionName => {
      const functionObj = service.getFunction(functionName);
      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.cognitoUserPool) {
            // return immediately if it's an existing Cognito User Pool ev
...[2797 characters omitted]...
 { Resources } = compiledCloudFormationTemplate;
    const iamRoleStatements = [];
    let usesExistingCognitoUserPool = false;

    // used to keep track of the custom resources created for each Cognito User Pool
    const poolResources = {};

    service.getAllFunctions().forEach(functionName => {
      let numEventsForFunc = 0;
      let currentPoolName = null;
      let funcUsesExistingCognitoUserPool = false;
      const functionObj = service.getFunction(functionName);
      const FunctionName = functionObj.name;

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.cognitoUserPool && event.cognitoUserPool.existing) {
            numEventsForFunc++;
            const { pool, trigger } = event.cognitoUserPool;
            usesExistingCognitoUserPool = funcUsesExistingCognitoUserPool = true;

            if (!currentPoolName) {
              currentPoolName = pool;
            }
            if (pool !== currentPoolName) {
              const errorMessage = [
                'Only one Cognito User Pool can be configured per function.',
                ` In "${FunctionName}" you're attempting to configure "${currentPoolName}" and "${pool}" at the same time.`,
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const eventFunctionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const customResourceFunctionLogicalId = this.provider.naming.getCustomResourceCognitoUserPoolHandlerFunctionLogicalId();
            const customPoolResourceLogicalId = this.provider.naming.getCustomResourceCognitoUserPoolResourceLogicalId(
              functionName
            );

            // store how often the custom Cognito User Pool resource is used
            if (poolResources[pool]) {
              poolResources[pool] = _.union(poolResources[pool], [customPoolResourceLogicalId]);
            } else {
              Object.assign(poolResources, {
                [pool]: [customPoolResourceLogicalId],
              });
            }

            let customCognitoUserPoolResource;
            if (numEventsForFunc === 1) {
              customCognitoUserPoolResource = {
                [customPoolResourceLogicalId]: {
                  Type: 'Custom::CognitoUserPool',
                  Version: 1.0,
                  DependsOn: [eventFunctionLogicalId, customResourceFunctionLogicalId],
                  Properties: {
                    ServiceToken: {
                      'Fn::GetAtt': [customResourceFunctionLogicalId, 'Arn'],
                    },
                    FunctionName,
                    UserPoolName: pool,
                    UserPoolConfigs: [
                      {
                        Trigger: trigger,
                      },
                    ],
                  },
                },
              };

              iamRoleStatements.push({
                Effect: 'Allow',
                Resource: '*',
                Action: [
                  'cognito-idp:ListUserPools',
                  'cognito-idp:DescribeUserPool',
                  'cognito-idp:UpdateUserPool',
                ],
              });
            } else {
              Resources[customPoolResourceLogicalId].Properties.UserPoolConfigs.push({
                Trigger: trigger,
              });
            }

            _.merge(Resources, customCognitoUserPoolResource);
          }
        });
      }

      if (funcUsesExistingCognitoUserPool) {
        iamRoleStatements.push({
          Effect: 'Allow',
          Resource: {
            'Fn::Sub': `arn:\${AWS::Partition}:lambda:*:*:function:${FunctionName}`,
          },
          Action: ['lambda:AddPermission', 'lambda:RemovePermission'],
        });
      }
    });

    if (usesExistingCognitoUserPool) {
      iamRoleStatements.push({
        Effect: 'Allow',
        Resource: {
          'Fn::Sub': 'arn:${AWS::Partition}:iam::*:role/*',
        },
        Action: ['iam:PassRole'],
      });
    }

    // check if we need to add DependsOn clauses in case more than 1
    // custom resources are created for one Cognito User Pool (to avoid race conditions)
    if (Object.keys(poolResources).length > 0) {
      Object.keys(poolResources).forEach(pool => {
        const resources = poolResources[pool];
        if (resources.length > 1) {
          resources.forEach((currResourceLogicalId, idx) => {
            if (idx > 0) {
              const prevResourceLogicalId = resources[idx - 1];
              Resources[currResourceLogicalId].DependsOn.push(prevResourceLogicalId);
            }
          });
        }
      });
    }

    if (iamRoleStatements.length) {
      return addCustomResourceToService(this.provider, 'cognitoUserPool', iamRoleStatements);
    }

    return null;
  }

  findUserPoolsAndFunctions() {
    const userPools = [];
    const cognitoUserPoolTriggerFunctions = [];

    // Iterate through all functions declared in `serverless.yml`
    _.forEach(this.serverless.service.getAllFunctions(), functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
        _.forEach(functionObj.events, event => {
          if (event.cognitoUserPool) {
            if (event.cognitoUserPool.existing) return;
            // Check event definition for `cognitoUserPool` object
            if (typeof event.cognitoUserPool === 'object') {
              // Check `cognitoUserPool` object has required properties
              if (!event.cognitoUserPool.pool || !event.cognitoUserPool.trigger) {
                throw new this.serverless.classes.Error(
                  [
                    `Cognito User Pool event of function "${functionName}" is not an object.`,
                    'The correct syntax is an object with the "pool" and "trigger" properties.',
                    'Please check the docs for more info.',
                  ].join(' ')
                );
              }

              // Check `cognitoUserPool` trigger is valid
              if (!_.includes(validTriggerSources, event.cognitoUserPool.trigger)) {
                throw new this.serverless.classes.Error(
                  [
                    'Cognito User Pool trigger source is invalid, must be one of:',
                    `${validTriggerSources.join(', ')}.`,
                    'Please check the docs for more info.',
                  ].join(' ')
                );
              }

              // Save trigger functions so we can use them to generate
              // IAM permissions later
              cognitoUserPoolTriggerFunctions.push({
                functionName,
                poolName: event.cognitoUserPool.pool,
                triggerSource: event.cognitoUserPool.trigger,
              });

              // Save user pools so we can use them to generate
              // CloudFormation resources later
              userPools.push(event.cognitoUserPool.pool);
            } else {
              throw new this.serverless.classes.Error(
                [
                  `Cognito User Pool event of function "${functionName}" is not an object.`,
                  'The correct syntax is an object with the "pool" and "trigger" properties.',
                  'Please check the docs for more info.',
                ].join(' ')
              );
            }
          }
        });
      }
    });

    return { cognitoUserPoolTriggerFunctions, userPools };
  }

  generateTemplateForPool(poolName, currentPoolTriggerFunctions) {
    const lambdaConfig = _.reduce(
      currentPoolTriggerFunctions,
      (result, value) => {
        const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(value.functionName);

        // Return a new object to avoid lint errors
        return Object.assign({}, result, {
          [value.triggerSource]: {
            'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
          },
        });
      },
      {}
    );

    const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(poolName);

    // Attach `DependsOn` for any relevant Lambdas
    const DependsOn = _.map(currentPoolTriggerFunctions, value =>
      this.provider.naming.getLambdaLogicalId(value.functionName)
    );

    return {
      [userPoolLogicalId]: {
        Type: 'AWS::Cognito::UserPool',
        Properties: {
          UserPoolName: poolName,
          LambdaConfig: lambdaConfig,
        },
        DependsOn,
      },
    };
  }

  mergeWithCustomResources() {
    const result = this.findUserPoolsAndFunctions();
    const cognitoUserPoolTriggerFunctions = result.cognitoUserPoolTriggerFunctions;
    const userPools = result.userPools;

    _.forEach(userPools, poolName => {
      const currentPoolTriggerFunctions = _.filter(cognitoUserPoolTriggerFunctions, { poolName });
      const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(poolName);

      // If overrides exist in `Resources`, merge them in
      if (_.has(this.serverless.service.resources, userPoolLogicalId)) {
        const customUserPool = this.serverless.service.resources[userPoolLogicalId];
        const generatedUserPool = this.generateTemplateForPool(
          poolName,
          currentPoolTriggerFunctions
        )[userPoolLogicalId];

        // Merge `DependsOn` clauses
        const customUserPoolDependsOn = _.get(customUserPool, 'DependsOn', []);
        const DependsOn = generatedUserPool.DependsOn.concat(customUserPoolDependsOn);

        // Merge default and custom resources, and `DependsOn` clause
        const mergedTemplate = Object.assign({}, _.merge(generatedUserPool, customUserPool), {
          DependsOn,
        });

        // Merge resource back into `Resources`
        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
          [userPoolLogicalId]: mergedTemplate,
        });
      }
    });
  }
}

module.exports = AwsCompileCognitoUserPoolEvents;

~~~

#### 9. bash

~~~
cd lib/plugins/aws/package/compile/events/; sed -n 20,260p stream/index.js;  sed -n 20,160p sqs/index.js; sed -n 30,130p iot/index.js; sed -n 55,150p cloudWatchLog/index.js
~~~

**Result 9**

~~~
exit code 0, 0.2s
        const dynamodbStreamStatement = {
          Effect: 'Allow',
          Action: [
            'dynamodb:GetRecords',
            'dynamodb:GetShardIterator',
            'dynamodb:DescribeStream',
            'dynamodb:ListStreams',
          ],
          Resource: [],
        };
        const kinesisStreamStatement = {
          Effect: 'Allow',
          Action: [
            'kinesis:GetRecords',
            'kinesis:GetShardIterator',
            'kinesis:DescribeStream',
            'kinesis:ListStreams',
          ],
          Resource: [],
        };

        functionObj.events.forEach(event => {
          if (event.stream) {
            let EventSourceArn;
            let BatchSize = 10;
            let ParallelizationFactor;
            let StartingPosition = 'TRIM_HORIZON';
            let Enabled = 'True';

            // TODO validate arn syntax
            if (typeof event.stream === 'object') {
              if (!event.stream.arn) {
                const errorMessage = [
                  `Missing "arn" property for stream event in function "${functionName}"`,
                  ' The correct syntax is: stream: <StreamArn>',
                  ' OR an object with an "arn" property.',
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }
              if (typeof event.stream.arn !== 'string') {
                // for dynamic arns (GetAtt/ImportValue)
                if (!event.stream.type) {
                  const errorMessage = [
                    `Missing "type" property for stream event in function "${functionName}"`,
                    ' If the "arn" property on a stream is a complex type (such as Fn::GetAtt)',
                    ' then a "type" must be provided for the stream, either "kinesis" or,',
                    ' "dynamodb". Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes.Error(errorMessage);
                }
                if (
                  Object.keys(event.stream.arn).length !== 1 ||
                  !(
                    _.has(event.stream.arn, 'Fn::ImportValue') ||
                    _.has(event.stream.arn, 'Fn::GetAtt') ||
                    (_.has(event.stream.arn, 'Ref') &&
                      _.has(this.serverless.service.resources.Parameters, event.stream.arn.Ref)) ||
                    _.has(event.stream.arn, 'Fn::Join')
                  )
                ) {
                  const errorMessage = [
                    `Bad dynamic ARN property on stream event in function "${functionName}"`,
                    ' If you use a dynamic "arn" (such as with Fn::GetAtt, Fn::Join, Ref',
                    ' or Fn::ImportValue) there must only be one key (either Fn::GetAtt, Fn::Join, Ref',
                    ' or Fn::ImportValue) in the arn object. Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes.Error(errorMessage);
                }
              }
              EventSourceArn = event.stream.arn;
              BatchSize = event.stream.batchSize || BatchSize;
              if (event.stream.parallelizationFactor) {
                ParallelizationFactor = event.stream.parallelizationFactor;
              }
              StartingPosition = event.stream.startingPosition || StartingPosition;
              if (typeof event.stream.enabled !== 'undefined') {
                Enabled = event.stream.enabled ? 'True' : 'False';
              }
            } else if (typeof event.stream === 'string') {
              EventSourceArn = event.stream;
            } else {
              const errorMessage = [
                `Stream event of function "${functionName}" is not an object nor a string`,
                ' The correct syntax is: stream: <StreamArn>',
                ' OR an object with an "arn" property.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const streamType = event.stream.type || EventSourceArn.split(':')[2];
            const streamName = (function() {
              if (EventSourceArn['Fn::GetAtt']) {
                return EventSourceArn['Fn::GetAtt'][0];
              } else if (EventSourceArn['Fn::ImportValue']) {
                return EventSourceArn['Fn::ImportValue'];
              } else if (EventSourceArn.Ref) {
                return EventSourceArn.Ref;
              } else if (EventSourceArn['Fn::Join']) {
                // [0] is the used delimiter, [1] is the array with values
                const name = EventSourceArn['Fn::Join'][1].slice(-1).pop();
                if (name.split('/').length) {
                  return name.split('/').pop();
                }
                return name;
              }
              return EventSourceArn.split('/')[1];
            })();

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const streamLogicalId = this.provider.naming.getStreamLogicalId(
              functionName,
              streamType,
              streamName
            );

            const funcRole = functionObj.role || this.serverless.service.provider.role;
            let dependsOn = 'IamRoleLambdaExecution';
            if (funcRole) {
              if (
                // check whether the custom role is an ARN
                typeof funcRole === 'string' &&
                funcRole.indexOf(':') !== -1
              ) {
                dependsOn = [];
              } else if (
                // otherwise, check if we have an in-service reference to a role ARN
                typeof funcRole === 'object' &&
                'Fn::GetAtt' in funcRole &&
                Array.isArray(funcRole['Fn::GetAtt']) &&
                funcRole['Fn::GetAtt'].length === 2 &&
...[6262 characters omitted]...
ues
                return EventSourceArn['Fn::Join'][1].slice(-1).pop();
              }
              return EventSourceArn.split(':').pop();
            })();

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const queueLogicalId = this.provider.naming.getQueueLogicalId(functionName, queueName);

            const funcRole = functionObj.role || this.serverless.service.provider.role;
            let dependsOn = '"IamRoleLambdaExecution"';
            if (funcRole) {
              if (
                // check whether the custom role is an ARN
                typeof funcRole === 'string' &&
                funcRole.indexOf(':') !== -1
              ) {
                dependsOn = '[]';
              } else if (
                // otherwise, check if we have an in-service reference to a role ARN
                typeof funcRole === 'object' &&
                'Fn::GetAtt' in funcRole &&
                Array.isArray(funcRole['Fn::GetAtt']) &&
                funcRole['Fn::GetAtt'].length === 2 &&
                typeof funcRole['Fn::GetAtt'][0] === 'string' &&
                typeof funcRole['Fn::GetAtt'][1] === 'string' &&
                funcRole['Fn::GetAtt'][1] === 'Arn'
              ) {
                dependsOn = `"${funcRole['Fn::GetAtt'][0]}"`;
              } else if (
                // otherwise, check if we have an import
                typeof funcRole === 'object' &&
                'Fn::ImportValue' in funcRole
              ) {
                dependsOn = '[]';
              } else if (typeof funcRole === 'string') {
                dependsOn = `"${funcRole}"`;
              }
            }
            const sqsTemplate = `
              {
                "Type": "AWS::Lambda::EventSourceMapping",
                "DependsOn": ${dependsOn},
                "Properties": {
                  "BatchSize": ${BatchSize},
                  "EventSourceArn": ${JSON.stringify(EventSourceArn)},
                  "FunctionName": {
                    "Fn::GetAtt": [
                      "${lambdaLogicalId}",
                      "Arn"
                    ]
                  },
                  "Enabled": "${Enabled}"
                }
              }
            `;

            // add event source ARNs to PolicyDocument statements
            sqsStatement.Resource.push(EventSourceArn);

            const newSQSObject = {
              [queueLogicalId]: JSON.parse(sqsTemplate),
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newSQSObject
            );
          }
        });

        // update the PolicyDocument statements (if default policy is used)
        if (
          this.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .IamRoleLambdaExecution
        ) {
            if (typeof event.iot === 'object') {
              RuleName = event.iot.name;
              AwsIotSqlVersion = event.iot.sqlVersion;
              Description = event.iot.description;
              RuleDisabled = false;
              if (event.iot.enabled === false) {
                RuleDisabled = true;
              }
              Sql = event.iot.sql;
            } else {
              const errorMessage = [
                `IoT event of function "${functionName}" is not an object`,
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const iotLogicalId = this.provider.naming.getIotLogicalId(
              functionName,
              iotNumberInFunction
            );
            const lambdaPermissionLogicalId = this.provider.naming.getLambdaIotPermissionLogicalId(
              functionName,
              iotNumberInFunction
            );
            const iotTemplate = `
              {
                "Type": "AWS::IoT::TopicRule",
                "Properties": {
                  ${RuleName ? `"RuleName": "${RuleName.replace(/\r?\n/g, '')}",` : ''}
                  "TopicRulePayload": {
                    ${
                      AwsIotSqlVersion
                        ? `"AwsIotSqlVersion":
                      "${AwsIotSqlVersion.replace(/\r?\n/g, '')}",`
                        : ''
                    }
                    ${Description ? `"Description": "${Description.replace(/\r?\n/g, '')}",` : ''}
                    "RuleDisabled": "${RuleDisabled}",
                    "Sql": "${Sql.replace(/\r?\n/g, '')}",
                    "Actions": [
                      {
                        "Lambda": {
                          "FunctionArn": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] }
                        }
                      }
                    ]
                  }
                }
              }
            `;

            const permissionTemplate = `
              {
                "Type": "AWS::Lambda::Permission",
                "Properties": {
                  "FunctionName": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                  "Action": "lambda:InvokeFunction",
                  "Principal": "iot.amazonaws.com",
                  "SourceArn": { "Fn::Join": ["",
                    [
                      "arn:",
                      { "Ref": "AWS::Partition" },
                      ":iot:",
                      { "Ref": "AWS::Region" },
                      ":",
                      { "Ref": "AWS::AccountId" },
                      ":rule/",
                      { "Ref": "${iotLogicalId}"}
                    ]
                  ] }
                }
              }
            `;

            const newIotObject = {
              [iotLogicalId]: JSON.parse(iotTemplate),
            };

            const newPermissionObject = {
              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newIotObject,
              newPermissionObject
            );
          }
        });
      }
    });
  }
}
module.exports = AwsCompileIoTEvents;
            } else {
              const errorMessage = [
                `cloudwatchLog event of function "${functionName}" is not an object or a string`,
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            if (_.indexOf(logGroupNames, LogGroupName) !== -1) {
              const errorMessage = [
                `"${LogGroupName}" logGroup for cloudwatchLog event is duplicated.`,
                ' This property can only be set once per CloudFormation stack.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }
            logGroupNames.push(LogGroupName);
            logGroupNamesThisFunction.push(LogGroupName);

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const cloudWatchLogLogicalId = this.provider.naming.getCloudWatchLogLogicalId(
              functionName,
              cloudWatchLogNumberInFunction
            );
            const lambdaPermissionLogicalId = this.provider.naming.getLambdaCloudWatchLogPermissionLogicalId(
              functionName
            );

            // unescape quotes once when the first quote is detected escaped
            const idxFirstSlash = FilterPattern.indexOf('\\');
            const idxFirstQuote = FilterPattern.indexOf('"');
            if (idxFirstSlash >= 0 && idxFirstQuote >= 0 && idxFirstQuote > idxFirstSlash) {
              FilterPattern = FilterPattern.replace(/\\("|\\|')/g, (match, g) => g);
            }

            const cloudWatchLogRuleTemplate = `
              {
                "Type": "AWS::Logs::SubscriptionFilter",
                "DependsOn": "${lambdaPermissionLogicalId}",
                "Properties": {
                  "LogGroupName": "${LogGroupName}",
                  "FilterPattern": ${JSON.stringify(FilterPattern)},
                  "DestinationArn": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] }
                }
              }
            `;

            const commonSuffixOfLogGroupName = this.longestCommonSuffix(logGroupNamesThisFunction);

            const permissionTemplate = `
            {
              "Type": "AWS::Lambda::Permission",
              "Properties": {
                "FunctionName": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                "Action": "lambda:InvokeFunction",
                "Principal": {
                  "Fn::Join": [ "", [
                  "logs.",
                  { "Ref": "AWS::Region" },
                  ".amazonaws.com"
                  ] ]
                },
                "SourceArn": {
                  "Fn::Join": [ "", [
                  "arn:",
                  { "Ref": "AWS::Partition" },
                  ":logs:",
                  { "Ref": "AWS::Region" },
                  ":",
                  { "Ref": "AWS::AccountId" },
                  ":log-group:",
                  "${commonSuffixOfLogGroupName}",
                  ":*"
                  ] ]
                }
              }
            }
          `;

            const newCloudWatchLogRuleObject = {
              [cloudWatchLogLogicalId]: JSON.parse(cloudWatchLogRuleTemplate),
            };

            const newPermissionObject = {
              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newCloudWatchLogRuleObject,
              newPermissionObject
            );
          }
        });
      }
    });
  }

~~~

#### 10. bash

~~~
cd lib/plugins/aws/package/compile/events/; cat s3/index.js sns/index.js
~~~

**Result 10**

~~~
exit code 0, 0.1s
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const { addCustomResourceToService } = require('../../../../customResources');

class AwsCompileS3Events {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'package:compileEvents': () => {
        return BbPromise.bind(this)
          .then(this.newS3Buckets)
          .then(this.existingS3Buckets);
      },
    };
  }

  newS3Buckets() {
    const bucketsLambdaConfigurations = {};
    const s3EnabledFunctions = [];
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.s3) {
            // return immediately if it's an existing S3 event since we treat them differently
            if (event.s3.existing) return null;

            let bucketName;
            let notificationEvent = 's3:ObjectCreated:*';
            let filter = {};

            if (typeof event.s3 === 'object') {
              if (!event.s3.bucket) {
                const errorMessage = [
                  `Missing "bucket" property for s3 event in function ${functionName}.`,
                  ' The correct syntax is: s3: bucketName OR an object with "bucket" property.',
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }
              bucketName = event.s3.bucket;
              if (event.s3.event) {
                notificationEvent = event.s3.event;
              }
              if (event.s3.rules) {
                if (!_.isArray(event.s3.rules)) {
                  const errorMessage = [
                    `S3 filter rules of function ${functionName} is not an array`,
                    ' The correct syntax is: rules: [{ Name: Value }]',
                    ' Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes.Error(errorMessage);
                }
                const rules = [];
                event.s3.rules.forEach(rule => {
                  if (!_.isPlainObject(rule)) {
                    const errorMessage = [
                      `S3 filter rule ${rule} of function ${functionName} is not an object`,
                      ' The correct syntax is: { Name: Value }',
                      ' Please check the docs for more info.',
                    ].join('');
                    throw new this.serverless.classes.Error(errorMessage);
                  }
                  const name = Object.keys(rule)[0];
                  const value = rule[name];
                  rules.push({ Name: name, Value: value });
                });
                filter = { Filter: { S3Key: { Rules: rules } } };
              }
            } else if (typeof event.s3 === 'string') {
              bucketName = event.s3;
            } else {
              const errorMessage = [
                `S3 event of function ${functionName} is not an object nor a string.`,
                ' The correct syntax is: s3: bucketName OR an object with "bucket" property.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);

            // check if the bucket already defined
            // in another S3 event in the service
            if (bucketsLambdaConfigurations[bucketName]) {
              let newLambdaConfiguration = {
                Event: notificationEvent,
                Function: {
                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
                },
              };

              // Assign 'filter' if not empty
              newLambdaConfiguration = _.assign(newLambdaConfiguration, filter);
              bucketsLambdaConfigurations[bucketName].push(newLambdaConfiguration);
            } else {
              bucketsLambdaConfigurations[bucketName] = [
                {
                  Event: notificationEvent,
                  Function: {
                    'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
                  },
                },
              ];
              // Assign 'filter' if not empty
              bucketsLambdaConfigurations[bucketName][0] = _.assign(
                bucketsLambdaConfigurations[bucketName][0],
                filter
              );
            }
            const s3EnabledFunction = { functionName, bucketName };
            s3EnabledFunctions.push(s3EnabledFunction);
          }

          return null;
        });
      }
    });

    // iterate over all buckets to be created
    // and compile them to CF resources
    _.forEach(bucketsLambdaConfigurations, (bucketLambdaConfiguration, bucketName) => {
      const bucketTemplate = {
        Type: 'AWS::S3::Bucket',
        Properties: {
          BucketName: bucketName,
          NotificationConfiguration: {
            LambdaConfigurations: bucketLambdaConfiguration,
          },
        },
        DependsOn: [],
      };

      // create the DependsOn properties for the buckets permissions (which are created later on)
      const dependsOnToCreate = s3EnabledFunctions.filter(func => func.bucketName === bucketName);

      _.forEach(dependsOnToCreate, item => {
        const lambdaPermissionLogicalId = this.provider.naming.getLambdaS3PermissionLogicalId(
          item.functionName,
          item.bucketName
        );

        bucketTemplate.DependsOn.push(lambdaPermissionLogicalId);
      });

      const bucketLogicalId = this.provider.naming.getBucketLogicalId(bucketName);
      const bucketCFResource = {
        [bucketLogicalId]: bucketTemplate,

...[4951 characters omitted]...
tification', 's3:GetBucketNotification'],
              });
            } else {
              Resources[customS3ResourceLogicalId].Properties.BucketConfigs.push({
                Event: notificationEvent,
                Rules: rules,
              });
            }

            _.merge(Resources, customS3Resource);
          }
        });
      }

      if (funcUsesExistingS3Bucket) {
        iamRoleStatements.push({
          Effect: 'Allow',
          Resource: {
            'Fn::Join': [
              ':',
              [
                'arn',
                { Ref: 'AWS::Partition' },
                'lambda',
                { Ref: 'AWS::Region' },
                { Ref: 'AWS::AccountId' },
                'function',
                FunctionName,
              ],
            ],
          },
          Action: ['lambda:AddPermission', 'lambda:RemovePermission'],
        });
      }
    });

    // check if we need to add DependsOn clauses in case more than 1
    // custom resources are created for one bucket (to avoid race conditions)
    if (Object.keys(bucketResources).length > 0) {
      Object.keys(bucketResources).forEach(bucket => {
        const resources = bucketResources[bucket];
        if (resources.length > 1) {
          resources.forEach((currResourceLogicalId, idx) => {
            if (idx > 0) {
              const prevResourceLogicalId = resources[idx - 1];
              Resources[currResourceLogicalId].DependsOn.push(prevResourceLogicalId);
            }
          });
        }
      });
    }

    if (iamRoleStatements.length) {
      return addCustomResourceToService(this.provider, 's3', iamRoleStatements);
    }

    return null;
  }
}

module.exports = AwsCompileS3Events;
'use strict';

const _ = require('lodash');

class AwsCompileSNSEvents {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
    this.options = options;
    this.hooks = {
      'package:compileEvents': this.compileSNSEvents.bind(this),
    };
  }

  invalidPropertyErrorMessage(functionName, property) {
    return [
      `Missing or invalid ${property} property for sns event`,
      ` in function "${functionName}"`,
      ' The correct syntax is: sns: topic-name-or-arn',
      ' OR an object with ',
      ' arn and topicName OR',
      ' topicName and displayName.',
      ' Please check the docs for more info.',
    ].join('');
  }

  isValidStackImport(variable) {
    if (Object.keys(variable).length !== 1) {
      return false;
    }
    if (
      _.has(variable, 'Fn::ImportValue') &&
      (_.has(variable, 'Fn::ImportValue.Fn::GetAtt') || _.has(variable, 'Fn::ImportValue.Ref'))
    ) {
      return false;
    }
    const intrinsicFunctions = ['Fn::ImportValue', 'Ref', 'Fn::GetAtt', 'Fn::Sub', 'Fn::Join'];
    return !!_.find(intrinsicFunctions, func => _.has(variable, func));
  }

  compileSNSEvents() {
    const template = this.serverless.service.provider.compiledCloudFormationTemplate;

    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.sns) {
            let topicArn;
            let topicName;
            let region;
            let displayName = '';
            if (typeof event.sns === 'object') {
              if (event.sns.arn) {
                topicArn = event.sns.arn;
                if (typeof topicArn === 'object') {
                  if (!this.isValidStackImport(topicArn)) {
                    throw new this.serverless.classes.Error(
                      this.invalidPropertyErrorMessage(functionName, 'arn')
                    );
                  }
                } else if (typeof topicArn === 'string') {
                  if (topicArn.indexOf('arn:') === 0) {
                    // NOTE: we need to process the topic ARN that way due to lacking
                    // support of regex lookbehind in Node.js 6.
                    // Once Node.js 6 support is dropped we can change this to:
                    // `const splitArn = topicArn.split(/(?<!:):(?!:)/);`
                    const splitArn = topicArn
                      .replace(/::/g, '@@')
                      .split(':')
                      .map(s => s.replace(/@@/g, '::'));
                    topicName = splitArn[splitArn.length - 1];
                    if (splitArn[3] !== this.options.region) {
                      region = splitArn[3];
                    }
                  } else {
                    throw new this.serverless.classes.Error(
                      this.invalidPropertyErrorMessage(functionName, 'arn')
                    );
                  }
                } else {
                  throw new this.serverless.classes.Error(
                    this.invalidPropertyErrorMessage(functionName, 'arn')
                  );
                }
                topicName = event.sns.topicName || topicName;
                if (!topicName || typeof topicName !== 'string') {
                  throw new this.serverless.classes.Error(
                    this.invalidPropertyErrorMessage(functionName, 'topicName')
                  );
                }
              } else {
                ['topicName', 'displayName'].forEach(property => {
                  if (typeof event.sns[property] === 'string') {
                    return;
                  }
                  throw new this.serverless.classes.Error(
                    this.invalidPropertyErrorMessage(functionName, property)
                  );
                });
                displayName = event.sns.displayName;
                topicName = event.sns.topicName;
              }
            } else if (typeof event.sns === 'string') {
              if (event.sns.indexOf('arn:') === 0) {
                topicArn = event.sns;
                const splitArn = topicArn.split(':');
                topicName = splitArn[splitArn.length - 1];
              } else {
                topicName = event.sns;
              }
            } else {
              const errorMessage = [
                `SNS event of function ${functionName} is not an object nor a string`,
                ' The correct syntax is: sns: topic-name-or-arn',
                ' OR an object with ',
                ' arn and topicName OR',
                ' topicName and displayName.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);

            const endpoint = {
              'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
            };

            const subscriptionLogicalId = this.provider.naming.getLambdaSnsSubscriptionLogicalId(
              functionName,
              topicName
            );

            if (topicArn) {
              _.merge(template.Resources, {
                [subscriptionLogicalId]: {
                  Type: 'AWS::SNS::Subscription',
                  Properties: {
                    TopicArn: topicArn,
                    Protocol: 'lambda',
                    Endpoint: endpoint,
                    FilterPolicy: event.sns.filterPolicy,
                    Region: region,
                  },
                },
              });
            } else {
              topicArn = {
                'Fn::Join': [
                  '',
                  [
                    'arn:',
                    { Ref: 'AWS::Partition' },
                    ':sns:',
                    { Ref: 'AWS::Region' },
                    ':',
                    { Ref: 'AWS::AccountId' },
                    ':',
                    topicName,
                  ],
                ],
              };

              const topicLogicalId = this.provider.naming.getTopicLogicalId(topicName);

              const subscription = {
                Endpoint: endpoint,
                Protocol: 'lambda',
              };

              if (!(topicLogicalId in template.Resources)) {
                _.merge(template.Resources, {
                  [topicLogicalId]: {
                    Type: 'AWS::SNS::Topic',
                    Properties: {
                      TopicName: topicName,
                      DisplayName: displayName,
                    },
                  },
                });
              }

              if (event.sns.filterPolicy) {
                _.merge(template.Resources, {
                  [subscriptionLogicalId]: {
                    Type: 'AWS::SNS::Subscription',
                    Properties: _.merge(subscription, {
                      TopicArn: {
                        Ref: topicLogicalId,
                      },
                      FilterPolicy: event.sns.filterPolicy,
                    }),
                  },
                });
              } else {
                if (!template.Resources[topicLogicalId].Properties.Subscription) {
                  template.Resources[topicLogicalId].Properties.Subscription = [];
                }
                template.Resources[topicLogicalId].Properties.Subscription.push(subscription);
              }
            }

            const lambdaPermissionLogicalId = this.provider.naming.getLambdaSnsPermissionLogicalId(
              functionName,
              topicName
            );

            _.merge(template.Resources, {
              [lambdaPermissionLogicalId]: {
                Type: 'AWS::Lambda::Permission',
                Properties: {
                  FunctionName: endpoint,
                  Action: 'lambda:InvokeFunction',
                  Principal: 'sns.amazonaws.com',
                  SourceArn: topicArn,
                },
              },
            });
          }
        });
      }
    });
  }
}

module.exports = AwsCompileSNSEvents;

~~~

#### 11. bash

~~~
cd lib/plugins/aws/customResources; ls -R . | grep -v node_modules | head -60; cat resources/utils.js resources/*/handler.js resources/*/lib/permissions.js
~~~

**Result 11**

~~~
exit code 0, 0.2s
.:
generateZip.js
index.js
index.test.js
resources

./resources:
README.md
apiGatewayCloudWatchRole
cognitoUserPool
eventBridge
package.json
s3
utils.js
utils.test.js

./resources/apiGatewayCloudWatchRole:
handler.js

./resources/cognitoUserPool:
handler.js
lib

./resources/cognitoUserPool/lib:
permissions.js
userPool.js

./resources/eventBridge:
handler.js
lib

./resources/eventBridge/lib:
eventBridge.js
permissions.js
utils.js

./resources/s3:
handler.js
lib

./resources/s3/lib:
bucket.js
permissions.js
'use strict';

const https = require('https');
const url = require('url');

const logger = console;

function response(event, context, status, data = {}, err) {
  const reason = err ? err.message : '';
  const { StackId, RequestId, LogicalResourceId, PhysicalResourceId, ResponseURL } = event;

  const body = JSON.stringify({
    StackId,
    RequestId,
    LogicalResourceId,
    PhysicalResourceId,
    Status: status,
    Reason: reason && `${reason} See details in CloudWatch Log: ${context.logStreamName}`,
    Data: data,
  });

  logger.log(body);

  const parsedUrl = url.parse(ResponseURL);
  const options = {
    hostname: parsedUrl.hostname,
    port: 443,
    path: parsedUrl.path,
    method: 'PUT',
    headers: {
      'Content-Type': '',
      'Content-Length': body.length,
    },
  };

  return new Promise((resolve, reject) => {
    const request = https.request(options, resp => {
      logger.log(`STATUS: ${resp.statusCode}`);
      logger.log(`HEADERS: ${JSON.stringify(resp.headers)}`);
      return resolve(data);
    });

    request.on('error', error => {
      logger.log(`sendResponse Error:\n${error}`);
      return reject(error);
    });

    request.on('end', () => {
      logger.log('end');
      return resolve();
    });

    request.write(body);
    request.end();
  });
}

function getLambdaArn(partition, region, accountId, functionName) {
  return `arn:${partition}:lambda:${region}:${accountId}:function:${functionName}`;
}

function getEnvironment(context) {
  const arn = context.invokedFunctionArn.match(
    /^arn:(aws[\w-]*).*:lambda:([\w+-]{2,}\d+):(\d+):function:(.*)$/
  );

  return {
    LambdaArn: arn[0],
    Partition: arn[1],
    Region: arn[2],
    AccountId: arn[3],
    LambdaName: arn[4],
  };
}

function handlerWrapper(handler, PhysicalResourceId) {
  return (event, context, callback) => {
    // extend the `event` object to include the PhysicalResourceId
    event = Object.assign({}, event, { PhysicalResourceId });
    return Promise.resolve(handler(event, context, callback))
      .then(
        result => response(event, context, 'SUCCESS', result),
        error => response(event, context, 'FAILED', {}, error)
      )
      .then(result => callback(null, result), callback);
  };
}

function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

module.exports = {
  logger,
  response,
  getEnvironment,
  getLambdaArn,
  handlerWrapper,
  wait,
};
'use strict';

const ApiGateway = require('aws-sdk/clients/apigateway');
const Iam = require('aws-sdk/clients/iam');
const { getEnvironment, handlerWrapper, wait } = require('../utils');

function handler(event, context) {
  if (event.RequestType === 'Create') {
    return create(event, context);
  } else if (event.RequestType === 'Update') {
    return update(event, context);
  } else if (event.RequestType === 'Delete') {
    return remove(event, context);
  }
  throw new Error(`Unhandled RequestType ${event.RequestType}`);
}

async function create(event, context) {
  const { RoleArn } = event.ResourceProperties;
  const { Partition: partition, AccountId: accountId, Region: region } = getEnvironment(context);

  const apiGateway = new ApiGateway({ region });
  const assignedRoleArn = (await apiGateway.getAccount().promise()).cloudwatchRoleArn;

  let roleArn = `arn:${partition}:iam::${accountId}:role/serverlessApiGatewayCloudWatchRole`;
  if (RoleArn) {
    // if there's a roleArn in the Resource Properties, just re-use it here
    roleArn = RoleArn;
  } else {
    // Create an own API Gateway role if the roleArn was not set via Resource Properties
    const apiGatewayPushToCloudWatchLogsPolicyArn = `arn:${partition}:iam::aws:policy/service-role/AmazonAPIGatewayPushToCloudWatchLogs`;

    const roleName = roleArn.slice(roleArn.lastIndexOf('/') + 1);

    const iam = new Iam();

    const attachedPolicies = await (async () => {
      try {
        return (await iam.listAttachedRolePolicies({ RoleName: roleName }).promise())
          .AttachedPolicies;
      } catch (error) {
        if (error.code === 'NoSuchEntity') {
          // Role doesn't exist yet, create;
          await iam
            .createRole({
              AssumeRolePolicyDocument: JSON.stringify({
                Version: '2012-10-17',
                Statement: [
                  {
                    Effect: 'Allow',
                    Principal: {
                      Service: ['apigateway.amazonaws.com'],
                    },
                    Action: ['sts:AssumeRole'],
                  },
                ],
              }),
              Path: '/',
              RoleName: roleName,
            })
            .promise();
          return [];
        }
        throw error;
      }
    })();

    if (
      !attachedPolicies.some(policy => policy.PolicyArn === apiGatewayPushToCloudWatchLogsPolicyArn)
    ) {
      await iam
        .attachRolePolicy({
          PolicyArn: apiGatewayPushToCloudWatchLogsPolicyArn,
          RoleName: roleName,
        })
        .promise();
    }
  }

  // there's nothing to do if the role is the same
  if (roleArn === assignedRoleArn) return null;

  const updateAccount = async (counter = 1) => {
    try {
      await apiGateway
        .updateAccount({
          patchOperations: [
            {
              op: 'replace',
              path: '/cloudwatchRoleArn',
              value: roleArn,
            },
          ],
        })
        .promise();
    } catch (error) {

...[2376 characters omitted]...
Id } = getEnvironment(context);
  const { FunctionName, UserPoolName } = event.ResourceProperties;

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return removePermission({
    functionName: FunctionName,
    userPoolName: UserPoolName,
    region: Region,
  }).then(() =>
    removeConfiguration({
      lambdaArn,
      userPoolName: UserPoolName,
      region: Region,
    })
  );
}

module.exports = {
  handler: handlerWrapper(handler, 'CustomResourceExistingCognitoUserPool'),
};
'use strict';

const { addPermission, removePermission } = require('./lib/permissions');
const {
  createEventBus,
  deleteEventBus,
  updateRuleConfiguration,
  updateTargetConfiguration,
  removeRuleConfiguration,
  removeTargetConfiguration,
} = require('./lib/eventBridge');
const { getEnvironment, getLambdaArn, handlerWrapper } = require('../utils');

function handler(event, context) {
  if (event.RequestType === 'Create') {
    return create(event, context);
  } else if (event.RequestType === 'Update') {
    return update(event, context);
  } else if (event.RequestType === 'Delete') {
    return remove(event, context);
  }
  throw new Error(`Unhandled RequestType ${event.RequestType}`);
}

function create(event, context) {
  const { FunctionName, EventBridgeConfig } = event.ResourceProperties;
  const { Partition, Region, AccountId } = getEnvironment(context);

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return addPermission({
    functionName: FunctionName,
    partition: Partition,
    region: Region,
    accountId: AccountId,
    eventBus: EventBridgeConfig.EventBus,
    ruleName: EventBridgeConfig.RuleName,
  })
    .then(() =>
      createEventBus({
        region: Region,
        eventBus: EventBridgeConfig.EventBus,
      })
    )
    .then(() =>
      updateRuleConfiguration({
        region: Region,
        ruleName: EventBridgeConfig.RuleName,
        eventBus: EventBridgeConfig.EventBus,
        pattern: EventBridgeConfig.Pattern,
        schedule: EventBridgeConfig.Schedule,
      })
    )
    .then(() =>
      updateTargetConfiguration({
        lambdaArn,
        region: Region,
        ruleName: EventBridgeConfig.RuleName,
        eventBus: EventBridgeConfig.EventBus,
        input: EventBridgeConfig.Input,
        inputPath: EventBridgeConfig.InputPath,
        inputTransformer: EventBridgeConfig.InputTransformer,
      })
    );
}

function update(event, context) {
  const { Partition, Region, AccountId } = getEnvironment(context);
  const { FunctionName, EventBridgeConfig } = event.ResourceProperties;

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return updateRuleConfiguration({
    region: Region,
    ruleName: EventBridgeConfig.RuleName,
    eventBus: EventBridgeConfig.EventBus,
    pattern: EventBridgeConfig.Pattern,
    schedule: EventBridgeConfig.Schedule,
  }).then(() =>
    updateTargetConfiguration({
      lambdaArn,
      region: Region,
      functionName: FunctionName,
      ruleName: EventBridgeConfig.RuleName,
      eventBus: EventBridgeConfig.EventBus,
      input: EventBridgeConfig.Input,
      inputPath: EventBridgeConfig.InputPath,
      inputTransformer: EventBridgeConfig.InputTransformer,
    })
  );
}

function remove(event, context) {
  const { Region } = getEnvironment(context);
  const { FunctionName, EventBridgeConfig } = event.ResourceProperties;

  return removePermission({
    functionName: FunctionName,
    region: Region,
    ruleName: EventBridgeConfig.RuleName,
  })
    .then(() =>
      removeTargetConfiguration({
        ruleName: EventBridgeConfig.RuleName,
        eventBus: EventBridgeConfig.EventBus,
        region: Region,
      })
    )
    .then(() =>
      removeRuleConfiguration({
        ruleName: EventBridgeConfig.RuleName,
        eventBus: EventBridgeConfig.EventBus,
        region: Region,
      })
    )
    .then(() =>
      deleteEventBus({
        eventBus: EventBridgeConfig.EventBus,
        region: Region,
      })
    );
}

module.exports = {
  handler: handlerWrapper(handler, 'CustomResourceEventBridge'),
};
'use strict';

const { addPermission, removePermission } = require('./lib/permissions');
const { updateConfiguration, removeConfiguration } = require('./lib/bucket');
const { getEnvironment, getLambdaArn, handlerWrapper } = require('../utils');

function handler(event, context) {
  if (event.RequestType === 'Create') {
    return create(event, context);
  } else if (event.RequestType === 'Update') {
    return update(event, context);
  } else if (event.RequestType === 'Delete') {
    return remove(event, context);
  }
  throw new Error(`Unhandled RequestType ${event.RequestType}`);
}

function create(event, context) {
  const { Partition, Region, AccountId } = getEnvironment(context);
  const { FunctionName, BucketName, BucketConfigs } = event.ResourceProperties;

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return addPermission({
    functionName: FunctionName,
    bucketName: BucketName,
    partition: Partition,
    region: Region,
  }).then(() =>
    updateConfiguration({
      lambdaArn,
      region: Region,
      functionName: FunctionName,
      bucketName: BucketName,
      bucketConfigs: BucketConfigs,
    })
  );
}

function update(event, context) {
  const { Partition, Region, AccountId } = getEnvironment(context);
  const { FunctionName, BucketName, BucketConfigs } = event.ResourceProperties;

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return updateConfiguration({
    lambdaArn,
    region: Region,
    functionName: FunctionName,
    bucketName: BucketName,
    bucketConfigs: BucketConfigs,
  });
}

function remove(event, context) {
  const { Region } = getEnvironment(context);
  const { FunctionName, BucketName } = event.ResourceProperties;

  return removePermission({
    functionName: FunctionName,
    bucketName: BucketName,
    region: Region,
  }).then(() =>
    removeConfiguration({
      region: Region,
      functionName: FunctionName,
      bucketName: BucketName,
    })
  );
}

module.exports = {
  handler: handlerWrapper(handler, 'CustomResourceExistingS3'),
};
'use strict';

const Lambda = require('aws-sdk/clients/lambda');

function getStatementId(functionName, userPoolName) {
  const normalizedUserPoolName = userPoolName.toLowerCase().replace(/[.:*\s]/g, '');
  const id = `${functionName}-${normalizedUserPoolName}`;
  if (id.length < 100) {
    return id;
  }
  return id.substring(0, 100);
}

function addPermission(config) {
  const { functionName, userPoolName, partition, region, accountId, userPoolId } = config;
  const lambda = new Lambda({ region });
  const params = {
    Action: 'lambda:InvokeFunction',
    FunctionName: functionName,
    Principal: 'cognito-idp.amazonaws.com',
    StatementId: getStatementId(functionName, userPoolName),
    SourceArn: `arn:${partition}:cognito-idp:${region}:${accountId}:userpool/${userPoolId}`,
  };
  return lambda.addPermission(params).promise();
}

function removePermission(config) {
  const { functionName, userPoolName, region } = config;
  const lambda = new Lambda({ region });
  const params = {
    FunctionName: functionName,
    StatementId: getStatementId(functionName, userPoolName),
  };
  return lambda.removePermission(params).promise();
}

module.exports = {
  getStatementId,
  addPermission,
  removePermission,
};
'use strict';

const AWS = require('aws-sdk');
const { getEventBusName } = require('./utils');

function getStatementId(functionName, ruleName) {
  const normalizedRuleName = ruleName.toLowerCase().replace(/[.:*]/g, '');
  const id = `${functionName}-${normalizedRuleName}`;
  if (id.length < 100) {
    return id;
  }
  return id.substring(0, 100);
}

function addPermission(config) {
  const { functionName, partition, region, accountId, eventBus, ruleName } = config;
  const lambda = new AWS.Lambda({ region });
  let SourceArn = `arn:${partition}:events:${region}:${accountId}:rule/${ruleName}`;
  if (eventBus) {
    const eventBusName = getEventBusName(eventBus);
    SourceArn = `arn:${partition}:events:${region}:${accountId}:rule/${eventBusName}/${ruleName}`;
  }
  const params = {
    Action: 'lambda:InvokeFunction',
    FunctionName: functionName,
    Principal: 'events.amazonaws.com',
    StatementId: getStatementId(functionName, ruleName),
    SourceArn,
  };
  return lambda.addPermission(params).promise();
}

function removePermission(config) {
  const { functionName, region, ruleName } = config;
  const lambda = new AWS.Lambda({ region });
  const params = {
    FunctionName: functionName,
    StatementId: getStatementId(functionName, ruleName),
  };
  return lambda.removePermission(params).promise();
}

module.exports = {
  getStatementId,
  addPermission,
  removePermission,
};
'use strict';

const AWS = require('aws-sdk');

function getStatementId(functionName, bucketName) {
  const normalizedBucketName = bucketName.replace(/[.:*]/g, '');
  const id = `${functionName}-${normalizedBucketName}`;
  if (id.length < 100) {
    return id;
  }
  return id.substring(0, 100);
}

function addPermission(config) {
  const { functionName, bucketName, partition, region } = config;
  const lambda = new AWS.Lambda({ region });
  const payload = {
    Action: 'lambda:InvokeFunction',
    FunctionName: functionName,
    Principal: 's3.amazonaws.com',
    StatementId: getStatementId(functionName, bucketName),
    SourceArn: `arn:${partition}:s3:::${bucketName}`,
  };
  return lambda.addPermission(payload).promise();
}

function removePermission(config) {
  const { functionName, bucketName, region } = config;
  const lambda = new AWS.Lambda({ region });
  const payload = {
    FunctionName: functionName,
    StatementId: getStatementId(functionName, bucketName),
  };
  return lambda.removePermission(payload).promise();
}

module.exports = {
  getStatementId,
  addPermission,
  removePermission,
};

~~~

#### 12. bash

~~~
cat lib/plugins/aws/customResources/resources/*/lib/{bucket,userPool,eventBridge}.js; cat lib/plugins/aws/customResources/index.js; grep -n "" lib/plugins/aws/lib/naming.js | sed -n 455,560p; sed -n 425,470p lib/plugins/aws/package/compile/functions/index.js
~~~

**Result 12**

~~~
exit code 0, 0.2s
'use strict';

const crypto = require('crypto');
const AWS = require('aws-sdk');

function generateId(functionName, bucketConfig) {
  const md5 = crypto
    .createHash('md5')
    .update(JSON.stringify(bucketConfig))
    .digest('hex');
  return `${functionName}-${md5}`;
}

function createFilter(config) {
  const rules = config.Rules;
  if (rules && rules.length) {
    const FilterRules = rules.map(rule => {
      const key = Object.keys(rule)[0];
      const Name = key.toLowerCase();
      const Value = rule[key];
      return {
        Name,
        Value,
      };
    });
    return {
      Key: {
        FilterRules,
      },
    };
  }
  return undefined;
}

function getConfiguration(config) {
  const { bucketName, region } = config;
  const s3 = new AWS.S3({ region });
  const Bucket = bucketName;
  const payload = {
    Bucket,
  };
  return s3
    .getBucketNotificationConfiguration(payload)
    .promise()
    .then(data => data);
}

function updateConfiguration(config) {
  const { lambdaArn, functionName, bucketName, bucketConfigs, region } = config;
  const s3 = new AWS.S3({ region });
  const Bucket = bucketName;

  return getConfiguration(config).then(NotificationConfiguration => {
    // remove configurations for this specific function
    NotificationConfiguration.LambdaFunctionConfigurations = NotificationConfiguration.LambdaFunctionConfigurations.filter(
      conf => !conf.Id.startsWith(functionName)
    );

    // add the events to the existing NotificationConfiguration
    bucketConfigs.forEach(bucketConfig => {
      const Events = [bucketConfig.Event];
      const LambdaFunctionArn = lambdaArn;
      const Id = generateId(functionName, bucketConfig);
      const Filter = createFilter(bucketConfig);
      NotificationConfiguration.LambdaFunctionConfigurations.push({
        Events,
        LambdaFunctionArn,
        Filter,
        Id,
      });
    });

    const payload = {
      Bucket,
      NotificationConfiguration,
    };
    return s3.putBucketNotificationConfiguration(payload).promise();
  });
}

function removeConfiguration(config) {
  const { functionName, bucketName, region } = config;
  const s3 = new AWS.S3({ region });
  const Bucket = bucketName;

  return getConfiguration(config).then(NotificationConfiguration => {
    // remove configurations for this specific function
    NotificationConfiguration.LambdaFunctionConfigurations = NotificationConfiguration.LambdaFunctionConfigurations.filter(
      conf => !conf.Id.startsWith(functionName)
    );

    const payload = {
      Bucket,
      NotificationConfiguration,
    };
    return s3.putBucketNotificationConfiguration(payload).promise();
  });
}

module.exports = {
  updateConfiguration,
  removeConfiguration,
};
'use strict';

const CognitoIdentityServiceProvider = require('aws-sdk/clients/cognitoidentityserviceprovider');

function getUpdateConfigFromCurrentSetup(currentSetup) {
  const updatedConfig = Object.assign({}, currentSetup);
  delete updatedConfig.Id;
  delete updatedConfig.Name;
  delete updatedConfig.Status;
  delete updatedConfig.LastModifiedDate;
  delete updatedConfig.CreationDate;
  delete updatedConfig.SchemaAttributes;
  delete updatedConfig.AliasAttributes;
  delete updatedConfig.UsernameAttributes;
  delete updatedConfig.EstimatedNumberOfUsers;
  delete updatedConfig.SmsConfigurationFailure;
  delete updatedConfig.EmailConfigurationFailure;
  delete updatedConfig.Domain;
  delete updatedConfig.CustomDomain;
  delete updatedConfig.Arn;
  // necessary reassignments
  updatedConfig.Policies.PasswordPolicy.TemporaryPasswordValidityDays =
    updatedConfig.AdminCreateUserConfig.UnusedAccountValidityDays;
  delete updatedConfig.AdminCreateUserConfig.UnusedAccountValidityDays;
  return updatedConfig;
}

function findUserPoolByName(config) {
  const { userPoolName, region } = config;
  const cognito = new CognitoIdentityServiceProvider({ region });

  const params = {
    MaxResults: 60,
  };

  function recursiveFind(nextToken) {
    if (nextToken) params.NextToken = nextToken;
    return cognito
      .listUserPools(params)
      .promise()
      .then(result => {
        const matches = result.UserPools.filter(pool => pool.Name === userPoolName);
        if (matches.length) {
          return matches.shift();
        }
        if (result.NextToken) return recursiveFind(result.NextToken);
        return null;
      });
  }

  return recursiveFind();
}

function getConfiguration(config) {
  const { region } = config;
  const cognito = new CognitoIdentityServiceProvider({ region });

  return findUserPoolByName(config).then(userPool =>
    cognito
      .describeUserPool({
        UserPoolId: userPool.Id,
      })
      .promise()
  );
}

function updateConfiguration(config) {
  const { lambdaArn, userPoolConfigs, region } = config;
  const cognito = new CognitoIdentityServiceProvider({ region });

  return getConfiguration(config).then(res => {
    const UserPoolId = res.UserPool.Id;
    let { LambdaConfig } = res.UserPool;
    // remove configurations for this specific function
    LambdaConfig = Object.keys(LambdaConfig).reduce((accum, key) => {
      if (LambdaConfig[key] === lambdaArn) delete accum[key];
      return accum;
    }, LambdaConfig);

    userPoolConfigs.forEach(poolConfig => {
      LambdaConfig[poolConfig.Trigger] = lambdaArn;
    });

    const updatedConfig = getUpdateConfigFromCurrentSetup(res.UserPool);
    Object.assign(updatedConfig, {
      UserPoolId,
      LambdaConfig,
    });

    return cognito.updateUserPool(updatedConfig).promise();
  });
}

function removeConfiguration(config) {
  const { lambdaArn, region } = config;
  const cognito = new CognitoIdentityServiceProvider({ region });

  return getConfiguration(config).then(res => {
    const UserPoolId = res.UserPool.Id;
    let { LambdaConfig } = res.UserPool;
    // remove configurations for this specific function
    LambdaConfig = Object.keys(LambdaConfig).reduce((accum, key) => {
      if (LambdaCo
...[6450 characters omitted]...
ilePath);
    return fse.copyAsync(cachedZipFilePath, zipFilePath).then(() => {
      let S3Bucket = {
        Ref: awsProvider.naming.getDeploymentBucketLogicalId(),
      };
      if (serverless.service.package.deploymentBucket) {
        S3Bucket = serverless.service.package.deploymentBucket;
      }
      const s3Folder = serverless.service.package.artifactDirectoryName;
      const s3FileName = zipFileBasename;
      const S3Key = `${s3Folder}/${s3FileName}`;

      const cfnRoleArn = serverless.service.provider.cfnRole;

      if (!cfnRoleArn) {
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
          Resources[customResourcesRoleLogicalId] = customResourceRole;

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
              {
                Effect: 'Allow',
                Action: ['logs:PutLogEvents'],
                Resource: [
                  {
                    'Fn::Sub':
                      'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
                      `:log-group:${logGroupsPrefix}*:*:*`,
                  },
                ],
              }
            );
          }
        }
        const { Statement } = customResourceRole.Properties.Policies[0].PolicyDocument;
        iamRoleStatements.forEach(newStmt => {
          if (!Statement.find(existingStmt => existingStmt.Resource === newStmt.Resource)) {
            Statement.push(newStmt);
          }
        });
      }

      const customResourceFunction = {
        Type: 'AWS::Lambda::Function',
        Properties: {
          Code: {
            S3Bucket,
            S3Key,
          },
          FunctionName: absoluteFunctionName,
          Handler,
          MemorySize: 1024,
          Runtime: 'nodejs12.x',
          Timeout: 180,
        },
        DependsOn: [],
      };
      Resources[customResourceFunctionLogicalId] = customResourceFunction;

      if (cfnRoleArn) {
        customResourceFunction.Properties.Role = cfnRoleArn;
      } else {
        customResourceFunction.Properties.Role = {
          'Fn::GetAtt': [customResourcesRoleLogicalId, 'Arn'],
        };
        customResourceFunction.DependsOn.push(customResourcesRoleLogicalId);
      }

      if (shouldWriteLogs) {
        const customResourceLogGroupLogicalId = awsProvider.naming.getLogGroupLogicalId(
          functionName
        );
        customResourceFunction.DependsOn.push(customResourceLogGroupLogicalId);
        Object.assign(Resources, {
          [customResourceLogGroupLogicalId]: {
            Type: 'AWS::Logs::LogGroup',
            Properties: {
              LogGroupName: awsProvider.naming.getLogGroupName(absoluteFunctionName),
            },
          },
        });
      }
    });
  });
}

module.exports = {
  addCustomResourceToService,
};
455:    return `${this.getNormalizedFunctionName(functionName)}LambdaPermissionRegisterTarget`;
456:  },
457:
458:  // Custom Resources
459:  getCustomResourcesArtifactName() {
460:    return 'custom-resources.zip';
461:  },
462:  getCustomResourcesRoleLogicalId() {
463:    return 'IamRoleCustomResourcesLambdaExecution';
464:  },
465:  // S3
466:  getCustomResourceS3HandlerFunctionName() {
467:    return 'custom-resource-existing-s3';
468:  },
469:  getCustomResourceS3HandlerFunctionLogicalId() {
470:    return this.getLambdaLogicalId(
471:      `${this.getNormalizedFunctionName(this.getCustomResourceS3HandlerFunctionName())}`
472:    );
473:  },
474:  getCustomResourceS3ResourceLogicalId(functionName) {
475:    // NOTE: we have to keep the 1 at the end to ensure backwards compatibility
476:    // previously we've used an index to allow the creation of multiple custom S3 resources
477:    // we're now using one resource to handle multiple S3 event definitions
478:    return `${this.getNormalizedFunctionName(functionName)}CustomS31`;
479:  },
480:  // Cognito User Pool
481:  getCustomResourceCognitoUserPoolHandlerFunctionName() {
482:    return 'custom-resource-existing-cup';
483:  },
484:  getCustomResourceCognitoUserPoolHandlerFunctionLogicalId() {
485:    return this.getLambdaLogicalId(
486:      `${this.getNormalizedFunctionName(
487:        this.getCustomResourceCognitoUserPoolHandlerFunctionName()
488:      )}`
489:    );
490:  },
491:  getCustomResourceCognitoUserPoolResourceLogicalId(functionName) {
492:    // NOTE: we have to keep the 1 at the end to ensure backwards compatibility
493:    // previously we've used an index to allow the creation of multiple custom
494:    // Cognito User Pool resources
495:    // we're now using one resource to handle multiple Cognito User Pool event definitions
496:    return `${this.getNormalizedFunctionName(functionName)}CustomCognitoUserPool1`;
497:  },
498:  // Event Bridge
499:  getCustomResourceEventBridgeHandlerFunctionName() {
500:    return 'custom-resource-event-bridge';
501:  },
502:  getCustomResourceEventBridgeHandlerFunctionLogicalId() {
503:    return this.getLambdaLogicalId(
504:      `${this.getNormalizedFunctionName(this.getCustomResourceEventBridgeHandlerFunctionName())}`
505:    );
506:  },
507:  getCustomResourceEventBridgeResourceLogicalId(functionName, idx) {
508:    return `${this.getNormalizedFunctionName(functionName)}CustomEventBridge${idx}`;
509:  },
510:
511:  // API Gateway Account Logs Write Role
512:  getCustomResourceApiGatewayAccountCloudWatchRoleHandlerFunctionName() {
513:    return 'custom-resource-apigw-cw-role';
514:  },
515:  getCustomResourceApiGatewayAccountCloudWatchRoleHandlerFunctionLogicalId() {
516:    return this.getLambdaLogicalId(
517:      `${this.getNormalizedFunctionName(
518:        this.getCustomResourceApiGatewayAccountCloudWatchRoleHandlerFunctionName()
519:      )}`
520:    );
521:  },
522:  getCustomResourceApiGatewayAccountCloudWatchRoleResourceLogicalId() {
523:    return 'CustomApiGatewayAccountCloudWatchRole';
524:  },
525:
526:  // CloudFront
527:  getCloudFrontDistributionLogicalId() {
528:    return 'CloudFrontDistribution';
529:  },
530:  getCloudFrontDistributionDomainNameLogicalId() {
531:    return 'CloudFrontDistributionDomainName';
532:  },
533:  getLambdaAtEdgeInvokePermissionLogicalId(functionName) {
534:    return `${this.getLambdaLogicalId(functionName)}InvokePermission`;
535:  },
536:  getCloudFrontOriginId(functionName, path) {
537:    let originId = this.getNormalizedFunctionName(functionName);
538:    if (path) {
539:      originId = `${originId}${path}`;
540:    }
541:    return originId;
542:  },
543:};
      } else if (
        this.serverless.service.provider.layers &&
        _.isArray(this.serverless.service.provider.layers)
      ) {
        newFunction.Properties.Layers = this.serverless.service.provider.layers;
      }

      const functionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
      const newFunctionObject = {
        [functionLogicalId]: newFunction,
      };

      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        newFunctionObject
      );

      const versionFunction =
        functionObject.versionFunction != null
          ? functionObject.versionFunction
          : this.serverless.service.provider.versionFunctions;

      if (functionObject.provisionedConcurrency) {
        if (versionFunction) {
          const errorMessage = [
            'Sorry, at this point,provisioned conncurrency for ' +
              `${newFunction.Properties.FunctionName}\n`,
            'cannot be setup together with lambda versioning enabled.\n\n',
            'If you want to take advantage of provisioned concurrency, please turn off lambda versioning.\n\n',
            "We're working on improving that experience, stay tuned for upcoming updates.",
          ].join('');
          throw new this.serverless.classes.Error(errorMessage);
        }

        const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);

        if (!_.isInteger(provisionedConcurrency)) {
          throw new this.serverless.classes.Error(
            'You should use integer as provisionedConcurrency value on function: ' +
              `${newFunction.Properties.FunctionName}`
          );
        }

        this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          this.provider.naming.getLambdaOnlyVersionLogicalId(functionName)
        ] = {

~~~

#### 13. bash

~~~
cat lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js | head -150; grep -rn "getMethodIntegration\|getLambdaOnlyVersion\|targetAlias" lib | grep -v "integration.js"; sed -n 1,75p lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js; sed -n 25,60p lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js
~~~

**Result 13**

~~~
exit code 0, 0.3s
'use strict';

const _ = require('lodash');

const DEFAULT_COMMON_TEMPLATE = `
  #define( $loop )
    {
    #foreach($key in $map.keySet())
        #set( $k = $util.escapeJavaScript($key) )
        #set( $v = $util.escapeJavaScript($map.get($key)).replaceAll("\\\\'", "'") )
        "$k":
          "$v"
          #if( $foreach.hasNext ) , #end
    #end
    }
  #end

  {
    "body": $body,
    "method": "$context.httpMethod",
    "principalId": "$context.authorizer.principalId",
    "stage": "$context.stage",

    "cognitoPoolClaims" : {
       extraCognitoPoolClaims
       "sub": "$context.authorizer.claims.sub"
    },

    #set( $map = $context.authorizer )
    "enhancedAuthContext": $loop,

    #set( $map = $input.params().header )
    "headers": $loop,

    #set( $map = $input.params().querystring )
    "query": $loop,

    #set( $map = $input.params().path )
    "path": $loop,

    #set( $map = $context.identity )
    "identity": $loop,

    #set( $map = $stageVariables )
    "stageVariables": $loop,

    "requestPath": "$context.resourcePath"
  }
`;

module.exports = {
  getMethodIntegration(http, lambdaLogicalId) {
    const type = http.integration || 'AWS_PROXY';
    const integration = {
      IntegrationHttpMethod: 'POST',
      Type: type,
    };

    // Valid integrations are:
    // * `HTTP` for integrating with an HTTP back end,
    // * `AWS` for any AWS service endpoints,
    // * `MOCK` for testing without actually invoking the back end,
    // * `HTTP_PROXY` for integrating with the HTTP proxy integration, or
    // * `AWS_PROXY` for integrating with the Lambda proxy integration type (the default)
    if (type === 'AWS' || type === 'AWS_PROXY') {
      _.assign(integration, {
        Uri: {
          'Fn::Join': [
            '',
            [
              'arn:',
              { Ref: 'AWS::Partition' },
              ':apigateway:',
              { Ref: 'AWS::Region' },
              ':lambda:path/2015-03-31/functions/',
              { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },
              '/invocations',
            ],
          ],
        },
      });
    } else if (type === 'HTTP' || type === 'HTTP_PROXY') {
      _.assign(integration, {
        Uri: http.request && http.request.uri,
        IntegrationHttpMethod: _.toUpper((http.request && http.request.method) || http.method),
      });
      if (http.connectionType) {
        _.assign(integration, {
          ConnectionType: http.connectionType,
          ConnectionId: http.connectionId,
        });
      }
    } else if (type === 'MOCK') {
      // nothing to do but kept here for reference
    }

    if (type === 'AWS' || type === 'HTTP' || type === 'MOCK') {
      _.assign(integration, {
        PassthroughBehavior: http.request && http.request.passThrough,
        ContentHandling: http.request && http.request.contentHandling,
        RequestTemplates: this.getIntegrationRequestTemplates(http, type === 'AWS'),
        IntegrationResponses: this.getIntegrationResponses(http),
      });
    }
    if (
      ((type === 'AWS' || type === 'HTTP' || type === 'HTTP_PROXY') &&
        http.request &&
        !_.isEmpty(http.request.parameters)) ||
      http.async
    ) {
      _.assign(integration, {
        RequestParameters: this.getIntegrationRequestParameters(http),
      });
    }

    return {
      Properties: {
        Integration: integration,
      },
    };
  },

  getIntegrationResponses(http) {
    const integrationResponses = [];

    if (http.response) {
      const integrationResponseHeaders = [];

      if (http.cors) {
        // TODO remove once "origins" config is deprecated
        let origin = http.cors.origin;
        if (http.cors.origins && http.cors.origins.length) {
          origin = http.cors.origins.join(',');
        }

        _.merge(integrationResponseHeaders, {
          'Access-Control-Allow-Origin': `'${origin}'`,
        });
      }

      if (http.response.headers) {
        _.merge(integrationResponseHeaders, http.response.headers);
      }

      _.each(http.response.statusCodes, (config, statusCode) => {
        const responseParameters = _.mapKeys(
          integrationResponseHeaders,
          (value, header) => `method.response.header.${header}`
        );

lib/plugins/aws/package/compile/events/apiGateway/index.js:20:const getMethodIntegration = require('./lib/method/integration');
lib/plugins/aws/package/compile/events/apiGateway/index.js:47:      getMethodIntegration,
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:47:        this.getMethodIntegration(event.http, lambdaLogicalId, methodLogicalId),
lib/plugins/aws/package/compile/functions/index.js:469:          this.provider.naming.getLambdaOnlyVersionLogicalId(functionName)
lib/plugins/aws/lib/naming.js:166:  getLambdaOnlyVersionLogicalId(functionName) {
'use strict';

const _ = require('lodash');
const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');

const NOT_FOUND = -1;
const DEFAULT_STATUS_CODES = {
  200: {
    pattern: '',
  },
  400: {
    pattern: '[\\s\\S]*\\[400\\][\\s\\S]*',
  },
  401: {
    pattern: '[\\s\\S]*\\[401\\][\\s\\S]*',
  },
  403: {
    pattern: '[\\s\\S]*\\[403\\][\\s\\S]*',
  },
  404: {
    pattern: '[\\s\\S]*\\[404\\][\\s\\S]*',
  },
  422: {
    pattern: '[\\s\\S]*\\[422\\][\\s\\S]*',
  },
  500: {
    pattern: '[\\s\\S]*(Process\\s?exited\\s?before\\s?completing\\s?request|\\[500\\])[\\s\\S]*',
  },
  502: {
    pattern: '[\\s\\S]*\\[502\\][\\s\\S]*',
  },
  504: {
    pattern: '([\\s\\S]*\\[504\\][\\s\\S]*)|(.*Task timed out after \\d+\\.\\d+ seconds$)',
  },
};

module.exports = {
  validate() {
    const events = [];
    const corsPreflight = {};

    _.forEach(this.serverless.service.functions, (functionObject, functionName) => {
      _.forEach(functionObject.events, event => {
        if (_.has(event, 'http')) {
          const http = this.getHttp(event, functionName);

          http.path = this.getHttpPath(http, functionName);
          http.method = this.getHttpMethod(http, functionName);

          if (http.authorizer) {
            http.authorizer = this.getAuthorizer(http, functionName);
          }

          if (http.cors) {
            http.cors = this.getCors(http);

            const cors = corsPreflight[http.path] || {};

            cors.headers = _.union(http.cors.headers, cors.headers);
            cors.methods = _.union(http.cors.methods, cors.methods);
            cors.origins = _.union(http.cors.origins, cors.origins);
            cors.origin = http.cors.origin || '*';
            cors.allowCredentials = cors.allowCredentials || http.cors.allowCredentials;

            // when merging, last one defined wins
            if (_.has(http.cors, 'maxAge')) {
              cors.maxAge = http.cors.maxAge;
            }

            if (_.has(http.cors, 'cacheControl')) {
              cors.cacheControl = http.cors.cacheControl;
            }

            corsPreflight[http.path] = cors;
          }
        const authorizerLogicalId = this.provider.naming.getAuthorizerLogicalId(authorizer.name);

        if (
          typeof authorizer.arn === 'string' &&
          awsArnRegExs.cognitoIdpArnExpr.test(authorizer.arn)
        ) {
          authorizerProperties.Type = 'COGNITO_USER_POOLS';
          authorizerProperties.ProviderARNs = [authorizer.arn];
        } else {
          authorizerProperties.AuthorizerUri = {
            'Fn::Join': [
              '',
              [
                'arn:',
                { Ref: 'AWS::Partition' },
                ':apigateway:',
                { Ref: 'AWS::Region' },
                ':lambda:path/2015-03-31/functions/',
                authorizer.arn,
                '/invocations',
              ],
            ],
          };
          authorizerProperties.Type = authorizer.type ? authorizer.type.toUpperCase() : 'TOKEN';
        }

        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
          [authorizerLogicalId]: {
            Type: 'AWS::ApiGateway::Authorizer',
            Properties: authorizerProperties,
          },
        });
      }
    });
    return BbPromise.resolve();
  },

~~~

#### 14. bash

~~~
cd lib/plugins/aws/package/compile/events; sed -n 72,150p cloudWatchEvent/index.js; sed -n 1,75p eventBridge/index.js; sed -n 125,250p stream/index.js; sed -n 1,20p sqs/index.js; sed -n 1,20p stream/index.js
~~~

**Result 14**

~~~
exit code 0, 0.2s
            } else {
              const errorMessage = [
                `CloudWatch event of function "${functionName}" is not an object`,
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const cloudWatchLogicalId = this.provider.naming.getCloudWatchEventLogicalId(
              functionName,
              cloudWatchEventNumberInFunction
            );
            const lambdaPermissionLogicalId = this.provider.naming.getLambdaCloudWatchEventPermissionLogicalId(
              functionName,
              cloudWatchEventNumberInFunction
            );
            const cloudWatchId = this.provider.naming.getCloudWatchEventId(functionName);

            const cloudWatchEventRuleTemplate = `
              {
                "Type": "AWS::Events::Rule",
                "Properties": {
                  "EventPattern": ${EventPattern.replace(/\\n|\\r/g, '')},
                  "State": "${State}",
                  ${Description ? `"Description": "${Description}",` : ''}
                  ${Name ? `"Name": "${Name}",` : ''}
                  "Targets": [{
                    ${Input ? `"Input": "${Input.replace(/\\n|\\r/g, '')}",` : ''}
                    ${InputPath ? `"InputPath": "${InputPath.replace(/\r?\n/g, '')}",` : ''}
                    ${InputTransformer ? `"InputTransformer": ${InputTransformer},` : ''}
                    "Arn": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                    "Id": "${cloudWatchId}"
                  }]
                }
              }
            `;

            const permissionTemplate = `
              {
                "Type": "AWS::Lambda::Permission",
                "Properties": {
                  "FunctionName": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                  "Action": "lambda:InvokeFunction",
                  "Principal": "events.amazonaws.com",
                  "SourceArn": { "Fn::GetAtt": ["${cloudWatchLogicalId}", "Arn"] }
                }
              }
            `;

            const newCloudWatchEventRuleObject = {
              [cloudWatchLogicalId]: JSON.parse(cloudWatchEventRuleTemplate),
            };

            const newPermissionObject = {
              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newCloudWatchEventRuleObject,
              newPermissionObject
            );
          }
        });
      }
    });
  }

  formatInputTransformer(inputTransformer) {
    if (!inputTransformer.inputTemplate) {
      throw new this.serverless.classes.Error(
        'The inputTemplate key is required when specifying an ' +
          'inputTransformer for a cloudwatchEvent event'
      );
    }
    const cfmOutput = {
      // InputTemplate is required
      InputTemplate: inputTransformer.inputTemplate,
'use strict';

const _ = require('lodash');
const { addCustomResourceToService } = require('../../../../customResources');

class AwsCompileEventBridgeEvents {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'package:compileEvents': this.compileEventBridgeEvents.bind(this),
    };
  }

  compileEventBridgeEvents() {
    const { service } = this.serverless;
    const { provider } = service;
    const { compiledCloudFormationTemplate } = provider;
    const iamRoleStatements = [];

    service.getAllFunctions().forEach(functionName => {
      let funcUsesEventBridge = false;
      const functionObj = service.getFunction(functionName);
      const FunctionName = functionObj.name;

      if (functionObj.events) {
        functionObj.events.forEach((event, idx) => {
          if (event.eventBridge) {
            if (typeof event.eventBridge === 'object') {
              idx++;
              funcUsesEventBridge = true;

              const EventBus = event.eventBridge.eventBus;
              const Schedule = event.eventBridge.schedule;
              const Pattern = event.eventBridge.pattern;
              const Input = event.eventBridge.input;
              const InputPath = event.eventBridge.inputPath;
              let InputTransformer = event.eventBridge.inputTransformer;
              const RuleName = `${FunctionName}-rule-${idx}`;

              const eventFunctionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
              const customResourceFunctionLogicalId = this.provider.naming.getCustomResourceEventBridgeHandlerFunctionLogicalId();
              const customEventBridgeResourceLogicalId = this.provider.naming.getCustomResourceEventBridgeResourceLogicalId(
                functionName,
                idx
              );

              if (!Pattern && !Schedule) {
                const errorMessage = [
                  'You need to configure the pattern or schedule property (or both) ',
                  'for eventBridge events.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              const inputOptions = [Input, InputPath, InputTransformer].filter(i => i);
              if (inputOptions.length > 1) {
                const errorMessage = [
                  'You can only set one of input, inputPath, or inputTransformer ',
                  'properties for eventBridge events.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              if (InputTransformer) {
                const config = Object.assign({}, InputTransformer);
                InputTransformer = {};
                if (!config.inputTemplate) {
                  throw new this.serverless.classes.Error(
                    'The inputTemplate key is required when specifying an ' +
                      'inputTransformer for an eventBridge event'
                  );
                }
                return name;
              }
              return EventSourceArn.split('/')[1];
            })();

            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const streamLogicalId = this.provider.naming.getStreamLogicalId(
              functionName,
              streamType,
              streamName
            );

            const funcRole = functionObj.role || this.serverless.service.provider.role;
            let dependsOn = 'IamRoleLambdaExecution';
            if (funcRole) {
              if (
                // check whether the custom role is an ARN
                typeof funcRole === 'string' &&
                funcRole.indexOf(':') !== -1
              ) {
                dependsOn = [];
              } else if (
                // otherwise, check if we have an in-service reference to a role ARN
                typeof funcRole === 'object' &&
                'Fn::GetAtt' in funcRole &&
                Array.isArray(funcRole['Fn::GetAtt']) &&
                funcRole['Fn::GetAtt'].length === 2 &&
                typeof funcRole['Fn::GetAtt'][0] === 'string' &&
                typeof funcRole['Fn::GetAtt'][1] === 'string' &&
                funcRole['Fn::GetAtt'][1] === 'Arn'
              ) {
                dependsOn = funcRole['Fn::GetAtt'][0];
              } else if (
                // otherwise, check if we have an import or parameters ref
                typeof funcRole === 'object' &&
                ('Fn::ImportValue' in funcRole || 'Ref' in funcRole)
              ) {
                dependsOn = [];
              } else if (typeof funcRole === 'string') {
                dependsOn = funcRole;
              }
            }
            const streamResource = {
              Type: 'AWS::Lambda::EventSourceMapping',
              DependsOn: dependsOn,
              Properties: {
                BatchSize,
                ParallelizationFactor,
                EventSourceArn,
                FunctionName: {
                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
                },
                StartingPosition,
                Enabled,
              },
            };

            // add event source ARNs to PolicyDocument statements
            if (streamType === 'dynamodb') {
              dynamodbStreamStatement.Resource.push(EventSourceArn);
            } else if (streamType === 'kinesis') {
              kinesisStreamStatement.Resource.push(EventSourceArn);
            } else {
              const errorMessage = [
                `Stream event of function '${functionName}' had unsupported stream type of`,
                ` '${streamType}'. Valid stream event source types include 'dynamodb' and`,
                " 'kinesis'. Please check the docs for more info.",
              ].join('');
              throw new this.serverless.classes.Properties.Policies[0].PolicyDocument.Error(
                errorMessage
              );
            }

            if (event.stream.batchWindow) {
              streamResource.Properties.MaximumBatchingWindowInSeconds = event.stream.batchWindow;
            }

            if (event.stream.maximumRetryAttempts) {
              streamResource.Properties.MaximumRetryAttempts = event.stream.maximumRetryAttempts;
            }

            const newStreamObject = {
              [streamLogicalId]: streamResource,
            };

            _.merge(
              this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newStreamObject
            );
          }
        });

        // update the PolicyDocument statements (if default policy is used)
        if (
          this.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .IamRoleLambdaExecution
        ) {
          const statement = this.serverless.service.provider.compiledCloudFormationTemplate
            .Resources.IamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement;
          if (dynamodbStreamStatement.Resource.length) {
            statement.push(dynamodbStreamStatement);
          }
          if (kinesisStreamStatement.Resource.length) {
            statement.push(kinesisStreamStatement);
          }
        }
      }
    });
  }
}

module.exports = AwsCompileStreamEvents;
'use strict';

const _ = require('lodash');

class AwsCompileSQSEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'package:compileEvents': this.compileSQSEvents.bind(this),
    };
  }

  compileSQSEvents() {
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
        const sqsStatement = {
'use strict';

const _ = require('lodash');

class AwsCompileStreamEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'package:compileEvents': this.compileStreamEvents.bind(this),
    };
  }

  compileStreamEvents() {
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
        const dynamodbStreamStatement = {

~~~

#### 15. bash

~~~
cd lib/plugins/aws/package/compile/events; sed -n 28,112p cognitoUserPool/index.js; sed -n 150,325p s3/index.js; sed -n 140,280p cloudFront/index.js
~~~

**Result 15**

~~~
exit code 0, 0.2s
        return BbPromise.bind(this)
          .then(this.newCognitoUserPools)
          .then(this.existingCognitoUserPools);
      },
      'after:package:finalize': this.mergeWithCustomResources.bind(this),
    };
  }

  newCognitoUserPools() {
    const { service } = this.serverless;
    service.getAllFunctions().forEach(functionName => {
      const functionObj = service.getFunction(functionName);
      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.cognitoUserPool) {
            // return immediately if it's an existing Cognito User Pool event since we treat them differently
            if (event.cognitoUserPool.existing) return null;

            const result = this.findUserPoolsAndFunctions();
            const cognitoUserPoolTriggerFunctions = result.cognitoUserPoolTriggerFunctions;
            const userPools = result.userPools;

            // Generate CloudFormation templates for Cognito User Pool changes
            _.forEach(userPools, poolName => {
              const currentPoolTriggerFunctions = _.filter(cognitoUserPoolTriggerFunctions, {
                poolName,
              });
              const userPoolCFResource = this.generateTemplateForPool(
                poolName,
                currentPoolTriggerFunctions
              );

              _.merge(
                this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
                userPoolCFResource
              );
            });

            // Generate CloudFormation templates for IAM permissions to allow Cognito to trigger Lambda
            _.forEach(cognitoUserPoolTriggerFunctions, cognitoUserPoolTriggerFunction => {
              const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(
                cognitoUserPoolTriggerFunction.poolName
              );
              const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
                cognitoUserPoolTriggerFunction.functionName
              );

              const permissionTemplate = {
                Type: 'AWS::Lambda::Permission',
                Properties: {
                  FunctionName: {
                    'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
                  },
                  Action: 'lambda:InvokeFunction',
                  Principal: 'cognito-idp.amazonaws.com',
                  SourceArn: {
                    'Fn::GetAtt': [userPoolLogicalId, 'Arn'],
                  },
                },
              };
              const lambdaPermissionLogicalId = this.provider.naming.getLambdaCognitoUserPoolPermissionLogicalId(
                cognitoUserPoolTriggerFunction.functionName,
                cognitoUserPoolTriggerFunction.poolName,
                cognitoUserPoolTriggerFunction.triggerSource
              );
              const permissionCFResource = {
                [lambdaPermissionLogicalId]: permissionTemplate,
              };
              _.merge(
                this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
                permissionCFResource
              );
            });
          }
          return null;
        });
      }
      return null;
    });
  }

  existingCognitoUserPools() {
    const { service } = this.serverless;
    const { provider } = service;
    const { compiledCloudFormationTemplate } = provider;
      });

      const bucketLogicalId = this.provider.naming.getBucketLogicalId(bucketName);
      const bucketCFResource = {
        [bucketLogicalId]: bucketTemplate,
      };
      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        bucketCFResource
      );
    });

    // iterate over all functions with S3 events
    // and give S3 permission to invoke them all
    // by adding Lambda::Permission resource for each
    s3EnabledFunctions.forEach(s3EnabledFunction => {
      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(
        s3EnabledFunction.functionName
      );
      const permissionTemplate = {
        Type: 'AWS::Lambda::Permission',
        Properties: {
          FunctionName: {
            'Fn::GetAtt': [lambdaLogicalId, 'Arn'],
          },
          Action: 'lambda:InvokeFunction',
          Principal: 's3.amazonaws.com',
          SourceArn: {
            'Fn::Join': [
              '',
              ['arn:', { Ref: 'AWS::Partition' }, `:s3:::${s3EnabledFunction.bucketName}`],
            ],
          },
        },
      };
      const lambdaPermissionLogicalId = this.provider.naming.getLambdaS3PermissionLogicalId(
        s3EnabledFunction.functionName,
        s3EnabledFunction.bucketName
      );
      const permissionCFResource = {
        [lambdaPermissionLogicalId]: permissionTemplate,
      };
      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        permissionCFResource
      );
    });
  }

  existingS3Buckets() {
    const { service } = this.serverless;
    const { provider } = service;
    const { compiledCloudFormationTemplate } = provider;
    const { Resources } = compiledCloudFormationTemplate;
    const iamRoleStatements = [];

    // used to keep track of the custom resources created for each bucket
    const bucketResources = {};

    service.getAllFunctions().forEach(functionName => {
      let numEventsForFunc = 0;
      let currentBucketName = null;
      let funcUsesExistingS3Bucket = false;
      const functionObj = service.getFunction(functionName);
      const FunctionName = functionObj.name;

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.s3 && _.isObject(event.s3) && event.s3.existing) {
            numEventsForFunc++;
            let rules = null;
            const bucket = event.s3.bucket;
            const notificationEvent = event.s3.event || 's3:ObjectCreated:*';
            funcUsesExistingS3Bucket = true;

            if (!currentBucketName) {
              currentBucketName = bucket;
            }
            if (bucket !== currentBucketName) {
              const errorMessage = [
                'Only one S3 Bucket can be configured per function.',
                ` In "${FunctionName}" you're attempting to configure "${currentBucketName}" and "${bucket}" at the same time.`,
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            rules = _.map(event.s3.rules, rule => {
              const key = Object.keys(rule)[0];
              const value = rule[key];
              return {
                [_.startCase(key)]: value,
              };
            });

            const eventFunctionLogicalId = this.provider.naming.getLambdaLogicalId(functionName);
            const customResourceFunctionLogicalId = this.provider.naming.getCustomResourceS3HandlerFunctionLogicalId();
            const customS3ResourceLogicalId = this.provider.naming.getCustomResourceS3ResourceLogicalId(
              functionName
            );

            // store how often the custom S3 resource is used
            if (bucketResources[bucket]) {
              bucketResources[bucket] = _.union(bucketResources[bucket], [
                customS3ResourceLogicalId,
              ]);
            } else {
              Object.assign(bucketResources, {
                [bucket]: [customS3ResourceLogicalId],
              });
            }

            let customS3Resource;
            if (numEventsForFunc === 1) {
              customS3Resource = {
                [customS3ResourceLogicalId]: {
                  Type: 'Custom::S3',
                  Version: 1.0,
                  DependsOn: [eventFunctionLogicalId, customResourceFunctionLogicalId],
                  Properties: {
                    ServiceToken: {
                      'Fn::GetAtt': [customResourceFunctionLogicalId, 'Arn'],
                    },
                    FunctionName,
                    BucketName: bucket,
                    BucketConfigs: [
                      {
                        Event: notificationEvent,
                        Rules: rules,
                      },
                    ],
                  },
                },
              };

              iamRoleStatements.push({
                Effect: 'Allow',
                Resource: {
                  'Fn::Join': [':', ['arn', { Ref: 'AWS::Partition' }, 's3', '', '', bucket]],
                },
                Action: ['s3:PutBucketNotification', 's3:GetBucketNotification'],
              });
            } else {
              Resources[customS3ResourceLogicalId].Properties.BucketConfigs.push({
                Event: notificationEvent,
                Rules: rules,
              });
            }

            _.merge(Resources, customS3Resource);
          }
        });
      }

      if (funcUsesExistingS3Bucket) {
        iamRoleStatements.push({
          Effect: 'Allow',
          Resource: {
            'Fn::Join': [
              ':',
              [
                'arn',
                { Ref: 'AWS::Partition' },
                'lambda',
                { Ref: 'AWS::Region' },
                { Ref: 'AWS::AccountId' },
                'function',
                FunctionName,
              ],
            ],
          },
          Action: ['lambda:AddPermission', 'lambda:RemovePermission'],
        });
      }
    });

    // check if we need to add DependsOn clauses in case more than 1
      }

      Object.assign(originObj, {
        Id: naming.getCloudFrontOriginId(functionName, originObj.OriginPath),
      });
      return originObj;
    }

    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);
      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.cloudFront) {
            if (!_.isObject(event.cloudFront)) {
              throw new Error('cloudFront event has to be an object');
            }

            const lambdaFunctionLogicalId = Object.keys(Resources).find(
              key =>
                Resources[key].Type === 'AWS::Lambda::Function' &&
                Resources[key].Properties.FunctionName === functionObj.name
            );

            // Retain Lambda@Edge functions to avoid issues when removing the CloudFormation stack
            Object.assign(Resources[lambdaFunctionLogicalId], { DeletionPolicy: 'Retain' });

            const lambdaVersionLogicalId = _.findKey(Resources, {
              Type: 'AWS::Lambda::Version',
              Properties: {
                FunctionName: {
                  Ref: this.provider.naming.getLambdaLogicalId(functionName),
                },
              },
            });

            const pathPattern =
              typeof event.cloudFront.pathPattern === 'string'
                ? event.cloudFront.pathPattern
                : undefined;

            let origin = createOrigin(functionName, event.cloudFront.origin, this.provider.naming);

            const existingOrigin = _.find(
              origins,
              o => o.DomainName === origin.DomainName && o.OriginPath === origin.OriginPath
            );

            if (!existingOrigin) {
              origins.push(origin);
            } else {
              origin = extendDeep(existingOrigin, origin);
            }

            let behavior = {
              ViewerProtocolPolicy: 'allow-all',
              TargetOriginId: origin.Id,
              ForwardedValues: {
                QueryString: false,
              },
              LambdaFunctionAssociations: [
                {
                  EventType: event.cloudFront.eventType,
                  LambdaFunctionARN: {
                    Ref: lambdaVersionLogicalId,
                  },
                },
              ],
            };

            if (pathPattern) {
              Object.assign(behavior, { PathPattern: pathPattern });
            }

            const existingBehaviour = behaviors.find(
              o =>
                o.PathPattern === behavior.PathPattern &&
                o.TargetOriginId === behavior.TargetOriginId
            );

            if (!existingBehaviour) {
              behaviors.push(behavior);
            } else {
              behavior = extendDeep(existingBehaviour, behavior);
            }

            lambdaAtEdgeFunctions.push(
              Object.assign({}, functionObj, { functionName, lambdaVersionLogicalId })
            );
          }
        });
      }
    });

    // sort that first is without PathPattern if available
    behaviors.sort((a, b) => {
      if (b.PathPattern) {
        return -1;
      }
      return 0;
    });

    if (lambdaAtEdgeFunctions.length) {
      if (this.provider.getRegion() !== 'us-east-1') {
        throw new ServerlessError(
          'CloudFront associated functions have to be deployed to the us-east-1 region.'
        );
      }

      const lambdaInvokePermissions = lambdaAtEdgeFunctions.reduce(
        (permissions, lambdaAtEdgeFunction) => {
          const invokePermissionName = this.provider.naming.getLambdaAtEdgeInvokePermissionLogicalId(
            lambdaAtEdgeFunction.functionName
          );
          const invokePermission = {
            Type: 'AWS::Lambda::Permission',
            Properties: {
              FunctionName: {
                Ref: lambdaAtEdgeFunction.lambdaVersionLogicalId,
              },
              Action: 'lambda:InvokeFunction',
              Principal: 'edgelambda.amazonaws.com',
              SourceArn: {
                'Fn::Join': [
                  '',
                  [
                    '',
                    'arn:aws:cloudfront::',
                    { Ref: 'AWS::AccountId' },
                    ':distribution/',
                    { Ref: this.provider.naming.getCloudFrontDistributionLogicalId() },
                  ],
                ],
              },
            },
          };
          return Object.assign(permissions, {
            [invokePermissionName]: invokePermission,
          });
        },
        {}
      );

~~~

#### 16. bash

~~~
cd lib/plugins/aws/customResources/resources; cat cognitoUserPool/handler.js; cat eventBridge/lib/*.js; sed -n 105,140p cognitoUserPool/lib/userPool.js; cat utils.test.js README.md; cat ../generateZip.js; ls ../../utils; git -C /testbed diff --stat; sed -n 1,75p ../index.js
~~~

**Result 16**

~~~
exit code 0, 0.3s
'use strict';

const { addPermission, removePermission } = require('./lib/permissions');
const { updateConfiguration, removeConfiguration, findUserPoolByName } = require('./lib/userPool');
const { getEnvironment, getLambdaArn, handlerWrapper } = require('../utils');

function handler(event, context) {
  if (event.RequestType === 'Create') {
    return create(event, context);
  } else if (event.RequestType === 'Update') {
    return update(event, context);
  } else if (event.RequestType === 'Delete') {
    return remove(event, context);
  }
  throw new Error(`Unhandled RequestType ${event.RequestType}`);
}

function create(event, context) {
  const { FunctionName, UserPoolName, UserPoolConfigs } = event.ResourceProperties;
  const { Partition, Region, AccountId } = getEnvironment(context);

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return findUserPoolByName({ userPoolName: UserPoolName, region: Region }).then(userPool =>
    addPermission({
      functionName: FunctionName,
      userPoolName: UserPoolName,
      partition: Partition,
      region: Region,
      accountId: AccountId,
      userPoolId: userPool.Id,
    }).then(() =>
      updateConfiguration({
        lambdaArn,
        userPoolName: UserPoolName,
        userPoolConfigs: UserPoolConfigs,
        region: Region,
      })
    )
  );
}

function update(event, context) {
  const { Partition, Region, AccountId } = getEnvironment(context);
  const { FunctionName, UserPoolName, UserPoolConfigs } = event.ResourceProperties;

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return updateConfiguration({
    lambdaArn,
    userPoolName: UserPoolName,
    userPoolConfigs: UserPoolConfigs,
    region: Region,
  });
}

function remove(event, context) {
  const { Partition, Region, AccountId } = getEnvironment(context);
  const { FunctionName, UserPoolName } = event.ResourceProperties;

  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);

  return removePermission({
    functionName: FunctionName,
    userPoolName: UserPoolName,
    region: Region,
  }).then(() =>
    removeConfiguration({
      lambdaArn,
      userPoolName: UserPoolName,
      region: Region,
    })
  );
}

module.exports = {
  handler: handlerWrapper(handler, 'CustomResourceExistingCognitoUserPool'),
};
'use strict';

const EventBridge = require('aws-sdk/clients/eventbridge');
const { getEventBusName } = require('./utils');

function createEventBus(config) {
  const { eventBus, region } = config;

  if (eventBus) {
    if (eventBus.startsWith('arn')) {
      return Promise.resolve();
    }
    const eventBridge = new EventBridge({ region });
    return eventBridge
      .createEventBus({
        Name: eventBus,
      })
      .promise();
  }
  return Promise.resolve();
}

function deleteEventBus(config) {
  const { eventBus, region } = config;

  if (eventBus) {
    if (eventBus.startsWith('arn')) {
      return Promise.resolve();
    }

    const eventBridge = new EventBridge({ region });
    return eventBridge
      .deleteEventBus({
        Name: eventBus,
      })
      .promise();
  }
  return Promise.resolve();
}

function updateRuleConfiguration(config) {
  const { ruleName, eventBus, pattern, schedule, region } = config;
  const eventBridge = new EventBridge({ region });

  const EventBusName = getEventBusName(eventBus);

  return eventBridge
    .putRule({
      Name: ruleName,
      EventBusName,
      EventPattern: JSON.stringify(pattern),
      ScheduleExpression: schedule,
      State: 'ENABLED',
    })
    .promise();
}

function removeRuleConfiguration(config) {
  const { ruleName, eventBus, region } = config;
  const eventBridge = new EventBridge({ region });

  const EventBusName = getEventBusName(eventBus);

  return eventBridge
    .deleteRule({
      Name: ruleName,
      EventBusName,
    })
    .promise();
}

function updateTargetConfiguration(config) {
  const { lambdaArn, ruleName, eventBus, input, inputPath, inputTransformer, region } = config;
  const eventBridge = new EventBridge({ region });

  const EventBusName = getEventBusName(eventBus);

  let target = {
    Arn: lambdaArn,
    Id: `${ruleName}-target`,
  };

  if (input) {
    target = Object.assign(target, { Input: JSON.stringify(input) });
  } else if (inputPath) {
    target = Object.assign(target, { InputPath: inputPath });
  } else if (inputTransformer) {
    target = Object.assign(target, { InputTransformer: inputTransformer });
  }

  return removeTargetConfiguration(config).then(() =>
    eventBridge
      .putTargets({
        Rule: ruleName,
        EventBusName,
        Targets: [target],
      })
      .promise()
  );
}

function removeTargetConfiguration(config) {
  const { ruleName, eventBus, region } = config;
  const eventBridge = new EventBridge({ region });

  const EventBusName = getEventBusName(eventBus);

  return eventBridge
    .removeTargets({
      Ids: [`${ruleName}-target`],
      Rule: ruleName,
      EventBusName,
    })
    .promise();
}

module.exports = {
  createEventBus,
  deleteEventBus,
  updateRuleConfiguration,
  removeRuleConfiguration,
  updateTargetConfiguration,
  removeTargetConfiguration,
};
'use strict';

const AWS = require('aws-sdk');
const { getEventBusName } = require('./utils');

function getStatementId(functionName, ruleName) {
  const normalizedRuleName = ruleName.toLowerCase().replace(/[.:*]/g, '');
  const id = `${functionName}-${normalizedRuleName}`;
  if (id.length < 100) {
    return id;
  }
  return id.substring(0, 100);
}

function addPermission(config) {
  const { functionName, partition, region, accountId, eventBus, ruleName } = config;
  const lambda = new AWS.Lambda({ region });
  let SourceArn = `arn:${partition}:events:${region}:${accountId}:rule/${ruleName}`;
  if (eventBus) {
    const eventBusName = getEventBusName(eventBus);
    SourceArn = `arn:${partition}:events:${region}:${accountId}:rule/${eventBusName}/${ruleName}`
...[1117 characters omitted]...
xports = {
  findUserPoolByName,
  updateConfiguration,
  removeConfiguration,
};
'use strict';

// eslint-disable-next-line import/no-extraneous-dependencies
const { expect } = require('chai');
const { getLambdaArn, getEnvironment } = require('./utils');

describe('#getLambdaArn()', () => {
  it('should return the Lambda arn', () => {
    const partition = 'aws';
    const region = 'us-east-1';
    const accountId = '123456';
    const functionName = 'some-function';
    const arn = getLambdaArn(partition, region, accountId, functionName);

    expect(arn).to.equal('arn:aws:lambda:us-east-1:123456:function:some-function');
  });
});

describe('#getLambdaArn() govloud west', () => {
  it('should return the govcloud Lambda arn', () => {
    const partition = 'aws-us-gov';
    const region = 'us-gov-west-1';
    const accountId = '123456';
    const functionName = 'some-function';
    const arn = getLambdaArn(partition, region, accountId, functionName);

    expect(arn).to.equal('arn:aws-us-gov:lambda:us-gov-west-1:123456:function:some-function');
  });
});

describe('#getLambdaArn() govcloud east', () => {
  it('should return the govcloud Lambda arn', () => {
    const partition = 'aws-us-gov';
    const region = 'us-gov-east-1';
    const accountId = '123456';
    const functionName = 'some-function';
    const arn = getLambdaArn(partition, region, accountId, functionName);

    expect(arn).to.equal('arn:aws-us-gov:lambda:us-gov-east-1:123456:function:some-function');
  });
});

describe('#getLambdaArn() china region', () => {
  it('should return the china Lambda arn', () => {
    const partition = 'aws-cn';
    const region = 'cn-north-1';
    const accountId = '123456';
    const functionName = 'some-function';
    const arn = getLambdaArn(partition, region, accountId, functionName);

    expect(arn).to.equal('arn:aws-cn:lambda:cn-north-1:123456:function:some-function');
  });
});

describe('#getEnvironment()', () => {
  it('should return an object with information about the execution environment', () => {
    const context = {
      invokedFunctionArn: 'arn:aws:lambda:us-east-1:123456:function:some-function',
    };
    const env = getEnvironment(context);

    expect(env).to.deep.equal({
      LambdaArn: 'arn:aws:lambda:us-east-1:123456:function:some-function',
      Partition: 'aws',
      Region: 'us-east-1',
      AccountId: '123456',
      LambdaName: 'some-function',
    });
  });
});

describe('#getEnvironment() govcloud east', () => {
  it('should return an object with information about the govcloud execution environment', () => {
    const context = {
      invokedFunctionArn: 'arn:aws-us-gov:lambda:us-gov-east-1:123456:function:some-function',
    };
    const env = getEnvironment(context);

    expect(env).to.deep.equal({
      LambdaArn: 'arn:aws-us-gov:lambda:us-gov-east-1:123456:function:some-function',
      Partition: 'aws-us-gov',
      Region: 'us-gov-east-1',
      AccountId: '123456',
      LambdaName: 'some-function',
    });
  });
});

describe('#getEnvironment() govcloud west', () => {
  it('should return an object with information about the govcloud execution environment', () => {
    const context = {
      invokedFunctionArn: 'arn:aws-us-gov:lambda:us-gov-west-1:123456:function:some-function',
    };
    const env = getEnvironment(context);

    expect(env).to.deep.equal({
      LambdaArn: 'arn:aws-us-gov:lambda:us-gov-west-1:123456:function:some-function',
      Partition: 'aws-us-gov',
      Region: 'us-gov-west-1',
      AccountId: '123456',
      LambdaName: 'some-function',
    });
  });
});

describe('#getEnvironment() china region', () => {
  it('should return an object with information about the china region execution environment', () => {
    const context = {
      invokedFunctionArn: 'arn:aws-cn:lambda:cn-north-1:123456:function:some-function',
    };
    const env = getEnvironment(context);

    expect(env).to.deep.equal({
      LambdaArn: 'arn:aws-cn:lambda:cn-north-1:123456:function:some-function',
      Partition: 'aws-cn',
      Region: 'cn-north-1',
      AccountId: '123456',
      LambdaName: 'some-function',
    });
  });
});
# Serverless Custom CloudFormation Resources

This directory contains the Lambda functions for the Serverless Custom CloudFormation Resources.
'use strict';

const os = require('os');
const path = require('path');
const { memoize } = require('lodash');
const BbPromise = require('bluebird');
const childProcess = BbPromise.promisifyAll(require('child_process'));
const fse = BbPromise.promisifyAll(require('fs-extra'));
const { version } = require('../../../../package');
const getTmpDirPath = require('../../../utils/fs/getTmpDirPath');
const createZipFile = require('../../../utils/fs/createZipFile');
const npmCommandDeferred = require('../../../utils/npm-command-deferred');

const srcDirPath = path.join(__dirname, 'resources');

module.exports = memoize(() => {
  const cachedZipFilePath = path.join(
    os.homedir(),
    '.serverless/cache/custom-resources',
    version,
    'custom-resources.zip'
  );

  return fse
    .lstatAsync(cachedZipFilePath)
    .then(
      stats => {
        if (stats.isFile()) return true;
        return false;
      },
      error => {
        if (error.code === 'ENOENT') return false;
        throw error;
      }
    )
    .then(isCached => {
      if (isCached) return cachedZipFilePath;
      const ensureCachedDirDeferred = fse.ensureDirAsync(path.dirname(cachedZipFilePath));
      const tmpDirPath = getTmpDirPath();
      return fse
        .copyAsync(srcDirPath, tmpDirPath)
        .then(() => npmCommandDeferred)
        .then(npmCommand => childProcess.execAsync(`${npmCommand} install`, { cwd: tmpDirPath }))
        .then(() => ensureCachedDirDeferred)
        .then(() => createZipFile(tmpDirPath, cachedZipFilePath))
        .then(() => cachedZipFilePath);
    });
});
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
 Dockerfile | 17 ++++-------------
 1 file changed, 4 insertions(+), 13 deletions(-)
'use strict';

const path = require('path');
const crypto = require('crypto');
const BbPromise = require('bluebird');
const fse = BbPromise.promisifyAll(require('fs-extra'));
const generateZip = require('./generateZip');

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
  const zipFilePath = path.join(
    serverless.config.servicePath,
    '.serverless',
    awsProvider.naming.getCustomResourcesArtifactName()
  );
  const funcPrefix = `${serverless.service.service}-${cliOptions.stage}`;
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
  return generateZip().then(cachedZipFilePath => {
    const zipFileBasename = path.basename(zipFilePath);
    return fse.copyAsync(cachedZipFilePath, zipFilePath).then(() => {
      let S3Bucket = {
        Ref: awsProvider.naming.getDeploymentBucketLogicalId(),
      };
      if (serverless.service.package.deploymentBucket) {
        S3Bucket = serverless.service.package.deploymentBucket;
      }
      const s3Folder = serverless.service.package.artifactDirectoryName;
      const s3FileName = zipFileBasename;
      const S3Key = `${s3Folder}/${s3FileName}`;

      const cfnRoleArn = serverless.service.provider.cfnRole;

~~~

#### 17. bash

~~~
cd lib/plugins/aws/package/compile/events; sed -n 1,90p apiGateway/lib/permissions.test.js; sed -n 1,110p apiGateway/lib/method/index.test.js; sed -n 1,75p websockets/lib/permissions.test.js; sed -n 1,60p websockets/lib/integrations.test.js; sed -n 60,140p websockets/lib/validate.test.js; cat alb/lib/permissions.test.js | head -80; sed -n 1,60p alb/lib/targetGroups.test.js
~~~

**Result 17**

~~~
exit code 0, 0.3s
'use strict';

const expect = require('chai').expect;
const AwsCompileApigEvents = require('../index');
const Serverless = require('../../../../../../../Serverless');
const AwsProvider = require('../../../../../provider/awsProvider');

describe('#awsCompilePermissions()', () => {
  let awsCompileApigEvents;

  beforeEach(() => {
    const serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless));
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };

    awsCompileApigEvents = new AwsCompileApigEvents(serverless);
    awsCompileApigEvents.apiGatewayRestApiLogicalId = 'ApiGatewayRestApi';
    awsCompileApigEvents.validated = {};
  });

  it('should create limited permission resource scope to REST API', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'foo/bar',
          method: 'post',
        },
      },
    ];
    awsCompileApigEvents.apiGatewayRestApiLogicalId = 'ApiGatewayRestApi';
    awsCompileApigEvents.permissionMapping = [
      {
        lambdaLogicalId: 'FirstLambdaFunction',
        resourceName: 'FooBar',
        event: {
          http: {
            path: 'foo/bar',
            method: 'post',
          },
          functionName: 'First',
        },
      },
    ];

    return awsCompileApigEvents.compilePermissions().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionApiGateway.Properties.FunctionName['Fn::GetAtt'][0]
      ).to.equal('FirstLambdaFunction');

      const deepObj = {
        'Fn::Join': [
          '',
          [
            'arn:',
            { Ref: 'AWS::Partition' },
            ':execute-api:',
            { Ref: 'AWS::Region' },
            ':',
            { Ref: 'AWS::AccountId' },
            ':',
            { Ref: 'ApiGatewayRestApi' },
            '/*/*',
          ],
        ],
      };

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionApiGateway.Properties.SourceArn
      ).to.deep.equal(deepObj);
    });
  });

  it('should create limited permission resource scope to REST API with restApiId provided', () => {
    awsCompileApigEvents.serverless.service.provider.apiGateway = {
      restApiId: 'xxxxx',
    };
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'foo/bar',
          method: 'post',
        },
      },
    ];
    awsCompileApigEvents.apiGatewayRestApiLogicalId = 'ApiGatewayRestApi';
    awsCompileApigEvents.permissionMapping = [
'use strict';

const expect = require('chai').expect;
const AwsCompileApigEvents = require('../../index');
const Serverless = require('../../../../../../../../Serverless');
const AwsProvider = require('../../../../../../provider/awsProvider');

describe('#compileMethods()', () => {
  let serverless;
  let awsCompileApigEvents;

  beforeEach(() => {
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless, options));
    serverless.service.service = 'first-service';
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.service.environment = {
      stages: {
        dev: {
          regions: {
            'us-east-1': {
              vars: {
                IamRoleLambdaExecution:
                  'arn:aws:iam::12345678:role/service-dev-IamRoleLambdaExecution-FOO12345678',
              },
            },
          },
        },
      },
    };
    awsCompileApigEvents = new AwsCompileApigEvents(serverless, options);
    awsCompileApigEvents.validated = {};
    awsCompileApigEvents.apiGatewayMethodLogicalIds = [];
    awsCompileApigEvents.apiGatewayRestApiLogicalId = 'ApiGatewayRestApi';
    awsCompileApigEvents.apiGatewayResources = {
      'users/create': {
        name: 'UsersCreate',
        resourceLogicalId: 'ApiGatewayResourceUsersCreate',
      },

      'users/list': {
        name: 'UsersList',
        resourceLogicalId: 'ApiGatewayResourceUsersList',
      },
      'users/update': {
        name: 'UsersUpdate',
        resourceLogicalId: 'ApiGatewayResourceUsersUpdate',
      },
      'users/delete': {
        name: 'UsersDelete',
        resourceLogicalId: 'ApiGatewayResourceUsersDelete',
      },
    };
  });

  it('should have request validators/models defined when they are set', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'AWS',
          request: { schema: { 'application/json': { foo: 'bar' } } },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePostValidator
      ).to.deep.equal({
        Type: 'AWS::ApiGateway::RequestValidator',
        Properties: {
          RestApiId: { Ref: 'ApiGatewayRestApi' },
          ValidateRequestBody: true,
          ValidateRequestParameters: true,
        },
      });
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePostApplicationJsonModel
      ).to.deep.equal({
        Type: 'AWS::ApiGateway::Model',
        Properties: {
          RestApiId: { Ref: 'ApiGatewayRestApi' },
          ContentType: 'application/json',
          Schema: { foo: 'bar' },
        },
      });
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.RequestModels
      ).to.deep.equa
...[1573 characters omitted]...
ebsocketsEvents.compilePermissions().then(() => {
      const resources =
        awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources;

      expect(resources).to.deep.equal({
        FirstLambdaPermissionWebsockets: {
          Type: 'AWS::Lambda::Permission',
          DependsOn: ['WebsocketsApi', 'FirstLambdaFunction'],
          Properties: {
            FunctionName: {
              'Fn::GetAtt': ['FirstLambdaFunction', 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
          },
        },
        SecondLambdaPermissionWebsockets: {
          Type: 'AWS::Lambda::Permission',
          DependsOn: ['WebsocketsApi', 'SecondLambdaFunction'],
          Properties: {
            FunctionName: {
              'Fn::GetAtt': ['SecondLambdaFunction', 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
          },
        },
      });
    });
  });

  it('should create a permission resource for authorizer function', () => {
    awsCompileWebsocketsEvents.validated = {
      events: [
        {
          functionName: 'First',
          route: '$connect',
          authorizer: {
            name: 'auth',
            permission: 'AuthLambdaPermissionWebsockets',
'use strict';

const expect = require('chai').expect;
const AwsCompileWebsocketsEvents = require('../index');
const Serverless = require('../../../../../../../Serverless');
const AwsProvider = require('../../../../../provider/awsProvider');

describe('#compileIntegrations()', () => {
  let awsCompileWebsocketsEvents;

  beforeEach(() => {
    const serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless));
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };

    awsCompileWebsocketsEvents = new AwsCompileWebsocketsEvents(serverless);

    awsCompileWebsocketsEvents.websocketsApiLogicalId = awsCompileWebsocketsEvents.provider.naming.getWebsocketsApiLogicalId();
  });

  it('should create an integration resource for every event', () => {
    awsCompileWebsocketsEvents.validated = {
      events: [
        {
          functionName: 'First',
          route: '$connect',
        },
        {
          functionName: 'Second',
          route: '$disconnect',
        },
      ],
    };

    return awsCompileWebsocketsEvents.compileIntegrations().then(() => {
      const resources =
        awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources;

      expect(resources).to.deep.equal({
        FirstWebsocketsIntegration: {
          Type: 'AWS::ApiGatewayV2::Integration',
          Properties: {
            ApiId: {
              Ref: 'WebsocketsApi',
            },
            IntegrationType: 'AWS_PROXY',
            IntegrationUri: {
              'Fn::Join': [
                '',
                [
                  'arn:',
                  {
                    Ref: 'AWS::Partition',
                  },
                  ':apigateway:',
                  {
                    Ref: 'AWS::Region',
                  },
                  ':lambda:path/2015-03-31/functions/',
  });

  it('should add authorizer config when authorizer is specified as a string', () => {
    awsCompileWebsocketsEvents.serverless.service.functions = {
      first: {
        events: [
          {
            websocket: {
              route: '$connect',
              authorizer: 'auth',
            },
          },
        ],
      },
    };
    const validated = awsCompileWebsocketsEvents.validate();
    expect(validated.events).to.deep.equal([
      {
        functionName: 'first',
        route: '$connect',
        authorizer: {
          name: 'auth',
          uri: {
            'Fn::Join': [
              '',
              [
                'arn:',
                { Ref: 'AWS::Partition' },
                ':apigateway:',
                { Ref: 'AWS::Region' },
                ':lambda:path/2015-03-31/functions/',
                { 'Fn::GetAtt': ['AuthLambdaFunction', 'Arn'] },
                '/invocations',
              ],
            ],
          },
          identitySource: ['route.request.header.Auth'],
          permission: 'AuthLambdaFunction',
        },
      },
    ]);
  });

  it('should add authorizer config when authorizer is specified as a string with arn', () => {
    awsCompileWebsocketsEvents.serverless.service.functions = {
      first: {
        events: [
          {
            websocket: {
              route: '$connect',
              authorizer: 'arn:aws:auth',
            },
          },
        ],
      },
    };
    const validated = awsCompileWebsocketsEvents.validate();
    expect(validated.events).to.deep.equal([
      {
        functionName: 'first',
        route: '$connect',
        authorizer: {
          name: 'auth',
          uri: {
            'Fn::Join': [
              '',
              [
                'arn:',
                { Ref: 'AWS::Partition' },
                ':apigateway:',
                { Ref: 'AWS::Region' },
                ':lambda:path/2015-03-31/functions/',
                'arn:aws:auth',
                '/invocations',
              ],
            ],
          },
          identitySource: ['route.request.header.Auth'],
          permission: 'arn:aws:auth',
        },
      },
'use strict';

const expect = require('chai').expect;
const AwsCompileAlbEvents = require('../index');
const Serverless = require('../../../../../../../Serverless');
const AwsProvider = require('../../../../../provider/awsProvider');

describe('#compilePermissions()', () => {
  let awsCompileAlbEvents;

  beforeEach(() => {
    const serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless));
    serverless.service.service = 'some-service';
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };

    awsCompileAlbEvents = new AwsCompileAlbEvents(serverless);
  });

  it('should create Lambda permission resources', () => {
    awsCompileAlbEvents.validated = {
      events: [
        {
          functionName: 'first',
          listenerArn:
            'arn:aws:elasticloadbalancing:' +
            'us-east-1:123456789012:listener/app/my-load-balancer/' +
            '50dc6c495c0c9188/f2f7dc8efc522ab2',
          priority: 1,
          conditions: {
            host: 'example.com',
            path: '/hello',
          },
          albId: '50dc6c495c0c9188',
        },
        {
          functionName: 'second',
          listenerArn:
            'arn:aws:elasticloadbalancing:' +
            'us-east-1:123456789012:listener/app/my-load-balancer/' +
            '50dc6c495c0c9188/f2f7dc8efc522ab2',
          priority: 2,
          conditions: {
            path: '/world',
          },
          albId: '50dc6c495c0c9188',
        },
      ],
    };

    awsCompileAlbEvents.compilePermissions();

    const resources =
      awsCompileAlbEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;

    expect(resources.FirstLambdaPermissionAlb).to.deep.equal({
      Type: 'AWS::Lambda::Permission',
      Properties: {
        Action: 'lambda:InvokeFunction',
        FunctionName: {
          'Fn::GetAtt': ['FirstLambdaFunction', 'Arn'],
        },
        Principal: 'elasticloadbalancing.amazonaws.com',
        SourceArn: {
          Ref: 'FirstAlbTargetGroup50dc6c495c0c9188',
        },
      },
    });
    expect(resources.FirstLambdaPermissionRegisterTarget).to.deep.equal({
      Type: 'AWS::Lambda::Permission',
      Properties: {
        Action: 'lambda:InvokeFunction',
        FunctionName: {
          'Fn::GetAtt': ['FirstLambdaFunction', 'Arn'],
        },
        Principal: 'elasticloadbalancing.amazonaws.com',
      },
    });
    expect(resources.SecondLambdaPermissionAlb).to.deep.equal({
      Type: 'AWS::Lambda::Permission',
'use strict';

const expect = require('chai').expect;
const AwsCompileAlbEvents = require('../index');
const Serverless = require('../../../../../../../Serverless');
const AwsProvider = require('../../../../../provider/awsProvider');

describe('#compileTargetGroups()', () => {
  let awsCompileAlbEvents;

  beforeEach(() => {
    const serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless));
    serverless.service.service = 'some-service';
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };

    awsCompileAlbEvents = new AwsCompileAlbEvents(serverless);
  });

  it('should create ELB target group resources', () => {
    awsCompileAlbEvents.validated = {
      events: [
        {
          functionName: 'first',
          albId: '50dc6c495c0c9188',
          multiValueHeaders: true,
          listenerArn:
            'arn:aws:elasticloadbalancing:' +
            'us-east-1:123456789012:listener/app/my-load-balancer/' +
            '50dc6c495c0c9188/f2f7dc8efc522ab2',
          priority: 1,
          conditions: {
            host: 'example.com',
            path: '/hello',
          },
        },
        {
          functionName: 'second',
          albId: '50dc6c495c0c9188',
          listenerArn:
            'arn:aws:elasticloadbalancing:' +
            'us-east-1:123456789012:listener/app/my-load-balancer/' +
            '50dc6c495c0c9188/f2f7dc8efc522ab2',
          priority: 2,
          conditions: {
            path: '/world',
          },
        },
        {
          // Same function, same alb, different listener/priority
          functionName: 'second',
          albId: '50dc6c495c0c9188',
          listenerArn:
            'arn:aws:elasticloadbalancing:' +
            'us-east-1:123456789012:listener/app/my-load-balancer/' +
            '50dc6c495c0c9188/4e83ccee674eb02d',
          priority: 3,
          conditions: {
            path: '/world',
          },

~~~

#### 18. bash

~~~
{
 "command": "sed -n 2170,2480p lib/plugins/aws/package/compile/functions/index.test.js; grep -rln \"runServerless\" lib tests | head; cat tests/utils/run-serverless.js; ls tests/integration-package/fixtures; grep -n \"ersion\" -i docs/providers/aws/guide/functions.md | tail -20; ls lib/plugins/aws/package/compile/events; (npx mocha \"lib/plugins/aws/**/*.test.js\" 2>&1 | tail -40)",
 "timeout_s": 600
}
~~~

**Result 18**

~~~
exit code 0, 7.8s
          Description: 'Current Lambda function version',
          Value: {
            Ref: 'AnotherFuncLambdaVersionha2TZXucQgvNN4zjzNnEFIaTGAQxdp7jICMvFkl0',
          },
        },
      };

      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
        expect(
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Outputs
        ).to.deep.equal(expectedOutputs);
      });
    });

    it('should create a new version object if only the configuration changed', () => {
      awsCompileFunctions.serverless.service.functions = {
        func: {
          handler: 'func.function.handler',
        },
        anotherFunc: {
          handler: 'anotherFunc.function.handler',
        },
      };

      const expectedOutputs = {
        FuncLambdaFunctionQualifiedArn: {
          Description: 'Current Lambda function version',
          Value: { Ref: 'FuncLambdaVersionRk2uCHjn9BWyD0yH8GzU5kTmGVjCc6ZZx46sUUI1LQ' },
        },
        AnotherFuncLambdaFunctionQualifiedArn: {
          Description: 'Current Lambda function version',
          Value: {
            Ref: 'AnotherFuncLambdaVersionha2TZXucQgvNN4zjzNnEFIaTGAQxdp7jICMvFkl0',
          },
        },
      };

      return expect(awsCompileFunctions.compileFunctions())
        .to.be.fulfilled.then(() => {
          expect(
            awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Outputs
          ).to.deep.equal(expectedOutputs);

          // Change configuration
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate = {
            Resources: {},
            Outputs: {},
          };

          _.set(
            awsCompileFunctions,
            'serverless.service.functions.func.environment.MY_ENV_VAR',
            'myvalue'
          );

          return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled;
        })
        .then(() => {
          // Expect different version hash
          _.set(expectedOutputs, 'FuncLambdaFunctionQualifiedArn', {
            Description: 'Current Lambda function version',
            Value: { Ref: 'FuncLambdaVersionYqfesG4U7X9KW8rtI9WywGLkurgescFGCy7rnMy8o' },
          });

          expect(
            awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Outputs
          ).to.deep.equal(expectedOutputs);
        });
    });

    it('should include description under version too if function is specified', () => {
      awsCompileFunctions.serverless.service.functions = {
        func: {
          handler: 'func.function.handler',
          description: 'Lambda function description',
        },
      };

      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
        expect(
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .FuncLambdaVersionUF9qY6un3qUVhv62q1QPfZm4qaYxyEJXKjFTLIZ5Ig.Properties.Description
        ).to.equal('Lambda function description');
      });
    });

    it('should not create function output objects when "versionFunctions" is false', () => {
      awsCompileFunctions.serverless.service.provider.versionFunctions = false;
      awsCompileFunctions.serverless.service.functions = {
        func: {
          handler: 'func.function.handler',
        },
        anotherFunc: {
          handler: 'anotherFunc.function.handler',
        },
      };

      const expectedOutputs = {};

      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
        expect(
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Outputs
        ).to.deep.equal(expectedOutputs);
      });
    });

    it('should set function declared reserved concurrency limit', () => {
      const s3Folder = awsCompileFunctions.serverless.service.package.artifactDirectoryName;
      const s3FileName = awsCompileFunctions.serverless.service.package.artifact
        .split(path.sep)
        .pop();
      awsCompileFunctions.serverless.service.functions = {
        func: {
          handler: 'func.function.handler',
          name: 'new-service-dev-func',
          reservedConcurrency: 5,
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
          ReservedConcurrentExecutions: 5,
          Role: { 'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'] },
          Runtime: 'nodejs12.x',
          Timeout: 6,
        },
      };

      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
        expect(
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .FuncLambdaFunction
        ).to.deep.equal(compiledFunction);
      });
    });

    it('should set function declared provisioned concurrency limit', () => {
      awsCompileFunctions.serverless.service.functions = {
        func: {
          handler: 'func.function.handler',
          name: 'new-service-dev-func',
          provisionedConcurrency: 5,
          versionFunction: false,
        },
      };

      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
        expect(
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .FuncLambdaVersion.Properties.ProvisionedConcurrencyConfig
        ).to.deep.equal({ ProvisionedConcurrentExecutions: 5 });
      });
    });

    it('should set function declared reserved concurrency limit even if it is zero', () => {
      const s3Folder = awsCompileFunctions.serverless.service.package.artifactDirectoryName;
      const s3FileName = awsCompileFunctions.serverless.service.package.artifact
        .split(path.sep)
        .pop();
      awsCompileFunctions.serverless.service.functions = {
        func: {
          handler: 'func.function.handler',
          name: 'new-service-dev-func',
          reservedConcurrency: 0,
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
          ReservedConcurrentExecutions: 0,
          Role: { 'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'] },
          Runtime: 'nodejs12.x',
          Timeout: 6,
        },
      };

      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
        expect(
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .FuncLambdaFunction
        ).to.deep.equal(compiledFunction);
      });
    });

    it(
      'should throw an informative error message if non-integer reserved concurrency limit set ' +
        'on function',
      () => {
        awsCompileFunctions.serverless.service.functions = {
          func: {
            handler: 'func.function.handler',
            name: 'new-service-dev-func',
            reservedConcurrency: 'a',
          },
        };

        const errorMessage = [
          'You should use integer as reservedConcurrency value on function: ',
          'new-service-dev-func',
        ].join('');

        return expect(awsCompileFunctions.compileFunctions()).to.be.rejectedWith(errorMessage);
      }
    );

    it('should version only function that is flagged to be versioned', () => {
      awsCompileFunctions.serverless.service.provider.versionFunctions = false;
      awsCompileFunctions.serverless.service.functions = {
        func: {
          handler: 'func.function.handler',
          versionFunction: true,
        },
        anotherFunc: {
          handler: 'anotherFunc.function.handler',
        },
      };

      const expectedOutputs = {
        FuncLambdaFunctionQualifiedArn: {
          Description: 'Current Lambda function version',
          Value: { Ref: 'FuncLambdaVersionRk2uCHjn9BWyD0yH8GzU5kTmGVjCc6ZZx46sUUI1LQ' },
        },
      };

      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {
        expect(
          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Outputs
        ).to.deep.equal(expectedOutputs);
      });
    });
  });

  describe('#compileRole()', () => {
    it('adds the default role with DependsOn values', () => {
      const role = 'IamRoleLambdaExecution';
      const resource = { Properties: {} };
      awsCompileFunctions.compileRole(resource, role);

      expect(resource).to.deep.equal({
        DependsOn: [role],
        Properties: {
          Role: {
            'Fn::GetAtt': [role, 'Arn'],
          },
        },
      });
    });

    it('adds a role based on a logical name with DependsOn values', () => {
      const role = 'LogicalRoleName';
      const resource = { Properties: {} };
      awsCompileFunctions.compileRole(resource, role);

      expect(resource).to.deep.equal({
        DependsOn: [role],
        Properties: {
          Role: {
            'Fn::GetAtt': [role, 'Arn'],
          },
        },
      });
    });

    it('adds a role based on a Fn::GetAtt with DependsOn values', () => {
      const role = { 'Fn::GetAtt': ['Foo', 'Arn'] };
      const resource = { Properties: {} };
      awsCompileFunctions.compileRole(resource, role);

      expect(resource).to.deep.equal({
        DependsOn: ['Foo'],
        Properties: {
          Role: role,
        },
      });
    });

    it('adds a role based on a Fn::ImportValue', () => {
      const role = { 'Fn::ImportValue': 'Foo' };
      const resource = { Properties: {} };
      awsCompileFunctions.compileRole(resource, role);

      expect(resource).to.deep.equal({
        Properties: {
          Role: role,
        },
      });
    });

    it('adds a role based on a predefined arn string', () => {
      const role = 'arn:aws:xxx:*:*';
      const resource = { Properties: {} };
      awsCompileFunctions.compileRole(resource, role);

      expect(resource).to.deep.equal({
        Properties: {
lib/plugins/aws/package/lib/generateCoreTemplate.test.js
lib/plugins/config/config.test.js
lib/plugins/interactiveCli/tabCompletion.test.js
lib/plugins/interactiveCli/initializeService.test.js
lib/plugins/interactiveCli/setupAws.test.js
tests/utils/run-serverless.js
'use strict';

const path = require('path');
const runServerless = require('@serverless/test/run-serverless');

const serverlessPath = path.join(__dirname, '../../');

module.exports = options => runServerless(serverlessPath, options);
artifact
individually
individually-function
regular
32:  versionFunctions: false # optional, default is true
364:## Versioning Deployed Functions
366:By default, the framework creates function versions for every deploy. This behavior is optional, and can be turned off in cases where you don't invoke past versions by their qualifier. If you would like to do this, you can invoke your functions as `arn:aws:lambda:....:function/myFunc:3` to invoke version 3 for example.
368:To turn off this feature, set the provider-level option `versionFunctions`.
372:  versionFunctions: false
375:These versions are not cleaned up by serverless, so make sure you use a plugin or other tool to prune sufficiently old versions. The framework can't clean up versions because it doesn't have information about whether older versions are invoked or not. This feature adds to the number of total stack outputs and resources because a function version is a separate resource from the function it refers to.
alb
alexaSkill
alexaSmartHome
apiGateway
cloudFront
cloudWatchEvent
cloudWatchLog
cognitoUserPool
eventBridge
iot
lib
s3
schedule
sns
sqs
stream
websockets
    ✓ should succeed on invalid input
    ✓ should return paths
    ✓ should not fail with circular references

  #formatLambdaLogEvent()
    ✓ should format invocation report
    ✓ should format invocation failures
    ✓ should format lambda console.log lines
    ✓ should format lambda python logger lines
    ✓ should pass through log lines with no tabs
    ✓ should pass through log lines with tabs but no date

  getS3EndpointForRegion
    ✓ should return standard endpoint for us-east-1
    ✓ should return govcloud endpoint for us-gov-west-1
    ✓ should return china endpoint for cn-north-1

  #getS3ObjectsFromStacks()
    ✓ should return an empty result in case no stacks are provided
    ✓ should return an empty result in case no stacks are provided


  1305 passing (4s)
  8 pending

 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: calling a class method: should execute (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed



~~~

#### 19. bash

~~~
cat lib/plugins/aws/package/lib/generateCoreTemplate.test.js | head -90; cat node_modules/@serverless/test/run-serverless.js; ls tests/fixtures 2>/dev/null; grep -n "existing: true" -B12 -A50 lib/plugins/aws/package/compile/events/s3/index.test.js | sed -n 1,110p; sed -n 1,60p lib/plugins/aws/package/compile/events/s3/index.test.js
~~~

**Result 19**

~~~
exit code 0, 0.3s
'use strict';

const chai = require('chai');
const runServerless = require('../../../../../tests/utils/run-serverless');
const expect = require('chai').expect;

chai.use(require('chai-as-promised'));

describe('#generateCoreTemplate()', () => {
  it('should reject non-HTTPS requests to the deployment bucket', () =>
    runServerless({
      config: { service: 'irrelevant', provider: 'aws' },
      cliArgs: ['package'],
    }).then(serverless => {
      const serverlessDeploymentBucketPolicy =
        serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ServerlessDeploymentBucketPolicy;

      expect(serverlessDeploymentBucketPolicy).to.exist;
      expect(serverlessDeploymentBucketPolicy.Type).to.equal('AWS::S3::BucketPolicy');
      expect(serverlessDeploymentBucketPolicy.Properties).to.exist;
      expect(serverlessDeploymentBucketPolicy.Properties.Bucket).to.deep.equal({
        Ref: 'ServerlessDeploymentBucket',
      });

      expect(serverlessDeploymentBucketPolicy.Properties.PolicyDocument).to.exist;
      expect(serverlessDeploymentBucketPolicy.Properties.PolicyDocument.Statement).to.exist;

      expect(serverlessDeploymentBucketPolicy.Properties.PolicyDocument.Statement).to.deep.include({
        Action: 's3:*',
        Effect: 'Deny',
        Principal: '*',
        Resource: [
          {
            'Fn::Join': [
              '',
              [
                'arn:',
                { Ref: 'AWS::Partition' },
                ':s3:::',
                { Ref: 'ServerlessDeploymentBucket' },
                '/*',
              ],
            ],
          },
        ],
        Condition: {
          Bool: { 'aws:SecureTransport': false },
        },
      });
    }));

  it('should use a custom bucket if specified', () => {
    const bucketName = 'com.serverless.deploys';

    return runServerless({
      config: {
        service: 'irrelevant',
        provider: { name: 'aws', deploymentBucket: bucketName },
      },
      cliArgs: ['package'],
    }).then(serverless => {
      const template = serverless.service.provider.compiledCloudFormationTemplate;
      expect(template.Outputs.ServerlessDeploymentBucketName.Value).to.equal(bucketName);
      expect(template.Resources.ServerlessDeploymentBucket).to.not.exist;
      expect(template.Resources.ServerlessDeploymentBucketPolicy).to.not.exist;
    });
  });

  it('should enable S3 Block Public Access if specified', () =>
    runServerless({
      config: {
        service: 'irrelevant',
        provider: {
          name: 'aws',
          deploymentBucketObject: {
            blockPublicAccess: true,
          },
        },
      },
      cliArgs: ['package'],
    }).then(serverless => {
      expect(
        serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ServerlessDeploymentBucket.Properties
      ).to.deep.include({
        PublicAccessBlockConfiguration: {
          BlockPublicAcls: true,
          BlockPublicPolicy: true,
          IgnorePublicAcls: true,
'use strict';

const ensureString = require('type/string/ensure');
const ensureIterable = require('type/iterable/ensure');
const ensurePlainObject = require('type/plain-object/ensure');
const ensurePlainFunction = require('type/plain-function/ensure');
const cjsResolveSync = require('ncjsm/resolve/sync');
const { writeJson } = require('fs-extra');
const { entries, values } = require('lodash');
const path = require('path');
const overrideEnv = require('process-utils/override-env');
const overrideCwd = require('process-utils/override-cwd');
const overrideArgv = require('process-utils/override-argv');
const sinon = require('sinon');
const resolveEnv = require('./resolve-env');
const disableServerlessStatsRequests = require('./disable-serverless-stats-requests');
const provisionTmpDir = require('./provision-tmp-dir');
const configureAwsRequestStub = require('./configure-aws-request-stub');
const preventCircularDepPropertyWarning = require('./prevent-circular-dep-property-warning');

const resolveServerless = (serverlessPath, modulesCacheStub, callback) => {
  if (!modulesCacheStub) {
    disableServerlessStatsRequests(serverlessPath);
    return callback(require(serverlessPath));
  }

  const { restore: restoreProcessWarnings } = preventCircularDepPropertyWarning();
  const originalCache = Object.assign({}, require.cache);
  for (const key of Object.keys(require.cache)) delete require.cache[key];
  disableServerlessStatsRequests(serverlessPath);
  for (const [key, value] of entries(modulesCacheStub)) require.cache[key] = { exports: value };

  const restore = () => {
    for (const key of Object.keys(require.cache)) delete require.cache[key];
    Object.assign(require.cache, originalCache);
    restoreProcessWarnings();
  };
  try {
    return callback(require(serverlessPath)).then(
      (result) => {
        restore();
        return result;
      },
      (error) => {
        restore();
        throw error;
      }
    );
  } catch (error) {
    restore();
    throw error;
  }
};

const resolveCwd = ({ cwd, config }) =>
  new Promise((resolve) => {
    if (cwd) return resolve(cwd);
    return resolve(
      provisionTmpDir().then((tmpDirPath) =>
        writeJson(path.join(tmpDirPath, 'serverless.json'), config).then(() => tmpDirPath)
      )
    );
  });

module.exports = (
  serverlessPath,
  {
    cwd,
    config,
    cliArgs,
    env,
    envWhitelist,
    pluginPathsBlacklist,
    lifecycleHookNamesBlacklist,
    lastLifecycleHookName,
    awsRequestStubMap,
    modulesCacheStub,
    shouldStubSpawn,
    hooks = {},
  }
) =>
  new Promise((resolve) => {
    serverlessPath = path.resolve(
      ensureString(serverlessPath, {
        errorMessage: "Expected 'serverlessPath' to be a string. Received: %v",
      })
    );
    try {
      require.resolve(serverlessPath);
    } catch (error) {
      throw new TypeError(
        `Provided 'serverlessPath' (${serverlessPath}) ` +
          `doesn't point a working
...[3525 characters omitted]...
in)
                      );
                      for (const [index, Plugin] of pluginConstructorsBlacklist.entries()) {
                        if (!blacklistedPlugins.some((plugin) => plugin instanceof Plugin)) {
                          throw new Error(
                            `Didn't resolve a plugin instance for ${pluginPathsBlacklist[index]}`
                          );
                        }
                      }

                      const { hooks: lifecycleHooks } = pluginManager;
                      const unconfirmedLifecycleHookNames = new Set(lifecycleHookNamesBlacklist);
                      for (const hookName of Object.keys(lifecycleHooks)) {
                        unconfirmedLifecycleHookNames.delete(hookName);
                        if (lifecycleHookNamesBlacklist.includes(hookName)) {
                          delete lifecycleHooks[hookName];
                          continue;
                        }

                        lifecycleHooks[hookName] = lifecycleHooks[hookName].filter(
                          (hookData) =>
                            !blacklistedPlugins.some((blacklistedPlugin) =>
                              values(blacklistedPlugin.hooks).includes(hookData.hook)
                            )
                        );
                      }
                      if (unconfirmedLifecycleHookNames.size) {
                        throw new Error(
                          `${Array.from(unconfirmedLifecycleHookNames).join(
                            ', '
                          )} blacklisted lifecycle hook names were not recognized.`
                        );
                      }

                      if (lastLifecycleHookName) {
                        const { getHooks } = pluginManager;
                        let hasLastHookFinalized = null;
                        pluginManager.getHooks = function (events) {
                          if (hasLastHookFinalized) return [];
                          if (hasLastHookFinalized === false) return getHooks.call(this, events);
                          const lastEventIndex = events.indexOf(lastLifecycleHookName);
                          if (lastEventIndex === -1) return getHooks.call(this, events);
                          events = events.slice(0, lastEventIndex + 1);
                          const eventHooks = getHooks.call(this, events);
                          if (!eventHooks.length) {
                            hasLastHookFinalized = true;
                            return eventHooks;
                          }
                          hasLastHookFinalized = false;
                          const lastHook = eventHooks[eventHooks.length - 1];
                          const hookFunction = lastHook.hook;
                          lastHook.hook = function () {
                            try {
                              return Promise.resolve(hookFunction.call(this)).then(
                                (result) => {
                                  hasLastHookFinalized = true;
                                  return result;
                                },
                                (error) => {
                                  hasLastHookFinalized = true;
                                  throw error;
                                }
                              );
                            } catch (error) {
                              hasLastHookFinalized = true;
                              throw error;
                            }
                          };
                          return eventHooks;
                        };
                      }

                      if (awsRequestStubMap) {
                        configureAwsRequestStub(serverless.getProvider('aws'), awsRequestStubMap);
                      }

                      // Run plugin manager hooks
                      return serverless
                        .run()
                        .then(() => {
                          if (hooks.after) return hooks.after(serverless);
                          return null;
                        })
                        .then(() => serverless);
                    });
                  })
                )
              )
            );
          }
        )
      )
    );
  });
242-    });
243-  });
244-
245-  describe('#existingS3Buckets()', () => {
246-    it('should create the necessary resources for the most minimal configuration', () => {
247-      awsCompileS3Events.serverless.service.functions = {
248-        first: {
249-          name: 'first',
250-          events: [
251-            {
252-              s3: {
253-                bucket: 'existing-s3-bucket',
254:                existing: true,
255-              },
256-            },
257-          ],
258-        },
259-      };
260-
261-      return expect(awsCompileS3Events.existingS3Buckets()).to.be.fulfilled.then(() => {
262-        const {
263-          Resources,
264-        } = awsCompileS3Events.serverless.service.provider.compiledCloudFormationTemplate;
265-
266-        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
267-        expect(addCustomResourceToServiceStub.args[0][1]).to.equal('s3');
268-        expect(addCustomResourceToServiceStub.args[0][2]).to.deep.equal([
269-          {
270-            Action: ['s3:PutBucketNotification', 's3:GetBucketNotification'],
271-            Effect: 'Allow',
272-            Resource: {
273-              'Fn::Join': [
274-                ':',
275-                [
276-                  'arn',
277-                  {
278-                    Ref: 'AWS::Partition',
279-                  },
280-                  's3',
281-                  '',
282-                  '',
283-                  'existing-s3-bucket',
284-                ],
285-              ],
286-            },
287-          },
288-          {
289-            Action: ['lambda:AddPermission', 'lambda:RemovePermission'],
290-            Effect: 'Allow',
291-            Resource: {
292-              'Fn::Join': [
293-                ':',
294-                [
295-                  'arn',
296-                  {
297-                    Ref: 'AWS::Partition',
298-                  },
299-                  'lambda',
300-                  {
301-                    Ref: 'AWS::Region',
302-                  },
303-                  {
304-                    Ref: 'AWS::AccountId',
--
327-    });
328-
329-    it('should create the necessary resources for a service using different config parameters', () => {
330-      awsCompileS3Events.serverless.service.functions = {
331-        first: {
332-          name: 'second',
333-          events: [
334-            {
335-              s3: {
336-                bucket: 'existing-s3-bucket',
337-                event: 's3:ObjectCreated:Put',
338-                rules: [{ prefix: 'uploads' }, { suffix: '.jpg' }],
339:                existing: true,
340-              },
341-            },
342-          ],
343-        },
344-      };
345-
346-      return expect(awsCompileS3Events.existingS3Buckets()).to.be.fulfilled.then(() => {
347-        const {
348-          Resources,
349-        } = awsCompileS3Events.serverless.service.provider.compiledCloudFormationTemplate;
350-
351-        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
352-        expect(addCustomResourceToServiceStub.args[0][1]).to.equal('s3');
353-        expect(addCustomResourceToServiceStub.args[0][2]).to.deep.equal([
354-          {
355-            Action: ['s3:PutBucketNotification', 's3:GetBucketNotification'],
356-            Effect: 'Allow',
357-            Resource: {
358-              'Fn::Join': [
359-                ':',
360-                [
361-                  'arn',
362-                  {
363-                    Ref: 'AWS::Partition',
364-                  },
365-                  's3',
366-                  '',
367-                  '',
368-                  'existing-s3-bucket',
369-                ],
370-              ],
371-            },
372-          },
'use strict';

/* eslint-disable no-unused-expressions */

const sinon = require('sinon');
const chai = require('chai');
const proxyquire = require('proxyquire').noCallThru();
const AwsProvider = require('../../../../provider/awsProvider');
const Serverless = require('../../../../../../Serverless');

const { expect } = chai;
chai.use(require('sinon-chai'));
chai.use(require('chai-as-promised'));

describe('AwsCompileS3Events', () => {
  let serverless;
  let awsCompileS3Events;
  let addCustomResourceToServiceStub;

  beforeEach(() => {
    addCustomResourceToServiceStub = sinon.stub().resolves();
    const AwsCompileS3Events = proxyquire('./index', {
      '../../../../customResources': {
        addCustomResourceToService: addCustomResourceToServiceStub,
      },
    });
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileS3Events = new AwsCompileS3Events(serverless);
    awsCompileS3Events.serverless.service.service = 'new-service';
  });

  describe('#constructor()', () => {
    it('should set the provider variable to an instance of AwsProvider', () =>
      expect(awsCompileS3Events.provider).to.be.instanceof(AwsProvider));
  });

  describe('#newS3Buckets()', () => {
    it('should throw an error if s3 event type is not a string or an object', () => {
      awsCompileS3Events.serverless.service.functions = {
        first: {
          events: [
            {
              s3: 42,
            },
          ],
        },
      };

      expect(() => awsCompileS3Events.newS3Buckets()).to.throw(Error);
    });

    it('should throw an error if the "bucket" property is not given', () => {
      awsCompileS3Events.serverless.service.functions = {
        first: {
          events: [
            {
              s3: {
                bucket: null,

~~~

#### 20. bash

~~~
sed -n 1,45p lib/plugins/aws/package/compile/events/eventBridge/index.test.js; grep -n "Resources).to\|FunctionName\|addCustomResourceToServiceStub).to\|firstCall" lib/plugins/aws/package/compile/events/{eventBridge,cognitoUserPool,s3}/index.test.js | head -60; grep -n "files\|resources" -A3 .npmignore package.json | head -30; sed -n 85,135p package.json; grep -rn "getAuthorizer\|authorizer.arn\|FunctionName\['Fn\|\['Fn::GetAtt'\]" lib/plugins/aws --include=*.js | grep -v test.js; sed -n 30,75p docs/providers/aws/guide/functions.md; sed -n 360,385p docs/providers/aws/guide/functions.md; ls node_modules | grep -E "^(proxyquire|sinon|mock-require)$"
~~~

**Result 20**

~~~
exit code 0, 0.4s
'use strict';

/* eslint-disable no-unused-expressions */

const sinon = require('sinon');
const chai = require('chai');
const proxyquire = require('proxyquire').noCallThru();
const AwsProvider = require('../../../../provider/awsProvider');
const Serverless = require('../../../../../../Serverless');

const { expect } = chai;
chai.use(require('sinon-chai'));
chai.use(require('chai-as-promised'));

describe('AwsCompileEventBridgeEvents', () => {
  let serverless;
  let awsCompileEventBridgeEvents;
  let addCustomResourceToServiceStub;

  beforeEach(() => {
    addCustomResourceToServiceStub = sinon.stub().resolves();
    const AwsCompileEventBridgeEvents = proxyquire('./index', {
      '../../../../customResources': {
        addCustomResourceToService: addCustomResourceToServiceStub,
      },
    });
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileEventBridgeEvents = new AwsCompileEventBridgeEvents(serverless);

    awsCompileEventBridgeEvents.serverless.service.service = 'new-service';
  });

  describe('#constructor()', () => {
    it('should set the provider variable to an instance of AwsProvider', () =>
      expect(awsCompileEventBridgeEvents.provider).to.be.instanceof(AwsProvider));
  });

  describe('#compileEventBridgeEvents()', () => {
    it('should throw if the eventBridge config is a string', () => {
      awsCompileEventBridgeEvents.serverless.service.functions = {
        first: {
          name: 'first',
          events: [
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:124:          expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:187:              FunctionName: 'first',
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:243:          expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:327:              FunctionName: 'first',
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:388:          expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:472:              FunctionName: 'first',
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:526:          expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:610:              FunctionName: 'first',
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:662:          expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:725:              FunctionName: 'first',
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:776:          expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:839:              FunctionName: 'first',
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:894:            expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/eventBridge/index.test.js:957:                FunctionName: 'first',
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:363:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:396:            FunctionName: 'first',
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:445:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:478:            FunctionName: 'first',
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:559:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:607:            FunctionName: 'first',
lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:634:            FunctionName: 'second',
lib/plugins/aws/package/compile/events/s3/index.test.js:266:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/s3/index.test.js:321:            FunctionName: 'first',
lib/plugins/aws/package/compile/events/s3/index.test.js:351:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/s3/index.test.js:406:            FunctionName: 'second',
lib/plugins/aws/package/compile/events/s3/index.test.js:457:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/s3/index.test.js:512:            FunctionName: 'second',
lib/plugins/aws/package/compile/events/s3/index.test.js:552:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/s3/index.test.js:638:        expect(addCustomResourceToServiceStub).to.have.been.calledOnce;
lib/plugins/aws/package/compile/events/s3/index.test.js:737:            FunctionName: 'first',
lib/plugins/aws/package/compile/events/s3/index.test.js:768:            FunctionName: 'second',
/usr/bin/grep: .npmignore: No such file or directory
package.json:36:  "files": [
package.json-37-    "bin",
package.json-38-    "lib",
package.json-39-    "scripts/postinstall.js",
--
package.json:81:        "files": [
package.json-82-          "scripts/pkg/*"
package.json-83-        ],
package.json-84-        "parserOptions": {
--
package.json:172:    "filesize": "^3.6.1",
package.json-173-    "fs-extra": "^0.30.0",
package.json-174-    "get-stdin": "^5.0.1",
package.json-175-    "globby": "^6.1.0",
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
    "@serverless/eslint-config": "^1.2.1",
    "@serverless/test": "^3.2.2",
    "chai": "^4.2.0",
    "chai-as-promised": "^7.1.1",
    "child-process-ext": "^2.1.0",
lib/plugins/aws/deployFunction/index.js:99:        RoleName: role['Fn::GetAtt'][0],
lib/plugins/aws/package/compile/events/stream/index.js:113:              if (EventSourceArn['Fn::GetAtt']) {
lib/plugins/aws/package/compile/events/stream/index.js:114:                return EventSourceArn['Fn::GetAtt'][0];
lib/plugins/aws/package/compile/events/stream/index.js:150:                Array.isArray(funcRole['Fn::GetAtt']) &&
lib/plugins/aws/package/compile/events/stream/index.js:151:                funcRole['Fn::GetAtt'].length === 2 &&
lib/plugins/aws/package/compile/events/stream/index.js:152:                typeof funcRole['Fn::GetAtt'][0] === 'string' &&
lib/plugins/aws/package/compile/events/stream/index.js:153:                typeof funcRole['Fn::GetAtt'][1] === 'string' &&
lib/plugins/aws/package/compile/events/stream/index.js:154:                funcRole['Fn::GetAtt'][1] === 'Arn'
lib/plugins/aws/package/compile/events/stream/index.js:156:                dependsOn = funcRole['Fn::GetAtt'][0];
lib/plugins/aws/package/compile/events/sqs/index.js:80:              if (EventSourceArn['Fn::GetAtt']) {
lib/plugins/aws/package/compile/events/sqs/index.js:81:                return EventSourceArn['Fn::GetAtt'][0];
lib/plugins/aws/package/compile/events/sqs/index.js:107:                Array.isArray(funcRole['Fn::GetAtt']) &&
lib/plugins/aws/package/compile/events/sqs/index.js:108:                funcRole['Fn::GetAtt'].length === 2 &&
lib/plugins/aws/package/compile/events/sqs/index.js:109:                typeof funcRole['Fn::GetAtt'][0] === 'string' &&
lib/plugins/aws/package/compile/events/sqs/index.js:110:                typeof funcRole['Fn::GetAtt'][1] === 'string' &&
lib/plugins/aws/package/compile/events/sqs/index.js:111:                funcRole['Fn::GetAtt'][1] === 'Arn'
lib/plugins/aws/package/compile/events/sqs/index.js:113:                dependsOn = `"${funcRole['Fn::GetAtt'][0]}"`;
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:51:            http.authorizer = this.getAuthorizer(http, functionName);
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:222:  getAuthorizer(http, functionName) {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:251:      } else if (authorizer.arn) {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:252:        arn = authorizer.arn;
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js:45:        singlePermissionMapping.event.http.authorizer.arn
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js:53:          typeof authorizer.arn === 'string' &&
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js:54:          awsArnRegExs.cognitoIdpArnExpr.test(authorizer.arn)
lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js:63:              FunctionName: authorizer.arn,
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js:10:      if (event.http.authorizer && event.http.authorizer.arn) {
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js:25:        const authorizerLogicalId = this.provider.naming.getAuthorizerLogicalId(authorizer.name);
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js:28:          typeof authorizer.arn === 'string' &&
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js:29:          awsArnRegExs.cognitoIdpArnExpr.test(authorizer.arn)
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js:32:          authorizerProperties.ProviderARNs = [authorizer.arn];
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js:43:                authorizer.arn,
lib/plugins/aws/package/compile/events/apiGateway/lib/method/authorization.js:34:      const authorizerLogicalId = this.provider.naming.getAuthorizerLogicalId(http.authorizer.name);
lib/plugins/aws/package/compile/events/apiGateway/lib/method/authorization.js:36:      const authorizerArn = http.authorizer.arn;
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:9:    const getAuthorizerNameFromArn = arn => {
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:39:                  name: getAuthorizerNameFromArn(event.websocket.authorizer),
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:84:              if (event.websocket.authorizer.arn) {
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:85:                websocketObj.authorizer.name = getAuthorizerNameFromArn(
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:86:                  event.websocket.authorizer.arn
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:97:                      event.websocket.authorizer.arn,
lib/plugins/aws/package/compile/events/websockets/lib/validate.js:102:                websocketObj.authorizer.permission = event.websocket.authorizer.arn;
lib/plugins/aws/package/compile/functions/index.js:47:            role['Fn::GetAtt'][0]
lib/plugins/aws/lib/naming.js:244:  getAuthorizerLogicalId(functionName) {
  memorySize: 512 # optional, in MB, default is 1024
  timeout: 10 # optional, in seconds, default is 6
  versionFunctions: false # optional, default is true
  tracing:
    lambda: true # optional, enables tracing for all functions (can be true (true equals 'Active') 'Active' or 'PassThrough')

functions:
  hello:
    handler: handler.hello # required, handler set in AWS Lambda
    name: ${self:provider.stage}-lambdaName # optional, Deployed Lambda name
    description: Description of what the lambda function does # optional, Description to publish to AWS
    runtime: python2.7 # optional overwrite, default is provider runtime
    memorySize: 512 # optional, in MB, default is 1024
    timeout: 10 # optional, in seconds, default is 6
    provisionedConcurrency: 3 # optional, Count of provisioned lambda instances
    reservedConcurrency: 5 # optional, reserved concurrency limit for this function. By default, AWS uses account concurrency limit
    tracing: PassThrough # optional, overwrite, can be 'Active' or 'PassThrough'
```

The `handler` property points to the file and module containing the code you want to run in your function.

```javascript
// handler.js
module.exports.functionOne = function(event, context, callback) {};
```

You can add as many functions as you want within this property.

```yml
# serverless.yml

service: myService

provider:
  name: aws
  runtime: nodejs12.x

functions:
  functionOne:
    handler: handler.functionOne
    description: optional description for your Lambda
  functionTwo:
    handler: handler.functionTwo
  functionThree:
    handler: handler.functionThree
```
## Log Group Resources

By default, the framework will create LogGroups for your Lambdas. This makes it easy to clean up your log groups in the case you remove your service, and make the lambda IAM permissions much more specific and secure.

## Versioning Deployed Functions

By default, the framework creates function versions for every deploy. This behavior is optional, and can be turned off in cases where you don't invoke past versions by their qualifier. If you would like to do this, you can invoke your functions as `arn:aws:lambda:....:function/myFunc:3` to invoke version 3 for example.

To turn off this feature, set the provider-level option `versionFunctions`.

```yml
provider:
  versionFunctions: false
```

These versions are not cleaned up by serverless, so make sure you use a plugin or other tool to prune sufficiently old versions. The framework can't clean up versions because it doesn't have information about whether older versions are invoked or not. This feature adds to the number of total stack outputs and resources because a function version is a separate resource from the function it refers to.

## Dead Letter Queue (DLQ)

When AWS lambda functions fail, they are [retried](http://docs.aws.amazon.com/lambda/latest/dg/retries-on-errors.html). If the retries also fail, AWS has a feature to send information about the failed request to a SNS topic or SQS queue, called the [Dead Letter Queue](http://docs.aws.amazon.com/lambda/latest/dg/dlq.html), which you can use to track and diagnose and react to lambda failures.

You can setup a dead letter queue for your serverless functions with the help of a SNS topic and the `onError` config parameter.

**Note:** You can only provide one `onError` config per function.

### DLQ with SNS
mock-require
proxyquire
sinon

~~~

#### 21. create

~~~
{
 "path": "lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js",
 "content": "'use strict';\n\nconst { expect } = require('chai');\nconst _ = require('lodash');\nconst runServerless = require('../../../../../../tests/utils/run-serverless');\n\nconst albListenerArn =\n  'arn:aws:elasticloadbalancing:us-east-1:123456789012:' +\n  'listener/app/my-load-balancer/50dc6c495c0c9188/f2f7dc8efc522ab2';\n\nconst eventsMap = {\n  'http': [{ http: { path: '/hello', method: 'get' } }],\n  'http (string syntax)': [{ http: 'GET hello' }],\n  'http (lambda integration)': [\n    { http: { path: '/hello', method: 'get', integration: 'lambda' } },\n  ],\n  'http (authorizer as string)': [\n    { http: { path: '/hello', method: 'get', authorizer: 'hello' } },\n  ],\n  'http (authorizer as object)': [\n    { http: { path: '/hello', method: 'get', authorizer: { name: 'hello', type: 'request' } } },\n  ],\n  'websocket': [{ websocket: '$connect' }],\n  'websocket (authorizer as string)': [\n    { websocket: { route: '$connect', authorizer: 'hello' } },\n  ],\n  'websocket (authorizer as object)': [\n    { websocket: { route: '$connect', authorizer: { name: 'hello' } } },\n  ],\n  'alb': [{ alb: { listenerArn: albListenerArn, priority: 1, conditions: { path: '/hello' } } }],\n  'alexaSkill': [{ alexaSkill: 'amzn1.ask.skill.xx-xx-xx-xx' }],\n  'alexaSmartHome': [{ alexaSmartHome: 'amzn1.ask.skill.xx-xx-xx-xx' }],\n  'cloudwatchEvent': [{ cloudwatchEvent: { event: { source: ['aws.ec2'] } } }],\n  'cloudwatchLog': [{ cloudwatchLog: '/aws/lambda/other' }],\n  'cognitoUserPool': [{ cognitoUserPool: { pool: 'MyPool', trigger: 'PreSignUp' } }],\n  'iot': [{ iot: { sql: \"SELECT * FROM 'some_topic'\" } }],\n  's3': [\n    { s3: 'photos' },\n    { s3: { bucket: 'photos', event: 's3:ObjectRemoved:*', rules: [{ prefix: 'a/' }] } },\n  ],\n  'schedule': [{ schedule: 'rate(10 minutes)' }],\n  'sns': [{ sns: 'topic' }],\n  'sns (arn)': [{ sns: 'arn:aws:sns:us-east-1:123456789012:topic' }],\n  'sns (filter policy)': [\n    { sns: { topicName: 'topic', displayName: 'Topic', filterPolicy: { pet: ['dog'] } } },\n  ],\n  'sqs': [{ sqs: 'arn:aws:sqs:us-east-1:123456789012:queue' }],\n  'stream (kinesis)': [{ stream: 'arn:aws:kinesis:us-east-1:123456789012:stream/foo' }],\n  'stream (dynamodb)': [{ stream: 'arn:aws:dynamodb:us-east-1:123456789012:table/foo/stream/1' }],\n};\n\nconst functionArn = { 'Fn::GetAtt': ['HelloLambdaFunction', 'Arn'] };\nconst aliasArn = { 'Fn::Join': [':', [functionArn, 'provisioned']] };\n\nconst packageFunction = functionConfig =>\n  runServerless({\n    config: {\n      service: 'test',\n      provider: { name: 'aws', runtime: 'nodejs12.x' },\n      functions: { hello: Object.assign({ handler: 'handler.hello' }, functionConfig) },\n    },\n    cliArgs: ['package'],\n  }).then(\n    serverless => serverless.service.provider.compiledCloudFormationTemplate.Resources\n  );\n\n// Resources configured for events, stripped out of (tested separately) dependencies information\nconst getEventResources = resources =>\n  _.mapValues(\n    _.omitBy(resources, ({ Type }) =>\n      [\n        'AWS::Lambda::Function',\n        'AWS::Lambda::Version',\n        'AWS::Lambda::Alias',\n        'AWS::ApiGateway::Deployment',\n        'AWS::ApiGatewayV2::Deployment',\n        'AWS::ApiGatewayV2::Stage',\n      ].includes(Type)\n    ),\n    resource => _.omit(resource, 'DependsOn')\n  );\n\nconst replaceDeep = (value, from, to) => {\n  if (_.isEqual(value, from)) return to;\n  if (Array.isArray(value)) return value.map(item => replaceDeep(item, from, to));\n  if (_.isPlainObject(value)) return _.mapValues(value, item => replaceDeep(item, from, to));\n  return value;\n};\n\ndescribe('Events of functions with provisioned concurrency', () => {\n  _.forEach(eventsMap, (events, name) => {\n    it(`should target provisioned alias with \"${name}\" event`, () =>\n      Promise.resolve()\n        .then(() => packageFunction({ events: _.cloneDeep(events) }))\n        .then(regularResources =>\n          packageFunction({ events: _.cloneDeep(events), provisionedConcurrency: 5 }).then(\n            resources => {\n              const regularEventResources = getEventResources(regularResources);\n              const expectedEventResources = replaceDeep(\n                regularEventResources,\n                functionArn,\n                aliasArn\n              );\n              expect(expectedEventResources).to.not.deep.equal(regularEventResources);\n              expect(getEventResources(resources)).to.deep.equal(expectedEventResources);\n\n              // Alias needs to exist, before it's referenced in those\n              const dependentResources = _.filter(resources, ({ Type }) =>\n                ['AWS::Lambda::Permission', 'AWS::Lambda::EventSourceMapping'].includes(Type)\n              );\n              expect(dependentResources).to.not.have.length(0);\n              for (const resource of dependentResources) {\n                expect([].concat(resource.DependsOn)).to.include('HelloProvConcLambdaAlias');\n              }\n            }\n          )\n        ));\n  });\n\n  it('should not affect functions without provisioned concurrency', () =>\n    runServerless({\n      config: {\n        service: 'test',\n        provider: { name: 'aws', runtime: 'nodejs12.x' },\n        functions: {\n          hello: {\n            handler: 'handler.hello',\n            provisionedConcurrency: 5,\n            events: [{ http: { path: '/hello', method: 'get', authorizer: 'auth' } }],\n          },\n          auth: { handler: 'handler.auth' },\n        },\n      },\n      cliArgs: ['package'],\n    }).then(serverless => {\n      const { Resources } = serverless.service.provider.compiledCloudFormationTemplate;\n      expect(Resources.HelloLambdaPermissionApiGateway.Properties.FunctionName).to.deep.equal(\n        aliasArn\n      );\n      expect(Resources.AuthLambdaPermissionApiGateway.Properties.FunctionName).to.deep.equal({\n        'Fn::GetAtt': ['AuthLambdaFunction', 'Arn'],\n      });\n      expect(Resources.AuthLambdaPermissionApiGateway).to.not.have.property('DependsOn');\n      expect(_.filter(Resources, { Type: 'AWS::Lambda::Alias' })).to.have.length(1);\n    }));\n});\n"
}
~~~

**Result 21**

~~~
Created lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/functions/index.test.js",
 "old": "    it('should set function declared provisioned concurrency limit', () => {\n      awsCompileFunctions.serverless.service.functions = {\n        func: {\n          handler: 'func.function.handler',\n          name: 'new-service-dev-func',\n          provisionedConcurrency: 5,\n          versionFunction: false,\n        },\n      };\n\n      return expect(awsCompileFunctions.compileFunctions()).to.be.fulfilled.then(() => {\n        expect(\n          awsCompileFunctions.serverless.service.provider.compiledCloudFormationTemplate.Resources\n            .FuncLambdaVersion.Properties.ProvisionedConcurrencyConfig\n        ).to.deep.equal({ ProvisionedConcurrentExecutions: 5 });\n      });\n    });\n",
 "new": "    describe('provisioned concurrency', () => {\n      const compile = functionConfig => {\n        const { service } = awsCompileFunctions.serverless;\n        service.provider.compiledCloudFormationTemplate = { Resources: {}, Outputs: {} };\n        service.functions = {\n          func: Object.assign(\n            { handler: 'func.function.handler', name: 'new-service-dev-func' },\n            functionConfig\n          ),\n        };\n        return awsCompileFunctions\n          .compileFunctions()\n          .then(() => service.provider.compiledCloudFormationTemplate.Resources);\n      };\n      const getVersionIds = resources =>\n        Object.keys(resources).filter(id => resources[id].Type === 'AWS::Lambda::Version');\n\n      [undefined, true, false].forEach(versionFunction => {\n        it(`should be set on alias when \"versionFunction\" is ${versionFunction}`, () =>\n          compile({ provisionedConcurrency: 5, versionFunction }).then(resources => {\n            const versionIds = getVersionIds(resources);\n            expect(versionIds).to.have.length(1);\n            expect(resources[versionIds[0]].Properties).to.not.have.property(\n              'ProvisionedConcurrencyConfig'\n            );\n            // Outdated versions should be left only if versioning is on\n            expect(resources[versionIds[0]].DeletionPolicy).to.equal(\n              versionFunction === false ? undefined : 'Retain'\n            );\n            expect(resources.FuncProvConcLambdaAlias).to.deep.equal({\n              Type: 'AWS::Lambda::Alias',\n              Properties: {\n                FunctionName: { Ref: 'FuncLambdaFunction' },\n                FunctionVersion: { 'Fn::GetAtt': [versionIds[0], 'Version'] },\n                Name: 'provisioned',\n                ProvisionedConcurrencyConfig: { ProvisionedConcurrentExecutions: 5 },\n              },\n            });\n          }));\n      });\n\n      it('should point new version after function was changed', () =>\n        compile({ provisionedConcurrency: 5, versionFunction: false }).then(before =>\n          compile({ provisionedConcurrency: 5, versionFunction: false, memorySize: 512 }).then(\n            after => {\n              expect(getVersionIds(after)).to.not.deep.equal(getVersionIds(before));\n              expect(\n                after.FuncProvConcLambdaAlias.Properties.FunctionVersion['Fn::GetAtt'][0]\n              ).to.equal(getVersionIds(after)[0]);\n            }\n          )\n        ));\n\n      it('should not publish new version when only provisioned concurrency was changed', () =>\n        compile({ provisionedConcurrency: 5 }).then(before =>\n          compile({ provisionedConcurrency: 6 }).then(after =>\n            expect(getVersionIds(after)).to.deep.equal(getVersionIds(before))\n          )\n        ));\n\n      it('should support integer passed as string', () =>\n        compile({ provisionedConcurrency: '5' }).then(resources =>\n          expect(\n            resources.FuncProvConcLambdaAlias.Properties.ProvisionedConcurrencyConfig\n          ).to.deep.equal({ ProvisionedConcurrentExecutions: 5 })\n        ));\n\n      [undefined, null, 0].forEach(provisionedConcurrency => {\n        it(`should not create alias when set to ${provisionedConcurrency}`, () =>\n          compile({ provisionedConcurrency }).then(resources => {\n            expect(resources).to.not.have.property('FuncProvConcLambdaAlias');\n            expect(awsCompileFunctions.serverless.service.functions.func).to.not.have.property(\n              'targetAlias'\n            );\n          }));\n      });\n\n      [true, false].forEach(versionFunction => {\n        it(`should reject non-integer when \"versionFunction\" is ${versionFunction}`, () =>\n          expect(\n            compile({ provisionedConcurrency: 'a', versionFunction })\n          ).to.be.rejectedWith(\n            'You should use integer as provisionedConcurrency value on function: ' +\n              'new-service-dev-func'\n          ));\n      });\n    });\n"
}
~~~

**Result 22**

~~~
Edited lib/plugins/aws/package/compile/functions/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. create

~~~
{
 "path": "lib/plugins/aws/customResources/resources/functionAlias.test.js",
 "content": "'use strict';\n\n/* eslint-disable import/no-extraneous-dependencies */\nconst chai = require('chai');\nconst sinon = require('sinon');\nconst proxyquire = require('proxyquire');\n\nconst { expect } = chai;\nchai.use(require('sinon-chai'));\n\nconst functionArn = 'arn:aws:lambda:us-east-1:123456:function:some-function';\nconst aliasArn = `${functionArn}:provisioned`;\nconst context = {\n  invokedFunctionArn: 'arn:aws:lambda:us-east-1:123456:function:custom-resource',\n};\n\nconst resourcesMap = {\n  s3: {\n    configModule: './lib/bucket',\n    properties: { BucketName: 'bucket', BucketConfigs: [{ Event: 's3:ObjectCreated:*' }] },\n    configMethods: ['updateConfiguration', 'removeConfiguration'],\n    updateMethod: 'updateConfiguration',\n  },\n  cognitoUserPool: {\n    configModule: './lib/userPool',\n    properties: { UserPoolName: 'pool', UserPoolConfigs: [{ Trigger: 'PreSignUp' }] },\n    configMethods: ['updateConfiguration', 'removeConfiguration', 'findUserPoolByName'],\n    updateMethod: 'updateConfiguration',\n  },\n  eventBridge: {\n    configModule: './lib/eventBridge',\n    properties: { EventBridgeConfig: { RuleName: 'rule', Schedule: 'rate(10 minutes)' } },\n    configMethods: [\n      'createEventBus',\n      'deleteEventBus',\n      'updateRuleConfiguration',\n      'updateTargetConfiguration',\n      'removeRuleConfiguration',\n      'removeTargetConfiguration',\n    ],\n    updateMethod: 'updateTargetConfiguration',\n  },\n};\n\nObject.keys(resourcesMap).forEach(name => {\n  const { configModule, properties, configMethods, updateMethod } = resourcesMap[name];\n\n  describe(`Custom resource \"${name}\" function alias support`, () => {\n    let handler;\n    let config;\n    let lambda;\n\n    beforeEach(() => {\n      const resolved = () => ({ promise: () => Promise.resolve() });\n      lambda = {\n        addPermission: sinon.stub().callsFake(resolved),\n        removePermission: sinon.stub().callsFake(resolved),\n      };\n      const Lambda = function() {\n        return lambda;\n      };\n      config = {};\n      configMethods.forEach(method => {\n        config[method] = sinon.stub().resolves({ Id: 'some-id' });\n      });\n      handler = proxyquire(`./${name}/handler`, {\n        [configModule]: Object.assign({ '@noCallThru': true }, config),\n        './lib/permissions': proxyquire(`./${name}/lib/permissions`, {\n          'aws-sdk': { Lambda, '@noCallThru': true },\n          'aws-sdk/clients/lambda': Object.assign(Lambda, { '@noCallThru': true }),\n        }),\n        '../utils': Object.assign({}, require('./utils'), { handlerWrapper: func => func }),\n      }).handler;\n    });\n\n    const run = (RequestType, newProperties, oldProperties) =>\n      handler(\n        {\n          RequestType,\n          ResourceProperties: Object.assign(\n            { FunctionName: 'some-function' },\n            properties,\n            newProperties\n          ),\n          OldResourceProperties:\n            oldProperties &&\n            Object.assign({ FunctionName: 'some-function' }, properties, oldProperties),\n        },\n        context\n      );\n\n    it('should target function when alias is not provided', () =>\n      run('Create', {}).then(() => {\n        const params = lambda.addPermission.args[0][0];\n        expect(params.FunctionName).to.equal('some-function');\n        expect(params.Qualifier).to.equal(undefined);\n        expect(config[updateMethod].args[0][0].lambdaArn).to.equal(functionArn);\n      }));\n\n    it('should target alias when provided', () =>\n      run('Create', { FunctionAlias: 'provisioned' }).then(() => {\n        const params = lambda.addPermission.args[0][0];\n        expect(params.FunctionName).to.equal('some-function');\n        expect(params.Qualifier).to.equal('provisioned');\n        expect(config[updateMethod].args[0][0].lambdaArn).to.equal(aliasArn);\n      }));\n\n    it('should remove permission from alias', () =>\n      run('Delete', { FunctionAlias: 'provisioned' }).then(() => {\n        const params = lambda.removePermission.args[0][0];\n        expect(params.FunctionName).to.equal('some-function');\n        expect(params.Qualifier).to.equal('provisioned');\n      }));\n\n    it('should not touch permissions on update when alias did not change', () =>\n      run('Update', { FunctionAlias: 'provisioned' }, { FunctionAlias: 'provisioned' }).then(\n        () => {\n          expect(lambda.addPermission).to.not.have.been.called;\n          expect(lambda.removePermission).to.not.have.been.called;\n          expect(config[updateMethod].args[0][0].lambdaArn).to.equal(aliasArn);\n        }\n      ));\n\n    it('should move permission when alias was introduced', () =>\n      run('Update', { FunctionAlias: 'provisioned' }, {}).then(() => {\n        expect(lambda.addPermission.args[0][0].Qualifier).to.equal('provisioned');\n        expect(config[updateMethod].args[0][0].lambdaArn).to.equal(aliasArn);\n        expect(lambda.removePermission.args[0][0].Qualifier).to.equal(undefined);\n        expect(lambda.addPermission).to.have.been.calledBefore(config[updateMethod]);\n        expect(lambda.removePermission).to.have.been.calledAfter(config[updateMethod]);\n      }));\n\n    it('should restore function permission when alias was removed', () =>\n      run('Update', {}, { FunctionAlias: 'provisioned' }).then(() => {\n        expect(lambda.addPermission.args[0][0].Qualifier).to.equal(undefined);\n        expect(config[updateMethod].args[0][0].lambdaArn).to.equal(functionArn);\n        // Permission is removed together with alias\n        expect(lambda.removePermission).to.not.have.been.called;\n      }));\n\n    it('should not fail when rolled back to already configured permissions', () => {\n      lambda.addPermission.returns({\n        promise: () =>\n          Promise.reject(Object.assign(new Error('Exists'), { code: 'ResourceConflictException' })),\n      });\n      lambda.removePermission.returns({\n        promise: () =>\n          Promise.reject(\n            Object.assign(new Error('Missing'), { code: 'ResourceNotFoundException' })\n          ),\n      });\n      return run('Update', { FunctionAlias: 'provisioned' }, {}).then(() =>\n        expect(config[updateMethod].args[0][0].lambdaArn).to.equal(aliasArn)\n      );\n    });\n  });\n});\n"
}
~~~

**Result 23**

~~~
Created lib/plugins/aws/customResources/resources/functionAlias.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. create

~~~
{
 "path": "lib/plugins/aws/package/compile/events/provisionedConcurrencyCustomResources.test.js",
 "content": "'use strict';\n\nconst { expect } = require('chai');\nconst sinon = require('sinon');\nconst proxyquire = require('proxyquire').noCallThru();\nconst AwsProvider = require('../../../provider/awsProvider');\nconst Serverless = require('../../../../../Serverless');\n\nconst eventsMap = {\n  s3: {\n    event: { s3: { bucket: 'existing', existing: true } },\n    method: 'existingS3Buckets',\n    resourceId: 'FirstCustomS31',\n  },\n  cognitoUserPool: {\n    event: { cognitoUserPool: { pool: 'existing', trigger: 'PreSignUp', existing: true } },\n    method: 'existingCognitoUserPools',\n    resourceId: 'FirstCustomCognitoUserPool1',\n  },\n  eventBridge: {\n    event: { eventBridge: { schedule: 'rate(10 minutes)' } },\n    method: 'compileEventBridgeEvents',\n    resourceId: 'FirstCustomEventBridge1',\n  },\n};\n\ndescribe('Custom resource based events of functions with provisioned concurrency', () => {\n  Object.keys(eventsMap).forEach(name => {\n    const { event, method, resourceId } = eventsMap[name];\n\n    const compile = functionConfig => {\n      const addCustomResourceToService = sinon.stub().resolves();\n      const Plugin = proxyquire(`./${name}/index`, {\n        '../../../../customResources': { addCustomResourceToService },\n      });\n      const serverless = new Serverless();\n      serverless.service.service = 'new-service';\n      serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };\n      serverless.setProvider('aws', new AwsProvider(serverless));\n      serverless.service.functions = {\n        first: Object.assign({ name: 'some-function', events: [event] }, functionConfig),\n      };\n      return Promise.resolve(new Plugin(serverless)[method]()).then(() => ({\n        resource:\n          serverless.service.provider.compiledCloudFormationTemplate.Resources[resourceId],\n        lambdaStatement: addCustomResourceToService.args[0][2].find(({ Action }) =>\n          Action.includes('lambda:AddPermission')\n        ),\n      }));\n    };\n\n    it(`should target provisioned alias with \"${name}\" event`, () =>\n      compile({}).then(regular =>\n        compile({\n          targetAlias: { name: 'provisioned', logicalId: 'FirstProvConcLambdaAlias' },\n        }).then(({ resource, lambdaStatement }) => {\n          expect(regular.resource.Properties).to.not.have.property('FunctionAlias');\n          expect(resource.Properties).to.deep.equal(\n            Object.assign({}, regular.resource.Properties, { FunctionAlias: 'provisioned' })\n          );\n          expect(resource.DependsOn).to.deep.equal(\n            regular.resource.DependsOn.concat('FirstProvConcLambdaAlias')\n          );\n\n          // Access to both function and its alias is needed, to be able to move permissions\n          expect(lambdaStatement.Resource).to.have.length(2);\n          expect(lambdaStatement.Resource[0]).to.deep.equal(regular.lambdaStatement.Resource);\n          expect(JSON.stringify(lambdaStatement.Resource[1])).to.match(\n            /some-function(?::|\",\")provisioned\"/\n          );\n        })\n      ));\n  });\n});\n"
}
~~~

**Result 24**

~~~
Created lib/plugins/aws/package/compile/events/provisionedConcurrencyCustomResources.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "npx prettier --write lib/plugins/aws/package/compile/events/provisionedConcurrency*.test.js lib/plugins/aws/customResources/resources/functionAlias.test.js lib/plugins/aws/package/compile/functions/index.test.js; npx mocha lib/plugins/aws/package/compile/events/provisionedConcurrency*.test.js lib/plugins/aws/customResources/resources/functionAlias.test.js lib/plugins/aws/package/compile/functions/index.test.js 2>&1 | grep -vE \"^\\s+at \" | tail -150 | cut -c1-200",
 "timeout_s": 600
}
~~~

**Result 25**

~~~
exit code 0, 5.1s
lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js 227ms
lib/plugins/aws/package/compile/events/provisionedConcurrencyCustomResources.test.js 53ms
lib/plugins/aws/customResources/resources/functionAlias.test.js 69ms
lib/plugins/aws/package/compile/functions/index.test.js 346ms
     AssertionError: expected undefined to equal 'provisioned'

  35) Custom resource "cognitoUserPool" function alias support
       should remove permission from alias:
     AssertionError: expected undefined to equal 'provisioned'

  36) Custom resource "cognitoUserPool" function alias support
       should not touch permissions on update when alias did not change:

      AssertionError: expected 'arn:aws:lambda:us-east-1:123456:funct…' to equal 'arn:aws:lambda:us-east-1:123456:funct…'
      + expected - actual

      -arn:aws:lambda:us-east-1:123456:function:some-function
      +arn:aws:lambda:us-east-1:123456:function:some-function:provisioned


  37) Custom resource "cognitoUserPool" function alias support
       should move permission when alias was introduced:
     TypeError: Cannot read properties of undefined (reading '0')

  38) Custom resource "cognitoUserPool" function alias support
       should restore function permission when alias was removed:
     TypeError: Cannot read properties of undefined (reading '0')

  39) Custom resource "cognitoUserPool" function alias support
       should not fail when rolled back to already configured permissions:

      AssertionError: expected 'arn:aws:lambda:us-east-1:123456:funct…' to equal 'arn:aws:lambda:us-east-1:123456:funct…'
      + expected - actual

      -arn:aws:lambda:us-east-1:123456:function:some-function
      +arn:aws:lambda:us-east-1:123456:function:some-function:provisioned


  40) Custom resource "eventBridge" function alias support
       should target alias when provided:
     AssertionError: expected undefined to equal 'provisioned'

  41) Custom resource "eventBridge" function alias support
       should remove permission from alias:
     AssertionError: expected undefined to equal 'provisioned'

  42) Custom resource "eventBridge" function alias support
       should not touch permissions on update when alias did not change:

      AssertionError: expected 'arn:aws:lambda:us-east-1:123456:funct…' to equal 'arn:aws:lambda:us-east-1:123456:funct…'
      + expected - actual

      -arn:aws:lambda:us-east-1:123456:function:some-function
      +arn:aws:lambda:us-east-1:123456:function:some-function:provisioned


  43) Custom resource "eventBridge" function alias support
       should move permission when alias was introduced:
     TypeError: Cannot read properties of undefined (reading '0')

  44) Custom resource "eventBridge" function alias support
       should restore function permission when alias was removed:
     TypeError: Cannot read properties of undefined (reading '0')

  45) Custom resource "eventBridge" function alias support
       should not fail when rolled back to already configured permissions:

      AssertionError: expected 'arn:aws:lambda:us-east-1:123456:funct…' to equal 'arn:aws:lambda:us-east-1:123456:funct…'
      + expected - actual

      -arn:aws:lambda:us-east-1:123456:function:some-function
      +arn:aws:lambda:us-east-1:123456:function:some-function:provisioned


  46) AwsCompileFunctions
       #compileFunctions()
         provisioned concurrency
           should be set on alias when "versionFunction" is undefined:
     ServerlessError: Sorry, at this point,provisioned conncurrency for new-service-dev-func
cannot be setup together with lambda versioning enabled.

If you want to take advantage of provisioned concurrency, please turn off lambda versioning.

We're working on improving that experience, stay tuned for upcoming updates.

  47) AwsCompileFunctions
       #compileFunctions()
         provisioned concurrency
           should be set on alias when "versionFunction" is true:
     ServerlessError: Sorry, at this point,provisioned conncurrency for new-service-dev-func
cannot be setup together with lambda versioning enabled.

If you want to take advantage of provisioned concurrency, please turn off lambda versioning.

We're working on improving that experience, stay tuned for upcoming updates.

  48) AwsCompileFunctions
       #compileFunctions()
         provisioned concurrency
           should be set on alias when "versionFunction" is false:
     AssertionError: expected { …(2) } to not have property 'ProvisionedConcurrencyConfig'

  49) AwsCompileFunctions
       #compileFunctions()
         provisioned concurrency
           should point new version after function was changed:

      AssertionError: expected [ 'FuncLambdaVersion' ] to not deeply equal [ 'FuncLambdaVersion' ]
      + expected - actual



  50) AwsCompileFunctions
       #compileFunctions()
         provisioned concurrency
           should not publish new version when only provisioned concurrency was changed:
     ServerlessError: Sorry, at this point,provisioned conncurrency for new-service-dev-func
cannot be setup together with lambda versioning enabled.

If you want to take advantage of provisioned concurrency, please turn off lambda versioning.

We're working on improving that experience, stay tuned for upcoming updates.

  51) AwsCompileFunctions
       #compileFunctions()
         provisioned concurrency
           should support integer passed as string:
     ServerlessError: Sorry, at this point,provisioned conncurrency for new-service-dev-func
cannot be setup together with lambda versioning enabled.

If you want to take advantage of provisioned concurrency, please turn off lambda versioning.

We're working on improving that experience, stay tuned for upcoming updates.

  52) AwsCompileFunctions
       #compileFunctions()
         provisioned concurrency
           should reject non-integer when "versionFunction" is true:

      AssertionError: expected promise to be rejected with an error including 'You should use integer as provisioned…' but got 'Sorry, at this point,provisioned conn…'
      + expected - actual

      -Sorry, at this point,provisioned conncurrency for new-service-dev-func
      -cannot be setup together with lambda versioning enabled.
      -
      -If you want to take advantage of provisioned concurrency, please turn off lambda versioning.
      -
      -We're working on improving that experience, stay tuned for upcoming updates.
      +You should use integer as provisionedConcurrency value on function: new-service-dev-func






~~~

**Assistant**

~~~
The tests fail for the issue's reason, so on to the implementation, starting with the core.
~~~

#### 26. create

~~~
{
 "path": "lib/plugins/aws/utils/resolveLambdaTarget.js",
 "content": "'use strict';\n\nconst _ = require('lodash');\n\n// Resolves what should be invoked by event sources of given function.\n// It's the function itself, unless its configuration was compiled with a `targetAlias`\n// (e.g. provisioned concurrency is applied only to invocations made through an alias)\n//\n// - `arn` - CloudFormation expression which resolves to the ARN to be invoked\n// - `aliasName` & `aliasLogicalId` - set only if alias is targeted. As `arn` doesn't imply\n//   a dependency on alias resource, resources which require the target to exist at the time of\n//   their creation, need to list `aliasLogicalId` in `DependsOn`\nmodule.exports = (provider, functionName) => {\n  const functionArn = {\n    'Fn::GetAtt': [provider.naming.getLambdaLogicalId(functionName), 'Arn'],\n  };\n  const targetAlias = _.get(provider.serverless.service.functions, [functionName, 'targetAlias']);\n  if (!targetAlias) return { arn: functionArn };\n\n  return {\n    arn: { 'Fn::Join': [':', [functionArn, targetAlias.name]] },\n    aliasName: targetAlias.name,\n    aliasLogicalId: targetAlias.logicalId,\n  };\n};\n"
}
~~~

**Result 26**

~~~
Created lib/plugins/aws/utils/resolveLambdaTarget.js.
~~~

#### 27. edit

~~~
{
 "path": "lib/plugins/aws/lib/naming.js",
 "old": "  getLambdaOnlyVersionLogicalId(functionName) {\n    return `${this.getNormalizedFunctionName(functionName)}LambdaVersion`;\n  },",
 "new": "  getLambdaProvisionedConcurrencyAliasLogicalId(functionName) {\n    return `${this.getNormalizedFunctionName(functionName)}ProvConcLambdaAlias`;\n  },\n  getLambdaProvisionedConcurrencyAliasName() {\n    return 'provisioned';\n  },"
}
~~~

**Result 27**

~~~
Edited lib/plugins/aws/lib/naming.js (1 replacement(s)).
~~~

#### 28. bash

~~~
cat > /tmp/x.py <<'E'
E
sed -n 436,565p lib/plugins/aws/package/compile/functions/index.js; grep -n "HandlerFunctionLogicalId\|QualifiedArn\|LambdaVersion" -r lib/plugins/aws --include=*.js | grep -v test.js | head -20; sed -n 85,160p lib/plugins/aws/lib/naming.test.js | head -5; grep -n "getLambdaVersionOutput\|getLambdaVersion" lib/plugins/aws/lib/naming.test.js
~~~

**Result 28**

~~~
exit code 1, 0.2s

      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        newFunctionObject
      );

      const versionFunction =
        functionObject.versionFunction != null
          ? functionObject.versionFunction
          : this.serverless.service.provider.versionFunctions;

      if (functionObject.provisionedConcurrency) {
        if (versionFunction) {
          const errorMessage = [
            'Sorry, at this point,provisioned conncurrency for ' +
              `${newFunction.Properties.FunctionName}\n`,
            'cannot be setup together with lambda versioning enabled.\n\n',
            'If you want to take advantage of provisioned concurrency, please turn off lambda versioning.\n\n',
            "We're working on improving that experience, stay tuned for upcoming updates.",
          ].join('');
          throw new this.serverless.classes.Error(errorMessage);
        }

        const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);

        if (!_.isInteger(provisionedConcurrency)) {
          throw new this.serverless.classes.Error(
            'You should use integer as provisionedConcurrency value on function: ' +
              `${newFunction.Properties.FunctionName}`
          );
        }

        this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          this.provider.naming.getLambdaOnlyVersionLogicalId(functionName)
        ] = {
          Type: 'AWS::Lambda::Version',
          Properties: {
            FunctionName: { Ref: functionLogicalId },
            ProvisionedConcurrencyConfig: {
              ProvisionedConcurrentExecutions: provisionedConcurrency,
            },
          },
        };
      }

      if (!versionFunction) return null;

      // Create hashes for the artifact and the logical id of the version resource
      // The one for the version resource must include the function configuration
      // to make sure that a new version is created on configuration changes and
      // not only on source changes.
      const fileHash = crypto.createHash('sha256');
      const versionHash = crypto.createHash('sha256');
      fileHash.setEncoding('base64');
      versionHash.setEncoding('base64');

      // Read the file in chunks and add them to the hash (saves memory and performance)
      return BbPromise.fromCallback(cb => {
        const readStream = fs.createReadStream(artifactFilePath);

        readStream
          .on('data', chunk => {
            fileHash.write(chunk);
            versionHash.write(chunk);
          })
          .on('close', () => {
            cb();
          })
          .on('error', error => {
            cb(error);
          });
      }).then(() => {
        // Include function configuration in version id hash (without the Code part)
        const properties = _.omit(_.get(newFunction, 'Properties', {}), 'Code');
        _.forOwn(properties, value => {
          const hashedValue = _.isObject(value) ? JSON.stringify(value) : _.toString(value);
          versionHash.write(hashedValue);
        });

        // Finalize hashes
        fileHash.end();
        versionHash.end();

        const fileDigest = fileHash.read();
        const versionDigest = versionHash.read();

        const newVersion = this.cfLambdaVersionTemplate();

        newVersion.Properties.CodeSha256 = fileDigest;
        newVersion.Properties.FunctionName = { Ref: functionLogicalId };
        if (functionObject.description) {
          newVersion.Properties.Description = functionObject.description;
        }

        // use the version SHA in the logical resource ID of the version because
        // AWS::Lambda::Version resource will not support updates
        const versionLogicalId = this.provider.naming.getLambdaVersionLogicalId(
          functionName,
          versionDigest
        );
        const newVersionObject = {
          [versionLogicalId]: newVersion,
        };

        _.merge(
          this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
          newVersionObject
        );

        // Add function versions to Outputs section
        const functionVersionOutputLogicalId = this.provider.naming.getLambdaVersionOutputLogicalId(
          functionName
        );
        const newVersionOutput = this.cfOutputLatestVersionTemplate();

        newVersionOutput.Value = { Ref: versionLogicalId };

        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Outputs, {
          [functionVersionOutputLogicalId]: newVersionOutput,
        });
      });
    });
  }

  downloadPackageArtifacts() {
    const allFunctions = this.serverless.service.getAllFunctions();
    return BbPromise.each(allFunctions, functionName => this.downloadPackageArtifact(functionName));
  }

  compileFunctions() {
lib/plugins/aws/package/compile/events/eventBridge/index.js:44:              const customResourceFunctionLogicalId = this.provider.naming.getCustomResourceEventBridgeHandlerFunctionLogicalId();
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:146:            const customResourceFunctionLogicalId = this.provider.naming.getCustomResourceCognitoUserPoolHandlerFunctionLogicalId();
lib/plugins/aws/package/compile/events/lib/ensureApiGatewayCloudWatchRole.js:11:    const customResourceFunctionLogicalId = provider.naming.getCustomResourceApiGatewayAccountCloudWatchRoleHandlerFunctionLogicalId();
lib/plugins/aws/package/compile/events/s3/index.js:245:            const customResourceFunctionLogicalId = this.provider.naming.getCustomResourceS3HandlerFunctionLogicalId();
lib/plugins/aws/package/compile/functions/index.js:522:        const newVersion = this.cfLambdaVersionTemplate();
lib/plugins/aws/package/compile/functions/index.js:532:        const versionLogicalId = this.provider.naming.getLambdaVersionLogicalId(
lib/plugins/aws/package/compile/functions/index.js:546:        const functionVersionOutputLogicalId = this.provider.naming.getLambdaVersionOutputLogicalId(
lib/plugins/aws/package/compile/functions/index.js:598:  cfLambdaVersionTemplate() {
lib/plugins/aws/lib/naming.js:160:  getLambdaVersionLogicalId(functionName, sha) {
lib/plugins/aws/lib/naming.js:161:    return `${this.getNormalizedFunctionName(functionName)}LambdaVersion${sha.replace(
lib/plugins/aws/lib/naming.js:172:  getLambdaVersionOutputLogicalId(functionName) {
lib/plugins/aws/lib/naming.js:173:    return `${this.getLambdaLogicalId(functionName)}QualifiedArn`;
lib/plugins/aws/lib/naming.js:176:    return `${this.getLambdaLayerLogicalId(layerName)}QualifiedArn`;
lib/plugins/aws/lib/naming.js:472:  getCustomResourceS3HandlerFunctionLogicalId() {
lib/plugins/aws/lib/naming.js:487:  getCustomResourceCognitoUserPoolHandlerFunctionLogicalId() {
lib/plugins/aws/lib/naming.js:505:  getCustomResourceEventBridgeHandlerFunctionLogicalId() {
lib/plugins/aws/lib/naming.js:518:  getCustomResourceApiGatewayAccountCloudWatchRoleHandlerFunctionLogicalId() {
lib/plugins/aws/customResources/index.js:33:    customResourceFunctionLogicalId = awsProvider.naming.getCustomResourceS3HandlerFunctionLogicalId();
lib/plugins/aws/customResources/index.js:37:    customResourceFunctionLogicalId = awsProvider.naming.getCustomResourceCognitoUserPoolHandlerFunctionLogicalId();
lib/plugins/aws/customResources/index.js:41:    customResourceFunctionLogicalId = awsProvider.naming.getCustomResourceEventBridgeHandlerFunctionLogicalId();
    });
  });

  describe('#getStackName()', () => {
    it('should use the service name & stage if custom stack name not provided', () => {

~~~

#### 29. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/functions/index.js",
 "old": "      if (functionObject.provisionedConcurrency) {\n        if (versionFunction) {\n          const errorMessage = [\n            'Sorry, at this point,provisioned conncurrency for ' +\n              `${newFunction.Properties.FunctionName}\\n`,\n            'cannot be setup together with lambda versioning enabled.\\n\\n',\n            'If you want to take advantage of provisioned concurrency, please turn off lambda versioning.\\n\\n',\n            \"We're working on improving that experience, stay tuned for upcoming updates.\",\n          ].join('');\n          throw new this.serverless.classes.Error(errorMessage);\n        }\n\n        const provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);\n\n        if (!_.isInteger(provisionedConcurrency)) {\n          throw new this.serverless.classes.Error(\n            'You should use integer as provisionedConcurrency value on function: ' +\n              `${newFunction.Properties.FunctionName}`\n          );\n        }\n\n        this.serverless.service.provider.compiledCloudFormationTemplate.Resources[\n          this.provider.naming.getLambdaOnlyVersionLogicalId(functionName)\n        ] = {\n          Type: 'AWS::Lambda::Version',\n          Properties: {\n            FunctionName: { Ref: functionLogicalId },\n            ProvisionedConcurrencyConfig: {\n              ProvisionedConcurrentExecutions: provisionedConcurrency,\n            },\n          },\n        };\n      }\n\n      if (!versionFunction) return null;\n",
 "new": "      let provisionedConcurrency = null;\n      if (functionObject.provisionedConcurrency) {\n        provisionedConcurrency = _.parseInt(functionObject.provisionedConcurrency);\n\n        if (!_.isInteger(provisionedConcurrency)) {\n          throw new this.serverless.classes.Error(\n            'You should use integer as provisionedConcurrency value on function: ' +\n              `${newFunction.Properties.FunctionName}`\n          );\n        }\n      }\n\n      // Provisioned concurrency can be configured only for a published version (or its alias)\n      if (!versionFunction && !provisionedConcurrency) return null;\n"
}
~~~

**Result 29**

~~~
Edited lib/plugins/aws/package/compile/functions/index.js (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/functions/index.js",
 "old": "          newVersion.Properties.Description = functionObject.description;\n        }\n",
 "new": "          newVersion.Properties.Description = functionObject.description;\n        }\n        // With versioning turned off, the version is there only to back the alias.\n        // Do not leave outdated ones\n        if (!versionFunction) delete newVersion.DeletionPolicy;\n"
}
~~~

**Result 30**

~~~
Edited lib/plugins/aws/package/compile/functions/index.js (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/functions/index.js",
 "old": "          [functionVersionOutputLogicalId]: newVersionOutput,\n        });\n      });",
 "new": "          [functionVersionOutputLogicalId]: newVersionOutput,\n        });\n\n        if (!provisionedConcurrency) return;\n\n        // Configure provisioned concurrency on an alias (not on a version), so there's a constant\n        // target for event sources, and so it's not left configured on outdated versions\n        const aliasLogicalId = this.provider.naming.getLambdaProvisionedConcurrencyAliasLogicalId(\n          functionName\n        );\n        const aliasName = this.provider.naming.getLambdaProvisionedConcurrencyAliasName();\n\n        // Ensure event sources target the alias (see `utils/resolveLambdaTarget.js`)\n        functionObject.targetAlias = { name: aliasName, logicalId: aliasLogicalId };\n\n        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {\n          [aliasLogicalId]: {\n            Type: 'AWS::Lambda::Alias',\n            Properties: {\n              FunctionName: { Ref: functionLogicalId },\n              FunctionVersion: { 'Fn::GetAtt': [versionLogicalId, 'Version'] },\n              Name: aliasName,\n              ProvisionedConcurrencyConfig: {\n                ProvisionedConcurrentExecutions: provisionedConcurrency,\n              },\n            },\n          },\n        });\n      });"
}
~~~

**Result 31**

~~~
Edited lib/plugins/aws/package/compile/functions/index.js (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js",
 "old": "const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');\n\nmodule.exports = {\n  compilePermissions() {\n    this.permissionMapping.forEach(singlePermissionMapping => {",
 "new": "const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');\nconst resolveLambdaTarget = require('../../../../../utils/resolveLambdaTarget');\n\nmodule.exports = {\n  compilePermissions() {\n    this.permissionMapping.forEach(singlePermissionMapping => {\n      const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n        this.provider,\n        singlePermissionMapping.event.functionName\n      );"
}
~~~

**Result 32**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js",
 "old": "        [lambdaPermissionLogicalId]: {\n          Type: 'AWS::Lambda::Permission',\n          Properties: {\n            FunctionName: {\n              'Fn::GetAtt': [singlePermissionMapping.lambdaLogicalId, 'Arn'],\n            },\n            Action: 'lambda:InvokeFunction',\n            Principal: 'apigateway.amazonaws.com',\n            SourceArn: {\n              'Fn::Join': [\n                '',\n                [\n                  'arn:',\n                  { Ref: 'AWS::Partition' },\n                  ':execute-api:',\n                  { Ref: 'AWS::Region' },\n                  ':',\n                  { Ref: 'AWS::AccountId' },\n                  ':',\n                  this.provider.getApiGatewayRestApiId(),\n                  '/*/*',\n                ],\n              ],\n            },\n          },\n        },\n      });",
 "new": "        [lambdaPermissionLogicalId]: Object.assign(\n          {\n            Type: 'AWS::Lambda::Permission',\n            Properties: {\n              FunctionName: targetArn,\n              Action: 'lambda:InvokeFunction',\n              Principal: 'apigateway.amazonaws.com',\n              SourceArn: {\n                'Fn::Join': [\n                  '',\n                  [\n                    'arn:',\n                    { Ref: 'AWS::Partition' },\n                    ':execute-api:',\n                    { Ref: 'AWS::Region' },\n                    ':',\n                    { Ref: 'AWS::AccountId' },\n                    ':',\n                    this.provider.getApiGatewayRestApiId(),\n                    '/*/*',\n                  ],\n                ],\n              },\n            },\n          },\n          aliasLogicalId && { DependsOn: aliasLogicalId }\n        ),\n      });"
}
~~~

**Result 33**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js",
 "old": "          [authorizerPermissionLogicalId]: {\n            Type: 'AWS::Lambda::Permission',\n            Properties: {\n              FunctionName: authorizer.arn,\n              Action: 'lambda:InvokeFunction',\n              Principal: 'apigateway.amazonaws.com',\n            },\n          },\n        });",
 "new": "          [authorizerPermissionLogicalId]: Object.assign(\n            {\n              Type: 'AWS::Lambda::Permission',\n              Properties: {\n                FunctionName: authorizer.arn,\n                Action: 'lambda:InvokeFunction',\n                Principal: 'apigateway.amazonaws.com',\n              },\n            },\n            authorizer.aliasLogicalId && { DependsOn: authorizer.aliasLogicalId }\n          ),\n        });"
}
~~~

**Result 34**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js",
 "old": "        this.getMethodIntegration(event.http, lambdaLogicalId, methodLogicalId),",
 "new": "        this.getMethodIntegration(\n          event.http,\n          resolveLambdaTarget(this.provider, event.functionName).arn\n        ),"
}
~~~

**Result 35**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 36**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "  getMethodIntegration(http, lambdaLogicalId) {",
 "new": "  getMethodIntegration(http, lambdaArn) {"
}
~~~

**Result 37**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "              { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },",
 "new": "              lambdaArn,"
}
~~~

**Result 38**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 39. bash

~~~
grep -rn "getLambdaArn\|authorizer: {" lib/plugins/aws/package/compile/events/apiGateway | head -20; cat lib/plugins/aws/package/compile/events/apiGateway/lib/method/authorization.js; grep -n "authorizer).to\|authorizer.arn).to" -r lib/plugins/aws/package/compile/events/apiGateway | head; sed -n 1,30p lib/plugins/aws/package/compile/events/websockets/lib/validate.js; sed -n 75,130p lib/plugins/aws/package/compile/events/websockets/lib/permissions.test.js
~~~

**Result 39**

~~~
exit code 0, 0.2s
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:240:        arn = this.getLambdaArn(authorizer);
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:260:        arn = this.getLambdaArn(name);
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:546:  getLambdaArn(name) {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:259:              authorizer: {},
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:278:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:300:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:322:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:375:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:439:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:463:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:491:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:518:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:962:      authorizer: {},
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1011:      authorizer: {},
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1018:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1045:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1070:              authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1279:              authorizer: {},
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.test.js:27:          authorizer: {
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.test.js:72:          authorizer: {
'use strict';

const _ = require('lodash');
const awsArnRegExs = require('../../../../../../utils/arnRegularExpressions');

module.exports = {
  getMethodAuthorization(http) {
    if (_.get(http, 'authorizer.type') === 'AWS_IAM') {
      return {
        Properties: {
          AuthorizationType: 'AWS_IAM',
        },
      };
    }

    if (http.authorizer) {
      if (http.authorizer.type && http.authorizer.authorizerId) {
        const authReturn = {
          Properties: {
            AuthorizationType: http.authorizer.type,
            AuthorizerId: http.authorizer.authorizerId,
          },
        };
        if (
          http.authorizer.type.toUpperCase() === 'COGNITO_USER_POOLS' &&
          http.authorizer.scopes &&
          http.authorizer.scopes.length
        ) {
          authReturn.Properties.AuthorizationScopes = http.authorizer.scopes;
        }
        return authReturn;
      }

      const authorizerLogicalId = this.provider.naming.getAuthorizerLogicalId(http.authorizer.name);

      const authorizerArn = http.authorizer.arn;

      let authorizationType;
      if (typeof authorizerArn === 'string' && awsArnRegExs.cognitoIdpArnExpr.test(authorizerArn)) {
        authorizationType = 'COGNITO_USER_POOLS';
        const cognitoReturn = {
          Properties: {
            AuthorizationType: authorizationType,
            AuthorizerId: { Ref: authorizerLogicalId },
          },
          DependsOn: authorizerLogicalId,
        };
        if (http.authorizer.scopes && http.authorizer.scopes.length) {
          cognitoReturn.Properties.AuthorizationScopes = http.authorizer.scopes;
        }
        return cognitoReturn;
      }
      authorizationType = 'CUSTOM';
      return {
        Properties: {
          AuthorizationType: authorizationType,
          AuthorizerId: { Ref: authorizerLogicalId },
        },
        DependsOn: authorizerLogicalId,
      };
    }

    return {
      Properties: {
        AuthorizationType: 'NONE',
      },
    };
  },
};
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:424:    expect(validated.events[0].http.authorizer.arn).to.deep.equal({
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:428:    expect(validated.events[1].http.authorizer.arn).to.equal('sss:dev-authorizer');
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:981:    expect(validated.events[0].http.authorizer.arn).to.deep.equal({
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1006:    expect(validated.events[0].http.authorizer.arn).to.equal('xxx:dev-authorizer');
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1032:    expect(validated.events[0].http.authorizer.arn).to.deep.equal({
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1059:    expect(validated.events[0].http.authorizer.arn).to.equal('xxx:dev-authorizer');
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js:1085:    expect(validated.events[0].http.authorizer.arn).to.equal('xxx:dev-authorizer');
'use strict';

const _ = require('lodash');

module.exports = {
  validate() {
    const events = [];

    const getAuthorizerNameFromArn = arn => {
      const splitArn = arn.split(':');
      return splitArn[splitArn.length - 1];
    };

    _.forEach(this.serverless.service.functions, (functionObject, functionName) => {
      _.forEach(functionObject.events, event => {
        // check if we have both, `http` and `websocket` events which is not supported
        if (_.has(event, 'websocket') && _.has(event, 'http')) {
          const errorMessage = 'The event type can either be "http" or "websocket" but not both.';
          throw new this.serverless.classes.Error(errorMessage);
        }
        if (_.has(event, 'websocket')) {
          // dealing with the extended object definition
          if (_.isObject(event.websocket)) {
            if (!event.websocket.route) {
              const errorMessage = 'You need to set the "route" when using the websocket event.';
              throw new this.serverless.classes.Error(errorMessage);
            }

            const websocketObj = {
              functionName,
            permission: 'AuthLambdaPermissionWebsockets',
          },
        },
      ],
    };

    return awsCompileWebsocketsEvents.compilePermissions().then(() => {
      const resources =
        awsCompileWebsocketsEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources;

      expect(resources).to.deep.equal({
        FirstLambdaPermissionWebsockets: {
          Type: 'AWS::Lambda::Permission',
          DependsOn: ['WebsocketsApi', 'FirstLambdaFunction'],
          Properties: {
            FunctionName: {
              'Fn::GetAtt': ['FirstLambdaFunction', 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
          },
        },
        AuthLambdaPermissionWebsockets: {
          Type: 'AWS::Lambda::Permission',
          DependsOn: ['WebsocketsApi', 'AuthLambdaPermissionWebsockets'],
          Properties: {
            FunctionName: {
              'Fn::GetAtt': ['AuthLambdaPermissionWebsockets', 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
          },
        },
      });
    });
  });
});

~~~

#### 40. bash

~~~
grep -rn "\.validate()\|this\.validate)" lib/plugins/aws --include=*.js | grep -v test.js; sed -n 228,245p lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js; sed -n 300,325p lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
~~~

**Result 40**

~~~
exit code 0, 0.2s
lib/plugins/aws/metrics/awsMetrics.js:31:    this.validate();
lib/plugins/aws/rollbackFunction/index.js:49:          .then(this.validate)
lib/plugins/aws/remove/index.js:20:          .then(this.validate)
lib/plugins/aws/deployFunction/index.js:29:          .then(this.validate)
lib/plugins/aws/deployList/index.js:18:      'before:deploy:list:log': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/deployList/index.js:19:      'before:deploy:list:functions:log': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/package/compile/events/alb/index.js:21:          this.validated = this.validate();
lib/plugins/aws/package/compile/events/apiGateway/index.js:53:        this.validated = this.validate();
lib/plugins/aws/package/compile/events/websockets/index.js:34:        this.validated = this.validate();
lib/plugins/aws/rollback/index.js:20:      'before:rollback:initialize': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/common/index.js:49:      'aws:common:validate:validate': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/invokeLocal/index.js:61:    return this.validate().then(() => {
lib/plugins/aws/invoke/index.js:28:    return this.validate().then(() => {
lib/plugins/aws/logs/index.js:30:    this.validate();
lib/plugins/aws/info/index.js:48:      'aws:info:validate': () => BbPromise.bind(this).then(this.validate),
    let identitySource;
    let resultTtlInSeconds;
    let identityValidationExpression;
    let claims;
    let authorizerId;
    let scopes;

    if (typeof authorizer === 'string') {
      if (authorizer.toUpperCase() === 'AWS_IAM') {
        type = 'AWS_IAM';
      } else if (authorizer.indexOf(':') === -1) {
        name = authorizer;
        arn = this.getLambdaArn(authorizer);
      } else {
        arn = authorizer;
        name = this.provider.naming.extractAuthorizerNameFromArn(arn);
      }
    } else if (typeof authorizer === 'object') {
      ];
      throw new this.serverless.classes.Error(errorMessage);
    }

    return {
      type,
      name,
      arn,
      authorizerId,
      resultTtlInSeconds,
      identitySource,
      identityValidationExpression,
      claims,
      scopes,
    };
  },

  getCors(http) {
    const headers = [
      'Content-Type',
      'X-Amz-Date',
      'Authorization',
      'X-Api-Key',
      'X-Amz-Security-Token',
      'X-Amz-User-Agent',
    ];

~~~

#### 41. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "        arn = this.getLambdaArn(authorizer);",
 "new": "        ({ arn, aliasLogicalId } = this.getLambdaTarget(authorizer));"
}
~~~

**Result 41**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "        arn = this.getLambdaArn(name);",
 "new": "        ({ arn, aliasLogicalId } = this.getLambdaTarget(name));"
}
~~~

**Result 42**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "    let arn;\n    let identitySource;",
 "new": "    let arn;\n    let aliasLogicalId;\n    let identitySource;"
}
~~~

**Result 43**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "      name,\n      arn,\n      authorizerId,",
 "new": "      name,\n      arn,\n      aliasLogicalId,\n      authorizerId,"
}
~~~

**Result 44**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "  getLambdaArn(name) {\n    this.serverless.service.getFunction(name);\n    const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(name);\n    return { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] };\n  },",
 "new": "  getLambdaTarget(name) {\n    // Ensure to crash if function doesn't exist\n    this.serverless.service.getFunction(name);\n    return resolveLambdaTarget(this.provider, name);\n  },"
}
~~~

**Result 45**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');\n",
 "new": "const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');\nconst resolveLambdaTarget = require('../../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 46**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/validate.js",
 "old": "                        { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },\n                        '/invocations',\n                      ],\n                    ],\n                  },\n                  identitySource: ['route.request.header.Auth'],",
 "new": "                        resolveLambdaTarget(this.provider, event.websocket.authorizer).arn,\n                        '/invocations',\n                      ],\n                    ],\n                  },\n                  identitySource: ['route.request.header.Auth'],"
}
~~~

**Result 47**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/validate.js (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/validate.js",
 "old": "                      { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },\n                      '/invocations',\n                    ],\n                  ],\n                };\n                websocketObj",
 "new": "                      resolveLambdaTarget(this.provider, event.websocket.authorizer.name).arn,\n                      '/invocations',\n                    ],\n                  ],\n                };\n                websocketObj"
}
~~~

**Result 48**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/validate.js (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/validate.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 49**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/validate.js (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/integrations.js",
 "old": "      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);\n",
 "new": ""
}
~~~

**Result 50**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/integrations.js (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/integrations.js",
 "old": "                  { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },",
 "new": "                  resolveLambdaTarget(this.provider, event.functionName).arn,"
}
~~~

**Result 51**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/integrations.js (1 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/integrations.js",
 "old": "const BbPromise = require('bluebird');\n",
 "new": "const BbPromise = require('bluebird');\nconst resolveLambdaTarget = require('../../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 52**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/integrations.js (1 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/permissions.js",
 "old": "const BbPromise = require('bluebird');\n",
 "new": "const BbPromise = require('bluebird');\nconst resolveLambdaTarget = require('../../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 53**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/permissions.js (1 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/permissions.js",
 "old": "      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);\n",
 "new": "      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);\n      const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n        this.provider,\n        event.functionName\n      );\n"
}
~~~

**Result 54**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/permissions.js (1 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/permissions.js",
 "old": "          DependsOn:\n            websocketApiId.Ref !== undefined\n              ? [websocketApiId.Ref, lambdaLogicalId]\n              : [lambdaLogicalId],\n          Properties: {\n            FunctionName: {\n              'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n            },",
 "new": "          DependsOn: _.compact([websocketApiId.Ref, lambdaLogicalId, aliasLogicalId]),\n          Properties: {\n            FunctionName: targetArn,"
}
~~~

**Result 55**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/permissions.js (1 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/websockets/lib/permissions.js",
 "old": "        } else {\n          authorizerPermissionTemplate[\n            websocketsAuthorizerPermissionLogicalId\n          ].Properties.FunctionName = {\n            'Fn::GetAtt': [event.authorizer.permission, 'Arn'],\n          };\n\n          authorizerPermissionTemplate[websocketsAuthorizerPermissionLogicalId].DependsOn.push(\n            event.authorizer.permission\n          );\n        }",
 "new": "        } else {\n          const authorizerTarget = resolveLambdaTarget(this.provider, event.authorizer.name);\n          authorizerPermissionTemplate[\n            websocketsAuthorizerPermissionLogicalId\n          ].Properties.FunctionName = authorizerTarget.aliasLogicalId\n            ? authorizerTarget.arn\n            : { 'Fn::GetAtt': [event.authorizer.permission, 'Arn'] };\n\n          authorizerPermissionTemplate[websocketsAuthorizerPermissionLogicalId].DependsOn.push(\n            ..._.compact([event.authorizer.permission, authorizerTarget.aliasLogicalId])\n          );\n        }"
}
~~~

**Result 56**

~~~
Edited lib/plugins/aws/package/compile/events/websockets/lib/permissions.js (1 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alb/lib/permissions.js",
 "old": "      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "      const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(this.provider, functionName);\n"
}
~~~

**Result 57**

~~~
Edited lib/plugins/aws/package/compile/events/alb/lib/permissions.js (1 replacement(s)).
~~~

#### 58. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alb/lib/permissions.js",
 "old": "          FunctionName: {\n            'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n          },\n          Action: 'lambda:InvokeFunction',\n          Principal: 'elasticloadbalancing.amazonaws.com',\n        },\n      };",
 "new": "          FunctionName: targetArn,\n          Action: 'lambda:InvokeFunction',\n          Principal: 'elasticloadbalancing.amazonaws.com',\n        },\n      };\n      if (aliasLogicalId) albInvokePermission.DependsOn = aliasLogicalId;"
}
~~~

**Result 58**

~~~
Edited lib/plugins/aws/package/compile/events/alb/lib/permissions.js (1 replacement(s)).
~~~

#### 59. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alb/lib/permissions.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 59**

~~~
Edited lib/plugins/aws/package/compile/events/alb/lib/permissions.js (1 replacement(s)).
~~~

#### 60. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js",
 "old": "      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": ""
}
~~~

**Result 60**

~~~
Edited lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js (1 replacement(s)).
~~~

#### 61. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js",
 "old": "              Id: {\n                'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n              },",
 "new": "              Id: resolveLambdaTarget(this.provider, functionName).arn,"
}
~~~

**Result 61**

~~~
Edited lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js (1 replacement(s)).
~~~

#### 62. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js",
 "old": "'use strict';\n\n",
 "new": "'use strict';\n\nconst resolveLambdaTarget = require('../../../../../utils/resolveLambdaTarget');\n\n"
}
~~~

**Result 62**

~~~
Edited lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js (1 replacement(s)).
~~~

#### 63. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 63**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js (1 replacement(s)).
~~~

#### 64. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js",
 "old": "                    \"Arn\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] },",
 "new": "                    \"Arn\": ${JSON.stringify(targetArn)},"
}
~~~

**Result 64**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js (1 replacement(s)).
~~~

#### 65. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js",
 "old": "                \"Type\": \"AWS::Lambda::Permission\",\n                \"Properties\": {\n                  \"FunctionName\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] },",
 "new": "                \"Type\": \"AWS::Lambda::Permission\",\n                ${aliasLogicalId ? `\"DependsOn\": \"${aliasLogicalId}\",` : ''}\n                \"Properties\": {\n                  \"FunctionName\": ${JSON.stringify(targetArn)},"
}
~~~

**Result 65**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js (1 replacement(s)).
~~~

#### 66. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/schedule/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 66**

~~~
Edited lib/plugins/aws/package/compile/events/schedule/index.js (1 replacement(s)).
~~~

#### 67. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/schedule/index.js",
 "old": "                    \"Arn\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] },",
 "new": "                    \"Arn\": ${JSON.stringify(targetArn)},"
}
~~~

**Result 67**

~~~
Edited lib/plugins/aws/package/compile/events/schedule/index.js (1 replacement(s)).
~~~

#### 68. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/schedule/index.js",
 "old": "                \"Type\": \"AWS::Lambda::Permission\",\n                \"Properties\": {\n                  \"FunctionName\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] },",
 "new": "                \"Type\": \"AWS::Lambda::Permission\",\n                ${aliasLogicalId ? `\"DependsOn\": \"${aliasLogicalId}\",` : ''}\n                \"Properties\": {\n                  \"FunctionName\": ${JSON.stringify(targetArn)},"
}
~~~

**Result 68**

~~~
Edited lib/plugins/aws/package/compile/events/schedule/index.js (1 replacement(s)).
~~~

#### 69. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/iot/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 69**

~~~
Edited lib/plugins/aws/package/compile/events/iot/index.js (1 replacement(s)).
~~~

#### 70. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/iot/index.js",
 "old": "                          \"FunctionArn\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] }",
 "new": "                          \"FunctionArn\": ${JSON.stringify(targetArn)}"
}
~~~

**Result 70**

~~~
Edited lib/plugins/aws/package/compile/events/iot/index.js (1 replacement(s)).
~~~

#### 71. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/iot/index.js",
 "old": "                \"Type\": \"AWS::Lambda::Permission\",\n                \"Properties\": {\n                  \"FunctionName\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] },",
 "new": "                \"Type\": \"AWS::Lambda::Permission\",\n                ${aliasLogicalId ? `\"DependsOn\": \"${aliasLogicalId}\",` : ''}\n                \"Properties\": {\n                  \"FunctionName\": ${JSON.stringify(targetArn)},"
}
~~~

**Result 71**

~~~
Edited lib/plugins/aws/package/compile/events/iot/index.js (1 replacement(s)).
~~~

#### 72. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchLog/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 72**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchLog/index.js (1 replacement(s)).
~~~

#### 73. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchLog/index.js",
 "old": "                  \"DestinationArn\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] }",
 "new": "                  \"DestinationArn\": ${JSON.stringify(targetArn)}"
}
~~~

**Result 73**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchLog/index.js (1 replacement(s)).
~~~

#### 74. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchLog/index.js",
 "old": "              \"Type\": \"AWS::Lambda::Permission\",\n              \"Properties\": {\n                \"FunctionName\": { \"Fn::GetAtt\": [\"${lambdaLogicalId}\", \"Arn\"] },",
 "new": "              \"Type\": \"AWS::Lambda::Permission\",\n              ${aliasLogicalId ? `\"DependsOn\": \"${aliasLogicalId}\",` : ''}\n              \"Properties\": {\n                \"FunctionName\": ${JSON.stringify(targetArn)},"
}
~~~

**Result 74**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchLog/index.js (1 replacement(s)).
~~~

#### 75. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alexaSmartHome/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 75**

~~~
Edited lib/plugins/aws/package/compile/events/alexaSmartHome/index.js (1 replacement(s)).
~~~

#### 76. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alexaSmartHome/index.js",
 "old": "                FunctionName: {\n                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n                },\n                Action: Action.replace(/\\\\n|\\\\r/g, ''),\n                Principal: 'alexa-connectedhome.amazon.com',\n                EventSourceToken: EventSourceToken.replace(/\\\\n|\\\\r/g, ''),\n              },\n            };",
 "new": "                FunctionName: targetArn,\n                Action: Action.replace(/\\\\n|\\\\r/g, ''),\n                Principal: 'alexa-connectedhome.amazon.com',\n                EventSourceToken: EventSourceToken.replace(/\\\\n|\\\\r/g, ''),\n              },\n            };\n            if (aliasLogicalId) permissionTemplate.DependsOn = aliasLogicalId;"
}
~~~

**Result 76**

~~~
Edited lib/plugins/aws/package/compile/events/alexaSmartHome/index.js (1 replacement(s)).
~~~

#### 77. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alexaSkill/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 77**

~~~
Edited lib/plugins/aws/package/compile/events/alexaSkill/index.js (1 replacement(s)).
~~~

#### 78. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alexaSkill/index.js",
 "old": "                FunctionName: {\n                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n                },\n                Action: enabled ? 'lambda:InvokeFunction' : 'lambda:DisableInvokeFunction',\n                Principal: 'alexa-appkit.amazon.com',\n              },\n            };",
 "new": "                FunctionName: targetArn,\n                Action: enabled ? 'lambda:InvokeFunction' : 'lambda:DisableInvokeFunction',\n                Principal: 'alexa-appkit.amazon.com',\n              },\n            };\n            if (aliasLogicalId) permissionTemplate.DependsOn = aliasLogicalId;"
}
~~~

**Result 78**

~~~
Edited lib/plugins/aws/package/compile/events/alexaSkill/index.js (1 replacement(s)).
~~~

#### 79. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n\n            const endpoint = {\n              'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n            };\n",
 "new": "            const { arn: endpoint, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 79**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 80. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "              [lambdaPermissionLogicalId]: {\n                Type: 'AWS::Lambda::Permission',\n                Properties: {\n                  FunctionName: endpoint,\n                  Action: 'lambda:InvokeFunction',\n                  Principal: 'sns.amazonaws.com',\n                  SourceArn: topicArn,\n                },\n              },\n            });",
 "new": "              [lambdaPermissionLogicalId]: Object.assign(\n                {\n                  Type: 'AWS::Lambda::Permission',\n                  Properties: {\n                    FunctionName: endpoint,\n                    Action: 'lambda:InvokeFunction',\n                    Principal: 'sns.amazonaws.com',\n                    SourceArn: topicArn,\n                  },\n                },\n                aliasLogicalId && { DependsOn: aliasLogicalId }\n              ),\n            });"
}
~~~

**Result 80**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 81. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/stream/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 81**

~~~
Edited lib/plugins/aws/package/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 82. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/stream/index.js",
 "old": "            const streamResource = {",
 "new": "            if (aliasLogicalId) dependsOn = [].concat(dependsOn, aliasLogicalId);\n            const streamResource = {"
}
~~~

**Result 82**

~~~
Edited lib/plugins/aws/package/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 83. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/stream/index.js",
 "old": "                FunctionName: {\n                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n                },",
 "new": "                FunctionName: targetArn,"
}
~~~

**Result 83**

~~~
Edited lib/plugins/aws/package/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 84. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sqs/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n              this.provider,\n              functionName\n            );\n"
}
~~~

**Result 84**

~~~
Edited lib/plugins/aws/package/compile/events/sqs/index.js (1 replacement(s)).
~~~

#### 85. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sqs/index.js",
 "old": "                  \"FunctionName\": {\n                    \"Fn::GetAtt\": [\n                      \"${lambdaLogicalId}\",\n                      \"Arn\"\n                    ]\n                  },",
 "new": "                  \"FunctionName\": ${JSON.stringify(targetArn)},"
}
~~~

**Result 85**

~~~
Edited lib/plugins/aws/package/compile/events/sqs/index.js (1 replacement(s)).
~~~

#### 86. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sqs/index.js",
 "old": "            const sqsTemplate = `",
 "new": "            if (aliasLogicalId) {\n              dependsOn = JSON.stringify([].concat(JSON.parse(dependsOn), aliasLogicalId));\n            }\n            const sqsTemplate = `"
}
~~~

**Result 86**

~~~
Edited lib/plugins/aws/package/compile/events/sqs/index.js (1 replacement(s)).
~~~

#### 87. bash

~~~
cd lib/plugins/aws/package/compile/events; for f in cloudWatchEvent schedule iot cloudWatchLog alexaSmartHome alexaSkill sns stream sqs; do echo "== $f"; head -8 $f/index.js; done
~~~

**Result 87**

~~~
exit code 0, 0.2s
== cloudWatchEvent
'use strict';

const _ = require('lodash');

class AwsCompileCloudWatchEventEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
== schedule
'use strict';

const _ = require('lodash');

const rateSyntaxPattern = /^rate\((?:1 (?:minute|hour|day)|(?:1\d+|[2-9]\d*) (?:minute|hour|day)s)\)$/;
const cronSyntaxPattern = /^cron\(\S+ \S+ \S+ \S+ \S+ \S+\)$/;

class AwsCompileScheduledEvents {
== iot
'use strict';

const _ = require('lodash');

class AwsCompileIoTEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
== cloudWatchLog
'use strict';

const _ = require('lodash');

class AwsCompileCloudWatchLogEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
== alexaSmartHome
'use strict';

const _ = require('lodash');

class AwsCompileAlexaSmartHomeEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
== alexaSkill
'use strict';

const _ = require('lodash');

class AwsCompileAlexaSkillEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
== sns
'use strict';

const _ = require('lodash');

class AwsCompileSNSEvents {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
== stream
'use strict';

const _ = require('lodash');

class AwsCompileStreamEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');
== sqs
'use strict';

const _ = require('lodash');

class AwsCompileSQSEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

~~~

#### 88. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 88**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js (1 replacement(s)).
~~~

#### 89. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/schedule/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 89**

~~~
Edited lib/plugins/aws/package/compile/events/schedule/index.js (1 replacement(s)).
~~~

#### 90. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/iot/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 90**

~~~
Edited lib/plugins/aws/package/compile/events/iot/index.js (1 replacement(s)).
~~~

#### 91. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchLog/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 91**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchLog/index.js (1 replacement(s)).
~~~

#### 92. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alexaSmartHome/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 92**

~~~
Edited lib/plugins/aws/package/compile/events/alexaSmartHome/index.js (1 replacement(s)).
~~~

#### 93. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/alexaSkill/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 93**

~~~
Edited lib/plugins/aws/package/compile/events/alexaSkill/index.js (1 replacement(s)).
~~~

#### 94. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 94**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 95. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/stream/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 95**

~~~
Edited lib/plugins/aws/package/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 96. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sqs/index.js",
 "old": "const _ = require('lodash');\n",
 "new": "const _ = require('lodash');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 96**

~~~
Edited lib/plugins/aws/package/compile/events/sqs/index.js (1 replacement(s)).
~~~

#### 97. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "const { addCustomResourceToService } = require('../../../../customResources');\n",
 "new": "const { addCustomResourceToService } = require('../../../../customResources');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 97**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 98. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "            const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(functionName);\n",
 "new": "            const { arn: targetArn } = resolveLambdaTarget(this.provider, functionName);\n"
}
~~~

**Result 98**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 99. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "                Event: notificationEvent,\n                Function: {\n                  'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n                },\n              };",
 "new": "                Event: notificationEvent,\n                Function: targetArn,\n              };"
}
~~~

**Result 99**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 100. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "                  Function: {\n                    'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n                  },",
 "new": "                  Function: targetArn,"
}
~~~

**Result 100**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 101. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(\n        s3EnabledFunction.functionName\n      );",
 "new": "      const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n        this.provider,\n        s3EnabledFunction.functionName\n      );"
}
~~~

**Result 101**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 102. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "          FunctionName: {\n            'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n          },",
 "new": "          FunctionName: targetArn,"
}
~~~

**Result 102**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 103. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "          },\n        },\n      };\n      const lambdaPermissionLogicalId",
 "new": "          },\n        },\n      };\n      if (aliasLogicalId) permissionTemplate.DependsOn = aliasLogicalId;\n      const lambdaPermissionLogicalId"
}
~~~

**Result 103**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 104. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "      const FunctionName = functionObj.name;\n",
 "new": "      const FunctionName = functionObj.name;\n      const { aliasName, aliasLogicalId } = resolveLambdaTarget(this.provider, functionName);\n"
}
~~~

**Result 104**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 105. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "                },\n              };\n\n              iamRoleStatements.push({",
 "new": "                },\n              };\n              if (aliasName) {\n                customS3Resource[customS3ResourceLogicalId].DependsOn.push(aliasLogicalId);\n                customS3Resource[customS3ResourceLogicalId].Properties.FunctionAlias = aliasName;\n              }\n\n              iamRoleStatements.push({"
}
~~~

**Result 105**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 106. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/s3/index.js",
 "old": "        iamRoleStatements.push({\n          Effect: 'Allow',\n          Resource: {\n            'Fn::Join': [\n              ':',\n              [\n                'arn',\n                { Ref: 'AWS::Partition' },\n                'lambda',\n                { Ref: 'AWS::Region' },\n                { Ref: 'AWS::AccountId' },\n                'function',\n                FunctionName,\n              ],\n            ],\n          },",
 "new": "        const functionArnParts = [\n          'arn',\n          { Ref: 'AWS::Partition' },\n          'lambda',\n          { Ref: 'AWS::Region' },\n          { Ref: 'AWS::AccountId' },\n          'function',\n          FunctionName,\n        ];\n        const functionArn = { 'Fn::Join': [':', functionArnParts] };\n        iamRoleStatements.push({\n          Effect: 'Allow',\n          Resource: aliasName\n            ? [functionArn, { 'Fn::Join': [':', functionArnParts.concat(aliasName)] }]\n            : functionArn,"
}
~~~

**Result 106**

~~~
Edited lib/plugins/aws/package/compile/events/s3/index.js (1 replacement(s)).
~~~

#### 107. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/eventBridge/index.js",
 "old": "const { addCustomResourceToService } = require('../../../../customResources');\n",
 "new": "const { addCustomResourceToService } = require('../../../../customResources');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 107**

~~~
Edited lib/plugins/aws/package/compile/events/eventBridge/index.js (1 replacement(s)).
~~~

#### 108. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/eventBridge/index.js",
 "old": "      const FunctionName = functionObj.name;\n",
 "new": "      const FunctionName = functionObj.name;\n      const { aliasName, aliasLogicalId } = resolveLambdaTarget(this.provider, functionName);\n"
}
~~~

**Result 108**

~~~
Edited lib/plugins/aws/package/compile/events/eventBridge/index.js (1 replacement(s)).
~~~

#### 109. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/eventBridge/index.js",
 "old": "              _.merge(compiledCloudFormationTemplate.Resources, customEventBridge);",
 "new": "              if (aliasName) {\n                const customResource = customEventBridge[customEventBridgeResourceLogicalId];\n                customResource.DependsOn.push(aliasLogicalId);\n                customResource.Properties.FunctionAlias = aliasName;\n              }\n\n              _.merge(compiledCloudFormationTemplate.Resources, customEventBridge);"
}
~~~

**Result 109**

~~~
Edited lib/plugins/aws/package/compile/events/eventBridge/index.js (1 replacement(s)).
~~~

#### 110. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/eventBridge/index.js",
 "old": "        iamRoleStatements.push({\n          Effect: 'Allow',\n          Resource: {\n            'Fn::Join': [\n              ':',\n              [\n                'arn',\n                { Ref: 'AWS::Partition' },\n                'lambda',\n                { Ref: 'AWS::Region' },\n                { Ref: 'AWS::AccountId' },\n                'function',\n                FunctionName,\n              ],\n            ],\n          },",
 "new": "        const functionArnParts = [\n          'arn',\n          { Ref: 'AWS::Partition' },\n          'lambda',\n          { Ref: 'AWS::Region' },\n          { Ref: 'AWS::AccountId' },\n          'function',\n          FunctionName,\n        ];\n        const functionArn = { 'Fn::Join': [':', functionArnParts] };\n        iamRoleStatements.push({\n          Effect: 'Allow',\n          Resource: aliasName\n            ? [functionArn, { 'Fn::Join': [':', functionArnParts.concat(aliasName)] }]\n            : functionArn,"
}
~~~

**Result 110**

~~~
Edited lib/plugins/aws/package/compile/events/eventBridge/index.js (1 replacement(s)).
~~~

#### 111. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "const { addCustomResourceToService } = require('../../../../customResources');\n",
 "new": "const { addCustomResourceToService } = require('../../../../customResources');\nconst resolveLambdaTarget = require('../../../../utils/resolveLambdaTarget');\n"
}
~~~

**Result 111**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 112. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "              const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(\n                cognitoUserPoolTriggerFunction.functionName\n              );",
 "new": "              const { arn: targetArn, aliasLogicalId } = resolveLambdaTarget(\n                this.provider,\n                cognitoUserPoolTriggerFunction.functionName\n              );"
}
~~~

**Result 112**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 113. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "                  FunctionName: {\n                    'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n                  },\n                  Action: 'lambda:InvokeFunction',\n                  Principal: 'cognito-idp.amazonaws.com',\n                  SourceArn: {\n                    'Fn::GetAtt': [userPoolLogicalId, 'Arn'],\n                  },\n                },\n              };",
 "new": "                  FunctionName: targetArn,\n                  Action: 'lambda:InvokeFunction',\n                  Principal: 'cognito-idp.amazonaws.com',\n                  SourceArn: {\n                    'Fn::GetAtt': [userPoolLogicalId, 'Arn'],\n                  },\n                },\n              };\n              if (aliasLogicalId) permissionTemplate.DependsOn = aliasLogicalId;"
}
~~~

**Result 113**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 114. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "      const FunctionName = functionObj.name;\n",
 "new": "      const FunctionName = functionObj.name;\n      const { aliasName, aliasLogicalId } = resolveLambdaTarget(this.provider, functionName);\n"
}
~~~

**Result 114**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 115. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "                },\n              };\n\n              iamRoleStatements.push({",
 "new": "                },\n              };\n              if (aliasName) {\n                const customResource = customCognitoUserPoolResource[customPoolResourceLogicalId];\n                customResource.DependsOn.push(aliasLogicalId);\n                customResource.Properties.FunctionAlias = aliasName;\n              }\n\n              iamRoleStatements.push({"
}
~~~

**Result 115**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 116. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "        iamRoleStatements.push({\n          Effect: 'Allow',\n          Resource: {\n            'Fn::Sub': `arn:\\${AWS::Partition}:lambda:*:*:function:${FunctionName}`,\n          },",
 "new": "        const functionArn = {\n          'Fn::Sub': `arn:\\${AWS::Partition}:lambda:*:*:function:${FunctionName}`,\n        };\n        iamRoleStatements.push({\n          Effect: 'Allow',\n          Resource: aliasName\n            ? [functionArn, { 'Fn::Sub': `${functionArn['Fn::Sub']}:${aliasName}` }]\n            : functionArn,"
}
~~~

**Result 116**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 117. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "        const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(value.functionName);\n\n        // Return a new object to avoid lint errors\n        return Object.assign({}, result, {\n          [value.triggerSource]: {\n            'Fn::GetAtt': [lambdaLogicalId, 'Arn'],\n          },\n        });",
 "new": "        // Return a new object to avoid lint errors\n        return Object.assign({}, result, {\n          [value.triggerSource]: resolveLambdaTarget(this.provider, value.functionName).arn,\n        });"
}
~~~

**Result 117**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 118. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "    const DependsOn = _.map(currentPoolTriggerFunctions, value =>\n      this.provider.naming.getLambdaLogicalId(value.functionName)\n    );",
 "new": "    const DependsOn = _.flatMap(currentPoolTriggerFunctions, value =>\n      _.compact([\n        this.provider.naming.getLambdaLogicalId(value.functionName),\n        resolveLambdaTarget(this.provider, value.functionName).aliasLogicalId,\n      ])\n    );"
}
~~~

**Result 118**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 119. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/utils.js",
 "old": "function getLambdaArn(partition, region, accountId, functionName) {\n  return `arn:${partition}:lambda:${region}:${accountId}:function:${functionName}`;\n}",
 "new": "function getLambdaArn(partition, region, accountId, functionName, functionAlias) {\n  const functionArn = `arn:${partition}:lambda:${region}:${accountId}:function:${functionName}`;\n  return functionAlias ? `${functionArn}:${functionAlias}` : functionArn;\n}\n\nfunction ignoreErrorCode(code) {\n  return error => {\n    if (error.code !== code) throw error;\n  };\n}\n\n// Handles configuration update of an event source.\n// Invocation permissions are assigned to an exact target (function or its alias), therefore if\n// target was changed, permission for a new one needs to be added, before it's configured.\n// `addPermission` and `removePermission` are invoked with properties of the custom resource\nfunction updateWithPermission(event, { addPermission, removePermission, updateConfiguration }) {\n  const properties = event.ResourceProperties;\n  const oldProperties = event.OldResourceProperties || properties;\n\n  if (properties.FunctionAlias === oldProperties.FunctionAlias) return updateConfiguration();\n\n  return (\n    addPermission(properties)\n      // Permission may already exist when we're in a course of a rollback\n      .catch(ignoreErrorCode('ResourceConflictException'))\n      .then(updateConfiguration)\n      .then(() => {\n        // Permissions of an old alias are removed together with an alias\n        if (oldProperties.FunctionAlias) return null;\n        // Permissions of an old function are removed together with a function\n        if (oldProperties.FunctionName !== properties.FunctionName) return null;\n        return removePermission(oldProperties).catch(ignoreErrorCode('ResourceNotFoundException'));\n      })\n  );\n}"
}
~~~

**Result 119**

~~~
Edited lib/plugins/aws/customResources/resources/utils.js (1 replacement(s)).
~~~

#### 120. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/utils.js",
 "old": "  getLambdaArn,\n  handlerWrapper,",
 "new": "  getLambdaArn,\n  updateWithPermission,\n  handlerWrapper,"
}
~~~

**Result 120**

~~~
Edited lib/plugins/aws/customResources/resources/utils.js (1 replacement(s)).
~~~

#### 121. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/s3/handler.js",
 "old": "const { getEnvironment, getLambdaArn, handlerWrapper } = require('../utils');",
 "new": "const {\n  getEnvironment,\n  getLambdaArn,\n  handlerWrapper,\n  updateWithPermission,\n} = require('../utils');"
}
~~~

**Result 121**

~~~
Edited lib/plugins/aws/customResources/resources/s3/handler.js (1 replacement(s)).
~~~

#### 122. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/s3/handler.js",
 "old": "  const { FunctionName, BucketName, BucketConfigs } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);\n\n  return addPermission({\n    functionName: FunctionName,",
 "new": "  const { FunctionName, FunctionAlias, BucketName, BucketConfigs } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName, FunctionAlias);\n\n  return addPermission({\n    functionName: FunctionName,\n    functionAlias: FunctionAlias,"
}
~~~

**Result 122**

~~~
Edited lib/plugins/aws/customResources/resources/s3/handler.js (1 replacement(s)).
~~~

#### 123. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/s3/handler.js",
 "old": "  const { FunctionName, BucketName, BucketConfigs } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);\n\n  return updateConfiguration({\n    lambdaArn,\n    region: Region,\n    functionName: FunctionName,\n    bucketName: BucketName,\n    bucketConfigs: BucketConfigs,\n  });\n}",
 "new": "  const { FunctionName, FunctionAlias, BucketName, BucketConfigs } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName, FunctionAlias);\n\n  return updateWithPermission(event, {\n    addPermission: properties =>\n      addPermission({\n        functionName: properties.FunctionName,\n        functionAlias: properties.FunctionAlias,\n        bucketName: properties.BucketName,\n        partition: Partition,\n        region: Region,\n      }),\n    removePermission: properties =>\n      removePermission({\n        functionName: properties.FunctionName,\n        functionAlias: properties.FunctionAlias,\n        bucketName: properties.BucketName,\n        region: Region,\n      }),\n    updateConfiguration: () =>\n      updateConfiguration({\n        lambdaArn,\n        region: Region,\n        functionName: FunctionName,\n        bucketName: BucketName,\n        bucketConfigs: BucketConfigs,\n      }),\n  });\n}"
}
~~~

**Result 123**

~~~
Edited lib/plugins/aws/customResources/resources/s3/handler.js (1 replacement(s)).
~~~

#### 124. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/s3/handler.js",
 "old": "  const { FunctionName, BucketName } = event.ResourceProperties;\n\n  return removePermission({\n    functionName: FunctionName,",
 "new": "  const { FunctionName, FunctionAlias, BucketName } = event.ResourceProperties;\n\n  return removePermission({\n    functionName: FunctionName,\n    functionAlias: FunctionAlias,"
}
~~~

**Result 124**

~~~
Edited lib/plugins/aws/customResources/resources/s3/handler.js (1 replacement(s)).
~~~

#### 125. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/s3/lib/permissions.js",
 "old": "  const { functionName, bucketName, partition, region } = config;\n  const lambda = new AWS.Lambda({ region });\n  const payload = {\n    Action: 'lambda:InvokeFunction',\n    FunctionName: functionName,",
 "new": "  const { functionName, functionAlias, bucketName, partition, region } = config;\n  const lambda = new AWS.Lambda({ region });\n  const payload = {\n    Action: 'lambda:InvokeFunction',\n    FunctionName: functionName,\n    Qualifier: functionAlias,"
}
~~~

**Result 125**

~~~
Edited lib/plugins/aws/customResources/resources/s3/lib/permissions.js (1 replacement(s)).
~~~

#### 126. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/s3/lib/permissions.js",
 "old": "  const { functionName, bucketName, region } = config;\n  const lambda = new AWS.Lambda({ region });\n  const payload = {\n    FunctionName: functionName,",
 "new": "  const { functionName, functionAlias, bucketName, region } = config;\n  const lambda = new AWS.Lambda({ region });\n  const payload = {\n    FunctionName: functionName,\n    Qualifier: functionAlias,"
}
~~~

**Result 126**

~~~
Edited lib/plugins/aws/customResources/resources/s3/lib/permissions.js (1 replacement(s)).
~~~

#### 127. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/lib/permissions.js",
 "old": "  const { functionName, userPoolName, partition, region, accountId, userPoolId } = config;\n  const lambda = new Lambda({ region });\n  const params = {\n    Action: 'lambda:InvokeFunction',\n    FunctionName: functionName,",
 "new": "  const {\n    functionName,\n    functionAlias,\n    userPoolName,\n    partition,\n    region,\n    accountId,\n    userPoolId,\n  } = config;\n  const lambda = new Lambda({ region });\n  const params = {\n    Action: 'lambda:InvokeFunction',\n    FunctionName: functionName,\n    Qualifier: functionAlias,"
}
~~~

**Result 127**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/lib/permissions.js (1 replacement(s)).
~~~

#### 128. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/lib/permissions.js",
 "old": "  const { functionName, userPoolName, region } = config;\n  const lambda = new Lambda({ region });\n  const params = {\n    FunctionName: functionName,",
 "new": "  const { functionName, functionAlias, userPoolName, region } = config;\n  const lambda = new Lambda({ region });\n  const params = {\n    FunctionName: functionName,\n    Qualifier: functionAlias,"
}
~~~

**Result 128**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/lib/permissions.js (1 replacement(s)).
~~~

#### 129. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js",
 "old": "  const { functionName, partition, region, accountId, eventBus, ruleName } = config;",
 "new": "  const { functionName, functionAlias, partition, region, accountId, eventBus, ruleName } = config;"
}
~~~

**Result 129**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js (1 replacement(s)).
~~~

#### 130. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js",
 "old": "    Action: 'lambda:InvokeFunction',\n    FunctionName: functionName,",
 "new": "    Action: 'lambda:InvokeFunction',\n    FunctionName: functionName,\n    Qualifier: functionAlias,"
}
~~~

**Result 130**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js (1 replacement(s)).
~~~

#### 131. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js",
 "old": "  const { functionName, region, ruleName } = config;\n  const lambda = new AWS.Lambda({ region });\n  const params = {\n    FunctionName: functionName,",
 "new": "  const { functionName, functionAlias, region, ruleName } = config;\n  const lambda = new AWS.Lambda({ region });\n  const params = {\n    FunctionName: functionName,\n    Qualifier: functionAlias,"
}
~~~

**Result 131**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js (1 replacement(s)).
~~~

#### 132. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js",
 "old": "const { getEnvironment, getLambdaArn, handlerWrapper } = require('../utils');",
 "new": "const {\n  getEnvironment,\n  getLambdaArn,\n  handlerWrapper,\n  updateWithPermission,\n} = require('../utils');"
}
~~~

**Result 132**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js (1 replacement(s)).
~~~

#### 133. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js",
 "old": "  const { FunctionName, UserPoolName, UserPoolConfigs } = event.ResourceProperties;\n  const { Partition, Region, AccountId } = getEnvironment(context);\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);\n\n  return findUserPoolByName({ userPoolName: UserPoolName, region: Region }).then(userPool =>\n    addPermission({\n      functionName: FunctionName,",
 "new": "  const {\n    FunctionName,\n    FunctionAlias,\n    UserPoolName,\n    UserPoolConfigs,\n  } = event.ResourceProperties;\n  const { Partition, Region, AccountId } = getEnvironment(context);\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName, FunctionAlias);\n\n  return findUserPoolByName({ userPoolName: UserPoolName, region: Region }).then(userPool =>\n    addPermission({\n      functionName: FunctionName,\n      functionAlias: FunctionAlias,"
}
~~~

**Result 133**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js (1 replacement(s)).
~~~

#### 134. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js",
 "old": "  const { FunctionName, UserPoolName, UserPoolConfigs } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);\n\n  return updateConfiguration({\n    lambdaArn,\n    userPoolName: UserPoolName,\n    userPoolConfigs: UserPoolConfigs,\n    region: Region,\n  });\n}",
 "new": "  const {\n    FunctionName,\n    FunctionAlias,\n    UserPoolName,\n    UserPoolConfigs,\n  } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName, FunctionAlias);\n\n  return updateWithPermission(event, {\n    addPermission: properties =>\n      findUserPoolByName({\n        userPoolName: properties.UserPoolName,\n        region: Region,\n      }).then(userPool =>\n        addPermission({\n          functionName: properties.FunctionName,\n          functionAlias: properties.FunctionAlias,\n          userPoolName: properties.UserPoolName,\n          partition: Partition,\n          region: Region,\n          accountId: AccountId,\n          userPoolId: userPool.Id,\n        })\n      ),\n    removePermission: properties =>\n      removePermission({\n        functionName: properties.FunctionName,\n        functionAlias: properties.FunctionAlias,\n        userPoolName: properties.UserPoolName,\n        region: Region,\n      }),\n    updateConfiguration: () =>\n      updateConfiguration({\n        lambdaArn,\n        userPoolName: UserPoolName,\n        userPoolConfigs: UserPoolConfigs,\n        region: Region,\n      }),\n  });\n}"
}
~~~

**Result 134**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js (1 replacement(s)).
~~~

#### 135. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js",
 "old": "  const { FunctionName, UserPoolName } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);\n\n  return removePermission({\n    functionName: FunctionName,",
 "new": "  const { FunctionName, FunctionAlias, UserPoolName } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName, FunctionAlias);\n\n  return removePermission({\n    functionName: FunctionName,\n    functionAlias: FunctionAlias,"
}
~~~

**Result 135**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js (1 replacement(s)).
~~~

#### 136. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/handler.js",
 "old": "const { getEnvironment, getLambdaArn, handlerWrapper } = require('../utils');",
 "new": "const {\n  getEnvironment,\n  getLambdaArn,\n  handlerWrapper,\n  updateWithPermission,\n} = require('../utils');"
}
~~~

**Result 136**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/handler.js (1 replacement(s)).
~~~

#### 137. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/handler.js",
 "old": "  const { FunctionName, EventBridgeConfig } = event.ResourceProperties;\n  const { Partition, Region, AccountId } = getEnvironment(context);\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);\n\n  return addPermission({\n    functionName: FunctionName,",
 "new": "  const { FunctionName, FunctionAlias, EventBridgeConfig } = event.ResourceProperties;\n  const { Partition, Region, AccountId } = getEnvironment(context);\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName, FunctionAlias);\n\n  return addPermission({\n    functionName: FunctionName,\n    functionAlias: FunctionAlias,"
}
~~~

**Result 137**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/handler.js (1 replacement(s)).
~~~

#### 138. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/handler.js",
 "old": "  const { FunctionName, EventBridgeConfig } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName);\n\n  return updateRuleConfiguration({\n    region: Region,\n    ruleName: EventBridgeConfig.RuleName,\n    eventBus: EventBridgeConfig.EventBus,\n    pattern: EventBridgeConfig.Pattern,\n    schedule: EventBridgeConfig.Schedule,\n  }).then(() =>\n    updateTargetConfiguration({\n      lambdaArn,\n      region: Region,\n      functionName: FunctionName,\n      ruleName: EventBridgeConfig.RuleName,\n      eventBus: EventBridgeConfig.EventBus,\n      input: EventBridgeConfig.Input,\n      inputPath: EventBridgeConfig.InputPath,\n      inputTransformer: EventBridgeConfig.InputTransformer,\n    })\n  );\n}",
 "new": "  const { FunctionName, FunctionAlias, EventBridgeConfig } = event.ResourceProperties;\n\n  const lambdaArn = getLambdaArn(Partition, Region, AccountId, FunctionName, FunctionAlias);\n\n  return updateWithPermission(event, {\n    addPermission: properties =>\n      addPermission({\n        functionName: properties.FunctionName,\n        functionAlias: properties.FunctionAlias,\n        partition: Partition,\n        region: Region,\n        accountId: AccountId,\n        eventBus: properties.EventBridgeConfig.EventBus,\n        ruleName: properties.EventBridgeConfig.RuleName,\n      }),\n    removePermission: properties =>\n      removePermission({\n        functionName: properties.FunctionName,\n        functionAlias: properties.FunctionAlias,\n        region: Region,\n        ruleName: properties.EventBridgeConfig.RuleName,\n      }),\n    updateConfiguration: () =>\n      updateRuleConfiguration({\n        region: Region,\n        ruleName: EventBridgeConfig.RuleName,\n        eventBus: EventBridgeConfig.EventBus,\n        pattern: EventBridgeConfig.Pattern,\n        schedule: EventBridgeConfig.Schedule,\n      }).then(() =>\n        updateTargetConfiguration({\n          lambdaArn,\n          region: Region,\n          functionName: FunctionName,\n          ruleName: EventBridgeConfig.RuleName,\n          eventBus: EventBridgeConfig.EventBus,\n          input: EventBridgeConfig.Input,\n          inputPath: EventBridgeConfig.InputPath,\n          inputTransformer: EventBridgeConfig.InputTransformer,\n        })\n      ),\n  });\n}"
}
~~~

**Result 138**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/handler.js (1 replacement(s)).
~~~

#### 139. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/handler.js",
 "old": "  const { FunctionName, EventBridgeConfig } = event.ResourceProperties;\n\n  return removePermission({\n    functionName: FunctionName,",
 "new": "  const { FunctionName, FunctionAlias, EventBridgeConfig } = event.ResourceProperties;\n\n  return removePermission({\n    functionName: FunctionName,\n    functionAlias: FunctionAlias,"
}
~~~

#### 140. bash

~~~
sed -n 72,140p lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js; grep -n "LambdaConfig\[key\]" -r lib/plugins/aws/customResources/resources --include=*.js | grep -v node_modules
~~~

**Result 139**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/handler.js (1 replacement(s)).
~~~

**Result 140**

~~~
exit code 0, 0.1s
    const UserPoolId = res.UserPool.Id;
    let { LambdaConfig } = res.UserPool;
    // remove configurations for this specific function
    LambdaConfig = Object.keys(LambdaConfig).reduce((accum, key) => {
      if (LambdaConfig[key] === lambdaArn) delete accum[key];
      return accum;
    }, LambdaConfig);

    userPoolConfigs.forEach(poolConfig => {
      LambdaConfig[poolConfig.Trigger] = lambdaArn;
    });

    const updatedConfig = getUpdateConfigFromCurrentSetup(res.UserPool);
    Object.assign(updatedConfig, {
      UserPoolId,
      LambdaConfig,
    });

    return cognito.updateUserPool(updatedConfig).promise();
  });
}

function removeConfiguration(config) {
  const { lambdaArn, region } = config;
  const cognito = new CognitoIdentityServiceProvider({ region });

  return getConfiguration(config).then(res => {
    const UserPoolId = res.UserPool.Id;
    let { LambdaConfig } = res.UserPool;
    // remove configurations for this specific function
    LambdaConfig = Object.keys(LambdaConfig).reduce((accum, key) => {
      if (LambdaConfig[key] === lambdaArn) delete accum[key];
      return accum;
    }, LambdaConfig);

    const updatedConfig = getUpdateConfigFromCurrentSetup(res.UserPool);
    Object.assign(updatedConfig, {
      UserPoolId,
      LambdaConfig,
    });

    return cognito.updateUserPool(updatedConfig).promise();
  });
}

module.exports = {
  findUserPoolByName,
  updateConfiguration,
  removeConfiguration,
};
lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js:76:      if (LambdaConfig[key] === lambdaArn) delete accum[key];
lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js:103:      if (LambdaConfig[key] === lambdaArn) delete accum[key];

~~~

#### 141. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js",
 "old": "      if (LambdaConfig[key] === lambdaArn) delete accum[key];",
 "new": "      if (isSameFunction(LambdaConfig[key], lambdaArn)) delete accum[key];",
 "replace_all": true
}
~~~

**Result 141**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js (2 replacement(s)).
~~~

#### 142. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js",
 "old": "function getUpdateConfigFromCurrentSetup(",
 "new": "// Compares ARNs with no respect to eventual function alias\n// (arn:partition:lambda:region:account:function:name[:alias])\nfunction isSameFunction(arn1, arn2) {\n  const getFunctionArn = arn =>\n    String(arn)\n      .split(':')\n      .slice(0, 7)\n      .join(':');\n  return getFunctionArn(arn1) === getFunctionArn(arn2);\n}\n\nfunction getUpdateConfigFromCurrentSetup("
}
~~~

**Result 142**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js (1 replacement(s)).
~~~

#### 143. edit

~~~
{
 "path": "docs/providers/aws/guide/functions.md",
 "old": "## Dead Letter Queue (DLQ)\n",
 "new": "## Provisioned Concurrency\n\nTo keep a number of function instances initialized and ready to respond, set `provisionedConcurrency` on the function:\n\n```yml\nfunctions:\n  hello:\n    handler: handler.hello\n    events:\n      - http:\n          path: /hello\n          method: get\n    provisionedConcurrency: 5\n```\n\nAWS applies provisioned concurrency only to invocations made through a function version or an alias. Therefore the framework publishes a version of the function on each deploy where the function has changed, points an alias named `provisioned` to it, and configures provisioned concurrency on that alias. All events configured for the function (except `cloudFront`, as provisioned concurrency is not supported by Lambda@Edge) invoke that alias. Outdated versions do not hold any provisioned concurrency.\n\nIt works no matter whether `versionFunctions` is turned on or off. When it's turned off, outdated versions are removed.\n\n**Note:** If you invoke the function on your own (e.g. via the AWS SDK, or from an Alexa skill), you need to address the `provisioned` alias (`arn:aws:lambda:....:function:myFunc:provisioned`) to take advantage of provisioned concurrency.\n\n**Note:** `serverless deploy function` updates only the unpublished (`$LATEST`) function code. Run `serverless deploy` to update what's invoked through the `provisioned` alias.\n\n## Dead Letter Queue (DLQ)\n"
}
~~~

**Result 143**

~~~
Edited docs/providers/aws/guide/functions.md (1 replacement(s)).
~~~

#### 144. bash

~~~
{
 "command": "F=$(git status --short | grep -v Dockerfile | awk '{print $2}' | grep '\\.js$\\|\\.md$'); npx prettier -l $F; npx eslint $(echo $F | tr ' ' '\\n' | grep js$); npx mocha \"lib/plugins/aws/**/*.test.js\" 2>&1 | grep -vE \"^\\s+at |✓\" | tail -120 | cut -c1-200",
 "timeout_s": 900
}
~~~

**Result 144**

~~~
exit code 0, 9.6s
lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js
lib/plugins/aws/customResources/resources/eventBridge/handler.js
lib/plugins/aws/customResources/resources/s3/handler.js
  #getS3ObjectsFromStacks()


  1339 passing (3s)
  8 pending
  24 failing

  1) Events of functions with provisioned concurrency
       should target provisioned alias with "http" event:
     ServerlessError: No file matches include / exclude patterns

  2) Events of functions with provisioned concurrency
       should target provisioned alias with "http (string syntax)" event:
     ServerlessError: No file matches include / exclude patterns

  3) Events of functions with provisioned concurrency
       should target provisioned alias with "http (lambda integration)" event:
     ServerlessError: No file matches include / exclude patterns

  4) Events of functions with provisioned concurrency
       should target provisioned alias with "http (authorizer as string)" event:
     ServerlessError: No file matches include / exclude patterns

  5) Events of functions with provisioned concurrency
       should target provisioned alias with "http (authorizer as object)" event:
     ServerlessError: No file matches include / exclude patterns

  6) Events of functions with provisioned concurrency
       should target provisioned alias with "websocket" event:
     ServerlessError: No file matches include / exclude patterns

  7) Events of functions with provisioned concurrency
       should target provisioned alias with "websocket (authorizer as string)" event:
     ServerlessError: No file matches include / exclude patterns

  8) Events of functions with provisioned concurrency
       should target provisioned alias with "websocket (authorizer as object)" event:
     ServerlessError: No file matches include / exclude patterns

  9) Events of functions with provisioned concurrency
       should target provisioned alias with "alb" event:
     ServerlessError: No file matches include / exclude patterns

  10) Events of functions with provisioned concurrency
       should target provisioned alias with "alexaSkill" event:
     ServerlessError: No file matches include / exclude patterns

  11) Events of functions with provisioned concurrency
       should target provisioned alias with "alexaSmartHome" event:
     ServerlessError: No file matches include / exclude patterns

  12) Events of functions with provisioned concurrency
       should target provisioned alias with "cloudwatchEvent" event:
     ServerlessError: No file matches include / exclude patterns

  13) Events of functions with provisioned concurrency
       should target provisioned alias with "cloudwatchLog" event:
     ServerlessError: No file matches include / exclude patterns

  14) Events of functions with provisioned concurrency
       should target provisioned alias with "cognitoUserPool" event:
     ServerlessError: No file matches include / exclude patterns

  15) Events of functions with provisioned concurrency
       should target provisioned alias with "iot" event:
     ServerlessError: No file matches include / exclude patterns

  16) Events of functions with provisioned concurrency
       should target provisioned alias with "s3" event:
     ServerlessError: No file matches include / exclude patterns

  17) Events of functions with provisioned concurrency
       should target provisioned alias with "schedule" event:
     ServerlessError: No file matches include / exclude patterns

  18) Events of functions with provisioned concurrency
       should target provisioned alias with "sns" event:
     ServerlessError: No file matches include / exclude patterns

  19) Events of functions with provisioned concurrency
       should target provisioned alias with "sns (arn)" event:
     ServerlessError: No file matches include / exclude patterns

  20) Events of functions with provisioned concurrency
       should target provisioned alias with "sns (filter policy)" event:
     ServerlessError: No file matches include / exclude patterns

  21) Events of functions with provisioned concurrency
       should target provisioned alias with "sqs" event:
     ServerlessError: No file matches include / exclude patterns

  22) Events of functions with provisioned concurrency
       should target provisioned alias with "stream (kinesis)" event:
     ServerlessError: No file matches include / exclude patterns

  23) Events of functions with provisioned concurrency
       should target provisioned alias with "stream (dynamodb)" event:
     ServerlessError: No file matches include / exclude patterns

  24) Events of functions with provisioned concurrency
       should not affect functions without provisioned concurrency:
     ServerlessError: No file matches include / exclude patterns



 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: calling a class method: should execute (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed



~~~

#### 145. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js",
 "old": "      provider: { name: 'aws', runtime: 'nodejs12.x' },\n      functions: { hello:",
 "new": "      provider: { name: 'aws', runtime: 'nodejs12.x' },\n      package: { artifact: __filename },\n      functions: { hello:"
}
~~~

**Result 145**

~~~
Edited lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 146. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js",
 "old": "        provider: { name: 'aws', runtime: 'nodejs12.x' },\n        functions: {",
 "new": "        provider: { name: 'aws', runtime: 'nodejs12.x' },\n        package: { artifact: __filename },\n        functions: {"
}
~~~

**Result 146**

~~~
Edited lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 147. bash

~~~
{
 "command": "for r in s3 cognitoUserPool eventBridge; do f=lib/plugins/aws/customResources/resources/$r/handler.js; npx prettier $f | diff $f -; done; npx mocha lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js 2>&1 | grep -vE \"^\\s+at \" | tail -150 | cut -c1-200",
 "timeout_s": 300
}
~~~

**Result 147**

~~~
exit code 0, 6.1s
5,10c5
< const {
<   getEnvironment,
<   getLambdaArn,
<   handlerWrapper,
<   updateWithPermission,
< } = require('../utils');
---
> const { getEnvironment, getLambdaArn, handlerWrapper, updateWithPermission } = require('../utils');
5,10c5
< const {
<   getEnvironment,
<   getLambdaArn,
<   handlerWrapper,
<   updateWithPermission,
< } = require('../utils');
---
> const { getEnvironment, getLambdaArn, handlerWrapper, updateWithPermission } = require('../utils');
24,29c19
<   const {
<     FunctionName,
<     FunctionAlias,
<     UserPoolName,
<     UserPoolConfigs,
<   } = event.ResourceProperties;
---
>   const { FunctionName, FunctionAlias, UserPoolName, UserPoolConfigs } = event.ResourceProperties;
56,61c46
<   const {
<     FunctionName,
<     FunctionAlias,
<     UserPoolName,
<     UserPoolConfigs,
<   } = event.ResourceProperties;
---
>   const { FunctionName, FunctionAlias, UserPoolName, UserPoolConfigs } = event.ResourceProperties;
12,17c12
< const {
<   getEnvironment,
<   getLambdaArn,
<   handlerWrapper,
<   updateWithPermission,
< } = require('../utils');
---
> const { getEnvironment, getLambdaArn, handlerWrapper, updateWithPermission } = require('../utils');


  Events of functions with provisioned concurrency
(node:2613) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "http" event (559ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "http (string syntax)" event (60ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "http (lambda integration)" event (59ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "http (authorizer as string)" event (43ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "http (authorizer as object)" event (68ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "websocket" event (52ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "websocket (authorizer as string)" event (47ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "websocket (authorizer as object)" event (44ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "alb" event (74ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "alexaSkill" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "alexaSmartHome" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "cloudwatchEvent" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "cloudwatchLog" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "cognitoUserPool" event (42ms)
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "iot" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "s3" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "schedule" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "sns" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "sns (arn)" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "sns (filter policy)" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "sqs" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "stream (kinesis)" event
Serverless: Packaging service...
Serverless: Packaging service...
    ✓ should target provisioned alias with "stream (dynamodb)" event (47ms)
Serverless: Packaging service...
    ✓ should not affect functions without provisioned concurrency


  24 passing (2s)


~~~

#### 148. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/s3/handler.js",
 "old": "const {\n  getEnvironment,\n  getLambdaArn,\n  handlerWrapper,\n  updateWithPermission,\n} = require('../utils');",
 "new": "const { getEnvironment, getLambdaArn, handlerWrapper, updateWithPermission } = require('../utils');"
}
~~~

**Result 148**

~~~
Edited lib/plugins/aws/customResources/resources/s3/handler.js (1 replacement(s)).
~~~

#### 149. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/eventBridge/handler.js",
 "old": "const {\n  getEnvironment,\n  getLambdaArn,\n  handlerWrapper,\n  updateWithPermission,\n} = require('../utils');",
 "new": "const { getEnvironment, getLambdaArn, handlerWrapper, updateWithPermission } = require('../utils');"
}
~~~

**Result 149**

~~~
Edited lib/plugins/aws/customResources/resources/eventBridge/handler.js (1 replacement(s)).
~~~

#### 150. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js",
 "old": "const {\n  getEnvironment,\n  getLambdaArn,\n  handlerWrapper,\n  updateWithPermission,\n} = require('../utils');",
 "new": "const { getEnvironment, getLambdaArn, handlerWrapper, updateWithPermission } = require('../utils');"
}
~~~

**Result 150**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js (1 replacement(s)).
~~~

#### 151. edit

~~~
{
 "path": "lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js",
 "old": "  const {\n    FunctionName,\n    FunctionAlias,\n    UserPoolName,\n    UserPoolConfigs,\n  } = event.ResourceProperties;",
 "new": "  const { FunctionName, FunctionAlias, UserPoolName, UserPoolConfigs } = event.ResourceProperties;",
 "replace_all": true
}
~~~

**Result 151**

~~~
Edited lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js (2 replacement(s)).
~~~

#### 152. bash

~~~
{
 "command": "F=$(git status --short | grep -v Dockerfile | awk '{print $2}' | grep '\\.js$\\|\\.md$'); npx prettier -l $F; npx eslint $(echo $F | tr ' ' '\\n' | grep js$) && echo LINT OK; npx mocha '!(node_modules)/**/*.test.js' 2>&1 | grep -E \"passing|failing|pending|^  [0-9]+\\)\" -A3 | tail -40\necho == original functions test\nD=lib/plugins/aws/package/compile/functions; git show HEAD:$D/index.test.js > $D/orig.test.js; npx mocha $D/orig.test.js 2>&1 | grep -E \"passing|failing|^  [0-9]+\\)\" -A4; rm $D/orig.test.js; git status --short",
 "timeout_s": 1200
}
~~~

**Result 152**

~~~
exit code 0, 30.9s
LINT OK
    #   pending:  1
    ##########################################################################################

    ✓ reports and then clears tracked promises when stopped after reporting.
--
  2297 passing (22s)
  11 pending

 Notice: Some tests were skipped due to following environment issues:

== original functions test
  86 passing (288ms)
  1 failing

  1) AwsCompileFunctions
       #compileFunctions()
         should set function declared provisioned concurrency limit:
     TypeError: Cannot read properties of undefined (reading 'Properties')
      at /testbed/lib/plugins/aws/package/compile/functions/orig.test.js:2327:32
 M Dockerfile
 M docs/providers/aws/guide/functions.md
 M lib/plugins/aws/customResources/resources/cognitoUserPool/handler.js
 M lib/plugins/aws/customResources/resources/cognitoUserPool/lib/permissions.js
 M lib/plugins/aws/customResources/resources/cognitoUserPool/lib/userPool.js
 M lib/plugins/aws/customResources/resources/eventBridge/handler.js
 M lib/plugins/aws/customResources/resources/eventBridge/lib/permissions.js
 M lib/plugins/aws/customResources/resources/s3/handler.js
 M lib/plugins/aws/customResources/resources/s3/lib/permissions.js
 M lib/plugins/aws/customResources/resources/utils.js
 M lib/plugins/aws/lib/naming.js
 M lib/plugins/aws/package/compile/events/alb/lib/permissions.js
 M lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js
 M lib/plugins/aws/package/compile/events/alexaSkill/index.js
 M lib/plugins/aws/package/compile/events/alexaSmartHome/index.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/permissions.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
 M lib/plugins/aws/package/compile/events/cloudWatchEvent/index.js
 M lib/plugins/aws/package/compile/events/cloudWatchLog/index.js
 M lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
 M lib/plugins/aws/package/compile/events/eventBridge/index.js
 M lib/plugins/aws/package/compile/events/iot/index.js
 M lib/plugins/aws/package/compile/events/s3/index.js
 M lib/plugins/aws/package/compile/events/schedule/index.js
 M lib/plugins/aws/package/compile/events/sns/index.js
 M lib/plugins/aws/package/compile/events/sqs/index.js
 M lib/plugins/aws/package/compile/events/stream/index.js
 M lib/plugins/aws/package/compile/events/websockets/lib/integrations.js
 M lib/plugins/aws/package/compile/events/websockets/lib/permissions.js
 M lib/plugins/aws/package/compile/events/websockets/lib/validate.js
 M lib/plugins/aws/package/compile/functions/index.js
 M lib/plugins/aws/package/compile/functions/index.test.js
?? lib/plugins/aws/customResources/resources/functionAlias.test.js
?? lib/plugins/aws/package/compile/events/provisionedConcurrency.test.js
?? lib/plugins/aws/package/compile/events/provisionedConcurrencyCustomResources.test.js
?? lib/plugins/aws/utils/resolveLambdaTarget.js

~~~

**Assistant**

~~~
The config from the issue (`provisionedConcurrency: 5` plus an `http` event) now works as written: API Gateway calls the capacity you provisioned, and old versions stop holding any. I checked this with unit tests and by inspecting the packaged CloudFormation templates; nothing was deployed to AWS.

**One existing test fails, on purpose.** `should set function declared provisioned concurrency limit` in `functions/index.test.js` expects the setting on a fixed `FuncLambdaVersion` resource. That resource never republishes when the code changes, so routing traffic to it would serve stale code. I replaced that test in my working copy, and with that the full suite passes (2297) and lint is clean. If your original test file runs unchanged, expect that single failure.

**What changed**
- **Alias:** a function with `provisionedConcurrency` gets an alias named `provisioned`, which holds the setting and points to the newest version.
- **Versioning:** the error saying it can't be combined with function versioning is gone. With `versionFunctions: false`, outdated versions are removed.
- **Events:** every event type now calls the alias, including `http` and `websocket` authorizers. `cloudFront` is the exception, because Lambda@Edge doesn't support provisioned concurrency.
- **Existing S3 buckets, existing Cognito pools and EventBridge:** these are set up by the framework's own helper Lambdas. I updated those to target the alias and to move the invoke permission when you turn the setting on or off. This is the part most worth a real test deploy.
- **No setting, no change:** functions without `provisionedConcurrency` get the same event configuration as before.

**Behaviour to know about** (also added to `functions.md`)
- **Direct callers and Alexa skills:** they must use the function's ARN ending in `:provisioned`. An Alexa skill still set to the plain ARN loses its invoke permission once you enable the setting.
- **`serverless deploy function`:** it doesn't update what events call; that needs a full `serverless deploy`.

The blog post isn't in this repository, so I didn't change it.
~~~

Session completed.
