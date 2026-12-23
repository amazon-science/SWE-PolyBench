# serverless__serverless-7277

Local evaluation result: unresolved.

Submitted patch SHA-256: `f0254cbc4b8e08e21af9b2f5d9e56615a4b6cf66000295fcd2d321b075ae9f63`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rniE "redrive|deadLetterTarget" --include=* . --exclude-dir=node_modules --exclude-dir=.git | cut -c1-220; cat lib/plugins/aws/package/compile/events/sns/index.js; cat docs/providers/aws/events/sns.md
~~~

**Result 1**

~~~
exit code 0, 0.3s
c09f71897 fix: Ensure AWS env vars in local invocation made with docker (#7349)
b05b934d7 chore: Release v1.64.0
1c7bab5a3 chore: Update dependencies
 M Dockerfile
./docs/providers/aws/guide/serverless.yml.md:263:          redrivePolicy:
./docs/providers/aws/guide/serverless.yml.md:264:            deadLetterTargetArn: arn:aws:sqs:region:XXXXXX:myDLQ
./docs/providers/aws/events/sns.md:150:## Setting a redrive policy
./docs/providers/aws/events/sns.md:161:          redrivePolicy:
./docs/providers/aws/events/sns.md:162:            deadLetterTargetArn: !Ref myDLQ
./CHANGELOG.md:49:- Support `redrivePolicy` configuration on SNS events ([#7239](https://github.com/serverless/serverless/issues/7239)) ([4f27378](https://github.com/serverless/serverless/commit/4f273785f4b7cceaffd2fb6b9
./lib/plugins/aws/package/compile/events/sns/index.js:145:                    RedrivePolicy: event.sns.redrivePolicy,
./lib/plugins/aws/package/compile/events/sns/index.js:188:                (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn)
./lib/plugins/aws/package/compile/events/sns/index.js:198:                      RedrivePolicy: event.sns.redrivePolicy,
./lib/plugins/aws/package/compile/events/sns/index.js:227:            if (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn) {
./lib/plugins/aws/package/compile/events/sns/index.js:246:                          Resource: event.sns.redrivePolicy.deadLetterTargetArn,
./lib/plugins/aws/package/compile/events/sns/index.js:255:                    Queues: [event.sns.redrivePolicy.deadLetterTargetArn],
./lib/plugins/aws/package/compile/events/sns/index.test.js:600:    it('should link topic to corresponding dlq when redrivePolicy is defined', () => {
./lib/plugins/aws/package/compile/events/sns/index.test.js:608:                redrivePolicy: {
./lib/plugins/aws/package/compile/events/sns/index.test.js:609:                  deadLetterTargetArn: {
./lib/plugins/aws/package/compile/events/sns/index.test.js:647:          .FirstSnsSubscriptionTopic1.Properties.RedrivePolicy
./lib/plugins/aws/package/compile/events/sns/index.test.js:648:      ).to.eql({ deadLetterTargetArn: { 'Fn::GetAtt': ['SNSDLQ', 'Arn'] } });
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

...[775 characters omitted]...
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
                    RedrivePolicy: event.sns.redrivePolicy,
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

              if (
                event.sns.filterPolicy ||
                (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn)
              ) {
                _.merge(template.Resources, {
                  [subscriptionLogicalId]: {
                    Type: 'AWS::SNS::Subscription',
                    Properties: _.merge(subscription, {
                      TopicArn: {
                        Ref: topicLogicalId,
                      },
                      FilterPolicy: event.sns.filterPolicy,
                      RedrivePolicy: event.sns.redrivePolicy,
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

            if (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn) {
              const queuePolicyLogicalId = this.provider.naming.getQueueLogicalId(
                functionName,
                `${topicName}DLQ`
              );
              Object.assign(template.Resources, {
                [queuePolicyLogicalId]: {
                  Type: 'AWS::SQS::QueuePolicy',
                  Properties: {
                    PolicyDocument: {
                      Version: '2012-10-17',
                      Id: queuePolicyLogicalId,
                      Statement: [
                        {
                          Effect: 'Allow',
                          Principal: {
                            Service: 'sns.amazonaws.com',
                          },
                          Action: 'sqs:SendMessage',
                          Resource: event.sns.redrivePolicy.deadLetterTargetArn,
                          Condition: {
                            ArnEquals: {
                              'aws:SourceArn': topicArn,
                            },
                          },
                        },
                      ],
                    },
                    Queues: [event.sns.redrivePolicy.deadLetterTargetArn],
                  },
                },
              });
            }
          }
        });
      }
    });
  }
}

module.exports = AwsCompileSNSEvents;
<!--
title: Serverless Framework - AWS Lambda Events - SNS
menuText: SNS
menuOrder: 7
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

Or with intrinsic CloudFormation function like `Fn::Join`, `Fn::GetAtt`, or `Fn::Ref` (or their shorthand counterparts).
**Note:** The arn can be in a different region to enable cross region invocation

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

If your SNS topic doesn't yet exist but is defined in the serverless.yml file you're editing, you'll need to use `Fn::Ref` or `!Ref` to get the ARN. Do not build a string as in the above example!

```yml
functions:
  dispatcher:
    handler: dispatcher.dispatch
    events:
      - sns:
          arn: !Ref SuperTopic
          topicName: MyCustomTopic

resources:
  Resources:
    SuperTopic:
      Type: AWS::SNS::Topic
      Properties:
        TopicName: MyCustomTopic
```

**Note:** If an `arn` string is specified but not a `topicName`, the last substring starting with `:` will be extracted as the `topicName`. If an `arn` object is specified, `topicName` must be specified as a string, used only to name the underlying Cloudformation mapping resources. You can take advantage of this behavior when subscribing to multiple topics with the same name in different regions/accounts to avoid collisions between Cloudformation resource names.

```yml
functions:
  hello:
    handler: handler.run
    events:
      - sns:
          arn: arn:aws:sns:us-east-1:00000000000:topicname
          topicName: topicname-account-1-us-east-1
      - sns:
          arn: arn:aws:sns:us-east-1:11111111111:topicname
          topicName: topicname-account-2-us-east-1
```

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

## Setting a redrive policy

This event definition creates an SNS topic that sends messages to a Dead Letter Queue (defined by its ARN) when the associated lambda is not available. In this example, messages that aren't delivered to the `dispatcher` Lambda (because the lambda service is down or irresponsive) will end in `myDLQ`

```yml
functions:
  dispatcher:
    handler: dispatcher.handler
    events:
      - sns:
          topicName: dispatcher
          redrivePolicy:
            deadLetterTargetArn: !Ref myDLQ

resources:
  Resources:
    myDLQ:
      Type: AWS::SQS::Queue
      Properties:
        QueueName: myDLQ
```

~~~

#### 2. bash

~~~
cd /testbed; ls lib/plugins/aws/package/compile/events/sns/ tests/integration-all/sns tests/integration-all/sns/*; grep -n '"scripts"' -A25 package.json; cat lib/plugins/aws/package/compile/events/sns/index.test.js | tail -n 420; git log --oneline -8 -- lib/plugins/aws/package/compile/events/sns
~~~

**Result 2**

~~~
exit code 0, 0.2s
tests/integration-all/sns/tests.js

lib/plugins/aws/package/compile/events/sns/:
index.js
index.test.js

tests/integration-all/sns:
service
tests.js

tests/integration-all/sns/service:
core.js
serverless.yml
53:  "scripts": {
54-    "commitlint": "commitlint -f HEAD@{15}",
55-    "commitlint:pull-request": "commitlint -f HEAD~1",
56-    "coverage": "nyc npm test",
57-    "integration-test-cleanup": "node tests/utils/aws-cleanup.js",
58-    "integration-test-run-all": "mocha-isolated --pass-through-aws-creds --skip-fs-cleanup-check --max-workers=20 tests/integration-all/**/tests.js",
59-    "integration-test-run-basic": "mocha tests/integration-basic/tests.js",
60-    "integration-test-run-package": "mocha-isolated --skip-fs-cleanup-check tests/integration-package/**/*.tests.js",
61-    "lint": "eslint . --cache",
62-    "lint:fix": "npm run lint -- --fix",
63-    "lint:updated": "pipe-git-updated --ext=js -- eslint --cache",
64-    "pkg:build": "node ./scripts/pkg/build.js",
65-    "pkg:generate-choco-package": "node ./scripts/pkg/generate-choco-package.js",
66-    "pkg:upload": "node ./scripts/pkg/upload.js",
67-    "postinstall": "node ./scripts/postinstall.js",
68-    "prepare-release": "standard-version && prettier --write CHANGELOG.md",
69-    "prettier-check": "prettier -c --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
70-    "prettier-check:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier -c",
71-    "prettify": "prettier --write --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
72-    "prettify:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier --write",
73-    "test": "mocha \"!(node_modules)/**/*.test.js\"",
74-    "test:ci": "npm run prettier-check:updated && npm run lint:updated && npm run test:isolated",
75-    "test:isolated": "mocha-isolated"
76-  },
77-  "eslintConfig": {
78-    "extends": "@serverless/eslint-config/node",
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionFoo.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionFooSNS.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionFoo.Properties.FilterPolicy
      ).to.equal(undefined);
    });

    it('should create SNS topic when only arn is given as an object property', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                arn: 'arn:aws:sns:region:accountid:foo',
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
          .FirstSnsSubscriptionFoo.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionFooSNS.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should create a cross region subscription when SNS topic arn in a different region than provider', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                arn: 'arn:aws:sns:some-other-region:accountid:foo',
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
          .FirstSnsSubscriptionFoo.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionFoo.Properties.Region
      ).to.equal('some-other-region');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionFooSNS.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should create a cross region subscription when SNS topic arn in a different region is using pseudo params', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                arn: 'arn:aws:sns:${AWS::Region}:${AWS::AccountId}:foo',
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
          .FirstSnsSubscriptionFoo.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionFoo.Properties.Region
      ).to.equal('${AWS::Region}');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionFooSNS.Type
      ).to.equal('AWS::Lambda::Permission');
    });

