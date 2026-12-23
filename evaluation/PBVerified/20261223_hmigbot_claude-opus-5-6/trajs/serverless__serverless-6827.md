# serverless__serverless-6827

Local evaluation result: resolved.

Submitted patch SHA-256: `bce7e02bbdcc07fab32240145a8a202657c7b3eb86f43d0cc406a7fdd6530e33`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; grep -n '"scripts"' -A25 package.json; d=$(dirname $(git ls-files | grep -i 'cloudWatchLog/index.js')); ls $d; cat $d/index.js; grep -rn -i "CloudWatchLogLogicalId\|LambdaCloudWatchLogPermission\|LogsSubscriptionFilterCloudWatchLog" --include=* lib docs tests | grep -v "$d"; git log --oneline -8 -- $d
~~~

**Result 1**

~~~
exit code 0, 0.6s
aba4e09c7 Merge pull request #6780 from drexler/mfa-pause
050cb9068 Merge pull request #6814 from serverless/improve-plugins-load
4d9006bcd Merge pull request #6808 from kdnakt/variables-add-question
53:  "scripts": {
54-    "test": "mocha \"!(node_modules)/**/*.test.js\"",
55-    "test-ci": "npm run prettier-check-updated && npm run lint-updated && npm run test-isolated",
56-    "test-isolated": "mocha-isolated",
57-    "coverage": "nyc --reporter=lcov --reporter=html --reporter=text-summary npm test",
58-    "lint": "eslint . --cache",
59-    "lint:fix": "npm run lint -- --fix",
60-    "lint-updated": "pipe-git-updated --ext=js -- eslint --cache",
61-    "integration-test-run-package": "mocha-isolated --skip-fs-cleanup-check tests/integration-package/**/*.tests.js",
62-    "integration-test-run-basic": "mocha tests/integration-basic/tests.js",
63-    "integration-test-run-all": "mocha-isolated --pass-through-aws-creds --skip-fs-cleanup-check tests/integration-all/**/tests.js",
64-    "integration-test-cleanup": "node tests/utils/aws-cleanup.js",
65-    "postinstall": "node ./scripts/postinstall.js",
66-    "prettier-check": "prettier -c --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
67-    "prettier-check-updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier -c",
68-    "prettify": "prettier --write --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
69-    "prettify-updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier --write"
70-  },
71-  "eslintConfig": {
72-    "extends": "@serverless/eslint-config/node",
73-    "root": true
74-  },
75-  "eslintIgnore": [
76-    "lib/plugins/create/templates/**"
77-  ],
78-  "mocha": {
index.js
index.test.js
'use strict';

const _ = require('lodash');

class AwsCompileCloudWatchLogEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'package:compileEvents': this.compileCloudWatchLogEvents.bind(this),
    };
  }

  compileCloudWatchLogEvents() {
    const logGroupNames = [];

    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObj = this.serverless.service.getFunction(functionName);
      let cloudWatchLogNumberInFunction = 0;

      if (functionObj.events) {
        const logGroupNamesThisFunction = [];

        functionObj.events.forEach(event => {
          if (event.cloudwatchLog) {
            cloudWatchLogNumberInFunction++;
            let LogGroupName;
            let FilterPattern;

            if (typeof event.cloudwatchLog === 'object') {
              if (!event.cloudwatchLog.logGroup) {
                const errorMessage = [
                  'Missing "logGroup" property for cloudwatchLog event ',
                  `in function ${functionName} Please check the docs for more info.`,
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              if (event.cloudwatchLog.filter && typeof event.cloudwatchLog.filter !== 'string') {
                const errorMessage = [
                  `"filter" property for cloudwatchLog event in function ${functionName} `,
                  'should be string. Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }

              LogGroupName = event.cloudwatchLog.logGroup.replace(/\r?\n/g, '');
              FilterPattern = event.cloudwatchLog.filter
                ? event.cloudwatchLog.filter.replace(/\r?\n/g, '')
                : '';
            } else if (typeof event.cloudwatchLog === 'string') {
              LogGroupName = event.cloudwatchLog.replace(/\r?\n/g, '');
              FilterPattern = '';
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

  longestCommonSuffix(logGroupNames) {
    const first = logGroupNames[0];
    const longestCommon = logGroupNames.reduce((last, current) => {
      for (let i = 0; i < last.length; i++) {
        if (last[i] !== current[i]) {
          return last.substring(0, i);
        }
      }
      return last;
    }, first);
    return longestCommon + (longestCommon === first ? '' : '*');
  }
}

module.exports = AwsCompileCloudWatchLogEvents;
lib/plugins/aws/lib/naming.js:351:  getCloudWatchLogLogicalId(functionName, logsIndex) {
lib/plugins/aws/lib/naming.js:354:    )}LogsSubscriptionFilterCloudWatchLog${logsIndex}`;
lib/plugins/aws/lib/naming.js:427:  getLambdaCloudWatchLogPermissionLogicalId(functionName) {
lib/plugins/aws/lib/naming.js:430:    )}LambdaPermissionLogsSubscriptionFilterCloudWatchLog`;
lib/plugins/aws/lib/naming.test.js:527:  describe('#getCloudWatchLogLogicalId()', () => {
lib/plugins/aws/lib/naming.test.js:529:      expect(sdk.naming.getCloudWatchLogLogicalId('functionName', 0)).to.equal(
lib/plugins/aws/lib/naming.test.js:530:        'FunctionNameLogsSubscriptionFilterCloudWatchLog0'
lib/plugins/aws/lib/naming.test.js:631:  describe('#getLambdaCloudWatchLogPermissionLogicalId()', () => {
lib/plugins/aws/lib/naming.test.js:633:      expect(sdk.naming.getLambdaCloudWatchLogPermissionLogicalId('functionName')).to.equal(
lib/plugins/aws/lib/naming.test.js:634:        'FunctionNameLambdaPermissionLogsSubscriptionFilterCloudWatchLog'
lib/plugins/aws/deploy/lib/checkForChanges.js:266:          const newLogicalId = this.provider.naming.getCloudWatchLogLogicalId(
lib/plugins/aws/deploy/lib/checkForChanges.test.js:727:              filterName: 'stack-name-FirstLogsSubscriptionFilterCloudWatchLog1-1KAK9SAG7Y9YN',
lib/plugins/aws/deploy/lib/checkForChanges.test.js:750:              filterName: 'stack-name-FirstLogsSubscriptionFilterCloudWatchLog1-1KAK9SAG7Y9YN',
lib/plugins/aws/deploy/lib/checkForChanges.test.js:773:              filterName: 'stack-name-FirstLogsSubscriptionFilterCloudWatchLog2-1KAK9SAG7Y9YN',
lib/plugins/aws/deploy/lib/checkForChanges.test.js:797:              filterName: 'stack-name-FirstLogsSubscriptionFilterCloudWatchLog1-1KAK9SAG7Y9YN',
lib/plugins/aws/deploy/lib/checkForChanges.test.js:828:              filterName: 'stack-name-FirstLogsSubscriptionFilterCloudWatchLog1-1KAK9SAG7Y9YN',
lib/plugins/aws/deploy/lib/checkForChanges.test.js:852:              filterName: 'stack-name-FirstLogsSubscriptionFilterCloudWatchLog1-1KAK9SAG7Y9YN',
docs/providers/aws/guide/resources.md:78:| Lambda::Permission              | <ul><li>**Schedule**: {normalizedFunctionName}LambdaPermissionEventsRuleSchedule{index}</li><li>**CloudWatch Event**: {normalizedFunctionName}LambdaPermissionEventsRuleCloudWatchEvent{index}</li><li>**CloudWatch Log**: {normalizedFunctionName}LambdaPermissionLogsSubscriptionFilterCloudWatchLog{index}</li><li>**IoT**: {normalizedFunctionName}LambdaPermissionIotTopicRule{index} </li><li>**S3**: {normalizedFunctionName}LambdaPermission{normalizedBucketName}S3</li><li>**APIG**: {normalizedFunctionName}LambdaPermissionApiGateway</li><li>**SNS**: {normalizedFunctionName}LambdaPermission{normalizedTopicName}SNS</li><li>**Alexa Skill**: {normalizedFunctionName}LambdaPermissionAlexaSkill</li><li>**Alexa Smart Home**: {normalizedFunctionName}LambdaPermissionAlexaSmartHome{index}</li><li>**Cognito User Pool Trigger Source**: {normalizedFunctionName}LambdaPermissionCognitoUserPool{normalizedPoolId}TriggerSource{triggerSource}</li> </ul> | <ul><li>**Schedule**: HelloLambdaPermissionEventsRuleSchedule1</li><li>**CloudWatch Event**: HelloLambdaPermissionEventsRuleCloudWatchEvent1</li><li>**CloudWatch Log**: HelloLambdaPermissionLogsSubscriptionFilterCloudWatchLog1</li><li>**IoT**: HelloLambdaPermissionIotTopicRule1 </li><li>**S3**: HelloLambdaPermissionBucketS3</li><li>**APIG**: HelloLambdaPermissionApiGateway</li><li>**SNS**: HelloLambdaPermissionTopicSNS</li><li>**Alexa Skill**: HelloLambdaPermissionAlexaSkill</li><li>**Alexa Smart Home**: HelloLambdaPermissionAlexaSmartHome1</li><li>**Cognito User Pool Trigger Source**: HelloLambdaPermissionCognitoUserPoolMyPoolTriggerSourceCustomMessage</li> </ul> |
docs/providers/aws/guide/resources.md:80:| AWS::Logs::SubscriptionFilter   | {normalizedFunctionName}LogsSubscriptionFilterCloudWatchLog{SequentialID}                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | HelloLogsSubscriptionFilterCloudWatchLog1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
4944f471b Prettify
0e0f4eb66 Solve the problem of principal format in China region
78f85c6bc Correct format.
d7719a266 Consolidate logGroup pattern per function, not per service.
ef4b8c58a Consolidate permission per function, not per service.
e7652a5da Minimize logGroup wildcard to improve security.
98572d7e5 Remove unused variable.
c216bc265 Generate Lambda::Permission objects in which logGroup name is wildcard to reduce final policy size.

~~~

#### 2. bash

~~~
cd /testbed; cat $(git ls-files | grep -i 'cloudWatchLog/index.test.js'); cat docs/providers/aws/events/cloudwatch-log.md; grep -n -i "PermissionLogicalId\|getCloudWatchLog" -A6 lib/plugins/aws/lib/naming.js; grep -n -i "cloudwatchlog" -B3 -A12 lib/plugins/aws/lib/naming.test.js
~~~

**Result 2**

~~~
exit code 0, 0.4s
'use strict';

const expect = require('chai').expect;
const AwsProvider = require('../../../../provider/awsProvider');
const AwsCompileCloudWatchLogEvents = require('./index');
const Serverless = require('../../../../../../Serverless');

describe('AwsCompileCloudWatchLogEvents', () => {
  let serverless;
  let awsCompileCloudWatchLogEvents;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileCloudWatchLogEvents = new AwsCompileCloudWatchLogEvents(serverless);
    awsCompileCloudWatchLogEvents.serverless.service.service = 'new-service';
  });

  describe('#constructor()', () => {
    it('should set the provider variable to an instance of AwsProvider', () =>
      expect(awsCompileCloudWatchLogEvents.provider).to.be.instanceof(AwsProvider));
  });

  describe('#compileCloudWatchLogEvents()', () => {
    it('should throw an error if cloudwatchLog event type is not an object or a string', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: 42,
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);

      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: [42],
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);
    });

    it('should throw an error if the "logGroup" property is not given', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {},
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);
    });

    it('should create corresponding resources when cloudwatchLog events are given', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
              },
            },
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello2',
              },
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Type
      ).to.equal('AWS::Logs::SubscriptionFilter');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog2.Type
      ).to.equal('AWS::Logs::SubscriptionFilter');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello1');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog2.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello2');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.FilterPattern
      ).to.equal('');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog2.Properties.FilterPattern
      ).to.equal('');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLambdaPermissionLogsSubscriptionFilterCloudWatchLog.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should respect "filter" variable', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
                filter: '{$.userIdentity.type = Root}',
              },
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.FilterPattern
      ).to.equal('{$.userIdentity.type = Root}');
    });

    it('should respect "filter" variable of plain text', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
                filter: '"Total amount" -"level=Debug"',
              },
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.FilterPattern
      ).to.equal('"Total amount" -"level=Debug"');
    });

    it('should respect escaped "filter" variable of plain text', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
                filter: '\\"Total amount\\" -\\"level=Debug\\"', // eslint-d
...[6123 characters omitted]...
          cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
              },
            },
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello2',
              },
            },
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
              },
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);
    });

    it('should respect variables if multi-line variables are given', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lam\nbda/hello1',
                filter: '{$.userIden\ntity.type = Root}',
              },
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello1');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.FilterPattern
      ).to.equal('{$.userIdentity.type = Root}');

      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: '/aws/lam\nbda/hello3',
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello3');
    });

    it('should not create corresponding resources when cloudwatchLog event is not given', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [{}],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources
      ).to.deep.equal({});
    });

    it('should not create corresponding resources when "events" property is not given', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {},
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources
      ).to.deep.equal({});
    });
  });
});
<!--
title: Serverless Framework - AWS Lambda Events - CloudWatch Log
menuText: CloudWatch Log
menuOrder: 13
description:  Setting up AWS CloudWatch Logs with AWS Lambda via the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->

### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/cloudwatch-log)

<!-- DOCS-SITE-LINK:END -->

# CloudWatch Log

## Simple event definition

This will enable your Lambda function to be called by a Log Stream.

```yml
functions:
  myCloudWatchLog:
    handler: myCloudWatchLog.handler
    events:
      - cloudwatchLog: '/aws/lambda/hello'
```

## Specifying a filter

Here's an example how you can specify a filter rule.

For more information about the filter pattern syntax, see [Filter and Pattern Syntax](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html)

```yml
functions:
  myCloudWatchLog:
    handler: myCloudWatchLog.handler
    events:
      - cloudwatchLog:
          logGroup: '/aws/lambda/hello'
          filter: '{$.userIdentity.type = Root}'
```

### Example

Update your `serverless.yml` file as follows and run `serverless deploy`.

```yml
functions:
  hello1:
    handler: handler.hello1
    events:
      - cloudwatchLog: '/aws/lambda/hello1'
  hello2:
    handler: handler.hello2
    events:
      - cloudwatchLog: '/aws/lambda/hello2'
```

Next up, edit `serverless.yml` and swap out the `logGroup` names. After that run `serverless deploy` again (the deployment will fail).

```yml
functions:
  hello1:
    handler: handler.hello1
    events:
      - cloudwatchLog: '/aws/lambda/hello2'
  hello2:
    handler: handler.hello2
    events:
      - cloudwatchLog: '/aws/lambda/hello1'
```
147:  getLambdaLayerPermissionLogicalId(layerName, account) {
148-    return `${this.getNormalizedFunctionName(layerName)}${account.replace(
149-      '*',
150-      'Wild'
151-    )}LambdaLayerPermission`;
152-  },
153-  getLambdaLogicalIdRegex() {
--
186:  getLambdaWebsocketsPermissionLogicalId(functionName) {
187-    return `${this.getNormalizedFunctionName(functionName)}LambdaPermissionWebsockets`;
188-  },
189-
190-  getNormalizedWebsocketsRouteKey(route) {
191-    return route
192-      .replace('$', 'S') // dollar sign
--
336:  getLambdaIotPermissionLogicalId(functionName, iotIndex) {
337-    return `${this.getNormalizedFunctionName(functionName)}LambdaPermissionIotTopicRule${iotIndex}`;
338-  },
339-
340-  // CloudWatch Event
341-  getCloudWatchEventId(functionName) {
342-    return `${functionName}CloudWatchEvent`;
--
351:  getCloudWatchLogLogicalId(functionName, logsIndex) {
352-    return `${this.getNormalizedFunctionName(
353-      functionName
354-    )}LogsSubscriptionFilterCloudWatchLog${logsIndex}`;
355-  },
356-
357-  // Cognito User Pool
--
389:  getLambdaS3PermissionLogicalId(functionName, bucketName) {
390-    return `${this.getNormalizedFunctionName(
391-      functionName
392-    )}LambdaPermission${this.normalizeBucketName(bucketName)}S3`;
393-  },
394:  getLambdaSnsPermissionLogicalId(functionName, topicName) {
395-    return `${this.getNormalizedFunctionName(
396-      functionName
397-    )}LambdaPermission${this.normalizeTopicName(topicName)}SNS`;
398-  },
399-  getLambdaSnsSubscriptionLogicalId(functionName, topicName) {
400-    return `${this.getNormalizedFunctionName(functionName)}SnsSubscription${this.normalizeTopicName(
--
404:  getLambdaSchedulePermissionLogicalId(functionName, scheduleIndex) {
405-    return `${this.getNormalizedFunctionName(
406-      functionName
407-    )}LambdaPermissionEventsRuleSchedule${scheduleIndex}`;
408-  },
409:  getLambdaCloudWatchEventPermissionLogicalId(functionName, cloudWatchIndex) {
410-    return `${this.getNormalizedFunctionName(
411-      functionName
412-    )}LambdaPermissionEventsRuleCloudWatchEvent${cloudWatchIndex}`;
413-  },
414:  getLambdaApiGatewayPermissionLogicalId(functionName) {
415-    return `${this.getNormalizedFunctionName(functionName)}LambdaPermissionApiGateway`;
416-  },
417:  getLambdaAlexaSkillPermissionLogicalId(functionName, alexaSkillIndex) {
418-    return `${this.getNormalizedFunctionName(
419-      functionName
420-    )}LambdaPermissionAlexaSkill${alexaSkillIndex || '0'}`;
421-  },
422:  getLambdaAlexaSmartHomePermissionLogicalId(functionName, alexaSmartHomeIndex) {
423-    return `${this.getNormalizedFunctionName(
424-      functionName
425-    )}LambdaPermissionAlexaSmartHome${alexaSmartHomeIndex}`;
426-  },
427:  getLambdaCloudWatchLogPermissionLogicalId(functionName) {
428-    return `${this.getNormalizedFunctionName(
429-      functionName
430-    )}LambdaPermissionLogsSubscriptionFilterCloudWatchLog`;
431-  },
432:  getLambdaCognitoUserPoolPermissionLogicalId(functionName, poolId, triggerSource) {
433-    return `${this.getNormalizedFunctionName(
434-      functionName
435-    )}LambdaPermissionCognitoUserPool${this.normalizeNameToAlphaNumericOnly(
436-      poolId
437-    )}TriggerSource${triggerSource}`;
438-  },
439:  getLambdaAlbPermissionLogicalId(functionName) {
440-    return `${this.getNormalizedFunctionName(functionName)}LambdaPermissionAlb`;
441-  },
442-
443-  // Custom Resources
444-  getCustomResourcesArtifactDirectoryName() {
445-    return 'custom-resources';
--
518:  getLambdaAtEdgeInvokePermissionLogicalId(functionName) {
519-    return `${this.getLambdaLogicalId(functionName)}InvokePermission`;
520-  },
521-  getCloudFrontOriginId(functionName, path) {
522-    let originId = this.getNormalizedFunctionName(functionName);
523-    if (path) {
524-      originId = `${originId}${path}`;
524-    });
525-  });
526-
527:  describe('#getCloudWatchLogLogicalId()', () => {
528-    it('should normalize the function name and add the standard suffix including the index', () => {
529:      expect(sdk.naming.getCloudWatchLogLogicalId('functionName', 0)).to.equal(
530:        'FunctionNameLogsSubscriptionFilterCloudWatchLog0'
531-      );
532-    });
533-  });
534-
535-  describe('#getCognitoUserPoolLogicalId()', () => {
536-    it('should normalize the user pool name and add the standard prefix', () => {
537-      expect(sdk.naming.getCognitoUserPoolLogicalId('us-east-1_v123sDAS1')).to.equal(
538-        'CognitoUserPoolUseast1v123sDAS1'
539-      );
540-    });
541-  });
542-
--
628-    });
629-  });
630-
631:  describe('#getLambdaCloudWatchLogPermissionLogicalId()', () => {
632-    it('should normalize the function name and add the standard suffix including event index', () => {
633:      expect(sdk.naming.getLambdaCloudWatchLogPermissionLogicalId('functionName')).to.equal(
634:        'FunctionNameLambdaPermissionLogsSubscriptionFilterCloudWatchLog'
635-      );
636-    });
637-  });
638-
639-  describe('#getLambdaCognitoUserPoolPermissionLogicalId()', () => {
640-    it('should normalize the function name and add the standard suffix', () => {
641-      expect(
642-        sdk.naming.getLambdaCognitoUserPoolPermissionLogicalId(
643-          'functionName',
644-          'Pool1',
645-          'CustomMessage'
646-        )

~~~

**Solver note**

~~~
The empty wildcard comes from `longestCommonSuffix`: when the first log group name is a prefix of the others, it returns that name unchanged, so no `*` gets added. I'm checking the existing tests for the wildcard cases next.


~~~

#### 3. bash

~~~
cd /testbed; f=$(git ls-files | grep -i 'cloudWatchLog/index.test.js'); echo $f; sed -n 185,415p $f; grep -rn "longestCommonSuffix" lib
~~~

**Result 3**

~~~
exit code 0, 0.3s
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
              },
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.FilterPattern
      ).to.equal('');
    });

    it('should throw an error if "filter" variable is not a string', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
                filter: {},
              },
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);

      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
                filter: [],
              },
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);
    });

    it('should create corresponding resources when cloudwatchLog events are given as a string', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: '/aws/lambda/hello1',
            },
            {
              cloudwatchLog: '/aws/lambda/hello2',
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Type
      ).to.equal('AWS::Logs::SubscriptionFilter');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog2.Type
      ).to.equal('AWS::Logs::SubscriptionFilter');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello1');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog2.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello2');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.FilterPattern
      ).to.equal('');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog2.Properties.FilterPattern
      ).to.equal('');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLambdaPermissionLogsSubscriptionFilterCloudWatchLog.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should create a longest-common suffix of logGroup to minimize scope', () => {
      expect(awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/hello1'])).to.equal(
        '/aws/lambda/hello1'
      );
      expect(
        awsCompileCloudWatchLogEvents.longestCommonSuffix([
          '/aws/lambda/hello1',
          '/aws/lambda/hello2',
        ])
      ).to.equal('/aws/lambda/hello*');
      expect(
        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/hello1', '/aws/lambda/hot'])
      ).to.equal('/aws/lambda/h*');
      expect(
        awsCompileCloudWatchLogEvents.longestCommonSuffix([
          '/aws/lambda/hello1',
          '/aws/lambda/tweet',
        ])
      ).to.equal('/aws/lambda/*');
      expect(
        awsCompileCloudWatchLogEvents.longestCommonSuffix([
          '/aws/lambda/hello1',
          '/aws/lex/log1',
          '/aws/lightsail/log1',
        ])
      ).to.equal('/aws/l*');
      expect(
        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/hello1', '/aws/batch/log1'])
      ).to.equal('/aws/*');
      expect(
        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/*', '/aws/lambda/hello'])
      ).to.equal('/aws/*');
      expect(
        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/*', '/aws/lambda/hello'])
      ).to.equal('/aws/lambda/*');
    });

    it('should throw an error if "logGroup" is duplicated in one CloudFormation stack', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: '/aws/lambda/hello1',
            },
            {
              cloudwatchLog: '/aws/lambda/hello2',
            },
            {
              cloudwatchLog: '/aws/lambda/hello1',
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);

      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
              },
            },
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello2',
              },
            },
            {
              cloudwatchLog: {
                logGroup: '/aws/lambda/hello1',
              },
            },
          ],
        },
      };

      expect(() => awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents()).to.throw(Error);
    });

    it('should respect variables if multi-line variables are given', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: {
                logGroup: '/aws/lam\nbda/hello1',
                filter: '{$.userIden\ntity.type = Root}',
              },
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello1');
      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.FilterPattern
      ).to.equal('{$.userIdentity.type = Root}');

      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [
            {
              cloudwatchLog: '/aws/lam\nbda/hello3',
            },
          ],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.FirstLogsSubscriptionFilterCloudWatchLog1.Properties.LogGroupName
      ).to.equal('/aws/lambda/hello3');
    });

    it('should not create corresponding resources when cloudwatchLog event is not given', () => {
      awsCompileCloudWatchLogEvents.serverless.service.functions = {
        first: {
          events: [{}],
        },
      };

      awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();

      expect(
        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources
      ).to.deep.equal({});
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:101:            const commonSuffixOfLogGroupName = this.longestCommonSuffix(logGroupNamesThisFunction);
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:152:  longestCommonSuffix(logGroupNames) {
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:280:      expect(awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/hello1'])).to.equal(
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:284:        awsCompileCloudWatchLogEvents.longestCommonSuffix([
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:290:        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/hello1', '/aws/lambda/hot'])
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:293:        awsCompileCloudWatchLogEvents.longestCommonSuffix([
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:299:        awsCompileCloudWatchLogEvents.longestCommonSuffix([
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:306:        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/hello1', '/aws/batch/log1'])
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:309:        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/*', '/aws/lambda/hello'])
lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:312:        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/*', '/aws/lambda/hello'])

~~~

**Assistant**

~~~
The existing tests also require that a trailing `*` isn't doubled, so that has to hold. Tests first.
~~~

#### 4. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js",
 "old": "        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/*', '/aws/lambda/hello'])\n      ).to.equal('/aws/lambda/*');\n    });\n",
 "new": "        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/*', '/aws/lambda/hello'])\n      ).to.equal('/aws/lambda/*');\n      expect(\n        awsCompileCloudWatchLogEvents.longestCommonSuffix(['/aws/lambda/hello', '/aws/lambda/*'])\n      ).to.equal('/aws/lambda/*');\n    });\n\n    it('should add a wildcard when one logGroup is a prefix of the others', () => {\n      const names = [\n        '/aws/lambda/yada-dev-dummy',\n        '/aws/lambda/yada-dev-dummy2',\n        '/aws/lambda/yada-dev-dummy2-extra',\n      ];\n      [\n        [names[0], names[1]],\n        [names[1], names[0]],\n        [names[0], names[1], names[2]],\n        [names[2], names[1], names[0]],\n        [names[1], names[0], names[2]],\n      ].forEach(logGroupNames =>\n        expect(awsCompileCloudWatchLogEvents.longestCommonSuffix(logGroupNames)).to.equal(\n          '/aws/lambda/yada-dev-dummy*'\n        )\n      );\n    });\n\n    describe('permission of a function with multiple cloudwatchLog events', () => {\n      const getSourceLogGroup = functionName =>\n        awsCompileCloudWatchLogEvents.serverless.service.provider.compiledCloudFormationTemplate\n          .Resources[`${functionName}LambdaPermissionLogsSubscriptionFilterCloudWatchLog`]\n          .Properties.SourceArn['Fn::Join'][1][7];\n\n      it('should cover all logGroups when the first one is a prefix of the second', () => {\n        awsCompileCloudWatchLogEvents.serverless.service.functions = {\n          first: {\n            events: [\n              {\n                cloudwatchLog: { logGroup: '/aws/lambda/yada-dev-dummy', filter: 'REPORT' },\n              },\n              {\n                cloudwatchLog: { logGroup: '/aws/lambda/yada-dev-dummy2', filter: 'REPORT' },\n              },\n            ],\n          },\n          second: {\n            events: [{ cloudwatchLog: '/aws/lambda/other' }],\n          },\n        };\n\n        awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();\n\n        expect(getSourceLogGroup('First')).to.equal('/aws/lambda/yada-dev-dummy*');\n        expect(getSourceLogGroup('Second')).to.equal('/aws/lambda/other');\n      });\n\n      it('should cover all logGroups given as strings', () => {\n        awsCompileCloudWatchLogEvents.serverless.service.functions = {\n          first: {\n            events: [\n              { cloudwatchLog: '/aws/lambda/yada-dev-dummy' },\n              { cloudwatchLog: '/aws/lambda/yada-dev-dummy2' },\n            ],\n          },\n        };\n\n        awsCompileCloudWatchLogEvents.compileCloudWatchLogEvents();\n\n        expect(getSourceLogGroup('First')).to.equal('/aws/lambda/yada-dev-dummy*');\n      });\n    });\n"
}
~~~

**Result 4**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
cd /testbed; npx mocha lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js 2>&1 | tail -80
~~~

**Result 5**

~~~
exit code 0, 4.1s


  AwsCompileCloudWatchLogEvents
    #constructor()
      ✓ should set the provider variable to an instance of AwsProvider
    #compileCloudWatchLogEvents()
      ✓ should throw an error if cloudwatchLog event type is not an object or a string
      ✓ should throw an error if the "logGroup" property is not given
      ✓ should create corresponding resources when cloudwatchLog events are given
      ✓ should respect "filter" variable
      ✓ should respect "filter" variable of plain text
      ✓ should respect escaped "filter" variable of plain text
      ✓ should set an empty string for FilterPattern statement when "filter" variable is not given
      ✓ should throw an error if "filter" variable is not a string
      ✓ should create corresponding resources when cloudwatchLog events are given as a string
      ✓ should create a longest-common suffix of logGroup to minimize scope
      1) should add a wildcard when one logGroup is a prefix of the others
      ✓ should throw an error if "logGroup" is duplicated in one CloudFormation stack
      ✓ should respect variables if multi-line variables are given
      ✓ should not create corresponding resources when cloudwatchLog event is not given
      ✓ should not create corresponding resources when "events" property is not given
      permission of a function with multiple cloudwatchLog events
        2) should cover all logGroups when the first one is a prefix of the second
        3) should cover all logGroups given as strings


  15 passing (106ms)
  3 failing

  1) AwsCompileCloudWatchLogEvents
       #compileCloudWatchLogEvents()
         should add a wildcard when one logGroup is a prefix of the others:

      AssertionError: expected '/aws/lambda/yada-dev-dummy' to equal '/aws/lambda/yada-dev-dummy*'
      + expected - actual

      -/aws/lambda/yada-dev-dummy
      +/aws/lambda/yada-dev-dummy*

      at /testbed/lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:332:85
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:331:9)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  2) AwsCompileCloudWatchLogEvents
       #compileCloudWatchLogEvents()
         permission of a function with multiple cloudwatchLog events
           should cover all logGroups when the first one is a prefix of the second:

      AssertionError: expected '/aws/lambda/yada-dev-dummy' to equal '/aws/lambda/yada-dev-dummy*'
      + expected - actual

      -/aws/lambda/yada-dev-dummy
      +/aws/lambda/yada-dev-dummy*

      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:363:47)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  3) AwsCompileCloudWatchLogEvents
       #compileCloudWatchLogEvents()
         permission of a function with multiple cloudwatchLog events
           should cover all logGroups given as strings:

      AssertionError: expected '/aws/lambda/yada-dev-dummy' to equal '/aws/lambda/yada-dev-dummy*'
      + expected - actual

      -/aws/lambda/yada-dev-dummy
      +/aws/lambda/yada-dev-dummy*

      at Context.<anonymous> (lib/plugins/aws/package/compile/events/cloudWatchLog/index.test.js:379:47)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)



(node:182) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)

~~~

**Assistant**

~~~
The three new failures match the issue, so now the fix.
~~~

#### 6. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/cloudWatchLog/index.js",
 "old": "    return longestCommon + (longestCommon === first ? '' : '*');",
 "new": "    // Without a wildcard the result covers only the log group of exactly that name\n    const isCoveringAll =\n      longestCommon.endsWith('*') || logGroupNames.every(name => name === longestCommon);\n    return longestCommon + (isCoveringAll ? '' : '*');"
}
~~~

**Result 6**

~~~
Edited lib/plugins/aws/package/compile/events/cloudWatchLog/index.js (1 replacement(s)).
~~~

#### 7. bash

~~~
cd /testbed; d=lib/plugins/aws/package/compile/events/cloudWatchLog; npx mocha $d/index.test.js lib/plugins/aws/lib/naming.test.js lib/plugins/aws/deploy/lib/checkForChanges.test.js 2>&1 | grep -A40 passing; npx eslint $d; npx prettier -c "$d/*.js"
~~~

**Result 7**

~~~
exit code 0, 9.6s
  166 passing (603ms)

Checking formatting...
All matched files use Prettier code style!

~~~

**Assistant**

~~~
A function with two or more `cloudwatchLog` events now gets a Lambda permission that covers all of its log groups, including the setup in the issue. The tests for this event, the naming code and the deploy change check all pass, and so do lint and formatting. I didn't run the full test suite or deploy to AWS.

**Cause:** the framework deliberately creates one permission per function. It uses the longest shared start of the log group names, followed by `*`. The `*` was left out whenever that shared start equalled the first name. With `…-dummy` and `…-dummy2`, the permission therefore covered only `…-dummy`, and AWS rejected the second subscription.

**Fix:** in `lib/plugins/aws/package/compile/events/cloudWatchLog/index.js`, `longestCommonSuffix` now adds the `*` unless every name is identical or the result already ends in `*`. The issue's example now gives `/aws/lambda/yada-<stage>-dummy*`.

**Unchanged:** a function with a single log group still gets an exact permission with no wildcard. There is still one permission per function, with the same resource name, so existing stacks won't see it renamed.

**Tests:** I added cases to `index.test.js` for the issue's configuration, the string form of the event, different orders, three log groups, and a second function that must stay unaffected. The ones for the reported bug failed before the fix.
~~~

Session completed.
