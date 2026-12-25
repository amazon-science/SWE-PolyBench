# serverless__serverless-3799

Local evaluation result: unresolved.

Submitted patch SHA-256: `7fda5a4b82b555a7b0aa86157441a83d28c4f76637188c92914cb64f5c762cd3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; grep -rniIl "cognitoUserPool\|cognito-user-pool\|cognito user pool" . --exclude-dir=node_modules --exclude-dir=.git; cat lib/plugins/aws/package/compile/events/cognitoUserPool/index.js; grep -n '"scripts"' -A15 package.json; git log --oneline -- lib/plugins/aws/package/compile/events/cognitoUserPool lib/plugins/aws/deploy/compile/events/cognitoUserPool
~~~

**Result 1**

~~~
exit code 0, 0.6s
fa6b32ce Merge pull request #3791 from ryanmurakami/cgnito
01647016 added words
8e7b0065 changing event link
427d0df2 Merge pull request #3787 from geoffreywiseman/master
71e76443 Avoid Referencing Providers
./README.md
./docs/providers/aws/README.md
./docs/providers/aws/guide/serverless.yml.md
./docs/providers/aws/guide/resources.md
./docs/providers/aws/events/apigateway.md
./docs/providers/aws/events/cognito-user-pool.md
./tests/utils/index.js
./tests/integration/aws/cognito-user-pool/multiple-pools-multiple-events-multiple-functions/service/serverless.yml
./tests/integration/aws/cognito-user-pool/multiple-pools-multiple-events-multiple-functions/tests.js
./tests/integration/aws/cognito-user-pool/single-pool-single-event-single-function/service/serverless.yml
./tests/integration/aws/cognito-user-pool/single-pool-single-event-single-function/tests.js
./tests/integration/aws/cognito-user-pool/single-pool-multiple-events-multiple-functions/service/serverless.yml
./tests/integration/aws/cognito-user-pool/single-pool-multiple-events-multiple-functions/tests.js
./tests/integration/aws/cognito-user-pool/multiple-pools-single-event-single-function/service/serverless.yml
./tests/integration/aws/cognito-user-pool/multiple-pools-single-event-single-function/tests.js
./CHANGELOG.md
./lib/plugins/Plugins.json
./lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
./lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
./lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.test.js
./lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js
./lib/plugins/aws/lib/naming.js
./lib/plugins/aws/lib/naming.test.js
./lib/plugins/create/templates/aws-groovy-gradle/serverless.yml
./lib/plugins/create/templates/aws-csharp/serverless.yml
./lib/plugins/create/templates/aws-java-maven/serverless.yml
./lib/plugins/create/templates/aws-java-gradle/serverless.yml
./lib/plugins/create/templates/aws-python3/serverless.yml
./lib/plugins/create/templates/aws-nodejs/serverless.yml
./lib/plugins/create/templates/aws-python/serverless.yml
./lib/plugins/create/templates/aws-scala-sbt/serverless.yml
'use strict';

const _ = require('lodash');

const validTriggerSources = [
  'PreSignUp',
  'PostConfirmation',
  'PreAuthentication',
  'PostAuthentication',
  'CustomMessage',
  'DefineAuthChallenge',
  'CreateAuthChallenge',
  'VerifyAuthChallengeResponse',
];

class AwsCompileCognitoUserPoolEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'package:compileEvents': this.compileCognitoUserPoolEvents.bind(this),
    };
  }

  compileCognitoUserPoolEvents() {
    const userPools = [];
    const cognitoUserPoolTriggerFunctions = [];

    // Iterate through all functions declared in `serverless.yml`
    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.cognitoUserPool) {
            // Check event definition for `cognitoUserPool` object
            if (typeof event.cognitoUserPool === 'object') {
              // Check `cognitoUserPool` object has required properties
              if (!event.cognitoUserPool.pool || !event.cognitoUserPool.trigger) {
                throw new this.serverless.classes
                  .Error([
                    `Cognito User Pool event of function "${functionName}" is not an object.`,
                    'The correct syntax is an object with the "pool" and "trigger" properties.',
                    'Please check the docs for more info.',
                  ].join(' '));
              }

              // Check `cognitoUserPool` trigger is valid
              if (!_.includes(validTriggerSources, event.cognitoUserPool.trigger)) {
                throw new this.serverless.classes
                  .Error([
                    'Cognito User Pool trigger source is invalid, must be one of:',
                    `${validTriggerSources.join(', ')}.`,
                    'Please check the docs for more info.',
                  ].join(' '));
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
              throw new this.serverless.classes
                .Error([
                  `Cognito User Pool event of function "${functionName}" is not an object.`,
                  'The correct syntax is an object with the "pool" and "trigger" properties.',
                  'Please check the docs for more info.',
                ].join(' '));
            }
          }
        });
      }
    });

    // Generate CloudFormation templates for Cognito User Pool changes
    _.forEach(userPools, (poolName) => {
      // Create a `LambdaConfig` object for the CloudFormation template
      const currentPoolTriggerFunctions = _.filter(cognitoUserPoolTriggerFunctions, {
        poolName,
      });

      const lambdaConfig = _.reduce(currentPoolTriggerFunctions, (result, value) => {
        const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(value.functionName);

        // Return a new object to avoid lint errors
        return Object.assign({}, result, {
          [value.triggerSource]: {
            'Fn::GetAtt': [
              lambdaLogicalId,
              'Arn',
            ],
          },
        });
      }, {});

      const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(poolName);

      const DependsOn = _.map(currentPoolTriggerFunctions, (value) => this
        .provider.naming.getLambdaLogicalId(value.functionName));

      const userPoolTemplate = {
        Type: 'AWS::Cognito::UserPool',
        Properties: {
          UserPoolName: poolName,
          LambdaConfig: lambdaConfig,
        },
        DependsOn,
      };

      const userPoolCFResource = {
        [userPoolLogicalId]: userPoolTemplate,
      };

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        userPoolCFResource);
    });

    // Generate CloudFormation templates for IAM permissions to allow Cognito to trigger Lambda
    cognitoUserPoolTriggerFunctions.forEach((cognitoUserPoolTriggerFunction) => {
      const userPoolLogicalId = this.provider.naming
        .getCognitoUserPoolLogicalId(cognitoUserPoolTriggerFunction.poolName);
      const lambdaLogicalId = this.provider.naming
        .getLambdaLogicalId(cognitoUserPoolTriggerFunction.functionName);

      const permissionTemplate = {
        Type: 'AWS::Lambda::Permission',
        Properties: {
          FunctionName: {
            'Fn::GetAtt': [
              lambdaLogicalId,
              'Arn',
            ],
          },
          Action: 'lambda:InvokeFunction',
          Principal: 'cognito-idp.amazonaws.com',
          SourceArn: {
            'Fn::GetAtt': [
              userPoolLogicalId,
              'Arn',
            ],
          },
        },
      };
      const lambdaPermissionLogicalId = this.provider.naming
        .getLambdaCognitoUserPoolPermissionLogicalId(cognitoUserPoolTriggerFunction.functionName,
          cognitoUserPoolTriggerFunction.poolName, cognitoUserPoolTriggerFunction.triggerSource);
      const permissionCFResource = {
        [lambdaPermissionLogicalId]: permissionTemplate,
      };
      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        permissionCFResource);
    });
  }
}

module.exports = AwsCompileCognitoUserPoolEvents;
52:  "scripts": {
53-    "test": "istanbul cover -x '**/*.test.js' node_modules/mocha/bin/_mocha '!(node_modules)/**/*.test.js' -- --require=sinon-bluebird -R spec --recursive",
54-    "lint": "eslint . --cache",
55-    "docs": "node scripts/generate-readme.js",
56-    "simple-integration-test": "jest --maxWorkers=5 simple-suite",
57-    "complex-integration-test": "jest --maxWorkers=5 integration",
58-    "postinstall": "node ./scripts/postinstall.js"
59-  },
60-  "jest": {
61-    "testRegex": "(\\.|/)(tests)\\.js$",
62-    "setupTestFrameworkScriptFile": "<rootDir>/tests/setupTests.js"
63-  },
64-  "devDependencies": {
65-    "chai": "^3.5.0",
66-    "chai-as-promised": "^6.0.0",
67-    "coveralls": "^2.12.0",
78b4960d Fix tests
f1367f30 Cosmetic updates for error messages
55d0a5e8 Remove merging of existing user pool resources
f0253fe7 Add DependsOn to UserPool template
ab92e3b8 Add fix for multiple pools with the same trigger
e12e45eb Use Lambda logical ID to retrieve its' ARN
4cf379d8 Add initial support for Cognito User Pools

~~~

#### 2. bash

~~~
cat lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js; cat docs/providers/aws/events/cognito-user-pool.md; grep -n -i cognitouserpool -B3 -A12 lib/plugins/aws/lib/naming.js lib/plugins/aws/lib/naming.test.js
~~~

**Result 2**

~~~
exit code 0, 0.3s
'use strict';

const expect = require('chai').expect;
const AwsProvider = require('../../../../provider/awsProvider');
const AwsCompileCognitoUserPoolEvents = require('./index');
const Serverless = require('../../../../../../Serverless');

describe('AwsCompileCognitoUserPoolEvents', () => {
  let serverless;
  let awsCompileCognitoUserPoolEvents;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileCognitoUserPoolEvents = new AwsCompileCognitoUserPoolEvents(serverless);
    awsCompileCognitoUserPoolEvents.serverless.service.service = 'new-service';
  });

  describe('#constructor()', () => {
    it('should set the provider variable to an instance of AwsProvider', () =>
      expect(awsCompileCognitoUserPoolEvents.provider).to.be.instanceof(AwsProvider));
  });

  describe('#compileCognitoUserPoolEvents()', () => {
    it('should throw an error if cognitoUserPool event type is not an object', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cognitoUserPool: 42,
            },
          ],
        },
      };

      expect(() => awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents()).to.throw(Error);
    });

    it('should throw an error if the "pool" property is not given', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cognitoUserPool: {
                pool: null,
              },
            },
          ],
        },
      };

      expect(() => awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents()).to.throw(Error);
    });

    it('should throw an error if the "trigger" property is not given', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cognitoUserPool: {
                trigger: null,
              },
            },
          ],
        },
      };

      expect(() => awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents()).to.throw(Error);
    });

    it('should throw an error if the "trigger" property is invalid', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cognitoUserPool: {
                pool: 'MyUserPool',
                trigger: 'invalidTrigger',
              },
            },
          ],
        },
      };

      expect(() => awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents()).to.throw(Error);
    });

    it('should create resources when CUP events are given as separate functions', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cognitoUserPool: {
                pool: 'MyUserPool1',
                trigger: 'PreSignUp',
              },
            },
          ],
        },
        second: {
          events: [
            {
              cognitoUserPool: {
                pool: 'MyUserPool2',
                trigger: 'PostConfirmation',
              },
            },
          ],
        },
      };

      awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents();

      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources.CognitoUserPoolMyUserPool1.Type
      ).to.equal('AWS::Cognito::UserPool');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources.CognitoUserPoolMyUserPool2.Type
      ).to.equal('AWS::Cognito::UserPool');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .FirstLambdaPermissionCognitoUserPoolMyUserPool1TriggerSourcePreSignUp.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .SecondLambdaPermissionCognitoUserPoolMyUserPool2TriggerSourcePostConfirmation.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should create resources when CUP events are given with the same function', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cognitoUserPool: {
                pool: 'MyUserPool1',
                trigger: 'PreSignUp',
              },
            },
            {
              cognitoUserPool: {
                pool: 'MyUserPool2',
                trigger: 'PostConfirmation',
              },
            },
          ],
        },
      };

      awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents();

      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources.CognitoUserPoolMyUserPool1.Type
      ).to.equal('AWS::Cognito::UserPool');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources.CognitoUserPoolMyUserPool2.Type
      ).to.equal('AWS::Cognito::UserPool');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .FirstLambdaPermissionCognitoUserPoolMyUserPool1TriggerSourcePreSignUp.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .FirstLambdaPermissionCognitoUserPoolMyUserPool2TriggerSourcePostConfirmation.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should create resources when CUP events are given with diff funcs and single event', () => {
      aws
...[1697 characters omitted]...
   .compiledCloudFormationTemplate.Resources
        .FirstLambdaPermissionCognitoUserPoolMyUserPool1TriggerSourcePreSignUp.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .SecondLambdaPermissionCognitoUserPoolMyUserPool2TriggerSourcePreSignUp.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should create single user pool resource when the same pool referenced repeatedly', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cognitoUserPool: {
                pool: 'MyUserPool',
                trigger: 'PreSignUp',
              },
            },
          ],
        },
        second: {
          events: [
            {
              cognitoUserPool: {
                pool: 'MyUserPool',
                trigger: 'PostConfirmation',
              },
            },
          ],
        },
      };

      awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents();

      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .CognitoUserPoolMyUserPool.Type
      ).to.equal('AWS::Cognito::UserPool');
      expect(Object.keys(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .CognitoUserPoolMyUserPool.Properties.LambdaConfig).length
      ).to.equal(2);
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .FirstLambdaPermissionCognitoUserPoolMyUserPoolTriggerSourcePreSignUp.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .SecondLambdaPermissionCognitoUserPoolMyUserPoolTriggerSourcePostConfirmation.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should not create resources when CUP events are not given', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [],
        },
      };

      awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents();

      expect(
        awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
      ).to.deep.equal({});
    });
  });
});
<!--
title: Serverless Framework - AWS Lambda Events - Cognito User Pool
menuText: Cognito User Pool
menuOrder: 10
description:  Setting up AWS Cognito User Pool Triggers with AWS Lambda via the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/cognito-user-pool)
<!-- DOCS-SITE-LINK:END -->

# Cognito User Pool

## Valid Triggers

Serverless supports all Cognito User Pool Triggers as specified [here][aws-triggers-list]. Use [this guide][aws-triggers-guide] to understand
the event objects that will be passed to your function.

## Simple event definition

This will create a Cognito User Pool with the specified name. You can reference the same pool multiple times.

```yml
functions:
  preSignUp:
    handler: preSignUp.handler
    events:
      - cognitoUserPool:
          pool: MyUserPool
          trigger: PreSignUp
  customMessage:
    handler: customMessage.handler
    events:
      - cognitoUserPool:
          pool: MyUserPool
          trigger: CustomMessage