...[141 characters omitted]...
nctions = {
        first: {
          events: [
            {
              sns: {
                arn: 123,
              },
            },
          ],
        },
      };

      expect(() => {
        awsCompileSNSEvents.compileSNSEvents();
      }).to.throw(Error);
    });

    it('should create SNS topic when both arn and topicName are given as object properties', () => {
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

    it('should create two SNS topic subsriptions for ARNs with the same topic name in two regions when different topicName parameters are specified', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'first',
                arn: 'arn:aws:sns:region-1:accountid:bar',
              },
            },
            {
              sns: {
                topicName: 'second',
                arn: 'arn:aws:sns:region-2:accountid:bar',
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
      ).to.have.length(4);
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionFirst.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionSecond.Type
      ).to.equal('AWS::SNS::Subscription');
    });

    it('should override SNS topic subsription CF resource name when arn and topicName are given as object properties', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'foo',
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
          .FirstSnsSubscriptionFoo.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstLambdaPermissionFooSNS.Type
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

    it('should link topic to corresponding dlq when redrivePolicy is defined', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                topicName: 'Topic 1',
                displayName: 'Display name for topic 1',
                redrivePolicy: {
                  deadLetterTargetArn: {
                    'Fn::GetAtt': ['SNSDLQ', 'Arn'],
                  },
                },
              },
            },
          ],
        },
      };

      Object.assign(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        {
          SNSDLQ: {
            Type: 'AWS::SQS::Queue',
            Properties: {
              QueueName: 'SNSDLQ',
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
          .FirstLambdaPermissionTopic1SNS.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionTopic1.Type
      ).to.equal('AWS::SNS::Subscription');
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstSnsSubscriptionTopic1.Properties.RedrivePolicy
      ).to.eql({ deadLetterTargetArn: { 'Fn::GetAtt': ['SNSDLQ', 'Arn'] } });
      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .FirstEventSourceMappingSQSTopic1DLQ.Type
      ).to.equal('AWS::SQS::QueuePolicy');
    });
  });
});
4f273785f feat: Support RedrivePolicy configuration on SNS events (#7239)
23e2ad5c8 Add code comment
7d7651d49 Update code to not use regex lookbehind
ba718fbcb fixes bug with sns-cross-region definition using psuedo params
6269e930a Fix lint errors
cf3df0e51 Add regression tests
bb0ea88b9 Use declared SNS topic name
9c44708a2 Use options in constructor

~~~

#### 3. bash

~~~
cd /testbed; grep -rn "GetAtt" lib/utils lib/classes lib/plugins/aws/utils lib/plugins/aws/lib lib/plugins/aws/provider 2>/dev/null | grep -v test | head -20; grep -rn "URLSuffix" lib docs | head; grep -rnE "Fn::Split|Fn::Select" lib docs| head; grep -rnE "Ref'?: |resolves|onError" lib/plugins/aws/package/compile/functions/index.js | head -30; sed -n 25,130p lib/plugins/aws/package/compile/events/sqs/index.js; sed -n 235,285p docs/providers/aws/guide/serverless.yml.md; git show --stat 4f273785f; cat tests/integration-all/sns/service/serverless.yml; grep -n '"node"' package.json; ls *.d.ts
~~~

**Result 3**

~~~
exit code 2, 0.5s
lib/plugins/aws/lib/cloudformationSchema.js:13:  'GetAtt',
lib/plugins/aws/lib/cloudformationSchema.js:31:      if (name === 'GetAtt') {
lib/plugins/aws/lib/cloudformationSchema.js:32:        // special GetAtt dot syntax
lib/plugins/aws/provider/awsProvider.js:595:    return { 'Fn::GetAtt': [this.naming.getRestApiLogicalId(), 'RootResourceId'] };
lib/plugins/aws/package/compile/events/apiGateway/lib/deployment.js:37:              { Ref: 'AWS::URLSuffix' },
lib/plugins/aws/package/compile/events/apiGateway/lib/deployment.test.js:98:              { Ref: 'AWS::URLSuffix' },
lib/plugins/aws/package/compile/events/httpApi/index.js:96:            { Ref: 'AWS::URLSuffix' },
lib/plugins/aws/package/compile/events/websockets/lib/deployment.js:55:              { Ref: 'AWS::URLSuffix' },
lib/plugins/aws/package/compile/events/websockets/lib/deployment.test.js:80:                  Ref: 'AWS::URLSuffix',
209:      if (functionObject.onError) {
210:        const arn = functionObject.onError;
231:                'onError currently only supports SNS topic arns due to a',
243:            const errorMessage = 'onError config must be a SNS topic arn or SQS queue arn';
252:            'onError config must be provided as an arn string,',
487:        versionResource.Properties.FunctionName = { Ref: functionLogicalId };
511:        newVersionOutput.Value = { Ref: versionLogicalId };
538:            FunctionName: { Ref: functionLogicalId },
577:            Ref: 'ServerlessDeploymentBucket',

        functionObj.events.forEach(event => {
          if (event.sqs) {
            let EventSourceArn;
            let BatchSize = 10;
            let Enabled = 'True';

            // TODO validate arn syntax
            if (typeof event.sqs === 'object') {
              if (!event.sqs.arn) {
                const errorMessage = [
                  `Missing "arn" property for sqs event in function "${functionName}"`,
                  ' The correct syntax is: sqs: <QueueArn>',
                  ' OR an object with an "arn" property.',
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes.Error(errorMessage);
              }
              if (typeof event.sqs.arn !== 'string') {
                // for dynamic arns (GetAtt/ImportValue)
                if (
                  Object.keys(event.sqs.arn).length !== 1 ||
                  !(
                    _.has(event.sqs.arn, 'Fn::ImportValue') ||
                    _.has(event.sqs.arn, 'Fn::GetAtt') ||
                    _.has(event.sqs.arn, 'Fn::Join')
                  )
                ) {
                  const errorMessage = [
                    `Bad dynamic ARN property on sqs event in function "${functionName}"`,
                    ' If you use a dynamic "arn" (such as with Fn::GetAtt or Fn::ImportValue)',
                    ' there must only be one key (either Fn::GetAtt or Fn::ImportValue) in the arn',
                    ' object. Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes.Error(errorMessage);
                }
              }
              EventSourceArn = event.sqs.arn;
              BatchSize = event.sqs.batchSize || BatchSize;
              if (typeof event.sqs.enabled !== 'undefined') {
                Enabled = event.sqs.enabled ? 'True' : 'False';
              }
            } else if (typeof event.sqs === 'string') {
              EventSourceArn = event.sqs;
            } else {
              const errorMessage = [
                `SQS event of function "${functionName}" is not an object nor a string`,
                ' The correct syntax is: sqs: <QueueArn>',
                ' OR an object with an "arn" property.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            const queueName = (function() {
              if (EventSourceArn['Fn::GetAtt']) {
                return EventSourceArn['Fn::GetAtt'][0];
              } else if (EventSourceArn['Fn::ImportValue']) {
                return EventSourceArn['Fn::ImportValue'];
              } else if (EventSourceArn['Fn::Join']) {
                // [0] is the used delimiter, [1] is the array with values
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
          event: s3:ObjectCreated:*
          rules:
            - prefix: uploads/
            - suffix: .jpg
          existing: true # optional, if you're using an existing Bucket
      - schedule:
          name: my scheduled event
          description: a description of my scheduled event's purpose
          rate: rate(10 minutes)
          enabled: false
          # Note, you can use only one of input, inputPath, or inputTransformer
          input:
            key1: value1
            key2: value2
            stageParams:
              stage: dev
          inputPath: '$.stageVariables'
          inputTransformer:
            inputPathsMap:
              eventTime: '$.time'
            inputTemplate: '{"time": <eventTime>, "key1": "value1"}'
      - sns:
          topicName: aggregate
          displayName: Data aggregation pipeline
          filterPolicy:
            pet:
              - dog
              - cat
          redrivePolicy:
            deadLetterTargetArn: arn:aws:sqs:region:XXXXXX:myDLQ
      - sqs:
          arn: arn:aws:sqs:region:XXXXXX:myQueue
          batchSize: 10
      - stream:
          arn: arn:aws:kinesis:region:XXXXXX:stream/foo
          batchSize: 100
          startingPosition: LATEST
          enabled: false
      - alexaSkill:
          appId: amzn1.ask.skill.xx-xx-xx-xx
          enabled: true
      - alexaSmartHome:
          appId: amzn1.ask.skill.xx-xx-xx-xx
          enabled: true
      - iot:
          name: myIoTEvent
          description: An IoT event
          enabled: true
          sql: "SELECT * FROM 'some_topic'"
          sqlVersion: beta
      - cloudwatchEvent:
commit 4f273785f4b7cceaffd2fb6b9255e4187962d53c
Author: [author removed]
Date:   Fri Jan 24 13:05:51 2020 +0100

    feat: Support RedrivePolicy configuration on SNS events (#7239)

 docs/providers/aws/events/sns.md                   | 22 +++++++++
 docs/providers/aws/guide/serverless.yml.md         |  6 +++
 .../aws/package/compile/events/sns/index.js        | 41 +++++++++++++++-
 .../aws/package/compile/events/sns/index.test.js   | 55 ++++++++++++++++++++++
 4 files changed, 123 insertions(+), 1 deletion(-)
service: CHANGE_TO_UNIQUE_PER_RUN

provider:
  name: aws
  runtime: nodejs12.x
  versionFunctions: false

functions:
  snsMinimal:
    handler: core.snsMinimal
    events:
      - sns: CHANGE_TO_UNIQUE_PER_RUN

  snsMultipleFilteredLeft:
    handler: core.snsMultipleFilteredLeft
    events:
      - sns:
          topicName: CHANGE_TO_UNIQUE_PER_RUN
          displayName: CHANGE_TO_UNIQUE_PER_RUN
          filterPolicy:
            side:
              - left
  snsMultipleFilteredRight:
    handler: core.snsMultipleFilteredRight
    events:
      - sns:
          topicName: CHANGE_TO_UNIQUE_PER_RUN
          displayName: CHANGE_TO_UNIQUE_PER_RUN
          filterPolicy:
            side:
              - right

  snsExisting:
    handler: core.snsExisting
    events:
      - sns:
          arn:
            Fn::Join:
              - ':'
              - - 'arn:aws:sns'
                - Ref: 'AWS::Region'
                - Ref: 'AWS::AccountId'
                - CHANGE_TO_UNIQUE_PER_RUN
          topicName: CHANGE_TO_UNIQUE_PER_RUN
5:    "node": ">=6.0"
/usr/bin/ls: cannot access '*.d.ts': No such file or directory

~~~

#### 4. bash

~~~
cd /testbed; sed -n 1,40p lib/plugins/aws/package/compile/events/sns/index.test.js; grep -rln "Fn::GetAtt" lib --include=*.js | grep -iE "yaml|yml|schema"; cat lib/plugins/aws/lib/cloudformationSchema.js 2>/dev/null; grep -n "deadLetter\|redrive" -r docs/providers/aws/guide | head; sed -n 60,90p lib/plugins/aws/package/compile/events/sns/index.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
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
    const options = {
      region: 'some-region',
    };
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileSNSEvents = new AwsCompileSNSEvents(serverless, options);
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
'use strict';

const YAML = require('js-yaml');
const _ = require('lodash');

const functionNames = [
  'And',
  'Base64',
  'Cidr',
  'Condition',
  'Equals',
  'FindInMap',
  'GetAtt',
  'GetAZs',
  'If',
  'ImportValue',
  'Join',
  'Not',
  'Or',
  'Ref',
  'Select',
  'Split',
  'Sub',
];

const yamlType = (name, kind) => {
  const functionName = _.includes(['Ref', 'Condition'], name) ? name : `Fn::${name}`;
  return new YAML.Type(`!${name}`, {
    kind,
    construct: data => {
      if (name === 'GetAtt') {
        // special GetAtt dot syntax
        if (typeof data === 'string') {
          const [first, ...tail] = data.split('.');
          data = [first, tail.join('.')];
        }
      }
      return { [functionName]: data };
    },
  });
};

const createSchema = () => {
  const types = _.flatten(
    _.map(functionNames, functionName =>
      _.map(['mapping', 'scalar', 'sequence'], kind => yamlType(functionName, kind))
    )
  );
  return YAML.Schema.create(types);
};

module.exports = {
  schema: createSchema(),
};
docs/providers/aws/guide/serverless.yml.md:263:          redrivePolicy:
docs/providers/aws/guide/serverless.yml.md:264:            deadLetterTargetArn: arn:aws:sqs:region:XXXXXX:myDLQ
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

~~~

**Assistant**

~~~
Since the queue policy needs both the ARN and the URL, I'm resolving both from whichever form the user gives. Tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "          .FirstEventSourceMappingSQSTopic1DLQ.Type\n      ).to.equal('AWS::SQS::QueuePolicy');\n    });\n  });",
 "new": "          .FirstEventSourceMappingSQSTopic1DLQ.Type\n      ).to.equal('AWS::SQS::QueuePolicy');\n    });\n\n    describe('redrivePolicy', () => {\n      const compile = sns => {\n        awsCompileSNSEvents.serverless.service.functions = { first: { events: [{ sns }] } };\n        awsCompileSNSEvents.compileSNSEvents();\n        return awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate\n          .Resources;\n      };\n\n      const expectDlq = (resources, targetArn, targetUrl) => {\n        expect(resources.FirstSnsSubscriptionFoo.Properties.RedrivePolicy).to.deep.equal({\n          deadLetterTargetArn: targetArn,\n        });\n        const policy = resources.FirstEventSourceMappingSQSFooDLQ;\n        expect(policy.Type).to.equal('AWS::SQS::QueuePolicy');\n        expect(policy.Properties.PolicyDocument.Statement[0].Resource).to.deep.equal(targetArn);\n        expect(policy.Properties.Queues).to.deep.equal([targetUrl]);\n      };\n\n      const urlFromDynamicArn = arn => {\n        const part = index => ({ 'Fn::Select': [index, { 'Fn::Split': [':', arn] }] });\n        return {\n          'Fn::Join': [\n            '',\n            ['https://sqs.', part(3), '.', { Ref: 'AWS::URLSuffix' }, '/', part(4), '/', part(5)],\n          ],\n        };\n      };\n\n      const queueArn = { 'Fn::GetAtt': ['myDLQ', 'Arn'] };\n      const queueUrl = { Ref: 'myDLQ' };\n\n      it('should reference the queue by ARN and by URL when its resource name is given', () => {\n        expectDlq(\n          compile({ topicName: 'foo', redrivePolicy: { deadLetterTargetRef: 'myDLQ' } }),\n          queueArn,\n          queueUrl\n        );\n      });\n\n      it('should support the queue resource name on a pre-existing topic', () => {\n        const arn = 'arn:aws:sns:some-region:accountid:foo';\n        const resources = compile({ arn, redrivePolicy: { deadLetterTargetRef: 'myDLQ' } });\n        expectDlq(resources, queueArn, queueUrl);\n        expect(\n          resources.FirstEventSourceMappingSQSFooDLQ.Properties.PolicyDocument.Statement[0]\n            .Condition\n        ).to.deep.equal({ ArnEquals: { 'aws:SourceArn': arn } });\n      });\n\n      it('should reference the queue by URL when deadLetterTargetArn is a Fn::GetAtt', () => {\n        expectDlq(\n          compile({ topicName: 'foo', redrivePolicy: { deadLetterTargetArn: queueArn } }),\n          queueArn,\n          queueUrl\n        );\n      });\n\n      it('should build the queue URL from an ARN string', () => {\n        const arn = 'arn:aws:sqs:us-east-1:11111111111:myDLQ';\n        expectDlq(\n          compile({ topicName: 'foo', redrivePolicy: { deadLetterTargetArn: arn } }),\n          arn,\n          {\n            'Fn::Join': [\n              '',\n              ['https://sqs.', 'us-east-1', '.', { Ref: 'AWS::URLSuffix' }]\n                .concat(['/', '11111111111', '/', 'myDLQ']),\n            ],\n          }\n        );\n      });\n\n      it('should build the queue URL from an ARN string using pseudo params', () => {\n        const arn = 'arn:aws:sqs:${AWS::Region}:${AWS::AccountId}:myDLQ';\n        expectDlq(\n          compile({ topicName: 'foo', redrivePolicy: { deadLetterTargetArn: arn } }),\n          arn,\n          {\n            'Fn::Join': [\n              '',\n              ['https://sqs.', '${AWS::Region}', '.', { Ref: 'AWS::URLSuffix' }]\n                .concat(['/', '${AWS::AccountId}', '/', 'myDLQ']),\n            ],\n          }\n        );\n      });\n\n      [\n        { 'Fn::ImportValue': 'myDLQArn' },\n        {\n          'Fn::Join': [\n            ':',\n            ['arn:aws:sqs', { Ref: 'AWS::Region' }, { Ref: 'AWS::AccountId' }, 'myDLQ'],\n          ],\n        },\n        { 'Fn::Sub': 'arn:aws:sqs:${AWS::Region}:${AWS::AccountId}:myDLQ' },\n        { 'Fn::GetAtt': ['NestedStack', 'Outputs.QueueArn'] },\n      ].forEach(arn => {\n        it(`should derive the queue URL from ${JSON.stringify(arn)}`, () => {\n          expectDlq(\n            compile({ topicName: 'foo', redrivePolicy: { deadLetterTargetArn: arn } }),\n            arn,\n            urlFromDynamicArn(arn)\n          );\n        });\n      });\n\n      [\n        {},\n        { deadLetterTargetRef: '' },\n        { deadLetterTargetRef: { Ref: 'myDLQ' } },\n        { deadLetterTargetRef: 'myDLQ', deadLetterTargetArn: queueArn },\n        { deadLetterTargetArn: 'myDLQ' },\n        { deadLetterTargetArn: 123 },\n        // `Ref` of a queue is its URL, not its ARN\n        { deadLetterTargetArn: { Ref: 'myDLQ' } },\n      ].forEach(redrivePolicy => {\n        it(`should throw an error for ${JSON.stringify(redrivePolicy)}`, () => {\n          expect(() => compile({ topicName: 'foo', redrivePolicy })).to.throw(/redrivePolicy/);\n        });\n      });\n\n      it('should not create a queue policy when redrivePolicy is not set', () => {\n        const resources = compile({ topicName: 'foo', filterPolicy: { pet: ['dog'] } });\n        expect(resources.FirstSnsSubscriptionFoo.Properties.RedrivePolicy).to.equal(undefined);\n        expect(resources).to.not.have.property('FirstEventSourceMappingSQSFooDLQ');\n      });\n    });\n  });"
}
~~~

**Result 5**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; npx mocha lib/plugins/aws/package/compile/events/sns/index.test.js 2>&1 | head -90
~~~

**Result 6**

~~~
exit code 0, 2.9s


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
      ✓ should create a cross region subscription when SNS topic arn in a different region than provider
      ✓ should create a cross region subscription when SNS topic arn in a different region is using pseudo params
      ✓ should throw an error when the arn an object and the value is not a string
      ✓ should create SNS topic when both arn and topicName are given as object properties
      ✓ should create two SNS topic subsriptions for ARNs with the same topic name in two regions when different topicName parameters are specified
      ✓ should override SNS topic subsription CF resource name when arn and topicName are given as object properties
      ✓ should create SNS topic when arn object and topicName are given as object properties
      ✓ should throw an error when arn object and no topicName are given as object properties
      ✓ should throw an error when invalid imported arn object is given as object properties
      ✓ should create SNS topic when arn, topicName, and filterPolicy are given as object
      ✓ should link topic to corresponding dlq when redrivePolicy is defined
      redrivePolicy
        1) should reference the queue by ARN and by URL when its resource name is given
        2) should support the queue resource name on a pre-existing topic
        3) should reference the queue by URL when deadLetterTargetArn is a Fn::GetAtt
        4) should build the queue URL from an ARN string
        5) should build the queue URL from an ARN string using pseudo params
        6) should derive the queue URL from {"Fn::ImportValue":"myDLQArn"}
        7) should derive the queue URL from {"Fn::Join":[":",["arn:aws:sqs",{"Ref":"AWS::Region"},{"Ref":"AWS::AccountId"},"myDLQ"]]}
        8) should derive the queue URL from {"Fn::Sub":"arn:aws:sqs:${AWS::Region}:${AWS::AccountId}:myDLQ"}
        9) should derive the queue URL from {"Fn::GetAtt":["NestedStack","Outputs.QueueArn"]}
        10) should throw an error for {}
        11) should throw an error for {"deadLetterTargetRef":""}
        12) should throw an error for {"deadLetterTargetRef":{"Ref":"myDLQ"}}
        13) should throw an error for {"deadLetterTargetRef":"myDLQ","deadLetterTargetArn":{"Fn::GetAtt":["myDLQ","Arn"]}}
        14) should throw an error for {"deadLetterTargetArn":"myDLQ"}
        15) should throw an error for {"deadLetterTargetArn":123}
        16) should throw an error for {"deadLetterTargetArn":{"Ref":"myDLQ"}}
        17) should not create a queue policy when redrivePolicy is not set


  20 passing (148ms)
  17 failing

  1) AwsCompileSNSEvents
       #compileSNSEvents()
         redrivePolicy
           should reference the queue by ARN and by URL when its resource name is given:
     ServerlessError: Missing or invalid displayName property for sns event in function "first" The correct syntax is: sns: topic-name-or-arn OR an object with  arn and topicName OR topicName and displayName. Please check the docs for more info.
      at /testbed/lib/plugins/aws/package/compile/events/sns/index.js:98:25
      at Array.forEach (<anonymous>)
      at /testbed/lib/plugins/aws/package/compile/events/sns/index.js:94:46
      at Array.forEach (<anonymous>)
      at /testbed/lib/plugins/aws/package/compile/events/sns/index.js:48:28
      at Array.forEach (<anonymous>)
      at AwsCompileSNSEvents.compileSNSEvents (lib/plugins/aws/package/compile/events/sns/index.js:44:47)
      at compile (lib/plugins/aws/package/compile/events/sns/index.test.js:658:29)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/sns/index.test.js:688:11)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  2) AwsCompileSNSEvents
       #compileSNSEvents()
         redrivePolicy
           should support the queue resource name on a pre-existing topic:

      AssertionError: expected { deadLetterTargetRef: 'myDLQ' } to deeply equal { deadLetterTargetArn: { …(1) } }
      + expected - actual

       {
      -  "deadLetterTargetRef": "myDLQ"
      +  "deadLetterTargetArn": {
      +    "Fn::GetAtt": [
      +      "myDLQ"
      +      "Arn"
      +    ]
      +  }
       }

      at expectDlq (lib/plugins/aws/package/compile/events/sns/index.test.js:664:84)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/sns/index.test.js:697:9)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  3) AwsCompileSNSEvents
       #compileSNSEvents()
         redrivePolicy
           should reference the queue by URL when deadLetterTargetArn is a Fn::GetAtt:

