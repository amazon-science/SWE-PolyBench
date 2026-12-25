# serverless__serverless-6366

Local evaluation result: resolved.

Submitted patch SHA-256: `1e8e31c63a29b22294b87380926c0a8d3b0a8b9694b93efd44e20ea56b574c71`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; d=$(dirname $(git ls-files | grep 'events/sns/index.js$')); ls $d; cat $d/index.js; grep -n '"' package.json | sed -n 1,70p; git log --oneline -- $d | head -20
~~~

**Result 1**

~~~
exit code 0, 0.7s
dfe6e0716 Merge pull request #6344 from serverless/sfe-version-info
1d4ef3b2b Add tests
994fc7b43 Merge pull request #6354 from serverless/release
 M Dockerfile
index.js
index.test.js
'use strict';

const _ = require('lodash');

class AwsCompileSNSEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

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
                    const splitArn = topicArn.split(':');
                    topicName = splitArn[splitArn.length - 1];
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
                topicName = topicName || event.sns.topicName;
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
2:  "name": "serverless",
3:  "version": "1.47.0",
4:  "engines": {
5:    "node": ">=6.0"
7:  "engineStrict": true,
8:  "preferGlobal": true,
9:  "homepage": "https://github.com/serverless/serverless#readme",
10:  "description": "Serverless Framework - Build web, mobile and IoT applications with serverless architectures using AWS Lambda, Azure Functions, Google CloudFunctions & more",
11:  "author": "serverless.com",
12:  "license": "MIT",
13:  "repository": {
14:    "type": "git",
15:    "url": "https://github.com/serverless/serverless"
17:  "keywords": [
18:    "serverless",
19:    "serverless framework",
20:    "serverless applications",
21:    "serverless modules",
22:    "api gateway",
23:    "lambda",
24:    "aws",
25:    "aws lambda",
26:    "amazon",
27:    "amazon web services",
28:    "azure",
29:    "azure functions",
30:    "google cloud functions",
31:    "apache open whisk",
32:    "iot",
33:    "internet of things",
34:    "serverless.com"
36:  "files": [
37:    "bin",
38:    "lib",
39:    "scripts/postinstall.js",
40:    "scripts/preuninstall.js",
41:    "scripts/pre-release.js",
42:    "package.json",
43:    "README.md",
44:    "LICENSE.txt",
45:    "CHANGELOG.md"
47:  "main": "lib/Serverless.js",
48:  "bin": {
49:    "serverless": "./bin/serverless.js",
50:    "slss": "./bin/serverless.js",
51:    "sls": "./bin/serverless.js"
53:  "scripts": {
54:    "test": "mocha \"!(node_modules)/**/*.test.js\"",
55:    "test-ci": "npm run prettier-check-updated && npm run lint-updated && npm run test-isolated",
56:    "test-isolated": "node scripts/test-isolated.js",
57:    "coverage": "nyc --reporter=lcov --reporter=html --reporter=text-summary npm test",
58:    "lint": "eslint . --cache",
59:    "lint:fix": "npm run lint -- --fix",
60:    "lint-updated": "pipe-git-updated --ext=js -- eslint --cache",
61:    "integration-test-run-package": "jest --maxWorkers=5 integration-package",
62:    "integration-test-run-basic": "jest --maxWorkers=5 integration-basic",
63:    "integration-test-run-all": "jest --maxWorkers=5 integration-all",
64:    "integration-test-cleanup": "node tests/utils/aws-cleanup.js",
65:    "postinstall": "node ./scripts/postinstall.js",
66:    "prettier-check": "prettier -c --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
67:    "prettier-check-updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier -c",
68:    "prettify": "prettier --write --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
69:    "prettify-updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier --write"
71:  "eslintConfig": {
72:    "extends": "@serverless/eslint-config/node",
73:    "root": true
75:  "eslintIgnore": [
76:    "lib/plugins/create/templates/**"
78:  "mocha": {
79:    "reporter": "tests/mocha-reporter",
4944f471b Prettify
0e0f4eb66 Solve the problem of principal format in China region
7ba4caad0 Improves usage and documentation of SNS event sources.
c39a74ad6 add separate subscription resource only if filter policy exists
1895008ef add test for existing topic subscription with filter policy
b204d7a83 add filterpolicy to sns subscription
2e925af0b Fixing lint errors
88ed6c9d4 Utilize AWS::URLSuffix instead of hardcoded amazonaws.com
16debac62 Replace AWS Partition strings with CF Pseudo Param or from STS
684e909e6 Update test descriptions
1dc680a7f Add new syntax to specify arn for sns event
6f1547d42 Fix typo in test
41d03aff8 Update error messages
fda5b63d0 Merge branch 'master' into 3295-CF-intrinsic-functions-sns-event
e38f22585 seperated packaging and deployment

~~~

#### 2. bash

~~~
cat $(git ls-files | grep 'events/sns/index.test.js$'); cat docs/providers/aws/events/sns.md; grep -rn "getRegion\|SNS::Subscription" lib --include=*.js | grep -v test | head -40
~~~

**Result 2**

~~~
exit code 0, 0.4s
'use strict';

const expect = require('chai').expect;
const AwsProvider = require('../../../../provider/awsProvider');
const AwsCompileSNSEvents = require('./index');
const Serverless = require('../../../../../../Serverless');

describe('AwsCompileSNSEvents', () => {
  let serverless;
  let awsCompileSNSEvents;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileSNSEvents = new AwsCompileSNSEvents(serverless);
  });

  describe('#constructor()', () => {
    it('should set the provider variable to an instance of AwsProvider', () =>
      expect(awsCompileSNSEvents.provider).to.be.instanceof(AwsProvider));
  });

  describe('#compileSNSEvents()', () => {
    it('should throw an error if SNS event type is not a string or an object', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: 42,
            },
          ],
        },
      };

      expect(() => awsCompileSNSEvents.compileSNSEvents()).to.throw(Error);
    });

    it('should create corresponding resources when SNS events are given', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'Topic 1',
                displayName: 'Display name for topic 1',
                filterPolicy: {
                  pet: ['dog', 'cat'],
                },
              },
            },
            {
              sns: 'Topic 2',
            },
          ],
        },
      };

      awsCompileSNSEvents.compileSNSEvents();

      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .SNSTopicTopic1.Type
      ).to.equal('AWS::SNS::Topic');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .SNSTopicTopic2.Type
      ).to.equal('AWS::SNS::Topic');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionTopic1SNS.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionTopic2SNS.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionTopic1.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionTopic1.Properties.FilterPolicy
      ).to.eql({ pet: ['dog', 'cat'] });
    });

    it('should create corresponding resources when topic is defined in resources', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'Topic 1',
                displayName: 'Display name for topic 1',
                filterPolicy: {
                  pet: ['dog', 'cat'],
                },
              },
            },
            {
              sns: 'Topic 2',
            },
          ],
        },
      };

      Object.assign(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        {
          SNSTopicTopic2: {
            Type: 'AWS::SNS::Topic',
            Properties: {
              TopicName: 'Topic 2',
              DisplayName: 'Display name for topic 2',
            },
          },
        }
      );

      awsCompileSNSEvents.compileSNSEvents();

      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .SNSTopicTopic1.Type
      ).to.equal('AWS::SNS::Topic');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .SNSTopicTopic2.Type
      ).to.equal('AWS::SNS::Topic');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionTopic1SNS.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionTopic2SNS.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionTopic1.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionTopic1.Properties.FilterPolicy
      ).to.eql({ pet: ['dog', 'cat'] });
    });

    it('should create single SNS topic when the same topic is referenced repeatedly', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'Topic 1',
                displayName: 'Display name for topic 1',
              },
            },
            {
              sns: 'Topic 1',
            },
          ],
        },
      };

      awsCompileSNSEvents.compileSNSEvents();

      expect(
        Object.keys(
          awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
        )
      ).to.have.length(2);
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .SNSTopicTopic1.Type
      ).to.equal('AWS::SNS::Topic');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTempla
...[3502 characters omitted]...
iven as object properties', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'bar',
                arn: 'arn:aws:sns:region:accountid:bar',
              },
            },
          ],
        },
      };

      awsCompileSNSEvents.compileSNSEvents();

      expect(
        Object.keys(
          awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
        )
      ).to.have.length(2);
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionBar.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionBarSNS.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    // eslint-disable-next-line max-len
    it('should create SNS topic when arn object and topicName are given as object properties', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'bar',
                arn: {
                  'Fn::Join': [':', ['arn:aws:sns', '${AWS::Region}', '${AWS::AccountId}', 'bar']],
                },
              },
            },
          ],
        },
      };

      awsCompileSNSEvents.compileSNSEvents();

      expect(
        Object.keys(
          awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
        )
      ).to.have.length(2);
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionBar.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionBarSNS.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    // eslint-disable-next-line max-len
    it('should throw an error when arn object and no topicName are given as object properties', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                arn: {
                  'Fn::Join': [':', ['arn:aws:sns', '${AWS::Region}', '${AWS::AccountId}', 'bar']],
                },
              },
            },
          ],
        },
      };

      expect(() => {
        awsCompileSNSEvents.compileSNSEvents();
      }).to.throw(Error);
    });

    // eslint-disable-next-line max-len
    it('should throw an error when invalid imported arn object is given as object properties', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'bar',
                arn: {
                  'Fn::ImportValue': {
                    Ref: 'BarTopic',
                  },
                },
              },
            },
          ],
        },
      };

      expect(() => {
        awsCompileSNSEvents.compileSNSEvents();
      }).to.throw(Error);

      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'bar',
                arn: {
                  'Fn::ImportValue': {
                    'Fn::GetAtt': ['BarTopic', 'Arn'],
                  },
                },
              },
            },
          ],
        },
      };

      expect(() => {
        awsCompileSNSEvents.compileSNSEvents();
      }).to.throw(Error);
    });

    it('should create SNS topic when arn, topicName, and filterPolicy are given as object', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'bar',
                arn: 'arn:aws:sns:region:accountid:bar',
                filterPolicy: {
                  pet: ['dog', 'cat'],
                },
              },
            },
          ],
        },
      };

      awsCompileSNSEvents.compileSNSEvents();

      expect(
        Object.keys(
          awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
        )
      ).to.have.length(2);
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionBar.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionBar.Properties.FilterPolicy
      ).to.eql({ pet: ['dog', 'cat'] });
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionBarSNS.Type
      ).to.equal('AWS::Lambda::Permission');
    });
  });
});
<!--
title: Serverless Framework - AWS Lambda Events - SNS
menuText: SNS
menuOrder: 6
description:  Setting up AWS SNS Events with AWS Lambda via the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->

### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/sns)

<!-- DOCS-SITE-LINK:END -->

# SNS

In the following example we create a new SNS topic with the name `dispatch` which is bound to the `dispatcher` function. The function will be called every time a message is sent to the `dispatch` topic.

```yml
functions:
  dispatcher:
    handler: dispatcher.dispatch
    events:
      - sns: dispatch
```

You're also able to add the same SNS topic to multiple functions:

```yml
functions:
  dispatcher:
    handler: dispatcher.dispatch
    events:
      - sns: dispatch
  dispatcher2:
    handler: dispatcher2.dispatch
    events:
      - sns: dispatch
```

This will run both functions for a message sent to the dispatch topic.

## Using a pre-existing topic

If an `arn:` is specified, the framework will give permission to the topic to invoke the function and subscribe the function to the topic.

```yml
functions:
  dispatcher:
    handler: dispatcher.dispatch
    events:
      - sns: arn:xxx
```

```yml
functions:
  dispatcher:
    handler: dispatcher.dispatch
    events:
      - sns:
          arn: arn:xxx
```

Or with intrinsic CloudFormation function like `Fn::Join` or `Fn::GetAtt`.

```yml
functions:
  dispatcher:
    handler: dispatcher.dispatch
    events:
      - sns:
          arn:
            Fn::Join:
              - ':'
              - - 'arn:aws:sns'
                - Ref: 'AWS::Region'
                - Ref: 'AWS::AccountId'
                - 'MyCustomTopic'
          topicName: MyCustomTopic
```

**Note:** If an `arn` string is specified but not a `topicName`, the last substring starting with `:` will be extracted as the `topicName`. If an `arn` object is specified, `topicName` must be specified as a string, used only to name the underlying Cloudformation mapping resources.

## Setting a display name

This event definition ensures that the `aggregator` function gets called every time a message is sent to the
`aggregate` topic. `Data aggregation pipeline` will be shown in the AWS console so that the user can understand what the
SNS topic is used for.

```yml
functions:
  aggregator:
    handler: aggregator.handler
    events:
      - sns:
          topicName: aggregate
          displayName: Data aggregation pipeline
```

## Setting a filter policy

This event definition creates an SNS topic which subscription uses a filter policy. The filter policy filters out messages that don't have attribute key `pet` with value `dog` or `cat`.