```

## Multiple pools event definitions

This will create multiple Cognito User Pools with their specified names:

```yml
functions:
  preSignUpForPool1:
    handler: preSignUp.handler
    events:
      - cognitoUserPool:
          pool: MyUserPool1
          trigger: PreSignUp
  preSignUpForPool2:
    handler: preSignUp.handler
    events:
      - cognitoUserPool:
          pool: MyUserPool2
          trigger: PreSignUp
```

You can also deploy the same function for different user pools:

```yml
functions:
  preSignUp:
    handler: preSignUp.handler
    events:
      - cognitoUserPool:
          pool: MyUserPool1
          trigger: PreSignUp
      - cognitoUserPool:
          pool: MyUserPool2
          trigger: PreSignUp
```

## Custom message trigger handlers

For custom messages, you will need to check `event.triggerSource` type inside your handler function:

```js
// customMessage.js
function handler(event, context, callback) {
  if (event.triggerSource === 'CustomMessage_AdminCreateUser') {
    // ...
  }
  if (event.triggerSource === 'CustomMessage_ResendCode') {
    // ...
  }
}
```

## Overriding a generated User Pool

A Cognito User Pool created by an event can be overridden by using the [logical resource name](../guide/resources.md#aws-cloudformation-resource-reference) in `Resources`:

```yml
functions:
  preSignUp:
    handler: preSignUpForPool1.handler
    events:
      - cognitoUserPool:
          pool: MyUserPool
          trigger: PreSignUp
  postConfirmation:
    handler: postConfirmation.handler
    events:
      - cognitoUserPool:
          pool: MyUserPool
          trigger: PostConfirmation

resources:
  Resources:
    CognitoUserPoolMyUserPool:
      Type: AWS::Cognito::UserPool