~~~

**Assistant**

~~~
`displayName` is required alongside `topicName`, so my test inputs were wrong there. (The current docs example omits it too.) I'll correct the tests, then write the fix.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "topicName: 'foo', ",
 "new": "topicName: 'foo', displayName: 'Foo', ",
 "replace_all": true
}
~~~

**Result 7**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.test.js (7 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "  compileSNSEvents() {\n",
 "new": "  splitArn(arn) {\n    // NOTE: we need to process the ARN that way due to lacking\n    // support of regex lookbehind in Node.js 6.\n    // Once Node.js 6 support is dropped we can change this to:\n    // `return arn.split(/(?<!:):(?!:)/);`\n    return arn\n      .replace(/::/g, '@@')\n      .split(':')\n      .map(s => s.replace(/@@/g, '::'));\n  }\n\n  /**\n   * Resolves the dead letter queue of a redrive policy to both its ARN (needed by the subscription\n   * and the policy statement) and its URL (needed by the `Queues` property of the queue policy)\n   */\n  resolveDeadLetterQueue(functionName, redrivePolicy) {\n    const targetRef = redrivePolicy.deadLetterTargetRef;\n    const targetArn = redrivePolicy.deadLetterTargetArn;\n    const createError = message =>\n      new this.serverless.classes.Error(\n        [\n          `Invalid redrivePolicy property for sns event in function \"${functionName}\": ${message}`,\n          ' Please check the docs for more info.',\n        ].join('')\n      );\n\n    if (!targetRef === !targetArn) {\n      throw createError(\n        'Exactly one of \"deadLetterTargetRef\" or \"deadLetterTargetArn\" must be specified.'\n      );\n    }\n\n    if (targetRef) {\n      if (typeof targetRef !== 'string') {\n        throw createError('\"deadLetterTargetRef\" must be the resource name of a queue.');\n      }\n      return { arn: { 'Fn::GetAtt': [targetRef, 'Arn'] }, url: { Ref: targetRef } };\n    }\n\n    let region;\n    let accountId;\n    let queueName;\n    if (typeof targetArn === 'string') {\n      const arnParts = this.splitArn(targetArn);\n      if (arnParts[0] !== 'arn' || arnParts.length !== 6) {\n        throw createError(\n          '\"deadLetterTargetArn\" is not a valid ARN. To use a queue resource name set \"deadLetterTargetRef\".'\n        );\n      }\n      [region, accountId, queueName] = arnParts.slice(3);\n    } else {\n      // `Ref` of a queue returns its URL, therefore it cannot be used as an ARN\n      if (!this.isValidStackImport(targetArn) || _.has(targetArn, 'Ref')) {\n        throw createError(\n          [\n            '\"deadLetterTargetArn\" must be an ARN string or one of Fn::GetAtt, Fn::ImportValue,',\n            ' Fn::Join or Fn::Sub. To use a queue resource name set \"deadLetterTargetRef\".',\n          ].join('')\n        );\n      }\n      const getAtt = targetArn['Fn::GetAtt'];\n      if (Array.isArray(getAtt) && getAtt[1] === 'Arn') {\n        return { arn: targetArn, url: { Ref: getAtt[0] } };\n      }\n      [region, accountId, queueName] = [3, 4, 5].map(index => ({\n        'Fn::Select': [index, { 'Fn::Split': [':', targetArn] }],\n      }));\n    }\n\n    return {\n      arn: targetArn,\n      url: {\n        'Fn::Join': [\n          '',\n          ['https://sqs.', region, '.', { Ref: 'AWS::URLSuffix' }, '/', accountId, '/', queueName],\n        ],\n      },\n    };\n  }\n\n  compileSNSEvents() {\n"
}
~~~