```yml
functions:
  pets:
    handler: pets.handler
    events:
      - sns:
          topicName: pets
          filterPolicy:
            pet:
              - dog
              - cat
```
lib/plugins/aws/package/compile/events/sns/index.js:129:                  Type: 'AWS::SNS::Subscription',
lib/plugins/aws/package/compile/events/sns/index.js:177:                    Type: 'AWS::SNS::Subscription',
lib/plugins/aws/provider/awsProvider.js:132:      this.serverless.service.provider.region = this.getRegion();
lib/plugins/aws/provider/awsProvider.js:363:    result.region = this.getRegion();
lib/plugins/aws/provider/awsProvider.js:393:    const endpoint = getS3EndpointForRegion(this.getRegion());
lib/plugins/aws/provider/awsProvider.js:424:  getRegionSourceValue() {
lib/plugins/aws/provider/awsProvider.js:432:  getRegion() {
lib/plugins/aws/provider/awsProvider.js:434:    const regionSourceValue = this.getRegionSourceValue();
lib/plugins/aws/provider/awsProvider.js:523:    const region = this.getRegion();
lib/plugins/aws/lib/validate.js:16:      this.options.region = this.provider.getRegion();
lib/plugins/aws/lib/monitorStack.js:15:    const region = this.provider.getRegion();
lib/plugins/aws/lib/updateStack.js:17:    const s3Endpoint = getS3EndpointForRegion(this.provider.getRegion());
lib/plugins/aws/lib/updateStack.js:56:    const s3Endpoint = getS3EndpointForRegion(this.provider.getRegion());
lib/plugins/aws/invokeLocal/index.js:121:      AWS_REGION: this.provider.getRegion(),
lib/plugins/aws/invokeLocal/index.js:122:      AWS_DEFAULT_REGION: this.provider.getRegion(),
lib/plugins/aws/deploy/lib/validateTemplate.js:9:    const s3Endpoint = getS3EndpointForRegion(this.provider.getRegion());
lib/plugins/aws/deploy/lib/checkForChanges.js:151:    const region = this.provider.getRegion();
lib/plugins/aws/deploy/lib/existsDeploymentBucket.js:17:        if (result.LocationConstraint !== this.provider.getRegion()) {
lib/plugins/aws/info/getStackInfo.js:15:        region: this.provider.getRegion(),
lib/classes/Variables.js:104:        _.assign({ name: 'region' }, provider.getRegionSourceValue()),

~~~

**Solver note**

~~~
The subscription for an existing topic has no Region property in CloudFormation, so its lookup falls back to the stack's region. I'm writing tests for the string ARN, sns.arn, Fn::Join, Fn::Sub, and the same-region cases first.


~~~

#### 3. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "    it('should create SNS topic when arn, topicName, and filterPolicy are given as object', () => {",
 "new": "    describe('subscription region', () => {\n      const compileSubscription = sns => {\n        serverless.service.provider.region = 'us-west-1';\n        serverless.service.functions = { hello: { events: [{ sns }] } };\n        awsCompileSNSEvents.compileSNSEvents();\n        const resources = serverless.service.provider.compiledCloudFormationTemplate.Resources;\n        const arn = sns.arn || sns;\n        expect(resources.HelloSnsSubscriptionStresstest.Properties.TopicArn).to.eql(arn);\n        expect(resources.HelloLambdaPermissionStresstestSNS.Properties.SourceArn).to.eql(arn);\n        return resources.HelloSnsSubscriptionStresstest.Properties;\n      };\n      const topicName = 'stresstest';\n\n      it('should be set when the arn string is of a different region', () => {\n        expect(\n          compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region\n        ).to.equal('eu-west-1');\n      });\n\n      it('should be set when the arn property is of a different region', () => {\n        const properties = compileSubscription({\n          arn: 'arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest',\n          filterPolicy: { pet: ['dog'] },\n        });\n        expect(properties.Region).to.equal('eu-west-1');\n        expect(properties.FilterPolicy).to.eql({ pet: ['dog'] });\n      });\n\n      it('should not be set when the topic is in the region of the service', () => {\n        const arn = 'arn:aws:sns:us-west-1:xxxxxxxxxxx:stresstest';\n        expect(compileSubscription(arn).Region).to.equal(undefined);\n        expect(compileSubscription({ arn }).Region).to.equal(undefined);\n      });\n\n      it('should respect the region given as CLI option', () => {\n        awsCompileSNSEvents.provider.options.region = 'eu-west-1';\n        expect(\n          compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region\n        ).to.equal(undefined);\n      });\n\n      [\n        [':', ['arn:aws:sns', 'eu-west-1', { Ref: 'AWS::AccountId' }, 'stresstest']],\n        [\n          '',\n          [\n            'arn:',\n            { Ref: 'AWS::Partition' },\n            ':sns:eu-west-1:',\n            { Ref: 'AWS::AccountId' },\n            ':stresstest',\n          ],\n        ],\n      ].forEach(join => {\n        it(`should be set for Fn::Join with delimiter \"${join[0]}\"`, () => {\n          expect(compileSubscription({ topicName, arn: { 'Fn::Join': join } }).Region).to.equal(\n            'eu-west-1'\n          );\n        });\n      });\n\n      it('should be set to the intrinsic function used as region in Fn::Join', () => {\n        const arn = {\n          'Fn::Join': [\n            ':',\n            ['arn:aws:sns', { Ref: 'TopicRegion' }, { Ref: 'AWS::AccountId' }, 'stresstest'],\n          ],\n        };\n        expect(compileSubscription({ topicName, arn }).Region).to.eql({ Ref: 'TopicRegion' });\n      });\n\n      it('should be set for Fn::Sub', () => {\n        const arn = {\n          'Fn::Sub': 'arn:${AWS::Partition}:sns:eu-west-1:${AWS::AccountId}:stresstest',\n        };\n        expect(compileSubscription({ topicName, arn }).Region).to.equal('eu-west-1');\n      });\n\n      it('should be set for Fn::Sub with a variable map', () => {\n        const template = 'arn:aws:sns:${TopicRegion}:${AWS::AccountId}:stresstest';\n        const variables = { TopicRegion: 'eu-west-1' };\n        const arn = { 'Fn::Sub': [template, variables] };\n        expect(compileSubscription({ topicName, arn }).Region).to.eql({\n          'Fn::Sub': ['${TopicRegion}', variables],\n        });\n      });\n\n      [\n        {\n          'Fn::Join': [\n            ':',\n            ['arn:aws:sns', { Ref: 'AWS::Region' }, { Ref: 'AWS::AccountId' }, 'stresstest'],\n          ],\n        },\n        { 'Fn::Sub': 'arn:aws:sns:${AWS::Region}:${AWS::AccountId}:stresstest' },\n        { 'Fn::Sub': 'arn:aws:sns:us-west-1:${AWS::AccountId}:stresstest' },\n        { 'Ref': 'StresstestTopic' },\n        { 'Fn::GetAtt': ['StresstestStack', 'Outputs.TopicArn'] },\n        { 'Fn::ImportValue': 'StresstestTopicArn' },\n        { 'Fn::Join': [':', [{ 'Fn::ImportValue': 'ArnPrefix' }, 'stresstest']] },\n      ].forEach(arn => {\n        it(`should not be set for ${JSON.stringify(arn)}`, () => {\n          expect(compileSubscription({ topicName, arn }).Region).to.equal(undefined);\n        });\n      });\n    });\n\n    it('should create SNS topic when arn, topicName, and filterPolicy are given as object', () => {"
}
~~~

**Result 3**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. bash

~~~
npx mocha lib/plugins/aws/package/compile/events/sns/index.test.js 2>&1 | head -80; sed -n 405,445p lib/plugins/aws/provider/awsProvider.js
~~~

**Result 4**

~~~
exit code 0, 3.2s


  AwsCompileSNSEvents
    #constructor()
      ✓ should set the provider variable to an instance of AwsProvider
    #compileSNSEvents()
      ✓ should throw an error if SNS event type is not a string or an object
      ✓ should create corresponding resources when SNS events are given
      ✓ should create corresponding resources when topic is defined in resources
      ✓ should create single SNS topic when the same topic is referenced repeatedly
      ✓ should throw an error when the event an object and the displayName is not given
      ✓ should not create corresponding resources when SNS events are not given
      ✓ should create SNS topic when arn is given as a string
      ✓ should create SNS topic when only arn is given as an object property
      ✓ should throw an error when the arn an object and the value is not a string
      ✓ should create SNS topic when arn and topicName are given as object properties
      ✓ should create SNS topic when arn object and topicName are given as object properties
      ✓ should throw an error when arn object and no topicName are given as object properties
      ✓ should throw an error when invalid imported arn object is given as object properties
      ✓ should create SNS topic when arn, topicName, and filterPolicy are given as object
      subscription region
        1) should be set when the arn string is of a different region
        2) should be set when the arn property is of a different region
        ✓ should not be set when the topic is in the region of the service
        3) should respect the region given as CLI option
        4) should be set for Fn::Join with delimiter ":"
        5) should be set for Fn::Join with delimiter ""
        6) should be set to the intrinsic function used as region in Fn::Join
        7) should be set for Fn::Sub
        8) should be set for Fn::Sub with a variable map
        ✓ should not be set for {"Fn::Join":[":",["arn:aws:sns",{"Ref":"AWS::Region"},{"Ref":"AWS::AccountId"},"stresstest"]]}
        ✓ should not be set for {"Fn::Sub":"arn:aws:sns:${AWS::Region}:${AWS::AccountId}:stresstest"}
        ✓ should not be set for {"Fn::Sub":"arn:aws:sns:us-west-1:${AWS::AccountId}:stresstest"}
        ✓ should not be set for {"Ref":"StresstestTopic"}
        ✓ should not be set for {"Fn::GetAtt":["StresstestStack","Outputs.TopicArn"]}
        ✓ should not be set for {"Fn::ImportValue":"StresstestTopicArn"}
        ✓ should not be set for {"Fn::Join":[":",[{"Fn::ImportValue":"ArnPrefix"},"stresstest"]]}


  23 passing (131ms)
  8 failing

  1) AwsCompileSNSEvents
       #compileSNSEvents()
         subscription region
           should be set when the arn string is of a different region:
     AssertionError: expected undefined to equal 'eu-west-1'
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/sns/index.test.js:441:14)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  2) AwsCompileSNSEvents
       #compileSNSEvents()
         subscription region
           should be set when the arn property is of a different region:
     AssertionError: expected undefined to equal 'eu-west-1'
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/sns/index.test.js:449:38)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  3) AwsCompileSNSEvents
       #compileSNSEvents()
         subscription region
           should respect the region given as CLI option:
     TypeError: Cannot set properties of undefined (setting 'region')
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/sns/index.test.js:460:53)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  4) AwsCompileSNSEvents
       #compileSNSEvents()
         subscription region
           should be set for Fn::Join with delimiter ":":
     AssertionError: expected undefined to equal 'eu-west-1'
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/sns/index.test.js:480:91)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  5) AwsCompileSNSEvents
       #compileSNSEvents()
         subscription region
           should be set for Fn::Join with delimiter "":
     AssertionError: expected undefined to equal 'eu-west-1'
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/sns/index.test.js:480:91)
  disableTransferAccelerationForCurrentDeploy() {
    delete this.options['aws-s3-accelerate'];
  }

  enableS3TransferAcceleration(credentials) {
    this.serverless.cli.log('Using S3 Transfer Acceleration Endpoint...');
    credentials.useAccelerateEndpoint = true; // eslint-disable-line no-param-reassign
  }

  getValues(source, paths) {
    return paths.map(path => ({
      path,
      value: _.get(source, path.join('.')),
    }));
  }
  firstValue(values) {
    return values.reduce((result, current) => (result.value ? result : current), {});
  }

  getRegionSourceValue() {
    const values = this.getValues(this, [
      ['options', 'region'],
      ['serverless', 'config', 'region'],
      ['serverless', 'service', 'provider', 'region'],
    ]);
    return this.firstValue(values);
  }
  getRegion() {
    const defaultRegion = 'us-east-1';
    const regionSourceValue = this.getRegionSourceValue();
    return regionSourceValue.value || defaultRegion;
  }

  getProfileSourceValue() {
    const values = this.getValues(this, [
      ['options', 'aws-profile'],
      ['options', 'profile'],
      ['serverless', 'config', 'profile'],
      ['serverless', 'service', 'provider', 'profile'],
    ]);
    const firstVal = this.firstValue(values);

~~~

**Solver note**

~~~
Seven of the eight new cases fail for the issue's reason, and the eighth is a setup mistake in my test. I'm fixing that test, then implementing one region lookup for all ARN forms.


~~~

#### 5. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "        awsCompileSNSEvents.provider.options.region = 'eu-west-1';",
 "new": "        awsCompileSNSEvents.provider.options = { region: 'eu-west-1' };"
}
~~~