```

[aws-triggers-guide]: http://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools-working-with-aws-lambda-triggers.html
[aws-triggers-list]:
https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-cognito-userpool-lambdaconfig.html
lib/plugins/aws/lib/naming.js-247-  },
lib/plugins/aws/lib/naming.js-248-
lib/plugins/aws/lib/naming.js-249-  // Cognito User Pool
lib/plugins/aws/lib/naming.js:250:  getCognitoUserPoolLogicalId(poolId) {
lib/plugins/aws/lib/naming.js:251:    return `CognitoUserPool${this.normalizeNameToAlphaNumericOnly(poolId)}`;
lib/plugins/aws/lib/naming.js-252-  },
lib/plugins/aws/lib/naming.js-253-
lib/plugins/aws/lib/naming.js-254-  // Permissions
lib/plugins/aws/lib/naming.js-255-  getLambdaS3PermissionLogicalId(functionName, bucketName) {
lib/plugins/aws/lib/naming.js-256-    return `${this.getNormalizedFunctionName(functionName)}LambdaPermission${this
lib/plugins/aws/lib/naming.js-257-      .normalizeBucketName(bucketName)}S3`;
lib/plugins/aws/lib/naming.js-258-  },
lib/plugins/aws/lib/naming.js-259-  getLambdaSnsPermissionLogicalId(functionName, topicName) {
lib/plugins/aws/lib/naming.js-260-    return `${this.getNormalizedFunctionName(functionName)}LambdaPermission${
lib/plugins/aws/lib/naming.js-261-      this.normalizeTopicName(topicName)}SNS`;
lib/plugins/aws/lib/naming.js-262-  },
lib/plugins/aws/lib/naming.js-263-  getLambdaSnsSubscriptionLogicalId(functionName, topicName) {
--
lib/plugins/aws/lib/naming.js-283-    return `${this.getNormalizedFunctionName(functionName)
lib/plugins/aws/lib/naming.js-284-    }LambdaPermissionLogsSubscriptionFilterCloudWatchLog${logsIndex}`;
lib/plugins/aws/lib/naming.js-285-  },
lib/plugins/aws/lib/naming.js:286:  getLambdaCognitoUserPoolPermissionLogicalId(functionName, poolId, triggerSource) {
lib/plugins/aws/lib/naming.js-287-    return `${this
lib/plugins/aws/lib/naming.js:288:      .getNormalizedFunctionName(functionName)}LambdaPermissionCognitoUserPool${
lib/plugins/aws/lib/naming.js-289-      this.normalizeNameToAlphaNumericOnly(poolId)}TriggerSource${triggerSource}`;
lib/plugins/aws/lib/naming.js-290-  },
lib/plugins/aws/lib/naming.js-291-};
--
lib/plugins/aws/lib/naming.test.js-388-    });
lib/plugins/aws/lib/naming.test.js-389-  });
lib/plugins/aws/lib/naming.test.js-390-
lib/plugins/aws/lib/naming.test.js:391:  describe('#getCognitoUserPoolLogicalId()', () => {
lib/plugins/aws/lib/naming.test.js-392-    it('should normalize the user pool name and add the standard prefix', () => {
lib/plugins/aws/lib/naming.test.js:393:      expect(sdk.naming.getCognitoUserPoolLogicalId('us-east-1_v123sDAS1'))
lib/plugins/aws/lib/naming.test.js:394:        .to.equal('CognitoUserPoolUseast1v123sDAS1');
lib/plugins/aws/lib/naming.test.js-395-    });
lib/plugins/aws/lib/naming.test.js-396-  });
lib/plugins/aws/lib/naming.test.js-397-
lib/plugins/aws/lib/naming.test.js-398-  describe('#getLambdaS3PermissionLogicalId()', () => {
lib/plugins/aws/lib/naming.test.js-399-    it('should normalize the function name and add the standard suffix', () => {
lib/plugins/aws/lib/naming.test.js-400-      expect(sdk.naming.getLambdaS3PermissionLogicalId('functionName', 'bucket'))
lib/plugins/aws/lib/naming.test.js-401-        .to.equal('FunctionNameLambdaPermissionBucketS3');
lib/plugins/aws/lib/naming.test.js-402-    });
lib/plugins/aws/lib/naming.test.js-403-  });
lib/plugins/aws/lib/naming.test.js-404-
lib/plugins/aws/lib/naming.test.js-405-  describe('#getLambdaSnsPermissionLogicalId()', () => {
lib/plugins/aws/lib/naming.test.js-406-    it('should normalize the function and topic names and add them as prefix and suffix to the ' +
--
lib/plugins/aws/lib/naming.test.js-471-      });
lib/plugins/aws/lib/naming.test.js-472-  });
lib/plugins/aws/lib/naming.test.js-473-
lib/plugins/aws/lib/naming.test.js:474:  describe('#getLambdaCognitoUserPoolPermissionLogicalId()', () => {
lib/plugins/aws/lib/naming.test.js-475-    it('should normalize the function name and add the standard suffix', () => {
lib/plugins/aws/lib/naming.test.js:476:      expect(sdk.naming.getLambdaCognitoUserPoolPermissionLogicalId(
lib/plugins/aws/lib/naming.test.js-477-        'functionName',
lib/plugins/aws/lib/naming.test.js-478-        'Pool1',
lib/plugins/aws/lib/naming.test.js-479-        'CustomMessage'
lib/plugins/aws/lib/naming.test.js:480:      )).to.equal('FunctionNameLambdaPermissionCognitoUserPoolPool1TriggerSourceCustomMessage');
lib/plugins/aws/lib/naming.test.js-481-    });
lib/plugins/aws/lib/naming.test.js-482-  });
lib/plugins/aws/lib/naming.test.js-483-});

~~~

#### 3. bash

~~~
cat lib/plugins/Plugins.json lib/plugins/aws/package/index.js lib/plugins/aws/package/lib/mergeCustomProviderResources.js lib/plugins/package/package.js; head -60 CHANGELOG.md; grep -n -i cognito -A12 CHANGELOG.md
~~~

**Result 3**

~~~
exit code 0, 0.3s
{
  "plugins": [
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
    "./aws/invokeLocal/index.js"
  ]
}
'use strict';

const BbPromise = require('bluebird');
const path = require('path');
const mergeCustomProviderResources = require('./lib/mergeCustomProviderResources');
const generateArtifactDirectoryName = require('./lib/generateArtifactDirectoryName');
const generateCoreTemplate = require('./lib/generateCoreTemplate');
const saveServiceState = require('./lib/saveServiceState');
const saveCompiledTemplate = require('./lib/saveCompiledTemplate');
const mergeIamTemplates = require('./lib/mergeIamTemplates');

class AwsPackage {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.servicePath = this.serverless.config.servicePath || '';
    this.packagePath = this.options.package ||
      this.serverless.service.package.path ||
      path.join(this.servicePath || '.', '.serverless');
    this.provider = this.serverless.getProvider('aws');

    Object.assign(
      this,
      generateCoreTemplate,
      mergeIamTemplates,
      generateArtifactDirectoryName,
      mergeCustomProviderResources,
      saveServiceState,
      saveCompiledTemplate
    );

    // Define inner lifecycles
    this.commands = {
      aws: {
        type: 'entrypoint',
        commands: {
          package: {
            commands: {
              finalize: {
                lifecycleEvents: [
                  'mergeCustomProviderResources',
                  'saveServiceState',
                ],
              },
            },
          },
        },
      },
    };

    this.hooks = {
      /**
       * Outer lifecycle hooks
       */
      'package:cleanup': () => BbPromise.bind(this)
        .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
        .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')),

      'package:initialize': () => BbPromise.bind(this)
        .then(this.generateCoreTemplate),

      'package:setupProviderConfiguration': () => BbPromise.bind(this)
        .then(this.mergeIamTemplates),

      'before:package:compileFunctions': () => BbPromise.bind(this)
        .then(this.generateArtifactDirectoryName),

      'package:finalize': () => BbPromise.bind(this)
        .then(() => this.serverless.pluginManager.spawn('aws:package:finalize')),

      /**
       * Inner lifecycle hooks
       */

      // Package finalize inner lifecycle
      'aws:package:finalize:mergeCustomProviderResources': () => BbPromise.bind(this)
        .then(this.mergeCustomProviderResources),

      'aws:package:finalize:saveServiceState': () => BbPromise.bind(this)
        .then(this.saveCompiledTemplate)
        .then(this.saveServiceState)
        .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToPackage')),
    };
  }
}

module.exports = AwsPackage;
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

const BbPromise = require('bluebird');
const path = require('path');
const validate = require('../lib/validate');
const zipService = require('./lib/zipService');
const packageService = require('./lib/packageService');

class Package {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.servicePath = this.serverless.config.servicePath || '';
    this.packagePath = this.options.package ||
      this.serverless.service.package.path ||
      path.join(this.servicePath || '.', '.serverless');

    Object.assign(
      this,
      validate,
      packageService,
      zipService
    );

    this.commands = {
      package: {
        usage: 'Packages a Serverless service',
        lifecycleEvents: [
          'cleanup',
          'initialize',
          'setupProviderConfiguration',
          'createDeploymentArtifacts',
          'compileFunctions',
          'compileEvents',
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
            usage: 'Output path for the package',
            shortcut: 'p',
          },
        },
        commands: {
          function: {
            type: 'entrypoint',
            lifecycleEvents: [
              'package',
            ],
          },
        },
      },
    };

    this.hooks = {
      'before:package:cleanup': () => BbPromise.bind(this)
        .then(this.validate),

      'package:createDeploymentArtifacts': () => BbPromise.bind(this)
        .then(this.packageService),

      'package:function:package': () => {
        if (this.options.function) {
          this.serverless.cli.log(`Packaging function: ${this.options.function}...`);
          return BbPromise.resolve(this.packageFunction(this.options.function));
        }
        return BbPromise.reject(new Error('Function name must be set'));
      },
    };
  }
}

module.exports = Package;
# 1.15.3 (12.06.2017)
- Fixed autocomplete bug with help option - #3781

## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.15.2...v1.15.3)


# 1.15.2 (10.06.2017)
- Fixed installation error - #3763

## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.15.0...v1.15.2)


# 1.15.0 (08.06.2017)
- Added autocomplete support to the CLI - #3753
- Added KMS key support - #3672
- Added Cognito User pool support - #3657
- Added serverless.json support - #3647
- Added aws-profile support - #3701
- Added CloudFormation validation support - #3668
- Fixed S3 event race condition bug - #3705
- Fixed CORS origin config bug - #3692

## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.14.0...v1.15.0)

# 1.14.0 (24.05.2017)
- Added login command - #3558
- Added support for DeadLetter Config with SNS - #3609
- Added support for S3 variables - #3592
- Added rollback function command - #3571
- Added `X-Amz-User-Agent` to list of allowed headers in CORS - #3614
- Added support for HTTP_PROXY API Gateway integration - #3534
- Added IS_LOCAL environment variable with invoke local command - #3642
- Removed package.json in exclude rules - #3644


## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.13.2...v1.14.0)


# 1.13.2 (15.05.2017)
- Fixed a bug when using dot notation in YAML keys (#3620)

## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.13.1...v1.13.2)


# 1.13.1 (12.05.2017)
- Fixed bug when referencing variables from other variable object values (#3604)
- Fixed bug when packaging a functions-free service (#3598)

## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.13.0...v1.13.1)


# 1.13.0 (10.05.2017)
- Added support for cross service communication via CloudFormation outputs (#3575)
- Add Lambda tagging functionality (#3548)
18:- Added Cognito User pool support - #3657
19-- Added serverless.json support - #3647
20-- Added aws-profile support - #3701
21-- Added CloudFormation validation support - #3668
22-- Fixed S3 event race condition bug - #3705
23-- Fixed CORS origin config bug - #3692
24-
25-## Meta
26-- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.14.0...v1.15.0)
27-
28-# 1.14.0 (24.05.2017)
29-- Added login command - #3558
30-- Added support for DeadLetter Config with SNS - #3609
--
216:* [Cognito user pool authorizer](https://serverless.com/framework/docs/providers/aws/events/apigateway/#http-endpoints-with-custom-authorizers) (#2141)
217-* Service installation with a name (#2616)
218-
219-## Bug Fixes
220-* Fix VTL string escaping (#2993)
221-* Scheduled events are enabled by default (#2940)
222-* Update status code regex to match newlines (#2991)
223-* Add check for preexistent service directory (#3014)
224-* Deployment monitoring fixes (#2906)
225-* Credential handling fixes (#2820)
226-* Reduced policy statement size significantly (#2952)
227-
228-## Meta

~~~

#### 4. bash

~~~
git show 55d0a5e8 f0253fe7 ab92e3b8 e12e45eb; grep -rn "mergeCustomProviderResources\|service\.resources" lib --include=*.js | grep -v test.js; cat lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js; grep -n "ormalizeName" -B2 -A6 lib/plugins/aws/lib/naming.js | head -60
~~~

**Result 4**

~~~
exit code 0, 0.3s
commit 55d0a5e8b01b275704004ed0242706364868f8e9
Author: [author removed]
Date:   Thu Jun 1 14:07:33 2017 +0200

    Remove merging of existing user pool resources

    Since this is not possible because resources are merged after all the events are compiled.

diff --git a/docs/providers/aws/events/cognito-user-pool-trigger.md b/docs/providers/aws/events/cognito-user-pool-trigger.md
index 25b03f82..127c0589 100644
--- a/docs/providers/aws/events/cognito-user-pool-trigger.md
+++ b/docs/providers/aws/events/cognito-user-pool-trigger.md
@@ -87,31 +87,6 @@ function handler(event, context, callback) {
 }
 ```

-## Referencing a User Pool from the current stack
-
-You can attach the functions as events on a Cognito User Pool defined in the `Resources` section.
-
-```yml
-functions:
-  preSignUp:
-    handler: preSignUpForPool1.handler
-    events:
-      - cognitoUserPool:
-          pool: MyUserPoolFromResources
-          trigger: PreSignUp
-  postConfirmation:
-    handler: postConfirmation.handler
-    events:
-      - cognitoUserPool:
-          pool: MyUserPoolFromResources
-          trigger: PostConfirmation
-
-resources:
-  Resources:
-    MyUserPoolFromResources:
-      Type: AWS::Cognito::UserPool
-```
-
 ## Overriding a generated User Pool

 A Cognito User Pool created by an event can be overridden by using the [logical resource name][logical-resource-names] in `Resources`:
diff --git a/lib/plugins/aws/package/compile/events/cognitoUserPool/index.js b/lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
index a48db5ce..f4b47202 100644
--- a/lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
+++ b/lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
@@ -115,43 +115,12 @@ class AwsCompileCognitoUserPoolEvents {
         DependsOn,
       };

-      // Check if pool name has been declared in `Resources` and the resource has
-      // the correct `Type`
-      if (_.has(
-        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
-        poolName
-      ) && this.serverless.service.provider.compiledCloudFormationTemplate
-          .Resources[poolName].Type === 'AWS::Cognito::UserPool'
-      ) {
-        // Merge with existing template
-        const userPoolCFResource = {
-          [poolName]: _.merge(
-            userPoolTemplate,
-            this.serverless.service.provider.compiledCloudFormationTemplate.Resources[poolName]
-          ),
-        };
-        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
-          userPoolCFResource);
-      } else if (_.has(
-        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
-        userPoolLogicalId
-      )) { // Merge with existing template
-        const userPoolCFResource = {
-          [userPoolLogicalId]: _.merge(
-            userPoolTemplate,
-            this.serverless.service.provider.compiledCloudFormationTemplate
-              .Resources[userPoolLogicalId]
-          ),
-        };
-        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
-          userPoolCFResource);
-      } else {  // Otherwise create new resource
-        const userPoolCFResource = {
-          [userPoolLogicalId]: userPoolTemplate,
-        };
-        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
-          userPoolCFResource);
-      }
+      const userPoolCFResource = {
+        [userPoolLogicalId]: userPoolTemplate,
+      };
+
+      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
+        userPoolCFResource);
     });

     // Generate CloudFormation templates for IAM permissions to allow Cognito to trigger Lambda
diff --git a/lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js b/lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
index c729d04b..b64d6129 100644
--- a/lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
+++ b/lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
@@ -86,8 +86,7 @@ describe('AwsCompileCognitoUserPoolEvents', () => {
       expect(() => awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents()).to.throw(Error);
     });