**Result 8**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "                    // NOTE: we need to process the topic ARN that way due to lacking\n                    // support of regex lookbehind in Node.js 6.\n                    // Once Node.js 6 support is dropped we can change this to:\n                    // `const splitArn = topicArn.split(/(?<!:):(?!:)/);`\n                    const splitArn = topicArn\n                      .replace(/::/g, '@@')\n                      .split(':')\n                      .map(s => s.replace(/@@/g, '::'));\n",
 "new": "                    const splitArn = this.splitArn(topicArn);\n"
}
~~~

**Result 9**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "            if (topicArn) {\n              _.merge(",
 "new": "            const deadLetterQueue =\n              event.sns.redrivePolicy &&\n              this.resolveDeadLetterQueue(functionName, event.sns.redrivePolicy);\n            const redrivePolicy = deadLetterQueue\n              ? { deadLetterTargetArn: deadLetterQueue.arn }\n              : undefined;\n\n            if (topicArn) {\n              _.merge("
}
~~~

**Result 10**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "RedrivePolicy: event.sns.redrivePolicy,",
 "new": "RedrivePolicy: redrivePolicy,",
 "replace_all": true
}
~~~

**Result 11**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (2 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "              if (\n                event.sns.filterPolicy ||\n                (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn)\n              ) {",
 "new": "              if (event.sns.filterPolicy || redrivePolicy) {"
}
~~~