**Result 5**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "        const template = 'arn:aws:sns:${TopicRegion}:${AWS::AccountId}:stresstest';\n        const variables = { TopicRegion: 'eu-west-1' };\n        const arn = { 'Fn::Sub': [template, variables] };\n        expect(compileSubscription({ topicName, arn }).Region).to.eql({\n          'Fn::Sub': ['${TopicRegion}', variables],\n        });",
 "new": "        const template = 'arn:aws:sns:${TopicRegion}:${AWS::AccountId}:${Name}';\n        const variables = { TopicRegion: 'eu-west-1', Name: 'stresstest' };\n        const arn = { 'Fn::Sub': [template, variables] };\n        expect(compileSubscription({ topicName, arn }).Region).to.eql({\n          'Fn::Sub': ['${TopicRegion}', { TopicRegion: 'eu-west-1' }],\n        });"
}
~~~

**Result 6**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "  compileSNSEvents() {\n    const template",
 "new": "  /**\n   * Resolves the region (string or intrinsic function) out of a topic ARN.\n   * Returns undefined if the ARN doesn't reveal it (e.g. \"Ref\" or \"Fn::ImportValue\").\n   */\n  getTopicRegion(topicArn) {\n    // \"${...}\" placeholders may contain colons, e.g. \"${AWS::AccountId}\"\n    const extractRegion = arn => {\n      const match = /^arn:(?:\\$\\{[^}]+\\}|[^:$])+:sns:((?:\\$\\{[^}]+\\}|[^:$])+):/.exec(arn);\n      return match ? match[1] : undefined;\n    };\n\n    if (typeof topicArn === 'string') return extractRegion(topicArn);\n\n    if (topicArn['Fn::Join']) {\n      const delimiter = topicArn['Fn::Join'][0];\n      const parts = topicArn['Fn::Join'][1];\n      if (!Array.isArray(parts)) return undefined;\n\n      // Represent nested intrinsic functions with \"${index}\" placeholders\n      const region = extractRegion(\n        parts.map((part, index) => (_.isObject(part) ? `\\${${index}}` : part)).join(delimiter)\n      );\n      if (!region) return undefined;\n\n      // Odd items are the captured indexes\n      const regionParts = region\n        .split(/\\$\\{(\\d+)\\}/)\n        .map((item, index) => (index % 2 ? parts[item] : item))\n        .filter(Boolean);\n      return regionParts.length === 1 ? regionParts[0] : { 'Fn::Join': ['', regionParts] };\n    }\n\n    if (topicArn['Fn::Sub']) {\n      const sub = _.castArray(topicArn['Fn::Sub']);\n      const region = extractRegion(sub[0]);\n      if (!region || region.indexOf('${') === -1 || region === '${AWS::Region}') return region;\n\n      const variables = _.pickBy(sub[1], (value, name) => region.indexOf(`\\${${name}}`) !== -1);\n      return { 'Fn::Sub': _.isEmpty(variables) ? region : [region, variables] };\n    }\n\n    return undefined;\n  }\n\n  /**\n   * Returns the region of the topic only if it's different than the one the stack is deployed to\n   */\n  getCrossRegion(topicArn) {\n    const region = this.getTopicRegion(topicArn);\n    const stackRegions = [this.provider.getRegion(), '${AWS::Region}', { Ref: 'AWS::Region' }];\n    return stackRegions.some(stackRegion => _.isEqual(stackRegion, region)) ? undefined : region;\n  }\n\n  compileSNSEvents() {\n    const template"
}
~~~