-    it('should create corresponding resources when Cognito User Pool events are given ' +
-      'as separate functions', () => {
+    it('should create resources when CUP events are given as separate functions', () => {
       awsCompileCognitoUserPoolEvents.serverless.service.functions = {
         first: {
           events: [
@@ -129,8 +128,7 @@ describe('AwsCompileCognitoUserPoolEvents', () => {
       ).to.equal('AWS::Lambda::Permission');
     });

-    it('should create corresponding resources when Cognito User Pool events are given ' +
-      'with the same function', () => {
+    it('should create resources when CUP events are given with the same function', () => {
       awsCompileCognitoUserPoolEvents.serverless.service.functions = {
         first: {
           events: [
@@ -168,8 +166,7 @@ describe('AwsCompileCognitoUserPoolEvents', () => {
       ).to.equal('AWS::Lambda::Permission');
     });

-    it('should create corresponding resources when Cognito User Pool events are given ' +
-      'with different functions and single event', () => {
+    it('should create resources when CUP events are given with diff funcs and single event', () => {
       awsCompileCognitoUserPoolEvents.serverless.service.functions = {
         first: {
           events: [
@@ -267,106 +264,7 @@ describe('AwsCompileCognitoUserPoolEvents', () => {
       ).to.equal('AWS::Lambda::Permission');
     });

-    it('should merge corresponding resources when Cognito User Pool is predefined ' +
-      'in Resources', () => {
-      serverless.service.provider.compiledCloudFormationTemplate = {
-        Resources: {
-          MyUserPool: {
-            Type: 'AWS::Cognito::UserPool',
-
...[10570 characters omitted]...
/index.js b/lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
index 92170483..af44b368 100644
--- a/lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
+++ b/lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
@@ -87,7 +87,14 @@ class AwsCompileCognitoUserPoolEvents {
         const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(value.functionName);

         // Return a new object to avoid lint errors
-        return Object.assign({}, result, { [value.triggerSource]: lambdaLogicalId });
+        return Object.assign({}, result, {
+          [value.triggerSource]: {
+            'Fn::GetAtt': [
+              lambdaLogicalId,
+              'Arn',
+            ],
+          },
+        });
       }, {});

       const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(poolName);
lib/plugins/aws/package/index.js:5:const mergeCustomProviderResources = require('./lib/mergeCustomProviderResources');
lib/plugins/aws/package/index.js:27:      mergeCustomProviderResources,
lib/plugins/aws/package/index.js:41:                  'mergeCustomProviderResources',
lib/plugins/aws/package/index.js:76:      'aws:package:finalize:mergeCustomProviderResources': () => BbPromise.bind(this)
lib/plugins/aws/package/index.js:77:        .then(this.mergeCustomProviderResources),
lib/plugins/aws/package/lib/mergeCustomProviderResources.js:7:  mergeCustomProviderResources() {
lib/plugins/aws/package/lib/mergeCustomProviderResources.js:8:    if (this.serverless.service.resources && !this.serverless.service.resources.Resources) {
lib/plugins/aws/package/lib/mergeCustomProviderResources.js:9:      this.serverless.service.resources.Resources = {};
lib/plugins/aws/package/lib/mergeCustomProviderResources.js:11:    if (this.serverless.service.resources && !this.serverless.service.resources.Outputs) {
lib/plugins/aws/package/lib/mergeCustomProviderResources.js:12:      this.serverless.service.resources.Outputs = {};
lib/plugins/aws/package/lib/mergeCustomProviderResources.js:17:      this.serverless.service.resources
lib/classes/Utils.js:127:    const resources = service.resources;
'use strict';

const path = require('path');
const expect = require('chai').expect;
const AwsPackage = require('../index');
const Serverless = require('../../../../Serverless');

describe('mergeCustomProviderResources', () => {
  let serverless;
  let awsPackage;
  let coreCloudFormationTemplate;

  beforeEach(() => {
    serverless = new Serverless();
    awsPackage = new AwsPackage(serverless, {});

    coreCloudFormationTemplate = awsPackage
      .serverless.utils.readFileSync(
        path.join(
          __dirname,
          '..',
          'lib',
          'core-cloudformation-template.json'
        )
      );

    awsPackage.serverless.service.provider
      .compiledCloudFormationTemplate = coreCloudFormationTemplate;
  });

  describe('#mergeCustomProviderResources()', () => {
    it('should set an empty resources.Resources object if it is not present', () => {
      awsPackage.serverless.service.provider
        .compiledCloudFormationTemplate.Resources = {}; // reset the core CloudFormation template
      awsPackage.serverless.service.resources.Resources = null;

      return awsPackage.mergeCustomProviderResources().then(() => {
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources)
          .to.deep.equal({});
      });
    });

    it('should set an empty resources.Outputs object if it is not present', () => {
      awsPackage.serverless.service.provider
        .compiledCloudFormationTemplate.Outputs = {}; // reset the core CloudFormation template
      awsPackage.serverless.service.resources.Outputs = null;

      return awsPackage.mergeCustomProviderResources().then(() => {
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Outputs)
          .to.deep.equal({});
      });
    });

    it('should be able to overwrite existing string properties', () => {
      const customResourcesMock = {
        Description: 'Some shiny new description',
      };

      awsPackage.serverless.service.resources = customResourcesMock;

      return awsPackage.mergeCustomProviderResources().then(() => {
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Description)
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

      awsPackage.serverless.service.resources = customResourcesMock;

      return awsPackage.mergeCustomProviderResources().then(() => {
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate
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

      awsPackage.serverless.service.resources = customResourcesMock;

      return awsPackage.mergeCustomProviderResources().then(() => {
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FakeResource1).to.deep.equal(customResourcesMock.Resources.FakeResource1);
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FakeResource2).to.deep.equal(customResourcesMock.Resources.FakeResource2);
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate
          .Outputs.FakeOutput1).to.deep.equal(customResourcesMock.Outputs.FakeOutput1);
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate
          .Outputs.FakeOutput2).to.deep.equal(customResourcesMock.Outputs.FakeOutput2);
        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate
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

      awsPackage.serverless.service.resources = customResourcesMock;

      return awsPackage.mergeCustomProviderResources().then(() => {
        expect(
          awsPackage.serverless.service.provider.compiledCloudFormationTemplate
            .AWSTemplateFormatVersion
        ).to.equal(
          coreCloudFormationTemplate.AWSTemplateFormatVersion
        );

        expect(
          awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Description
        ).to.equal(
          coreCloudFormationTemplate.Description
        );

        expect(awsPackage.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ServerlessDeploymentBucket
        ).to.deep.equal(
          coreCloudFormationTemplate.Resources.ServerlessDeploymentBucket
        );

        expect(
          awsPackage.serverless.service.provider.compiledCloudFormationTemplate
            .Outputs.ServerlessDeploymentBucketName
        ).to.deep.equal(
          coreCloudFormationTemplate.Outputs.ServerlessDeploymentBucketName
        );
      });
    });
  });
});
26-
27-  // General
28:  normalizeName(name) {
29-    return `${_.upperFirst(name)}`;
30-  },
31:  normalizeNameToAlphaNumericOnly(name) {
32:    return this.normalizeName(name.replace(/[^0-9A-Za-z]/g, ''));
33-  },
34-  normalizePathPart(path) {
35-    return _.upperFirst(
36-      _.capitalize(path)
37-        .replace(/-/g, 'Dash')
38-        .replace(/\{(.*)\}/g, '$1Var')
--
116-  // Lambda
117-  getNormalizedFunctionName(functionName) {
118:    return this.normalizeName(functionName
119-      .replace(/-/g, 'Dash')
120-      .replace(/_/g, 'Underscore'));
121-  },
122-  extractLambdaNameFromArn(functionArn) {
123-    return functionArn.substring(functionArn.lastIndexOf(':') + 1);
124-  },
--
172-  },
173-  normalizeMethodName(methodName) {
174:    return this.normalizeName(methodName.toLowerCase());
175-  },
176-  getMethodLogicalId(resourceId, methodName) {
177-    return `ApiGatewayMethod${resourceId}${this.normalizeMethodName(methodName)}`;
178-  },
179-  getApiKeyLogicalId(apiKeyNumber) {
180-    return `ApiGatewayApiKey${apiKeyNumber}`;
--
192-  },
193-  normalizeBucketName(bucketName) {
194:    return this.normalizeNameToAlphaNumericOnly(bucketName);
195-  },
196-  getBucketLogicalId(bucketName) {
197-    return `S3Bucket${this.normalizeBucketName(bucketName)}`;
198-  },
199-
200-  // SNS
201-  normalizeTopicName(topicName) {
202:    return this.normalizeNameToAlphaNumericOnly(topicName);
203-  },
204-  getTopicLogicalId(topicName) {
205-    return `SNSTopic${this.normalizeTopicName(topicName)}`;
206-  },
207-
208-  // Schedule
--
219-      this.getNormalizedFunctionName(functionName)
220-    }EventSourceMapping${
221:      this.normalizeName(streamType)
222:    }${this.normalizeNameToAlphaNumericOnly(streamName)}`;
223-  },
224-
225-  // IoT
226-  getIotLogicalId(functionName, iotIndex) {

~~~

#### 5. bash

~~~
cat tests/integration/aws/cognito-user-pool/*/tests.js | head -150; grep -n -i cognito -B3 -A30 docs/providers/aws/guide/resources.md; grep -rn "DependsOn" lib/plugins/aws --include=*.js | grep -v test.js; sed -n 60,140p lib/classes/Service.js
~~~

**Result 5**

~~~
exit code 0, 0.3s
'use strict';

const path = require('path');
const expect = require('chai').expect;
const Utils = require('../../../../utils/index');

describe('AWS - Cognito User Pool: Multiple User Pools with multiple ' +
  'events with multiple functions', () => {
  beforeAll(() => {
    Utils.createTestService('aws-nodejs', path.join(__dirname, 'service'));
    Utils.deployService();
  });

  it('should call the specified function on the first User Pool when PreSignUp ' +
    'event is triggered', () => Utils
    .getCognitoUserPoolId(process.env.COGNITO_USER_POOL_1)
    .then((poolId) =>
      Promise.all([
        poolId,
        Utils.createCognitoUser(poolId, '[email removed]', 'Password123!'),
      ])
    )
    .delay(60000)
    .then((promiseResponse) => {
      const poolId = promiseResponse[0];
      const logs = Utils.getFunctionLogs('preSignUp1');

      expect(RegExp(`"userPoolId":"${poolId}"`, 'g').test(logs)).to.equal(true);
      expect(/"triggerSource":"PreSignUp_\w+"/g.test(logs)).to.equal(true);
    })
  );

  it('should call the specified function on the first User Pool when CustomMessage ' +
    'event is triggered', () => Utils
    .getCognitoUserPoolId(process.env.COGNITO_USER_POOL_1)
    .then((poolId) => {
      const logs = Utils.getFunctionLogs('customMessage1');

      expect(RegExp(`"userPoolId":"${poolId}"`, 'g').test(logs)).to.equal(true);
      expect(/"triggerSource":"CustomMessage_AdminCreateUser"/g.test(logs)).to.equal(true);
    })
  );

  it('should call the specified function on the second User Pool when PreSignUp ' +
    'event is triggered', () => Utils
    .getCognitoUserPoolId(process.env.COGNITO_USER_POOL_2)
    .then((poolId) =>
      Promise.all([
        poolId,
        Utils.createCognitoUser(poolId, '[email removed]', 'Password123!'),
      ])
    )
    .delay(60000)
    .then((promiseResponse) => {
      const poolId = promiseResponse[0];
      const logs = Utils.getFunctionLogs('preSignUp2');

      expect(RegExp(`"userPoolId":"${poolId}"`, 'g').test(logs)).to.equal(true);
      expect(/"triggerSource":"PreSignUp_\w+"/g.test(logs)).to.equal(true);
    })
  );

  it('should call the specified function on the second User Pool when CustomMessage ' +
    'event is triggered', () => Utils
    .getCognitoUserPoolId(process.env.COGNITO_USER_POOL_2)
    .then((poolId) => {
      const logs = Utils.getFunctionLogs('customMessage2');

      expect(RegExp(`"userPoolId":"${poolId}"`, 'g').test(logs)).to.equal(true);
      expect(/"triggerSource":"CustomMessage_AdminCreateUser"/g.test(logs)).to.equal(true);
    })
  );

  afterAll(() => {
    Utils.removeService();
  });
});
'use strict';

const path = require('path');
const expect = require('chai').expect;
const Utils = require('../../../../utils/index');

describe('AWS - Cognito User Pool: Multiple User Pools with single ' +
  'event with single function', () => {
  beforeAll(() => {
    Utils.createTestService('aws-nodejs', path.join(__dirname, 'service'));
    Utils.deployService();
  });

  it('should call the specified function on the first User Pool when PreSignUp ' +
    'event is triggered', () => Utils
    .getCognitoUserPoolId(process.env.COGNITO_USER_POOL_1)
    .then((poolId) =>
      Promise.all([
        poolId,
        Utils.createCognitoUser(poolId, '[email removed]', 'Password123!'),
      ])
    )
    .delay(60000)
    .then((promiseResponse) => {
      const poolId = promiseResponse[0];
      const logs = Utils.getFunctionLogs('preSignUp');
      expect(RegExp(`"userPoolId":"${poolId}"`, 'g').test(logs)).to.equal(true);
      expect(/"triggerSource":"PreSignUp_\w+"/g.test(logs)).to.equal(true);
    })
  );

  it('should call the specified function on the second User Pool when PreSignUp ' +
    'event is triggered', () => Utils
    .getCognitoUserPoolId(process.env.COGNITO_USER_POOL_2)
    .then((poolId) =>
      Promise.all([
        poolId,
        Utils.createCognitoUser(poolId, '[email removed]', 'Password123!'),
      ])
    )
    .delay(60000)
    .then((promiseResponse) => {
      const poolId = promiseResponse[0];
      const logs = Utils.getFunctionLogs('preSignUp');
      expect(RegExp(`"userPoolId":"${poolId}"`, 'g').test(logs)).to.equal(true);
      expect(/"triggerSource":"PreSignUp_\w+"/g.test(logs)).to.equal(true);
    })
  );

  afterAll(() => {
    Utils.removeService();
  });
});
'use strict';

const path = require('path');
const expect = require('chai').expect;
const Utils = require('../../../../utils/index');

describe('AWS - Cognito User Pool: Single User Pool with multiple ' +
  'events with multiple functions', () => {
  beforeAll(() => {
    Utils.createTestService('aws-nodejs', path.join(__dirname, 'service'));
    Utils.deployService();
  });

  it('should call the specified function when PreSignUp event is triggered', () => Utils
    .getCognitoUserPoolId(process.env.COGNITO_USER_POOL_1)
    .then((poolId) =>
      Utils.createCognitoUser(poolId, '[email removed]', 'Password123!')
    )
    .delay(60000)
    .then(() => {
70-|Lambda::Function       | {normalizedFunctionName}LambdaFunction                  | HelloLambdaFunction           |
71-|Lambda::Version        | {normalizedFunctionName}LambdaVersion{sha256}                           | HelloLambdaVersionr3pgoTvv1xT4E4NiCL6JG02fl6vIyi7OS1aW0FwAI |
72-|Logs::LogGroup         | {normalizedFunctionName}LogGroup                        | HelloLogGroup                 |
73:|Lambda::Permission     | <ul><li>**Schedule**: {normalizedFunctionName}LambdaPermissionEventsRuleSchedule{index}</li><li>**CloudWatch Event**: {normalizedFunctionName}LambdaPermissionEventsRuleCloudWatchEvent{index}</li><li>**CloudWatch Log**: {normalizedFunctionName}LambdaPermissionLogsSubscriptionFilterCloudWatchLog{index}</li><li>**IoT**: {normalizedFunctionName}LambdaPermissionIotTopicRule{index} </li><li>**S3**: {normalizedFunctionName}LambdaPermission{normalizedBucketName}S3</li><li>**APIG**: {normalizedFunctionName}LambdaPermissionApiGateway</li><li>**SNS**: {normalizedFunctionName}LambdaPermission{normalizedTopicName}SNS</li><li>**Alexa Skill**: {normalizedFunctionName}LambdaPermissionAlexaSkill</li><li>**Cognito User Pool Trigger Source**: {normalizedFunctionName}LambdaPermissionCognitoUserPool{normalizedPoolId}TriggerSource{triggerSource}</li> </ul> | <ul><li>**Schedule**: HelloLambdaPermissionEventsRuleSchedule1</li><li>**CloudWatch Event**: HelloLambdaPermissionEventsRuleCloudWatchEvent1</li><li>**CloudWatch Log**: HelloLambdaPermissionLogsSubscriptionFilterCloudWatchLog1</li><li>**IoT**: HelloLambdaPermissionIotTopicRule1 </li><li>**S3**: HelloLambdaPermissionBucketS3</li><li>**APIG**: HelloLambdaPermissionApiGateway</li><li>**SNS**: HelloLambdaPermissionTopicSNS</li><li>**Alexa Skill**: HelloLambdaPermissionAlexaSkill</li><li>**Cognito User Pool Trigger Source**: HelloLambdaPermissionCognitoUserPoolMyPoolTriggerSourceCustomMessage</li> </ul>|
74-|Events::Rule           | <ul><li>**Schedule**: {normalizedFuntionName}EventsRuleSchedule{SequentialID}</li><li>**CloudWatch Event**: {normalizedFuntionName}EventsRuleCloudWatchEvent{SequentialID}</li> </ul> | <ul><li>**Schedule**: HelloEventsRuleSchedule1</li><li>**CloudWatch Event**: HelloEventsRuleCloudWatchEvent1</li></ul>      |
75-|AWS::Logs::SubscriptionFilter    | {normalizedFuntionName}LogsSubscriptionFilterCloudWatchLog{SequentialID}       | HelloLogsSubscriptionFilterCloudWatchLog1            |
76-|AWS::IoT::TopicRule    | {normalizedFuntionName}IotTopicRule{SequentialID}       | HelloIotTopicRule1            |
77-|ApiGateway::RestApi    | ApiGatewayRestApi                                       | ApiGatewayRestApi             |
78-|ApiGateway::Resource   | ApiGatewayResource{normalizedPath}                      | ApiGatewayResourceUsers       |
79-|ApiGateway::Method     | ApiGatewayMethod{normalizedPath}{normalizedMethod}      | ApiGatewayMethodUsersGet      |
80-|ApiGateway::Authorizer | {normalizedFunctionName}ApiGatewayAuthorizer            | HelloApiGatewayAuthorizer     |
81-|ApiGateway::Deployment | ApiGatewayDeployment{randomNumber}                      | ApiGatewayDeployment12356789  |
82-|ApiGateway::ApiKey     | ApiGatewayApiKey{SequentialID}                          | ApiGatewayApiKey1             |
83-|SNS::Topic             | SNSTopic{normalizedTopicName}                           | SNSTopicSometopic             |
84-|SNS::Subscription      | {normalizedFunctionName}SnsSubscription{normalizedTopicName}   | HelloSnsSubscriptionSomeTopic             |
85-|AWS::Lambda::EventSourceMapping | <ul><li>**DynamoDB:** {normalizedFunctionName}EventSourceMappingDynamodb{tableName}</li><li>**Kinesis:** {normalizedFunctionName}EventSourceMappingKinesis{streamName}</li></ul> | <ul><li>**DynamoDB:** HelloLambdaEventSourceMappingDynamodbUsers</li><li>**Kinesis:** HelloLambdaEventSourceMappingKinesisMystream</li></ul> |
86:|Cognito::UserPool      | CognitoUserPool{normalizedPoolId}                       | CognitoUserPoolPoolId         |
87-
88-## Override AWS CloudFormation Resource
89-
90-You can override the specific CloudFormation resource to apply your own options. For example, if you want to set `AWS::Logs::LogGroup` retention time to 30 days, override it with above table's `Name Template`.
91-
92-When you do overriding the basic resources, the important part is `normalizedFunctionName`. There are two rules.
93-
94-- Should start with uppercase character.
95-- The `-` will be changed to `Dash`, `_` will be changed to `Underscore`.
96-
97-Here's an example:
98-
99-```yml
100-functions:
101-  write-post:
102-    handler: handler.writePost
103-    events:
104-      - http:
105-          method: post
106-          path: ${self:service}/api/posts/new
107-          cors: true
108-
109-resources:
110-  Resources:
111-    WriteDashPostLogGroup:
112-      Properties:
113-        RetentionInDays: "30"
114-```
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:106:      const DependsOn = _.map(currentPoolTriggerFunctions, (value) => this
lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:115:        DependsOn,
lib/plugins/aws/package/compile/events/stream/index.js:146:                "DependsOn": ${dependsOn},
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:84:                "DependsOn": "${lambdaPermissionLogicalId}",
lib/plugins/aws/package/compile/events/s3/index.js:140:        DependsOn: [],
lib/plugins/aws/package/compile/events/s3/index.js:143:      // create the DependsOn properties for the buckets permissions (which are created later on)
lib/plugins/aws/package/compile/events/s3/index.js:152:        bucketTemplate.DependsOn.push(lambdaPermissionLogicalId);
lib/plugins/aws/package/compile/events/apiGateway/lib/deployment.js:18:        DependsOn: this.apiGatewayMethodLogicalIds,
lib/plugins/aws/package/compile/events/apiGateway/lib/apiKeys.js:34:            DependsOn: this.apiGatewayDeploymentLogicalId,
lib/plugins/aws/package/compile/events/apiGateway/lib/method/authorization.js:32:        DependsOn: authorizerLogicalId,
lib/plugins/aws/package/compile/functions/index.js:41:          compiledFunction.DependsOn = [role['Fn::GetAtt'][0]];
lib/plugins/aws/package/compile/functions/index.js:56:          compiledFunction.DependsOn = [
lib/plugins/aws/package/compile/functions/index.js:62:          compiledFunction.DependsOn = [role];
lib/plugins/aws/package/compile/functions/index.js:269:    newFunction.DependsOn = [this.provider.naming.getLogGroupLogicalId(functionName)]
lib/plugins/aws/package/compile/functions/index.js:270:      .concat(newFunction.DependsOn || []);
      _.first(serviceFilePaths);
    const serviceFilename = serviceFileIndex !== -1 ?
      serviceFilenames[serviceFileIndex] :
      _.first(serviceFilenames);

    return that.serverless.yamlParser
      .parse(serviceFilePath)
      .then((serverlessFileParam) => {
        const serverlessFile = serverlessFileParam;
        // basic service level validation
        const version = this.serverless.utils.getVersion();
        const ymlVersion = serverlessFile.frameworkVersion;
        if (ymlVersion && !semver.satisfies(version, ymlVersion)) {
          const errorMessage = [
            `The Serverless version (${version}) does not satisfy the`,
            ` "frameworkVersion" (${ymlVersion}) in ${serviceFilename}`,
          ].join('');
          throw new ServerlessError(errorMessage);
        }
        if (!serverlessFile.service) {
          throw new ServerlessError(`"service" property is missing in ${serviceFilename}`);
        }
        if (_.isObject(serverlessFile.service) && !serverlessFile.service.name) {
          throw new ServerlessError(`"service" is missing the "name" property in ${serviceFilename}`);   // eslint-disable-line max-len
        }
        if (!serverlessFile.provider) {
          throw new ServerlessError(`"provider" property is missing in ${serviceFilename}`);
        }

        if (typeof serverlessFile.provider !== 'object') {
          const providerName = serverlessFile.provider;
          serverlessFile.provider = {
            name: providerName,
          };
        }

        const providers = ['aws', 'azure', 'google', 'openwhisk'];
        if (providers.indexOf(serverlessFile.provider.name) === -1) {
          const errorMessage = [
            `Provider "${serverlessFile.provider.name}" is not supported.`,
            ` Valid values for provider are: ${providers.join(', ')}.`,
            ` Please provide one of those values to the "provider" property in ${serviceFilename}`,
          ].join('');
          throw new ServerlessError(errorMessage);
        }

        if (_.isObject(serverlessFile.service)) {
          that.serviceObject = serverlessFile.service;
          that.service = serverlessFile.service.name;
        } else {
          that.serviceObject = { name: serverlessFile.service };
          that.service = serverlessFile.service;
        }
        that.custom = serverlessFile.custom;
        that.plugins = serverlessFile.plugins;
        that.resources = serverlessFile.resources;
        that.functions = serverlessFile.functions || {};

        // merge so that the default settings are still in place and
        // won't be overwritten
        that.provider = _.merge(that.provider, serverlessFile.provider);

        if (serverlessFile.package) {
          that.package.individually = serverlessFile.package.individually;
          that.package.path = serverlessFile.package.path;
          that.package.artifact = serverlessFile.package.artifact;
          that.package.exclude = serverlessFile.package.exclude;
          that.package.include = serverlessFile.package.include;
        }

        return this;
      });
  }

  setFunctionNames(rawOptions) {
    const that = this;
    const options = rawOptions || {};
    options.stage = options.stage || options.s;
    options.region = options.region || options.r;

    // setup function.name property

~~~

#### 6. bash

~~~
grep -n "before:\|after:\|getHooks" -B3 -A12 lib/classes/PluginManager.js | head -80; tail -22 lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js; grep -rn "'before:\|'after:" lib/plugins --include=*.js | head; grep -n "pool" -i docs/providers/aws/guide/serverless.yml.md lib/plugins/create/templates/aws-nodejs/serverless.yml; cat lib/plugins/aws/package/lib/saveServiceState.js
~~~

**Result 6**

~~~
exit code 0, 0.4s
158-    const pluginName = pluginInstance.constructor.name;
159-    _.forEach(pluginInstance.hooks, (hook, event) => {
160-      let target = event;
161:      const baseEvent = _.replace(event, /^(?:after:|before:)/, '');
162-      if (_.has(this.deprecatedEvents, baseEvent) && pluginName !== 'ServerlessAlpha') {
163-        if (process.env.SLS_DEBUG) {
164-          this.serverless.cli.log(`WARNING: Plugin ${pluginName} uses deprecated hook ${event}`);
165-        }
166-        const redirectedEvent = this.deprecatedEvents[baseEvent];
167-        if (redirectedEvent) {
168-          target = _.replace(event, baseEvent, redirectedEvent);
169-        }
170-      }
171-      this.hooks[target] = this.hooks[target] || [];
172-      this.hooks[target].push({
173-        pluginName,
--
223-
224-  getEvents(command) {
225-    return _.flatMap(command.lifecycleEvents, (event) => [
226:      `before:${command.key}:${event}`,
227-      `${command.key}:${event}`,
228:      `after:${command.key}:${event}`,
229-    ]);
230-  }
231-
232-  getPlugins() {
233-    return this.plugins;
234-  }
235-
236:  getHooks(events) {
237-    return _.flatMap([].concat(events), (event) => this.hooks[event] || []);
238-  }
239-
240-  invoke(commandsArray, allowEntryPoints) {
241-    const command = this.getCommand(commandsArray, allowEntryPoints);
242-
243-    this.convertShortcutsIntoOptions(command);
244-    this.validateOptions(command);
245-
246-    const events = this.getEvents(command);
247:    const hooks = this.getHooks(events);
248-
249-    if (hooks.length === 0 && process.env.SLS_DEBUG) {
250-      const warningMessage = 'Warning: The command you entered did not catch on any hooks';
251-      this.serverless.cli.log(warningMessage);
252-    }
253-
254-    return BbPromise.reduce(hooks, (__, hook) => hook.hook(), null);
255-  }
256-
257-  /**
258-   * Invokes the given command and starts the command's lifecycle.
259-   * This method can be called by plugins directly to spawn a separate sub lifecycle.
      expect(awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .SecondLambdaPermissionCognitoUserPoolMyUserPoolTriggerSourcePostConfirmation.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should not create resources when CUP events are not given', () => {
      awsCompileCognitoUserPoolEvents.serverless.service.functions = {
        first: {
          events: [],
        },
      };

      awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents();

      expect(
        awsCompileCognitoUserPoolEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
      ).to.deep.equal({});
    });
  });
});
lib/plugins/aws/deployList/index.js:21:      'before:deploy:list:log': () => BbPromise.bind(this)
lib/plugins/aws/deployList/index.js:23:      'before:deploy:list:functions:log': () => BbPromise.bind(this)
lib/plugins/aws/package/index.js:65:      'before:package:compileFunctions': () => BbPromise.bind(this)
lib/plugins/aws/package/index.test.js:139:      .hooks['before:package:compileFunctions']().then(() => {
lib/plugins/aws/rollback/index.js:26:      'before:rollback:initialize': () => BbPromise.bind(this)
lib/plugins/aws/rollback/index.test.js:39:      return awsRollback.hooks['before:rollback:initialize']().then(() => {
lib/plugins/aws/deploy/index.js:71:      'before:deploy:deploy': () => BbPromise.bind(this)
lib/plugins/aws/deploy/index.test.js:138:        return awsDeploy.hooks['before:deploy:deploy']().then(() => {
lib/plugins/aws/deploy/index.test.js:149:        return awsDeploy.hooks['before:deploy:deploy']().then(() => {
lib/plugins/aws/deploy/index.test.js:163:        return awsDeploy.hooks['before:deploy:deploy']().then(() => {
docs/providers/aws/guide/serverless.yml.md:143:      - cognitoUserPool:
docs/providers/aws/guide/serverless.yml.md:144:          pool: MyUserPool
lib/plugins/create/templates/aws-nodejs/serverless.yml:85:#      - cognitoUserPool:
lib/plugins/create/templates/aws-nodejs/serverless.yml:86:#          pool: MyUserPool
'use strict';

const BbPromise = require('bluebird');
const path = require('path');
const _ = require('lodash');
const findReferences = require('../../utils/findReferences');

module.exports = {
  saveServiceState() {
    const serviceStateFileName = this.provider.naming.getServiceStateFileName();

    const serviceStateFilePath = path.join(
      this.serverless.config.servicePath,
      '.serverless',
      serviceStateFileName
    );

    const artifact = _.last(
      _.split(
        _.get(this.serverless.service, 'package.artifact', ''), path.sep
      )
    );

    const strippedService = _.assign(
      {}, _.omit(this.serverless.service, ['serverless', 'package'])
    );
    const selfReferences = findReferences(strippedService, this.serverless.service);
    _.forEach(selfReferences, refPath => _.set(strippedService, refPath, '${self:}'));

    const state = {
      service: strippedService,
      package: {
        individually: this.serverless.service.package.individually,
        artifactDirectoryName: this.serverless.service.package.artifactDirectoryName,
        artifact,
      },
    };

    this.serverless.utils.writeFileSync(serviceStateFilePath, state);

    return BbPromise.resolve();
  },
};

~~~

#### 7. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js",
 "old": "      ).to.deep.equal({});\n    });\n  });\n});",
 "new": "      ).to.deep.equal({});\n    });\n\n    it('should link the function to the trigger of the generated user pool', () => {\n      serverless.service.functions = {\n        customMessageHandler: {\n          events: [\n            { cognitoUserPool: { pool: 'us-east-1_v123sDAS1', trigger: 'CustomMessage' } },\n          ],\n        },\n      };\n\n      awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents();\n\n      expect(serverless.service.provider.compiledCloudFormationTemplate.Resources\n        .CognitoUserPoolUseast1v123sDAS1\n      ).to.deep.equal({\n        Type: 'AWS::Cognito::UserPool',\n        Properties: {\n          UserPoolName: 'us-east-1_v123sDAS1',\n          LambdaConfig: {\n            CustomMessage: { 'Fn::GetAtt': ['CustomMessageHandlerLambdaFunction', 'Arn'] },\n          },\n        },\n        DependsOn: ['CustomMessageHandlerLambdaFunction'],\n      });\n    });\n\n    it('should depend only once on a function which handles multiple triggers', () => {\n      serverless.service.functions = {\n        first: {\n          events: [\n            { cognitoUserPool: { pool: 'MyUserPool', trigger: 'PreSignUp' } },\n            { cognitoUserPool: { pool: 'MyUserPool', trigger: 'CustomMessage' } },\n          ],\n        },\n      };\n\n      awsCompileCognitoUserPoolEvents.compileCognitoUserPoolEvents();\n\n      expect(serverless.service.provider.compiledCloudFormationTemplate.Resources\n        .CognitoUserPoolMyUserPool.DependsOn\n      ).to.deep.equal(['FirstLambdaFunction']);\n    });\n  });\n\n  describe('overriding a generated user pool in the custom resources', () => {\n    let awsPackage;\n\n    // Runs the lifecycle events which compile and merge the user pool resources\n    const compile = () => {\n      const hooks = awsCompileCognitoUserPoolEvents.hooks;\n      const mergeEvent = 'aws:package:finalize:mergeCustomProviderResources';\n\n      hooks['package:compileEvents']();\n      hooks[`before:${mergeEvent}`]();\n      return awsPackage.hooks[mergeEvent]()\n        .then(() => serverless.service.provider.compiledCloudFormationTemplate.Resources);\n    };\n\n    beforeEach(() => {\n      awsPackage = new AwsPackage(serverless, {});\n      serverless.service.functions = {\n        first: {\n          events: [{ cognitoUserPool: { pool: 'MyUserPool', trigger: 'PreSignUp' } }],\n        },\n        second: {\n          events: [{ cognitoUserPool: { pool: 'MyUserPool', trigger: 'PostConfirmation' } }],\n        },\n      };\n    });\n\n    const lambdaConfig = {\n      PreSignUp: { 'Fn::GetAtt': ['FirstLambdaFunction', 'Arn'] },\n      PostConfirmation: { 'Fn::GetAtt': ['SecondLambdaFunction', 'Arn'] },\n    };\n    const generatedUserPool = {\n      Type: 'AWS::Cognito::UserPool',\n      Properties: { UserPoolName: 'MyUserPool', LambdaConfig: lambdaConfig },\n      DependsOn: ['FirstLambdaFunction', 'SecondLambdaFunction'],\n    };\n\n    it('should keep the triggers when custom properties are given', () => {\n      serverless.service.resources = {\n        Resources: {\n          CognitoUserPoolMyUserPool: {\n            Type: 'AWS::Cognito::UserPool',\n            Properties: { UserPoolName: 'CustomName', MfaConfiguration: 'OFF' },\n          },\n        },\n      };\n\n      return compile().then((resources) => {\n        expect(resources.CognitoUserPoolMyUserPool).to.deep.equal({\n          Type: 'AWS::Cognito::UserPool',\n          Properties: {\n            UserPoolName: 'CustomName',\n            MfaConfiguration: 'OFF',\n            LambdaConfig: lambdaConfig,\n          },\n          DependsOn: ['FirstLambdaFunction', 'SecondLambdaFunction'],\n        });\n      });\n    });\n\n    it('should add custom \"DependsOn\" lists to the generated one', () => {\n      serverless.service.resources = {\n        Resources: {\n          CognitoUserPoolMyUserPool: { DependsOn: ['Something', 'FirstLambdaFunction'] },\n        },\n      };\n\n      return compile().then((resources) => {\n        expect(resources.CognitoUserPoolMyUserPool.DependsOn).to.deep\n          .equal(['FirstLambdaFunction', 'SecondLambdaFunction', 'Something']);\n      });\n    });\n\n    it('should add custom \"DependsOn\" strings to the generated list', () => {\n      serverless.service.resources = {\n        Resources: { CognitoUserPoolMyUserPool: { DependsOn: 'Something' } },\n      };\n\n      return compile().then((resources) => {\n        expect(resources.CognitoUserPoolMyUserPool.DependsOn).to.deep\n          .equal(['FirstLambdaFunction', 'SecondLambdaFunction', 'Something']);\n      });\n    });\n\n    it('should leave unrelated custom resources untouched', () => {\n      const Other = { Type: 'AWS::Cognito::UserPool', DependsOn: 'Something' };\n      serverless.service.resources = { Resources: { Other } };\n\n      return compile().then((resources) => {\n        expect(resources.Other).to.deep\n          .equal({ Type: 'AWS::Cognito::UserPool', DependsOn: 'Something' });\n        expect(resources.CognitoUserPoolMyUserPool).to.deep.equal(generatedUserPool);\n        expect(serverless.service.resources.Resources).to.have.all.keys('Other');\n      });\n    });\n\n    [undefined, null, {}, { Resources: null }].forEach((customResources) => {\n      it(`should support custom resources of ${JSON.stringify(customResources)}`, () => {\n        serverless.service.resources = customResources;\n\n        return compile().then((resources) => {\n          expect(resources.CognitoUserPoolMyUserPool).to.deep.equal(generatedUserPool);\n        });\n      });\n    });\n  });\n});"
}
~~~

**Result 7**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js",
 "old": "const AwsCompileCognitoUserPoolEvents = require('./index');\n",
 "new": "const AwsPackage = require('../../../index');\nconst AwsCompileCognitoUserPoolEvents = require('./index');\n"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cp lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js /tmp/t.js; node_modules/.bin/mocha --require=sinon-bluebird lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js 2>&1 | head -120
~~~

**Result 9**

~~~
exit code 0, 2.3s


  AwsCompileCognitoUserPoolEvents
    #constructor()
      ✓ should set the provider variable to an instance of AwsProvider
    #compileCognitoUserPoolEvents()
      ✓ should throw an error if cognitoUserPool event type is not an object
      ✓ should throw an error if the "pool" property is not given
      ✓ should throw an error if the "trigger" property is not given
      ✓ should throw an error if the "trigger" property is invalid
      ✓ should create resources when CUP events are given as separate functions
      ✓ should create resources when CUP events are given with the same function
      ✓ should create resources when CUP events are given with diff funcs and single event
      ✓ should create single user pool resource when the same pool referenced repeatedly
      ✓ should not create resources when CUP events are not given
      ✓ should link the function to the trigger of the generated user pool
      1) should depend only once on a function which handles multiple triggers
    overriding a generated user pool in the custom resources
      2) should keep the triggers when custom properties are given
      3) should add custom "DependsOn" lists to the generated one
      4) should add custom "DependsOn" strings to the generated list
      5) should leave unrelated custom resources untouched
      6) should support custom resources of undefined
      7) should support custom resources of null
      8) should support custom resources of {}
      9) should support custom resources of {"Resources":null}


  11 passing (175ms)
  9 failing

  1) AwsCompileCognitoUserPoolEvents #compileCognitoUserPoolEvents() should depend only once on a function which handles multiple triggers:

      AssertionError: expected [ Array(2) ] to deeply equal [ 'FirstLambdaFunction' ]
      + expected - actual

       [
         "FirstLambdaFunction"
      -  "FirstLambdaFunction"
       ]

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:322:17)
      at processImmediate (node:internal/timers:466:21)

  2) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should keep the triggers when custom properties are given:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:372:14)
      at processImmediate (node:internal/timers:466:21)

  3) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should add custom "DependsOn" lists to the generated one:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:392:14)
      at processImmediate (node:internal/timers:466:21)

  4) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should add custom "DependsOn" strings to the generated list:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:403:14)
      at processImmediate (node:internal/timers:466:21)

  5) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should leave unrelated custom resources untouched:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:413:14)
      at processImmediate (node:internal/timers:466:21)

  6) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should support custom resources of undefined:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:425:16)
      at processImmediate (node:internal/timers:466:21)

  7) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should support custom resources of null:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:425:16)
      at processImmediate (node:internal/timers:466:21)

  8) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should support custom resources of {}:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:425:16)
      at processImmediate (node:internal/timers:466:21)

  9) AwsCompileCognitoUserPoolEvents overriding a generated user pool in the custom resources should support custom resources of {"Resources":null}:
     TypeError: hooks[mergeEvent] is not a function
      at compile (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:335:36)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js:425:16)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
The existing link compiles fine, but overriding breaks: the array merge overwrites the generated `DependsOn` on the Lambda functions, and functions with several triggers get listed twice. I'm fixing both next.


~~~

#### 10. bash

~~~
grep -n "" lib/plugins/aws/package/compile/events/cognitoUserPool/index.js | sed -n 16,32p; git status --short
~~~

**Result 10**

~~~
exit code 0, 0.5s
16:class AwsCompileCognitoUserPoolEvents {
17:  constructor(serverless) {
18:    this.serverless = serverless;
19:    this.provider = this.serverless.getProvider('aws');
20:
21:    this.hooks = {
22:      'package:compileEvents': this.compileCognitoUserPoolEvents.bind(this),
23:    };
24:  }
25:
26:  compileCognitoUserPoolEvents() {
27:    const userPools = [];
28:    const cognitoUserPoolTriggerFunctions = [];
29:
30:    // Iterate through all functions declared in `serverless.yml`
31:    this.serverless.service.getAllFunctions().forEach((functionName) => {
32:      const functionObj = this.serverless.service.getFunction(functionName);
 M Dockerfile
 M lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
 M package-lock.json

~~~

#### 11. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "      'package:compileEvents': this.compileCognitoUserPoolEvents.bind(this),\n    };\n  }\n\n  compileCognitoUserPoolEvents() {\n    const userPools = [];",
 "new": "      'package:compileEvents': this.compileCognitoUserPoolEvents.bind(this),\n      // Needs to run right before the custom `Resources` are merged into the compiled template\n      'before:aws:package:finalize:mergeCustomProviderResources':\n        this.mergeWithCustomResources.bind(this),\n    };\n  }\n\n  findUserPoolsAndFunctions() {\n    const userPools = [];"
}
~~~

**Result 11**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "    // Generate CloudFormation templates for Cognito User Pool changes\n    _.forEach(userPools, (poolName) => {\n      // Create a `LambdaConfig` object for the CloudFormation template\n      const currentPoolTriggerFunctions = _.filter(cognitoUserPoolTriggerFunctions, {\n        poolName,\n      });\n\n      const lambdaConfig = _.reduce(currentPoolTriggerFunctions, (result, value) => {\n        const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(value.functionName);\n\n        // Return a new object to avoid lint errors\n        return Object.assign({}, result, {\n          [value.triggerSource]: {\n            'Fn::GetAtt': [\n              lambdaLogicalId,\n              'Arn',\n            ],\n          },\n        });\n      }, {});\n\n      const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(poolName);\n\n      const DependsOn = _.map(currentPoolTriggerFunctions, (value) => this\n        .provider.naming.getLambdaLogicalId(value.functionName));\n\n      const userPoolTemplate = {\n        Type: 'AWS::Cognito::UserPool',\n        Properties: {\n          UserPoolName: poolName,\n          LambdaConfig: lambdaConfig,\n        },\n        DependsOn,\n      };\n\n      const userPoolCFResource = {\n        [userPoolLogicalId]: userPoolTemplate,\n      };\n",
 "new": "    return { userPools: _.uniq(userPools), cognitoUserPoolTriggerFunctions };\n  }\n\n  generateTemplateForPool(poolName, cognitoUserPoolTriggerFunctions) {\n    const currentPoolTriggerFunctions = _.filter(cognitoUserPoolTriggerFunctions, {\n      poolName,\n    });\n\n    // Create a `LambdaConfig` object for the CloudFormation template\n    const lambdaConfig = _.reduce(currentPoolTriggerFunctions, (result, value) => {\n      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(value.functionName);\n\n      // Return a new object to avoid lint errors\n      return Object.assign({}, result, {\n        [value.triggerSource]: {\n          'Fn::GetAtt': [\n            lambdaLogicalId,\n            'Arn',\n          ],\n        },\n      });\n    }, {});\n\n    const DependsOn = _.uniq(_.map(currentPoolTriggerFunctions, (value) => this\n      .provider.naming.getLambdaLogicalId(value.functionName)));\n\n    return {\n      Type: 'AWS::Cognito::UserPool',\n      Properties: {\n        UserPoolName: poolName,\n        LambdaConfig: lambdaConfig,\n      },\n      DependsOn,\n    };\n  }\n\n  compileCognitoUserPoolEvents() {\n    const result = this.findUserPoolsAndFunctions();\n    const userPools = result.userPools;\n    const cognitoUserPoolTriggerFunctions = result.cognitoUserPoolTriggerFunctions;\n\n    // Generate CloudFormation templates for Cognito User Pool changes\n    _.forEach(userPools, (poolName) => {\n      const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(poolName);\n      const userPoolCFResource = {\n        [userPoolLogicalId]: this\n          .generateTemplateForPool(poolName, cognitoUserPoolTriggerFunctions),\n      };\n"
}
~~~

**Result 12**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cognitoUserPool/index.js",
 "old": "        permissionCFResource);\n    });\n  }\n",
 "new": "        permissionCFResource);\n    });\n  }\n\n  // Completes user pools which are overridden in the custom `Resources` with the generated\n  // definition, so that the triggers and the dependencies on their functions are kept\n  mergeWithCustomResources() {\n    const customResources = _.get(this.serverless.service, 'resources.Resources');\n    const result = this.findUserPoolsAndFunctions();\n\n    _.forEach(result.userPools, (poolName) => {\n      const userPoolLogicalId = this.provider.naming.getCognitoUserPoolLogicalId(poolName);\n\n      if (_.has(customResources, userPoolLogicalId)) {\n        const customUserPool = customResources[userPoolLogicalId];\n        const generatedUserPool = this\n          .generateTemplateForPool(poolName, result.cognitoUserPoolTriggerFunctions);\n\n        // `DependsOn` can be a string or a list and needs to be combined rather than overwritten\n        const DependsOn = _.union(\n          generatedUserPool.DependsOn,\n          _.compact(_.castArray(_.get(customUserPool, 'DependsOn')))\n        );\n\n        customResources[userPoolLogicalId] = _.merge(\n          generatedUserPool,\n          _.omit(customUserPool, 'DependsOn'),\n          { DependsOn }\n        );\n      }\n    });\n  }\n"
}
~~~

**Result 13**

~~~
Edited lib/plugins/aws/package/compile/events/cognitoUserPool/index.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "docs/providers/aws/events/cognito-user-pool.md",
 "old": "This will create a Cognito User Pool with the specified name. You can reference the same pool multiple times.\n",
 "new": "This will create a Cognito User Pool with the specified name. You can reference the same pool multiple times.\n\n**Note:** `pool` is the name of a User Pool which is created and managed by your service. It's not possible to attach\ntriggers to a User Pool which already exists outside of your service. If you specify the name or id of such a pool, a\nnew User Pool with that name is created and the existing one is left unchanged.\n"
}
~~~

**Result 14**

~~~
Edited docs/providers/aws/events/cognito-user-pool.md (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "docs/providers/aws/events/cognito-user-pool.md",
 "old": "    CognitoUserPoolMyUserPool:\n      Type: AWS::Cognito::UserPool\n```\n",
 "new": "    CognitoUserPoolMyUserPool:\n      Type: AWS::Cognito::UserPool\n      Properties:\n        UserPoolName: MyUserPool\n        MfaConfiguration: \"OFF\"\n```\n\nThe logical resource name is `CognitoUserPool` followed by the name of the pool with an uppercase first letter and\nwithout any non-alphanumeric characters. Your definition is merged with the generated one, so the triggers\n(`LambdaConfig`) and the dependencies on the functions (`DependsOn`) are kept.\n"
}
~~~

**Result 15**

~~~
Edited docs/providers/aws/events/cognito-user-pool.md (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "node_modules/.bin/eslint lib/plugins/aws/package; node_modules/.bin/mocha --require=sinon-bluebird '!(node_modules)/**/*.test.js' --recursive -R dot 2>&1 | tail -60\ncat > /tmp/run.sh <<'E'\nmkdir -p /tmp/svc && cd /tmp/svc && echo 'exports.handle=()=>{}' > h.js && cat > serverless.yml <<'Y'\nservice: hc-cognito-service\nprovider:\n  name: aws\n  runtime: nodejs6.10\nfunctions:\n  customMessageHandler:\n    handler: h.handle\n    events:\n      - cognitoUserPool:\n          pool: my-pool\n          trigger: CustomMessage\nresources:\n  Resources:\n    CognitoUserPoolMypool:\n      Type: AWS::Cognito::UserPool\n      DependsOn: Foo\n      Properties:\n        MfaConfiguration: \"OFF\"\n    Foo:\n      Type: AWS::SNS::Topic\nY\nAWS_ACCESS_KEY_ID=a AWS_SECRET_ACCESS_KEY=b timeout 60 node /testbed/bin/serverless package | tail -20\nnode -e 'console.log(JSON.stringify(require(\"/tmp/svc/.serverless/cloudformation-template-update-stack.json\").Resources.CognitoUserPoolMypool,null,1))'\nE\nbash /tmp/run.sh; git status --short",
 "timeout_s": 600
}
~~~

**Result 16**

~~~
exit code 0, 72.4s
(node:336) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:336) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:336) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:693:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  29) #zipService() should re-include files using include config:
     AssertionError: expected [ Array(10) ] to have a length of 11 but got 10
      at lib/plugins/package/lib/zipService.test.js:303:16
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:693:18)
      at Async._drainQueue (node_modules/bluebird/js/release/async.js:133:16)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:143:10)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  30) Serverless #run() should resolve if the stats logging call throws an error / is rejected:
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
      at lib/classes/PluginManager.js:102:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:101:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:128:10)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:97:10)
      at lib/Serverless.js:68:28

  31) Serverless #run() "after each" hook for "should resolve if the stats logging call throws an error / is rejected":
     TypeError: serverless.utils.logStat.restore is not a function
      at Context.<anonymous> (lib/Serverless.test.js:213:32)
      at processImmediate (node:internal/timers:466:21)

  32) Serverless "before each" hook:
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)



Serverless: Packaging service...
{
 "Type": "AWS::Cognito::UserPool",
 "Properties": {
  "UserPoolName": "my-pool",
  "LambdaConfig": {
   "CustomMessage": {
    "Fn::GetAtt": [
     "CustomMessageHandlerLambdaFunction",
     "Arn"
    ]
   }
  },
  "MfaConfiguration": "OFF"
 },
 "DependsOn": [
  "CustomMessageHandlerLambdaFunction",
  "Foo"
 ]
}
 M Dockerfile
 M docs/providers/aws/events/cognito-user-pool.md
 M lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
 M lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
 M package-lock.json

~~~

**Assistant**

~~~
The packaged template is now right end to end. Next I'll check whether the failures in the full run were there before my change, using a clean copy of the original commit.
~~~

#### 17. bash

~~~
{
 "command": "run(){ node_modules/.bin/mocha --require=sinon-bluebird '!(node_modules)/**/*.test.js' --recursive -R spec 2>&1 | grep -E \"^ +[0-9]+\\) |passing|failing\" | sed -E 's/^ +[0-9]+\\) //' | sort -u; }\nrun > /tmp/after.txt\nrm -rf /tmp/base && cp -r /testbed /tmp/base && cd /tmp/base && git checkout -q HEAD -- lib && run > /tmp/before.txt\ndiff /tmp/before.txt /tmp/after.txt; grep -E \"passing|failing\" /tmp/before.txt /tmp/after.txt\ncd /testbed; node_modules/.bin/mocha --require=sinon-bluebird lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js 2>&1 | tail -30; rm -rf /tmp/base /tmp/svc; git status --short",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 109.1s
1c1
<   1042 passing (43s)
---
>   1052 passing (1m)
/tmp/before.txt:  1042 passing (43s)
/tmp/before.txt:  32 failing
/tmp/after.txt:  1052 passing (1m)
/tmp/after.txt:  32 failing


  AwsCompileCognitoUserPoolEvents
    #constructor()
      ✓ should set the provider variable to an instance of AwsProvider
    #compileCognitoUserPoolEvents()
      ✓ should throw an error if cognitoUserPool event type is not an object
      ✓ should throw an error if the "pool" property is not given
      ✓ should throw an error if the "trigger" property is not given
      ✓ should throw an error if the "trigger" property is invalid
      ✓ should create resources when CUP events are given as separate functions
      ✓ should create resources when CUP events are given with the same function
      ✓ should create resources when CUP events are given with diff funcs and single event
      ✓ should create single user pool resource when the same pool referenced repeatedly
      ✓ should not create resources when CUP events are not given
      ✓ should link the function to the trigger of the generated user pool
      ✓ should depend only once on a function which handles multiple triggers
    overriding a generated user pool in the custom resources
      ✓ should keep the triggers when custom properties are given
      ✓ should add custom "DependsOn" lists to the generated one
      ✓ should add custom "DependsOn" strings to the generated list
      ✓ should leave unrelated custom resources untouched
      ✓ should support custom resources of undefined
      ✓ should support custom resources of null
      ✓ should support custom resources of {}
      ✓ should support custom resources of {"Resources":null}


  20 passing (104ms)

 M Dockerfile
 M docs/providers/aws/events/cognito-user-pool.md
 M lib/plugins/aws/package/compile/events/cognitoUserPool/index.js
 M lib/plugins/aws/package/compile/events/cognitoUserPool/index.test.js
 M package-lock.json

~~~

**Assistant**

~~~
I fixed two bugs in how Cognito triggers are compiled, but the exact setup in the issue still can't work. You can't attach a trigger to a user pool that already exists outside the service, which is what `pool: <my pool Id>` tries to do.

**Why the issue's config does nothing:** `pool` is treated as the name of a pool the service creates. Giving an existing pool's ID creates a new pool with that name and leaves the real one unchanged, with no error. CloudFormation can't modify a pool it doesn't manage, so I documented this rather than changing the behaviour. The alternative is defining the pool in your service, and that's where the bugs were.

**What I fixed** (in `cognitoUserPool/index.js`):
- **Overriding a generated pool under `resources`:** if your override had its own `DependsOn`, it overwrote some or all of the generated dependencies on the Lambda functions. The two lists are now combined, and your own properties still win over the generated ones.
- **One function with several triggers on the same pool:** the function was listed more than once in the pool's `DependsOn`. It's now listed once.

**Docs:** the Cognito page now explains what `pool` means and that existing pools can't be linked. It also covers how the override's resource name is formed, with a fuller example.

**Testing:** I added 10 tests, including the issue's `CustomMessage` case with an ID-style pool name, and they all pass. That case already passed before the fix, so the trigger link itself was being generated correctly. Running `serverless package` on a sample service with an override also gave the right template; nothing was deployed to AWS. The full suite has 32 failures, and the same 32 occur without my change.

If you want triggers on existing pools, that would be a separate feature that calls the Cognito API directly at deploy time. A smaller step would be a warning when `pool` looks like a pool ID, since the current behaviour is silent.
~~~

Session completed.