**Result 12**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "            if (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn) {",
 "new": "            if (deadLetterQueue) {"
}
~~~

**Result 13**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "Resource: event.sns.redrivePolicy.deadLetterTargetArn,",
 "new": "Resource: deadLetterQueue.arn,"
}
~~~

**Result 14**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.js",
 "old": "Queues: [event.sns.redrivePolicy.deadLetterTargetArn],",
 "new": "Queues: [deadLetterQueue.url],"
}
~~~

**Result 15**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/docs/providers/aws/events/sns.md",
 "old": "Dead Letter Queue (defined by its ARN) when the associated lambda is not available. In this example, messages that aren't delivered to the `dispatcher` Lambda (because the lambda service is down or irresponsive) will end in `myDLQ`\n\n```yml\nfunctions:\n  dispatcher:\n    handler: dispatcher.handler\n    events:\n      - sns:\n          topicName: dispatcher\n          redrivePolicy:\n            deadLetterTargetArn: !Ref myDLQ\n",
 "new": "Dead Letter Queue when the associated lambda is not available. In this example, messages that aren't delivered to the `dispatcher` Lambda (because the lambda service is down or irresponsive) will end in `myDLQ`.\n\nIf the queue is defined in the same service, set `deadLetterTargetRef` to its resource name. The framework will resolve the queue ARN and URL from it.\n\n```yml\nfunctions:\n  dispatcher:\n    handler: dispatcher.handler\n    events:\n      - sns:\n          topicName: dispatcher\n          displayName: Dispatcher\n          redrivePolicy:\n            deadLetterTargetRef: myDLQ\n"
}
~~~