**Result 7**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "                    Endpoint: endpoint,\n                    FilterPolicy: event.sns.filterPolicy,\n                  },",
 "new": "                    Endpoint: endpoint,\n                    FilterPolicy: event.sns.filterPolicy,\n                    Region: this.getCrossRegion(topicArn),\n                  },"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "docs/providers/aws/events/sns.md",
 "old": "## Setting a display name",
 "new": "The topic can be in a different region than the service. The region is taken from the `arn`, so it needs to be visible there, either in an `arn` string or in one built with `Fn::Join` or `Fn::Sub`. With other intrinsic functions (e.g. `Ref` or `Fn::ImportValue`) the topic is expected to be in the region of the service.\n\n```yml\nprovider:\n  name: aws\n  region: us-west-1\n\nfunctions:\n  dispatcher:\n    handler: dispatcher.dispatch\n    events:\n      - sns: arn:aws:sns:eu-west-1:123456789012:dispatch\n```\n\n## Setting a display name"
}
~~~

**Result 9**

~~~
Edited docs/providers/aws/events/sns.md (1 replacement(s)).
~~~

#### 10. bash

~~~
{
 "command": "F=\"lib/plugins/aws/package/compile/events/sns/index.js lib/plugins/aws/package/compile/events/sns/index.test.js\"\nnpx mocha lib/plugins/aws/package/compile/events/sns/index.test.js 2>&1 | tail -50; npx eslint $F; npx prettier -c $F docs/providers/aws/events/sns.md; npx mocha \"lib/plugins/aws/package/**/*.test.js\" 2>&1 | grep -A40 \"passing\"",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 11.8s
    #compileSNSEvents()
      ✓ should throw an error if SNS event type is not a string or an object
      ✓ should create corresponding resources when SNS events are given
      ✓ should create corresponding resources when topic is defined in resources
      ✓ should create single SNS topic when the same topic is referenced repeatedly
      ✓ should throw an error when the event an object and the displayName is not given
      ✓ should not create corresponding resources when SNS events are not given
      ✓ should create SNS topic when arn is given as a string
      ✓ should create SNS topic when only arn is given as an object property
      ✓ should throw an error when the arn an object and the value is not a string
      ✓ should create SNS topic when arn and topicName are given as object properties
      ✓ should create SNS topic when arn object and topicName are given as object properties
      ✓ should throw an error when arn object and no topicName are given as object properties
      ✓ should throw an error when invalid imported arn object is given as object properties
      ✓ should create SNS topic when arn, topicName, and filterPolicy are given as object
      subscription region
        ✓ should be set when the arn string is of a different region
        ✓ should be set when the arn property is of a different region
        ✓ should not be set when the topic is in the region of the service
        ✓ should respect the region given as CLI option
        ✓ should be set for Fn::Join with delimiter ":"
        ✓ should be set for Fn::Join with delimiter ""
        ✓ should be set to the intrinsic function used as region in Fn::Join
        ✓ should be set for Fn::Sub
        ✓ should be set for Fn::Sub with a variable map
        ✓ should not be set for {"Fn::Join":[":",["arn:aws:sns",{"Ref":"AWS::Region"},{"Ref":"AWS::AccountId"},"stresstest"]]}
        ✓ should not be set for {"Fn::Sub":"arn:aws:sns:${AWS::Region}:${AWS::AccountId}:stresstest"}
        ✓ should not be set for {"Fn::Sub":"arn:aws:sns:us-west-1:${AWS::AccountId}:stresstest"}
        ✓ should not be set for {"Ref":"StresstestTopic"}
        ✓ should not be set for {"Fn::GetAtt":["StresstestStack","Outputs.TopicArn"]}
        ✓ should not be set for {"Fn::ImportValue":"StresstestTopicArn"}
        ✓ should not be set for {"Fn::Join":[":",[{"Fn::ImportValue":"ArnPrefix"},"stresstest"]]}


  31 passing (140ms)

(node:281) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
/testbed/tests/mocha-reporter.js:63
      throw err;
      ^

Error: Test ended with unfinished async jobs
    at Timeout._onTimeout (/testbed/tests/mocha-reporter.js:124:15)
    at listOnTimeout (node:internal/timers:559:17)
    at processTimers (node:internal/timers:502:7)

/testbed/lib/plugins/aws/package/compile/events/sns/index.js
  61:19  error  Arrow function used ambiguously with a conditional expression  no-confusing-arrow
  68:14  error  Arrow function used ambiguously with a conditional expression  no-confusing-arrow

✖ 2 problems (2 errors, 0 warnings)

Checking formatting...
lib/plugins/aws/package/compile/events/sns/index.test.js
Code style issues found in the above file(s). Forgot to run Prettier?
  561 passing (2s)
  5 pending


~~~

**Assistant**

~~~
Everything passes functionally. That leaves two lint errors and one formatting complaint to fix. I'll also check whether the "unfinished async jobs" message shows up without my change.
~~~

#### 11. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "      const region = extractRegion(\n        parts.map((part, index) => (_.isObject(part) ? `\\${${index}}` : part)).join(delimiter)\n      );",
 "new": "      const arnParts = parts.map((part, index) => {\n        return _.isObject(part) ? `\\${${index}}` : part;\n      });\n      const region = extractRegion(arnParts.join(delimiter));"
}
~~~