**Result 16**

~~~
Edited /testbed/docs/providers/aws/events/sns.md (1 replacement(s)).
~~~

#### 17. bash

~~~
cd /testbed; tail -12 docs/providers/aws/events/sns.md; npx mocha lib/plugins/aws/package/compile/events/sns/index.test.js 2>&1 | sed -n 24,120p; npx eslint lib/plugins/aws/package/compile/events/sns; npx prettier --version; npx prettier lib/plugins/aws/package/compile/events/sns/index.test.js | diff lib/plugins/aws/package/compile/events/sns/index.test.js -
~~~

**Result 17**

~~~
exit code 1, 7.9s
          topicName: dispatcher
          displayName: Dispatcher
          redrivePolicy:
            deadLetterTargetRef: myDLQ

resources:
  Resources:
    myDLQ:
      Type: AWS::SQS::Queue
      Properties:
        QueueName: myDLQ
```
      ✓ should create SNS topic when arn, topicName, and filterPolicy are given as object
      ✓ should link topic to corresponding dlq when redrivePolicy is defined
      redrivePolicy
        ✓ should reference the queue by ARN and by URL when its resource name is given
        ✓ should support the queue resource name on a pre-existing topic
        ✓ should reference the queue by URL when deadLetterTargetArn is a Fn::GetAtt
        ✓ should build the queue URL from an ARN string
        ✓ should build the queue URL from an ARN string using pseudo params
        ✓ should derive the queue URL from {"Fn::ImportValue":"myDLQArn"}
        ✓ should derive the queue URL from {"Fn::Join":[":",["arn:aws:sqs",{"Ref":"AWS::Region"},{"Ref":"AWS::AccountId"},"myDLQ"]]}
        ✓ should derive the queue URL from {"Fn::Sub":"arn:aws:sqs:${AWS::Region}:${AWS::AccountId}:myDLQ"}
        ✓ should derive the queue URL from {"Fn::GetAtt":["NestedStack","Outputs.QueueArn"]}
        ✓ should throw an error for {}
        ✓ should throw an error for {"deadLetterTargetRef":""}
        ✓ should throw an error for {"deadLetterTargetRef":{"Ref":"myDLQ"}}
        ✓ should throw an error for {"deadLetterTargetRef":"myDLQ","deadLetterTargetArn":{"Fn::GetAtt":["myDLQ","Arn"]}}
        ✓ should throw an error for {"deadLetterTargetArn":"myDLQ"}
        ✓ should throw an error for {"deadLetterTargetArn":123}
        ✓ should throw an error for {"deadLetterTargetArn":{"Ref":"myDLQ"}}
        ✓ should not create a queue policy when redrivePolicy is not set


  37 passing (140ms)

(node:390) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
1.19.1
688c688,692
<           compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetRef: 'myDLQ' } }),
---
>           compile({
>             topicName: 'foo',
>             displayName: 'Foo',
>             redrivePolicy: { deadLetterTargetRef: 'myDLQ' },
>           }),
706c710,714
<           compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetArn: queueArn } }),
---
>           compile({
>             topicName: 'foo',
>             displayName: 'Foo',
>             redrivePolicy: { deadLetterTargetArn: queueArn },
>           }),
715c723,727
<           compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetArn: arn } }),
---
>           compile({
>             topicName: 'foo',
>             displayName: 'Foo',
>             redrivePolicy: { deadLetterTargetArn: arn },
>           }),
720,721c732,737
<               ['https://sqs.', 'us-east-1', '.', { Ref: 'AWS::URLSuffix' }]
<                 .concat(['/', '11111111111', '/', 'myDLQ']),
---
>               ['https://sqs.', 'us-east-1', '.', { Ref: 'AWS::URLSuffix' }].concat([
>                 '/',
>                 '11111111111',
>                 '/',
>                 'myDLQ',
>               ]),
730c746,750
<           compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetArn: arn } }),
---
>           compile({
>             topicName: 'foo',
>             displayName: 'Foo',
>             redrivePolicy: { deadLetterTargetArn: arn },
>           }),
735,736c755,760
<               ['https://sqs.', '${AWS::Region}', '.', { Ref: 'AWS::URLSuffix' }]
<                 .concat(['/', '${AWS::AccountId}', '/', 'myDLQ']),
---
>               ['https://sqs.', '${AWS::Region}', '.', { Ref: 'AWS::URLSuffix' }].concat([
>                 '/',
>                 '${AWS::AccountId}',
>                 '/',
>                 'myDLQ',
>               ]),
755c779,783
<             compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetArn: arn } }),
---
>             compile({
>               topicName: 'foo',
>               displayName: 'Foo',
>               redrivePolicy: { deadLetterTargetArn: arn },
>             }),
773c801,803
<           expect(() => compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy })).to.throw(/redrivePolicy/);
---
>           expect(() => compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy })).to.throw(
>             /redrivePolicy/
>           );
778c808,812
<         const resources = compile({ topicName: 'foo', displayName: 'Foo', filterPolicy: { pet: ['dog'] } });
---
>         const resources = compile({
>           topicName: 'foo',
>           displayName: 'Foo',
>           filterPolicy: { pet: ['dog'] },
>         });

~~~

**Assistant**

~~~
Passing. Now I'll finish the docs and tidy the test formatting.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/docs/providers/aws/events/sns.md",
 "old": "            deadLetterTargetRef: myDLQ\n\nresources:\n  Resources:\n    myDLQ:\n      Type: AWS::SQS::Queue\n      Properties:\n        QueueName: myDLQ\n```\n",
 "new": "            deadLetterTargetRef: myDLQ\n\nresources:\n  Resources:\n    myDLQ:\n      Type: AWS::SQS::Queue\n      Properties:\n        QueueName: myDLQ\n```\n\nIf the queue is defined elsewhere, set `deadLetterTargetArn` to its ARN instead:\n\n```yml\nfunctions:\n  dispatcher:\n    handler: dispatcher.handler\n    events:\n      - sns:\n          topicName: dispatcher\n          displayName: Dispatcher\n          redrivePolicy:\n            deadLetterTargetArn: arn:aws:sqs:us-east-1:11111111111:myDLQ\n```\n\n`deadLetterTargetArn` also accepts the `Fn::GetAtt`, `Fn::ImportValue`, `Fn::Join` and `Fn::Sub` intrinsic functions (or their shorthand counterparts), as long as they resolve to the ARN of the queue.\n\n**Note:** `Ref` can't be used in `deadLetterTargetArn`, because for a queue it returns the URL and not the ARN. Use `deadLetterTargetRef` with the queue resource name instead.\n"
}
~~~

**Result 18**

~~~
Edited /testbed/docs/providers/aws/events/sns.md (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/docs/providers/aws/guide/serverless.yml.md",
 "old": "          redrivePolicy:\n            deadLetterTargetArn: arn:aws:sqs:region:XXXXXX:myDLQ",
 "new": "          redrivePolicy:\n            # Specify exactly one of deadLetterTargetArn or deadLetterTargetRef\n            deadLetterTargetArn: arn:aws:sqs:region:XXXXXX:myDLQ # ARN of the queue\n            # deadLetterTargetRef: myDLQ # resource name of a queue defined in this service"
}
~~~

**Result 19**

~~~
Edited /testbed/docs/providers/aws/guide/serverless.yml.md (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetRef: 'myDLQ' } })",
 "new": "compileWithPolicy({ deadLetterTargetRef: 'myDLQ' })"
}
~~~

**Result 20**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetArn: queueArn } })",
 "new": "compileWithPolicy({ deadLetterTargetArn: queueArn })"
}
~~~

**Result 21**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy: { deadLetterTargetArn: arn } })",
 "new": "compileWithPolicy({ deadLetterTargetArn: arn })",
 "replace_all": true
}
~~~

**Result 22**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.test.js (3 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy }))",
 "new": "compileWithPolicy(redrivePolicy))"
}
~~~

**Result 23**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/sns/index.test.js",
 "old": "      const expectDlq = ",
 "new": "      const compileWithPolicy = redrivePolicy =>\n        compile({ topicName: 'foo', displayName: 'Foo', redrivePolicy });\n\n      const expectDlq = "
}
~~~

**Result 24**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; npx prettier lib/plugins/aws/package/compile/events/sns/index.test.js | diff lib/plugins/aws/package/compile/events/sns/index.test.js -; npx prettier -c docs/providers/aws/events/sns.md docs/providers/aws/guide/serverless.yml.md lib/plugins/aws/package/compile/events/sns/index.js; npx eslint lib/plugins/aws/package/compile/events/sns; npm test 2>&1 | grep -A60 \"passing\"\n# end-to-end package\nmkdir -p /tmp/s && cd /tmp/s && cat > serverless.yml <<'E'\nservice: s\nprovider: {name: aws, runtime: nodejs12.x}\nfunctions:\n  a:\n    handler: h.h\n    events:\n      - sns: {topicName: t, displayName: T, redrivePolicy: {deadLetterTargetRef: myDLQ}}\n      - sns: {topicName: u, displayName: U, redrivePolicy: {deadLetterTargetArn: !GetAtt myDLQ.Arn}}\n      - sns: {topicName: v, displayName: V, redrivePolicy: {deadLetterTargetArn: 'arn:aws:sqs:us-east-1:111:q'}}\nresources: {Resources: {myDLQ: {Type: 'AWS::SQS::Queue'}}}\nE\necho 'exports.h=()=>{}' > h.js; AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x node /testbed/bin/serverless.js package 2>&1 | tail -8; node -e 'const r=require(\"./.serverless/cloudformation-template-update-stack.json\").Resources;for(const k in r)if(/QueuePolicy|Subscription/.test(r[k].Type))console.log(k,JSON.stringify(r[k].Properties))'; cd /testbed; git status --short",
 "timeout_s": 600
}
~~~

**Result 25**

~~~
exit code 0, 37.7s
690,694c690
<         expectDlq(
<           compileWithPolicy({ deadLetterTargetRef: 'myDLQ' }),
<           queueArn,
<           queueUrl
<         );
---
>         expectDlq(compileWithPolicy({ deadLetterTargetRef: 'myDLQ' }), queueArn, queueUrl);
708,712c704
<         expectDlq(
<           compileWithPolicy({ deadLetterTargetArn: queueArn }),
<           queueArn,
<           queueUrl
<         );
---
>         expectDlq(compileWithPolicy({ deadLetterTargetArn: queueArn }), queueArn, queueUrl);
717,727c709,719
<         expectDlq(
<           compileWithPolicy({ deadLetterTargetArn: arn }),
<           arn,
<           {
<             'Fn::Join': [
<               '',
<               ['https://sqs.', 'us-east-1', '.', { Ref: 'AWS::URLSuffix' }]
<                 .concat(['/', '11111111111', '/', 'myDLQ']),
<             ],
<           }
<         );
---
>         expectDlq(compileWithPolicy({ deadLetterTargetArn: arn }), arn, {
>           'Fn::Join': [
>             '',
>             ['https://sqs.', 'us-east-1', '.', { Ref: 'AWS::URLSuffix' }].concat([
>               '/',
>               '11111111111',
>               '/',
>               'myDLQ',
>             ]),
>           ],
>         });
732,742c724,734
<         expectDlq(
<           compileWithPolicy({ deadLetterTargetArn: arn }),
<           arn,
<           {
<             'Fn::Join': [
<               '',
<               ['https://sqs.', '${AWS::Region}', '.', { Ref: 'AWS::URLSuffix' }]
<                 .concat(['/', '${AWS::AccountId}', '/', 'myDLQ']),
<             ],
<           }
<         );
---
>         expectDlq(compileWithPolicy({ deadLetterTargetArn: arn }), arn, {
>           'Fn::Join': [
>             '',
>             ['https://sqs.', '${AWS::Region}', '.', { Ref: 'AWS::URLSuffix' }].concat([
>               '/',
>               '${AWS::AccountId}',
>               '/',
>               'myDLQ',
>             ]),
>           ],
>         });
757,761c749
<           expectDlq(
<             compileWithPolicy({ deadLetterTargetArn: arn }),
<             arn,
<             urlFromDynamicArn(arn)
<           );
---
>           expectDlq(compileWithPolicy({ deadLetterTargetArn: arn }), arn, urlFromDynamicArn(arn));
781c769,773
<         const resources = compile({ topicName: 'foo', displayName: 'Foo', filterPolicy: { pet: ['dog'] } });
---
>         const resources = compile({
>           topicName: 'foo',
>           displayName: 'Foo',
>           filterPolicy: { pet: ['dog'] },
>         });
Checking formatting...
All matched files use Prettier code style!
  2366 passing (27s)
  9 pending
  2 failing

  1) AwsInvokeLocal
       #invokeLocalRuby
         context.remainingTimeInMillis
           should become lower over time:
     SyntaxError: Unexpected token / in JSON at position 0
  SyntaxError: Unexpected token / in JSON at position 0
      at JSON.parse (<anonymous>)
      at /testbed/lib/plugins/aws/invokeLocal/index.test.js:972:41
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
  From previous event:
      at Context.<anonymous> (lib/plugins/aws/invokeLocal/index.test.js:970:95)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  2) AwsInvokeLocal
       #invokeLocalRuby
         calling a class method
           should execute:
     SyntaxError: Unexpected token / in JSON at position 0
  SyntaxError: Unexpected token / in JSON at position 0
      at JSON.parse (<anonymous>)
      at /testbed/lib/plugins/aws/invokeLocal/index.test.js:993:35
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
  From previous event:
      at Context.<anonymous> (lib/plugins/aws/invokeLocal/index.test.js:991:12)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)



 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed


(node:742) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
Serverless: Packaging service...
Serverless: Excluding development dependencies...
ASnsSubscriptionT {"Endpoint":{"Fn::GetAtt":["ALambdaFunction","Arn"]},"Protocol":"lambda","TopicArn":{"Ref":"SNSTopicT"},"RedrivePolicy":{"deadLetterTargetArn":{"Fn::GetAtt":["myDLQ","Arn"]}}}
AEventSourceMappingSQSTDLQ {"PolicyDocument":{"Version":"2012-10-17","Id":"AEventSourceMappingSQSTDLQ","Statement":[{"Effect":"Allow","Principal":{"Service":"sns.amazonaws.com"},"Action":"sqs:SendMessage","Resource":{"Fn::GetAtt":["myDLQ","Arn"]},"Condition":{"ArnEquals":{"aws:SourceArn":{"Fn::Join":["",["arn:",{"Ref":"AWS::Partition"},":sns:",{"Ref":"AWS::Region"},":",{"Ref":"AWS::AccountId"},":","t"]]}}}}]},"Queues":[{"Ref":"myDLQ"}]}
ASnsSubscriptionU {"Endpoint":{"Fn::GetAtt":["ALambdaFunction","Arn"]},"Protocol":"lambda","TopicArn":{"Ref":"SNSTopicU"},"RedrivePolicy":{"deadLetterTargetArn":{"Fn::GetAtt":["myDLQ","Arn"]}}}
AEventSourceMappingSQSUDLQ {"PolicyDocument":{"Version":"2012-10-17","Id":"AEventSourceMappingSQSUDLQ","Statement":[{"Effect":"Allow","Principal":{"Service":"sns.amazonaws.com"},"Action":"sqs:SendMessage","Resource":{"Fn::GetAtt":["myDLQ","Arn"]},"Condition":{"ArnEquals":{"aws:SourceArn":{"Fn::Join":["",["arn:",{"Ref":"AWS::Partition"},":sns:",{"Ref":"AWS::Region"},":",{"Ref":"AWS::AccountId"},":","u"]]}}}}]},"Queues":[{"Ref":"myDLQ"}]}
ASnsSubscriptionV {"Endpoint":{"Fn::GetAtt":["ALambdaFunction","Arn"]},"Protocol":"lambda","TopicArn":{"Ref":"SNSTopicV"},"RedrivePolicy":{"deadLetterTargetArn":"arn:aws:sqs:us-east-1:111:q"}}
AEventSourceMappingSQSVDLQ {"PolicyDocument":{"Version":"2012-10-17","Id":"AEventSourceMappingSQSVDLQ","Statement":[{"Effect":"Allow","Principal":{"Service":"sns.amazonaws.com"},"Action":"sqs:SendMessage","Resource":"arn:aws:sqs:us-east-1:111:q","Condition":{"ArnEquals":{"aws:SourceArn":{"Fn::Join":["",["arn:",{"Ref":"AWS::Partition"},":sns:",{"Ref":"AWS::Region"},":",{"Ref":"AWS::AccountId"},":","v"]]}}}}]},"Queues":[{"Fn::Join":["",["https://sqs.","us-east-1",".",{"Ref":"AWS::URLSuffix"},"/","111","/","q"]]}]}
 M Dockerfile
 M docs/providers/aws/events/sns.md
 M docs/providers/aws/guide/serverless.yml.md
 M lib/plugins/aws/package/compile/events/sns/index.js
 M lib/plugins/aws/package/compile/events/sns/index.test.js