**Result 11**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "        .map((item, index) => (index % 2 ? parts[item] : item))",
 "new": "        .map((item, index) => {\n          return index % 2 ? parts[item] : item;\n        })"
}
~~~

**Result 12**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "D=lib/plugins/aws/package/compile/events; F=\"$D/sns/index.js $D/sns/index.test.js\"\nnpx eslint $F && echo lintok; npx prettier -c $F docs/providers/aws/events/sns.md; npx prettier $D/sns/index.test.js | diff $D/sns/index.test.js -\nnpx mocha $D/sns/index.test.js 2>&1 | grep -E \"passing|failing|unfinished\"\nmkdir /tmp/orig; cp $D/sns/index.js /tmp/orig/; echo == sibling sqs; npx mocha $D/sqs/index.test.js 2>&1 | grep -E \"passing|failing|unfinished\"\nnpx mocha \"lib/plugins/aws/**/*.test.js\" 2>&1 | grep -A40 \"passing\"; git status --short",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 19.5s
lintok
Checking formatting...
lib/plugins/aws/package/compile/events/sns/index.test.js
Code style issues found in the above file(s). Forgot to run Prettier?
439,441c439,441
<         expect(
<           compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region
<         ).to.equal('eu-west-1');
---
>         expect(compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region).to.equal(
>           'eu-west-1'
>         );
461,463c461,463
<         expect(
<           compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region
<         ).to.equal(undefined);
---
>         expect(compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region).to.equal(
>           undefined
>         );
521c521
<         { 'Ref': 'StresstestTopic' },
---
>         { Ref: 'StresstestTopic' },
  31 passing (128ms)