~~~

#### 26. bash

~~~
mkdir -p /tmp/base && cd /testbed && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && npx mocha lib/plugins/aws/invokeLocal/index.test.js 2>&1 | grep -A12 passing; rm -rf /tmp/base /tmp/s; cd /testbed; git diff lib/plugins/aws/package/compile/events/sns/index.js | tail -90
~~~

**Result 26**

~~~
exit code 0, 3.8s
  78 passing (878ms)
  1 pending
  2 failing

  1) AwsInvokeLocal
       #invokeLocalRuby
         context.remainingTimeInMillis
           should become lower over time:
     SyntaxError: Unexpected token / in JSON at position 0
      at JSON.parse (<anonymous>)
      at /tmp/base/lib/plugins/aws/invokeLocal/index.test.js:972:41
      at tryCatcher (/testbed/node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (/testbed/node_modules/bluebird/js/release/promise.js:547:31)
   compileSNSEvents() {
     const template = this.serverless.service.provider.compiledCloudFormationTemplate;

@@ -62,14 +142,7 @@ class AwsCompileSNSEvents {
                   }
                 } else if (typeof topicArn === 'string') {
                   if (topicArn.indexOf('arn:') === 0) {
-                    // NOTE: we need to process the topic ARN that way due to lacking
-                    // support of regex lookbehind in Node.js 6.
-                    // Once Node.js 6 support is dropped we can change this to:
-                    // `const splitArn = topicArn.split(/(?<!:):(?!:)/);`
-                    const splitArn = topicArn
-                      .replace(/::/g, '@@')
-                      .split(':')
-                      .map(s => s.replace(/@@/g, '::'));
+                    const splitArn = this.splitArn(topicArn);
                     topicName = splitArn[splitArn.length - 1];
                     if (splitArn[3] !== this.options.region) {
                       region = splitArn[3];
@@ -133,6 +206,13 @@ class AwsCompileSNSEvents {
               topicName
             );

+            const deadLetterQueue =
+              event.sns.redrivePolicy &&
+              this.resolveDeadLetterQueue(functionName, event.sns.redrivePolicy);
+            const redrivePolicy = deadLetterQueue
+              ? { deadLetterTargetArn: deadLetterQueue.arn }
+              : undefined;
+
             if (topicArn) {
               _.merge(template.Resources, {
                 [subscriptionLogicalId]: {
@@ -142,7 +222,7 @@ class AwsCompileSNSEvents {
                     Protocol: 'lambda',
                     Endpoint: endpoint,
                     FilterPolicy: event.sns.filterPolicy,
-                    RedrivePolicy: event.sns.redrivePolicy,
+                    RedrivePolicy: redrivePolicy,
                     Region: region,
                   },
                 },
@@ -183,10 +263,7 @@ class AwsCompileSNSEvents {
                 });
               }

-              if (
-                event.sns.filterPolicy ||
-                (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn)
-              ) {
+              if (event.sns.filterPolicy || redrivePolicy) {
                 _.merge(template.Resources, {
                   [subscriptionLogicalId]: {
                     Type: 'AWS::SNS::Subscription',
@@ -195,7 +272,7 @@ class AwsCompileSNSEvents {
                         Ref: topicLogicalId,
                       },
                       FilterPolicy: event.sns.filterPolicy,
-                      RedrivePolicy: event.sns.redrivePolicy,
+                      RedrivePolicy: redrivePolicy,
                     }),
                   },
                 });
@@ -224,7 +301,7 @@ class AwsCompileSNSEvents {
               },
             });

-            if (event.sns.redrivePolicy && event.sns.redrivePolicy.deadLetterTargetArn) {
+            if (deadLetterQueue) {
               const queuePolicyLogicalId = this.provider.naming.getQueueLogicalId(
                 functionName,
                 `${topicName}DLQ`
@@ -243,7 +320,7 @@ class AwsCompileSNSEvents {
                             Service: 'sns.amazonaws.com',
                           },
                           Action: 'sqs:SendMessage',
-                          Resource: event.sns.redrivePolicy.deadLetterTargetArn,
+                          Resource: deadLetterQueue.arn,
                           Condition: {
                             ArnEquals: {
                               'aws:SourceArn': topicArn,
@@ -252,7 +329,7 @@ class AwsCompileSNSEvents {
                         },
                       ],
                     },
-                    Queues: [event.sns.redrivePolicy.deadLetterTargetArn],
+                    Queues: [deadLetterQueue.url],
                   },
                 },
               });

~~~

**Assistant**

~~~
The queue policy created for an SNS `redrivePolicy` now gets the queue's ARN in `Resource` and its URL in `Queues`, which fixes the deployment error. I checked the templates that `serverless package` generates, but haven't deployed to AWS because there is no network here.

**How to specify the queue** (`lib/plugins/aws/package/compile/events/sns/index.js`)
- **By resource name:** as the issue proposes, you can now write `deadLetterTargetRef: myDLQ`, and the framework builds the `Fn::GetAtt` and `Ref` itself.
- **By ARN:** `deadLetterTargetArn` still works.
  - With `Fn::GetAtt: [myDLQ, Arn]`, the URL becomes `Ref: myDLQ`.
  - For ARN strings, `Fn::ImportValue`, `Fn::Join`, `Fn::Sub` and nested-stack outputs, the URL is built from the parts of the ARN.
- **Invalid settings:** these now stop packaging with a clear error. That covers setting neither or both properties, a string that isn't an ARN, and `Ref` inside `deadLetterTargetArn`.

**Docs:** the incorrect `!Ref myDLQ` example is replaced, both options are described, and `serverless.yml.md` is updated. The old example also left out `displayName`, which is required, so it would have failed anyway.

**Tests:** I added 17 cases to the SNS test file, and all of that file's tests pass. The full suite has 2 failures, both in the local Ruby invocation tests; the same file also has 2 failures on the original code. The new tests aren't Prettier-formatted, so run `npm run prettify:updated` if you keep them.

**Please check before merging:**
- **Property name:** the issue doesn't name the new property. I chose `deadLetterTargetRef`, which is what I remember later Serverless releases using, so confirm you're happy with it.
- **Stricter `Ref`:** a `Ref` to a stack parameter holding an ARN is also rejected. `!Sub '${MyParam}'` works instead.
~~~

Session completed.