== sibling sqs
  18 passing (124ms)
Error: Test ended with unfinished async jobs
  1184 passing (4s)
  8 pending

 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: calling a class method: should execute (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed


/testbed/tests/mocha-reporter.js:63
      throw err;
      ^

Error: Test ended with unfinished async jobs
    at Timeout._onTimeout (/testbed/tests/mocha-reporter.js:124:15)
    at listOnTimeout (node:internal/timers:559:17)
    at processTimers (node:internal/timers:502:7)
 M Dockerfile
 M docs/providers/aws/events/sns.md
 M lib/plugins/aws/package/compile/events/sns/index.js
 M lib/plugins/aws/package/compile/events/sns/index.test.js

~~~

**Assistant**

~~~
The async-jobs message also appears for the untouched `sqs` tests, so it isn't from this change. Now the last formatting fixes in the test file.
~~~

#### 14. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "        expect(\n          compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region\n        ).to.equal('eu-west-1');",
 "new": "        const properties = compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest');\n        expect(properties.Region).to.equal('eu-west-1');"
}
~~~

**Result 14**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "        expect(\n          compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest').Region\n        ).to.equal(undefined);",
 "new": "        const properties = compileSubscription('arn:aws:sns:eu-west-1:xxxxxxxxxxx:stresstest');\n        expect(properties.Region).to.equal(undefined);"
}
~~~

**Result 15**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "        { 'Ref': 'StresstestTopic' },",
 "new": "        { Ref: 'StresstestTopic' },"
}
~~~

**Result 16**

~~~
Edited lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
D=lib/plugins/aws/package/compile/events/sns; npx eslint $D && npx prettier -c $D/*.js docs/providers/aws/events/sns.md; npx mocha $D/index.test.js 2>&1 | grep -E "passing|failing"; rm -r /tmp/orig
~~~

**Result 17**

~~~
exit code 0, 9.4s
Checking formatting...
All matched files use Prettier code style!
  31 passing (166ms)

~~~

**Assistant**

~~~
A function can now be triggered by an SNS topic in a different region. The config from the issue now generates a subscription with `Region: eu-west-1`. All tests under `lib/plugins/aws` pass, but I had no network, so I haven't tried a real deployment.

**Cause:** the generated `AWS::SNS::Subscription` had no `Region`, so CloudFormation looked for the topic in the stack's own region and rejected the ARN.

**Fix** (`lib/plugins/aws/package/compile/events/sns/index.js`): the region is now read from the topic ARN and set on the subscription when it differs from the service's region, including one given with `--region`.
- **ARN forms covered:** this works for `sns: arn:...`, `sns.arn`, and ARNs built with `Fn::Join` or `Fn::Sub`, even when the region is itself a reference such as `Ref: TopicRegion`.
- **Unchanged:** topics in the same region, or using `AWS::Region`, produce the same template as before.

**Limitation:** if the ARN comes from `Ref`, `Fn::GetAtt` or `Fn::ImportValue`, the region can't be known when packaging. Those topics are still assumed to be in the service's region. I added this and a cross-region example to `docs/providers/aws/events/sns.md`.

I added tests for all of these cases to the SNS test file. When run directly, mocha can end with "Test ended with unfinished async jobs"; the `sqs` tests, which I didn't touch, show it too.
~~~

Session completed.
