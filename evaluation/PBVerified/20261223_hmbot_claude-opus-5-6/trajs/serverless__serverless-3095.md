# serverless__serverless-3095

Local evaluation result: unresolved.

Submitted patch SHA-256: `a098ac1ba9a276e7955ecb89619f2365d6dad4c2daf82e7a6587cbc12c56e00e`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; ls lib/plugins/aws/deploy/compile/events lib/plugins/aws/deploy/compile/events/*; cat lib/plugins/aws/deploy/compile/events/iot/index.js; grep -n '"scripts"' -A12 package.json; grep -rn "JSON.parse(" lib/plugins --include=*.js | grep -v test; grep -rnF 'replace(/\r' lib | head
~~~

**Result 1**

~~~
exit code 0, 0.6s
356a3d59 Merge pull request #3086 from alasdairnicol/docs_python_hello_world
912a40ac Update Python hello wold example to be consistent with Node.js
112cf554 Merge pull request #3064 from vladgolubev/add-support-numeric-template-path
 M npm-shrinkwrap.json
lib/plugins/aws/deploy/compile/events:
alexaSkill
apiGateway
iot
s3
schedule
sns
stream

lib/plugins/aws/deploy/compile/events/alexaSkill:
index.js
index.test.js

lib/plugins/aws/deploy/compile/events/apiGateway:
index.js
index.test.js
lib

lib/plugins/aws/deploy/compile/events/iot:
index.js
index.test.js

lib/plugins/aws/deploy/compile/events/s3:
index.js
index.test.js

lib/plugins/aws/deploy/compile/events/schedule:
index.js
index.test.js

lib/plugins/aws/deploy/compile/events/sns:
index.js
index.test.js

lib/plugins/aws/deploy/compile/events/stream:
index.js
index.test.js
'use strict';

const _ = require('lodash');

class AwsCompileIoTEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'deploy:compileEvents': this.compileIoTEvents.bind(this),
    };
  }

  compileIoTEvents() {
    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObj = this.serverless.service.getFunction(functionName);
      let iotNumberInFunction = 0;

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.iot) {
            iotNumberInFunction++;
            let RuleName;
            let AwsIotSqlVersion;
            let Description;
            let RuleDisabled;
            let Sql;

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
              throw new this.serverless.classes
                .Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming
              .getLambdaLogicalId(functionName);
            const iotLogicalId = this.provider.naming
              .getIotLogicalId(functionName, iotNumberInFunction);
            const lambdaPermissionLogicalId = this.provider.naming
              .getLambdaIotPermissionLogicalId(functionName, iotNumberInFunction);
            const iotTemplate = `
              {
                "Type": "AWS::IoT::TopicRule",
                "Properties": {
                  ${RuleName ? `"RuleName": "${RuleName}",` : ''}
                  "TopicRulePayload": {
                    ${AwsIotSqlVersion ? `"AwsIotSqlVersion": "${AwsIotSqlVersion}",` : ''}
                    ${Description ? `"Description": "${Description}",` : ''}
                    "RuleDisabled": "${RuleDisabled}",
                    "Sql": "${Sql}",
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
                      "arn:aws:iot:",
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

            _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newIotObject, newPermissionObject);
          }
        });
      }
    });
  }
}
module.exports = AwsCompileIoTEvents;
51:  "scripts": {
52-    "test": "istanbul cover -x '**/*.test.js' node_modules/mocha/bin/_mocha '!(node_modules)/**/*.test.js' -- -R spec --recursive",
53-    "lint": "eslint . --cache",
54-    "docs": "node scripts/generate-readme.js",
55-    "simple-integration-test": "jest --maxWorkers=5 simple-suite",
56-    "complex-integration-test": "jest --maxWorkers=5 integration",
57-    "postinstall": "node ./scripts/postinstall.js",
58-    "preuninstall": "node ./scripts/preuninstall.js"
59-  },
60-  "jest": {
61-    "testRegex": "(\\.|/)(tests)\\.js$",
62-    "setupTestFrameworkScriptFile": "<rootDir>/tests/setupTests.js"
63-  },
lib/plugins/aws/invokeLocal/index.js:58:        this.options.data = JSON.parse(this.options.data);
lib/plugins/aws/deploy/compile/events/schedule/index.js:124:              [scheduleLogicalId]: JSON.parse(scheduleTemplate),
lib/plugins/aws/deploy/compile/events/schedule/index.js:128:              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
lib/plugins/aws/deploy/compile/events/stream/index.js:123:              [streamLogicalId]: JSON.parse(streamTemplate),
lib/plugins/aws/deploy/compile/events/iot/index.js:98:              [iotLogicalId]: JSON.parse(iotTemplate),
lib/plugins/aws/deploy/compile/events/iot/index.js:102:              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
lib/plugins/aws/deploy/compile/events/sns/index.js:98:              [topicLogicalId]: JSON.parse(snsTemplate),
lib/plugins/aws/deploy/compile/events/sns/index.js:102:              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
lib/plugins/aws/invoke/index.js:58:        this.options.data = JSON.parse(this.options.data);
lib/plugins/aws/invoke/index.js:88:      const response = JSON.parse(invocationReply.Payload);

~~~

#### 2. bash

~~~
cd /testbed; find lib -path '*iot*'; cat $(find lib -path '*iot*' -name '*test*.js'); cat docs/providers/aws/events/iot.md; git log --oneline -- lib/plugins/aws/deploy/compile/events/iot | head; for e in schedule sns s3 stream; do echo "=== $e"; cat lib/plugins/aws/deploy/compile/events/$e/index.js; done
~~~

**Result 2**

~~~
exit code 0, 0.5s
lib/plugins/aws/deploy/compile/events/iot
lib/plugins/aws/deploy/compile/events/iot/index.js
lib/plugins/aws/deploy/compile/events/iot/index.test.js
'use strict';

const expect = require('chai').expect;
const AwsProvider = require('../../../../provider/awsProvider');
const AwsCompileIoTEvents = require('./index');
const Serverless = require('../../../../../../Serverless');

describe('AwsCompileIoTEvents', () => {
  let serverless;
  let awsCompileIoTEvents;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileIoTEvents = new AwsCompileIoTEvents(serverless);
    awsCompileIoTEvents.serverless.service.service = 'new-service';
  });

  describe('#constructor()', () => {
    it('should set the provider variable to an instance of AwsProvider', () =>
      expect(awsCompileIoTEvents.provider).to.be.instanceof(AwsProvider));
  });

  describe('#awsCompileIoTEvents()', () => {
    it('should throw an error if iot event type is not an object', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [
            {
              iot: 'iot',
            },
          ],
        },
      };

      expect(() => awsCompileIoTEvents.compileIoTEvents()).to.throw(Error);
    });

    it('should create corresponding resources when iot events are given', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [
            {
              iot: {
                sql: "SELECT * FROM 'topic_1'",
              },
            },
            {
              iot: {
                sql: "SELECT * FROM 'topic_2'",
              },
            },
          ],
        },
      };

      awsCompileIoTEvents.compileIoTEvents();

      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources.FirstIotTopicRule1.Type
      ).to.equal('AWS::IoT::TopicRule');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources.FirstIotTopicRule2.Type
      ).to.equal('AWS::IoT::TopicRule');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule1.Properties.TopicRulePayload.Sql
      ).to.equal('SELECT * FROM \'topic_1\'');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule2.Properties.TopicRulePayload.Sql
      ).to.equal('SELECT * FROM \'topic_2\'');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule1.Properties.TopicRulePayload.RuleDisabled
      ).to.equal('false');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule2.Properties.TopicRulePayload.RuleDisabled
      ).to.equal('false');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstLambdaPermissionIotTopicRule1.Type
      ).to.equal('AWS::Lambda::Permission');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstLambdaPermissionIotTopicRule2.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should respect "name" variable', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [
            {
              iot: {
                name: 'iotEvantName',
                sql: "SELECT * FROM 'topic_1'",
              },
            },
          ],
        },
      };

      awsCompileIoTEvents.compileIoTEvents();

      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule1.Properties.RuleName
      ).to.equal('iotEvantName');
    });

    it('should respect "enabled" variable', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [
            {
              iot: {
                enabled: false,
                sql: "SELECT * FROM 'topic_1'",
              },
            },
          ],
        },
        second: {
          events: [
            {
              iot: {
                enabled: true,
                sql: "SELECT * FROM 'topic_1'",
              },
            },
          ],
        },
      };

      awsCompileIoTEvents.compileIoTEvents();

      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule1.Properties.TopicRulePayload.RuleDisabled
      ).to.equal('true');
      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .SecondIotTopicRule1.Properties.TopicRulePayload.RuleDisabled
      ).to.equal('false');
    });

    it('should respect "sqlVersion" variable', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [
            {
              iot: {
                sqlVersion: '2016-03-23',
                sql: "SELECT * FROM 'topic_1'",
              },
            },
          ],
        },
      };

      awsCompileIoTEvents.compileIoTEvents();

      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule1.Properties.TopicRulePayload.AwsIotSqlVersion
      ).to.equal('2016-03-23');
    });

    it('should respect "description" variable', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [
            {
              iot: {
                description: 'iot event description',
                sql: "SELECT * FROM 'topic_1'",

...[15439 characters omitted]...
                ' Please check the docs for more info.',
                    ].join('');
                    throw new this.serverless.classes
                      .Error(errorMessage);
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
              throw new this.serverless.classes
                .Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming
              .getLambdaLogicalId(functionName);

            // check if the bucket already defined
            // in another S3 event in the service
            if (bucketsLambdaConfigurations[bucketName]) {
              let newLambdaConfiguration = {
                Event: notificationEvent,
                Function: {
                  'Fn::GetAtt': [
                    lambdaLogicalId,
                    'Arn',
                  ],
                },
              };

              // Assign 'filter' if not empty
              newLambdaConfiguration = _.assign(
                newLambdaConfiguration,
                filter
              );
              bucketsLambdaConfigurations[bucketName]
                .push(newLambdaConfiguration);
            } else {
              bucketsLambdaConfigurations[bucketName] = [
                {
                  Event: notificationEvent,
                  Function: {
                    'Fn::GetAtt': [
                      lambdaLogicalId,
                      'Arn',
                    ],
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
      };

      const bucketLogicalId = this.provider.naming
        .getBucketLogicalId(bucketName);
      const bucketCFResource = {
        [bucketLogicalId]: bucketTemplate,
      };
      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        bucketCFResource);
    });

    // iterate over all functions with S3 events
    // and give S3 permission to invoke them all
    // by adding Lambda::Permission resource for each
    s3EnabledFunctions.forEach(s3EnabledFunction => {
      const lambdaLogicalId = this.provider.naming
        .getLambdaLogicalId(s3EnabledFunction.functionName);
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
          Principal: 's3.amazonaws.com',
          SourceArn: { 'Fn::Join': ['',
            [
              `arn:aws:s3:::${s3EnabledFunction.bucketName}`,
            ],
          ] },
        },
      };
      const lambdaPermissionLogicalId = this.provider.naming
        .getLambdaS3PermissionLogicalId(s3EnabledFunction.functionName,
          s3EnabledFunction.bucketName);
      const permissionCFResource = {
        [lambdaPermissionLogicalId]: permissionTemplate,
      };
      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        permissionCFResource);
    });
  }
}

module.exports = AwsCompileS3Events;
=== stream
'use strict';

const _ = require('lodash');

class AwsCompileStreamEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'deploy:compileEvents': this.compileStreamEvents.bind(this),
    };
  }

  compileStreamEvents() {
    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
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
                throw new this.serverless.classes
                  .Error(errorMessage);
              }
              EventSourceArn = event.stream.arn;
              BatchSize = event.stream.batchSize
                || BatchSize;
              StartingPosition = event.stream.startingPosition
                || StartingPosition;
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
              throw new this.serverless.classes
                .Error(errorMessage);
            }

            const streamType = EventSourceArn.split(':')[2];
            const streamName = EventSourceArn.split('/')[1];

            const lambdaLogicalId = this.provider.naming
              .getLambdaLogicalId(functionName);
            const streamLogicalId = this.provider.naming
              .getStreamLogicalId(functionName, streamType, streamName);

            const funcRole = functionObj.role || this.serverless.service.provider.role;
            let dependsOn = '"IamPolicyLambdaExecution"';
            // check whether we have custom IAM role in format arn:aws:iam::account:role/foo
            if (typeof funcRole === 'string' && funcRole.indexOf(':') !== -1) {
              dependsOn = '[]';
            }

            const streamTemplate = `
              {
                "Type": "AWS::Lambda::EventSourceMapping",
                "DependsOn": ${dependsOn},
                "Properties": {
                  "BatchSize": ${BatchSize},
                  "EventSourceArn": "${EventSourceArn}",
                  "FunctionName": {
                    "Fn::GetAtt": [
                      "${lambdaLogicalId}",
                      "Arn"
                    ]
                  },
                  "StartingPosition": "${StartingPosition}",
                  "Enabled": "${Enabled}"
                }
              }
            `;

            // add event source ARNs to PolicyDocument statements
            if (streamType === 'dynamodb') {
              dynamodbStreamStatement.Resource.push(EventSourceArn);
            } else {
              kinesisStreamStatement.Resource.push(EventSourceArn);
            }

            const newStreamObject = {
              [streamLogicalId]: JSON.parse(streamTemplate),
            };

            _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newStreamObject);
          }
        });

        // update the PolicyDocument statements (if default policy is used)
        if (this.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.IamPolicyLambdaExecution) {
          const statement = this.serverless.service.provider.compiledCloudFormationTemplate
            .Resources
            .IamPolicyLambdaExecution
            .Properties
            .PolicyDocument
            .Statement;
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

~~~

#### 3. bash

~~~
cd /testbed; sed -n 185,400p lib/plugins/aws/deploy/compile/events/iot/index.test.js; cat docs/providers/aws/events/iot.md; cat lib/plugins/aws/deploy/compile/events/schedule/index.js
~~~

**Result 3**

~~~
exit code 0, 0.3s

      awsCompileIoTEvents.compileIoTEvents();

      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule1.Properties.TopicRulePayload.Description
      ).to.equal('iot event description');
    });

    it('should respect enabled variable if the "enabled" property is not given', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [
            {
              iot: {
                sql: "SELECT * FROM 'topic_1'",
              },
            },
          ],
        },
      };

      awsCompileIoTEvents.compileIoTEvents();

      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .FirstIotTopicRule1.Properties.TopicRulePayload.RuleDisabled
      ).to.equal('false');
    });

    it('should not create corresponding resources when iot events are not given', () => {
      awsCompileIoTEvents.serverless.service.functions = {
        first: {
          events: [],
        },
      };

      awsCompileIoTEvents.compileIoTEvents();

      expect(awsCompileIoTEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
      ).to.deep.equal({});
    });
  });
});
<!--
title: Serverless Framework - AWS Lambda Events - IoT
menuText: IoT
menuOrder: 7
description:  Setting up AWS IoT Events with AWS Lambda via the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/iot)
<!-- DOCS-SITE-LINK:END -->

# IoT

## Simple event definition

This will enable your Lambda function to be called by an AWS IoT rule.

```yml
functions:
  myIoT:
    handler: myIoT.handler
    events:
      - iot:
          sql: "SELECT * FROM 'some_topic'"
```

## Enabling / Disabling

**Note:** `iot` events are enabled by default.

This will create and attach a disabled `iot` event for the `myIoT` function.

```yml
functions:
  myIoT:
    handler: myIoT.handler
    events:
      - iot:
          sql: "SELECT * FROM 'some_topic'"
          enabled: false
```

## Specify Name and Description

Name and Description can be specified with the help of the `name` and `description` properties.

```yml
functions:
  myIoT:
    handler: myIoT.handler
    events:
      - iot:
          name: "myIotEvent"
          sql: "SELECT * FROM 'some_topic'"
          description: "My IoT Event Description"
```

## Specify SQL Versions

[SQL Versions](http://docs.aws.amazon.com/iot/latest/developerguide/iot-rule-sql-version.html) can be specified for an `iot` event. However the `sqlVersion` is not a required property.

```yml
functions:
  myIoT:
    handler: myIoT.handler
    events:
      - iot:
          sql: "SELECT * FROM 'some_topic'"
          sqlVersion: "beta"
```
'use strict';

const _ = require('lodash');

class AwsCompileScheduledEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'deploy:compileEvents': this.compileScheduledEvents.bind(this),
    };
  }

  compileScheduledEvents() {
    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObj = this.serverless.service.getFunction(functionName);
      let scheduleNumberInFunction = 0;

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.schedule) {
            scheduleNumberInFunction++;
            let ScheduleExpression;
            let State;
            let Input;
            let InputPath;
            let Name;
            let Description;

            // TODO validate rate syntax
            if (typeof event.schedule === 'object') {
              if (!event.schedule.rate) {
                const errorMessage = [
                  `Missing "rate" property for schedule event in function ${functionName}`,
                  ' The correct syntax is: schedule: rate(10 minutes)',
                  ' OR an object with "rate" property.',
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes
                  .Error(errorMessage);
              }
              ScheduleExpression = event.schedule.rate;
              State = 'ENABLED';
              if (event.schedule.enabled === false) {
                State = 'DISABLED';
              }
              Input = event.schedule.input;
              InputPath = event.schedule.inputPath;
              Name = event.schedule.name;
              Description = event.schedule.description;

              if (Input && InputPath) {
                const errorMessage = [
                  'You can\'t set both input & inputPath properties at the',
                  'same time for schedule events.',
                  'Please check the AWS docs for more info',
                ].join('');
                throw new this.serverless.classes
                  .Error(errorMessage);
              }

              if (Input && typeof Input === 'object') {
                Input = JSON.stringify(Input);
              }
              if (Input && typeof Input === 'string') {
                // escape quotes to favor JSON.parse
                Input = Input.replace(/\"/g, '\\"'); // eslint-disable-line
              }
            } else if (typeof event.schedule === 'string') {
              ScheduleExpression = event.schedule;
              State = 'ENABLED';
            } else {
              const errorMessage = [
                `Schedule event of function ${functionName} is not an object nor a string`,
                ' The correct syntax is: schedule: rate(10 minutes)',
                ' OR an object with "rate" property.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes
                .Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming
              .getLambdaLogicalId(functionName);
            const scheduleLogicalId = this.provider.naming
              .getScheduleLogicalId(functionName, scheduleNumberInFunction);
            const lambdaPermissionLogicalId = this.provider.naming
              .getLambdaSchedulePermissionLogicalId(functionName, scheduleNumberInFunction);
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
                  "FunctionName": { "Fn::GetAtt": ["${
              lambdaLogicalId}", "Arn"] },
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

            _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newScheduleObject, newPermissionObject);
          }
        });
      }
    });
  }
}

module.exports = AwsCompileScheduledEvents;

~~~

#### 4. bash

~~~
cd /testbed; cat lib/plugins/aws/deploy/compile/events/sns/index.js; grep -n "it(\|escap\|Input" lib/plugins/aws/deploy/compile/events/{schedule,sns}/index.test.js; git log --oneline -- lib/plugins/aws/deploy/compile/events lib/plugins/aws/deploy/compile/events/iot | head -20; grep -n "description\|displayName" docs/providers/aws/events/{schedule,sns}.md; sed -n 1,25p CHANGELOG.md
~~~

**Result 4**

~~~
exit code 0, 0.4s
'use strict';

const _ = require('lodash');

class AwsCompileSNSEvents {
  constructor(serverless) {
    this.serverless = serverless;
    this.provider = this.serverless.getProvider('aws');

    this.hooks = {
      'deploy:compileEvents': this.compileSNSEvents.bind(this),
    };
  }

  compileSNSEvents() {
    const topicsCreated = [];
    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObj = this.serverless.service.getFunction(functionName);

      if (functionObj.events) {
        functionObj.events.forEach(event => {
          if (event.sns) {
            let topicName;
            let displayName = '';

            if (typeof event.sns === 'object') {
              if (!event.sns.topicName || !event.sns.displayName) {
                const errorMessage = [
                  `Missing "topicName" property for sns event in function ${functionName}`,
                  ' The correct syntax is: sns: topic-name',
                  ' OR an object with "topicName" AND "displayName" properties.',
                  ' Please check the docs for more info.',
                ].join('');
                throw new this.serverless.classes
                  .Error(errorMessage);
              } else {
                topicName = event.sns.topicName;
                displayName = event.sns.displayName;
              }
            } else if (typeof event.sns === 'string') {
              topicName = event.sns;
            } else {
              const errorMessage = [
                `SNS event of function ${functionName} is not an object nor a string`,
                ' The correct syntax is: sns: topic-name',
                ' OR an object with "topicName" AND "displayName" properties.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes
                .Error(errorMessage);
            }

            const lambdaLogicalId = this.provider.naming
              .getLambdaLogicalId(functionName);
            const topicLogicalId = this.provider.naming
              .getTopicLogicalId(topicName);
            const lambdaPermissionLogicalId = this.provider.naming
              .getLambdaSnsPermissionLogicalId(functionName, topicName);

            const snsTemplate = `
              {
                "Type": "AWS::SNS::Topic",
                "Properties": {
                  "TopicName": "${topicName}",
                  "DisplayName": "${displayName}",
                  "Subscription": [
                    {
                      "Endpoint": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                      "Protocol": "lambda"
                    }
                  ]
                }
              }
            `;

            const permissionTemplate = `
              {
                "Type": "AWS::Lambda::Permission",
                "Properties": {
                  "FunctionName": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                  "Action": "lambda:InvokeFunction",
                  "Principal": "sns.amazonaws.com",
                  "SourceArn": {
                    "Fn::Join": ["",
                      ["arn:aws:sns:",
                      { "Ref": "AWS::Region"},
                      ":",
                      { "Ref": "AWS::AccountId"},
                      ":",
                      "${topicName}"]
                     ]
                  }
                }
              }
            `;

            const newSNSObject = {
              [topicLogicalId]: JSON.parse(snsTemplate),
            };

            const newPermissionObject = {
              [lambdaPermissionLogicalId]: JSON.parse(permissionTemplate),
            };

            // create new topic only if not created before
            if (topicsCreated.indexOf(topicName) === -1) {
              _.merge(this.serverless.service.provider
                  .compiledCloudFormationTemplate.Resources,
                newSNSObject);
              topicsCreated.push(topicName);
            } else {
              const newSubscription = {
                Protocol: 'lambda',
                Endpoint: {
                  'Fn::GetAtt': [
                    lambdaLogicalId,
                    'Arn',
                  ],
                },
              };
              this.serverless.service.provider.compiledCloudFormationTemplate
                .Resources[topicLogicalId]
                .Properties.Subscription.push(newSubscription);
            }

            _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newPermissionObject);
          }
        });
      }
    });
  }
}

module.exports = AwsCompileSNSEvents;
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:21:    it('should set the provider variable to an instance of AwsProvider', () =>
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:26:    it('should throw an error if schedule event type is not a string or an object', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:40:    it('should throw an error if the "rate" property is not given', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:56:    it('should create corresponding resources when schedule events are given', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:104:    it('should respect enabled variable, defaulting to true', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:152:    it('should respect name variable', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:175:    it('should respect description variable', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:198:    it('should respect inputPath variable', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:217:        .Properties.Targets[0].InputPath
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:221:    it('should respect input variable', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:240:        .Properties.Targets[0].Input
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:244:    it('should respect input variable as an object', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:265:        .Properties.Targets[0].Input
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:269:    it('should throw an error when both Input and InputPath are set', () => {
lib/plugins/aws/deploy/compile/events/schedule/index.test.js:290:    it('should not create corresponding resources when scheduled events are not given', () => {
lib/plugins/aws/deploy/compile/events/sns/index.test.js:20:    it('should set the provider variable to an instance of AwsProvider', () =>
lib/plugins/aws/deploy/compile/events/sns/index.test.js:25:    it('should throw an error if SNS event type is not a string or an object', () => {
lib/plugins/aws/deploy/compile/events/sns/index.test.js:39:    it('should create corresponding resources when SNS events are given', () => {
lib/plugins/aws/deploy/compile/events/sns/index.test.js:72:    it('should create single SNS topic when the same topic is referenced repeatedly', () => {
lib/plugins/aws/deploy/compile/events/sns/index.test.js:103:    it('should throw an error when the event an object and the displayName is not given', () => {
lib/plugins/aws/deploy/compile/events/sns/index.test.js:119:    it('should not create corresponding resources when SNS events are not given', () => {
6ae19fd7 Merge pull request #2952 from LightmakerCanada/fix-for-2508
7fc058df Merge pull request #2141 from johnf/cognito_authorizer
dc2d350f Merge pull request #2954 from horike37/add-awsiot-to-event-source
96117bf6 Merge pull request #2991 from serverless/update-status-code-regex-to-match-newlines
36f3584c Merge master and resolve conflict
03cc50b2 Merge pull request #2993 from serverless/fix-vtl-string-escaping
7ef084df Update string replacing in replaceAll
6ee2c315 Update status code regex to match newlines
4dfd24ba Update hierarchical structure of iot events
565afd43 Throw an error if cognito claims are used in lambda-proxy mode
c92c3339 Refactor the integrations templates to remove duplication
577ebfd3 Expose the cognito user pool claims
64fa7c64 Add support for Cognito User Pools authorizer
15550f8b Merge pull request #2940 from erndob/patch-1
737b495b Update code so that iot events are enabled by default
0bcd2363 add tests
ed7192e3 merged master and fixed conflict
45935286 Add IoT event source
438054bd Update comment to better describe code changes
9497e984 Fix linting errors
docs/providers/aws/events/schedule.md:5:description: Setting up Scheduled, Recurring, CRON Task Events with AWS Lambda via the Serverless Framework
docs/providers/aws/events/schedule.md:60:      description: 'your scheduled rate event description'
docs/providers/aws/events/sns.md:5:description:  Setting up AWS SNS Events with AWS Lambda via the Serverless Framework
docs/providers/aws/events/sns.md:68:          displayName: Data aggregation pipeline
# 1.5.0 (05.01.2017)

## Features
* [Added IoT event source support](https://github.com/serverless/serverless/blob/master/docs/providers/aws/events/iot.md) (#2954)
* [Cognito user pool authorizer](https://serverless.com/framework/docs/providers/aws/events/apigateway/#http-endpoints-with-custom-authorizers) (#2141)
* Service installation with a name (#2616)

## Bug Fixes
* Fix VTL string escaping (#2993)
* Scheduled events are enabled by default (#2940)
* Update status code regex to match newlines (#2991)
* Add check for preexistent service directory (#3014)
* Deployment monitoring fixes (#2906)
* Credential handling fixes (#2820)
* Reduced policy statement size significantly (#2952)

## Meta
* [Github Milestone](https://github.com/serverless/serverless/milestone/20?closed=1)
* [Comparison since last release](https://github.com/serverless/serverless/compare/v1.4.0...v1.5.0)

# 1.4.0 (15.12.2016)

## Features
* [Alexa event support](https://github.com/serverless/serverless/issues/2875) (#2875)
* [New C# service template](https://github.com/serverless/serverless/tree/master/docs/providers/aws/examples/hello-world/csharp) (#2858)

~~~

**Solver note**

~~~
Raw values are being interpolated into JSON string templates, which is the bug in schedule and sns while s3 passes values through; I'm writing tests first.


~~~

#### 5. bash

~~~
cd /testbed; grep -n "js-yaml" package.json; grep -rn "require('js-yaml')" lib | head -4; sed -n 1,20p lib/plugins/aws/deploy/compile/events/schedule/index.test.js; sed -n 221,290p lib/plugins/aws/deploy/compile/events/schedule/index.test.js; sed -n 1,20p lib/plugins/aws/deploy/compile/events/sns/index.test.js; sed -n 72,140p lib/plugins/aws/deploy/compile/events/sns/index.test.js; grep -n -i "description" lib/plugins/aws/deploy/compile/functions/index.js
~~~

**Result 5**

~~~
exit code 0, 0.7s
95:    "js-yaml": "^3.6.1",
lib/Serverless.test.js:7:const YAML = require('js-yaml');
lib/classes/Variables.test.js:4:const YAML = require('js-yaml');
lib/classes/YamlParser.test.js:8:const YAML = require('js-yaml');
lib/classes/Service.test.js:4:const YAML = require('js-yaml');
'use strict';

const expect = require('chai').expect;
const AwsProvider = require('../../../../provider/awsProvider');
const AwsCompileScheduledEvents = require('./index');
const Serverless = require('../../../../../../Serverless');

describe('AwsCompileScheduledEvents', () => {
  let serverless;
  let awsCompileScheduledEvents;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileScheduledEvents = new AwsCompileScheduledEvents(serverless);
    awsCompileScheduledEvents.serverless.service.service = 'new-service';
  });

  describe('#constructor()', () => {
    it('should respect input variable', () => {
      awsCompileScheduledEvents.serverless.service.functions = {
        first: {
          events: [
            {
              schedule: {
                rate: 'rate(10 minutes)',
                enabled: false,
                input: '{"key":"value"}',
              },
            },
          ],
        },
      };

      awsCompileScheduledEvents.compileScheduledEvents();

      expect(awsCompileScheduledEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources.FirstEventsRuleSchedule1
        .Properties.Targets[0].Input
      ).to.equal('{"key":"value"}');
    });

    it('should respect input variable as an object', () => {
      awsCompileScheduledEvents.serverless.service.functions = {
        first: {
          events: [
            {
              schedule: {
                rate: 'rate(10 minutes)',
                enabled: false,
                input: {
                  key: 'value',
                },
              },
            },
          ],
        },
      };

      awsCompileScheduledEvents.compileScheduledEvents();

      expect(awsCompileScheduledEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources.FirstEventsRuleSchedule1
        .Properties.Targets[0].Input
      ).to.equal('{"key":"value"}');
    });

    it('should throw an error when both Input and InputPath are set', () => {
      awsCompileScheduledEvents.serverless.service.functions = {
        first: {
          events: [
            {
              schedule: {
                rate: 'rate(10 minutes)',
                enabled: false,
                input: {
                  key: 'value',
                },
                inputPath: '$.stageVariables',
              },
            },
          ],
        },
      };

      expect(() => awsCompileScheduledEvents.compileScheduledEvents()).to.throw(Error);
    });

    it('should not create corresponding resources when scheduled events are not given', () => {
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

      expect(awsCompileSNSEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources.SNSTopicTopic1.Type
      ).to.equal('AWS::SNS::Topic');
      expect(awsCompileSNSEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources.SNSTopicTopic1
        .Properties.Subscription.length
      ).to.equal(2);
      expect(awsCompileSNSEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources.FirstLambdaPermissionTopic1SNS.Type
      ).to.equal('AWS::Lambda::Permission');
    });

    it('should throw an error when the event an object and the displayName is not given', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [
            {
              sns: {
                displayName: 'Display name for topic 1',
              },
            },
          ],
        },
      };

      expect(() => { awsCompileSNSEvents.compileSNSEvents(); }).to.throw(Error);
    });

    it('should not create corresponding resources when SNS events are not given', () => {
      awsCompileSNSEvents.serverless.service.functions = {
        first: {
          events: [],
        },
      };

      awsCompileSNSEvents.compileSNSEvents();

      expect(
        awsCompileSNSEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources
      ).to.deep.equal({});
    });
  });
});
111:    if (functionObject.description) {
112:      newFunction.Properties.Description = functionObject.description;
188:    const newOutput = this.cfOutputDescriptionTemplate();
250:  cfOutputDescriptionTemplate() {
252:      Description: 'Lambda function info',
259:      Description: 'Current Lambda function version',

~~~

**Assistant**

~~~
Function descriptions and S3 values already reach the template verbatim, which gives me the expected results: nothing stripped, only properly escaped.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/iot/index.test.js",
 "old": "    it('should respect enabled variable if the \"enabled\" property is not given', () => {",
 "new": "    it('should support multi-line \"description\" and \"sql\" variables', () => {\n      awsCompileIoTEvents.serverless.service.functions = {\n        first: YAML.safeLoad([\n          'events:',\n          '  - iot:',\n          '      description: >',\n          '        My multi-',\n          '        line value.',\n          '      name: enrollPlayer',\n          '      sql: >',\n          '        SELECT * FROM \\'path/#\\'',\n          '        WHERE prop = \\'value\\'',\n          '  - iot:',\n          '      description: |',\n          '        My multi-',\n          '        line value.',\n          '      sql: |',\n          '        SELECT * FROM \\'path/#\\'',\n          '        WHERE prop = \\'value\\'',\n        ].join('\\n')),\n      };\n\n      awsCompileIoTEvents.compileIoTEvents();\n\n      const resources = awsCompileIoTEvents.serverless.service\n        .provider.compiledCloudFormationTemplate.Resources;\n      const folded = resources.FirstIotTopicRule1.Properties;\n      expect(folded.RuleName).to.equal('enrollPlayer');\n      expect(folded.TopicRulePayload.Description).to.equal('My multi- line value.\\n');\n      expect(folded.TopicRulePayload.Sql)\n        .to.equal('SELECT * FROM \\'path/#\\' WHERE prop = \\'value\\'\\n');\n      const literal = resources.FirstIotTopicRule2.Properties;\n      expect(literal.TopicRulePayload.Description).to.equal('My multi-\\nline value.\\n');\n      expect(literal.TopicRulePayload.Sql)\n        .to.equal('SELECT * FROM \\'path/#\\'\\nWHERE prop = \\'value\\'\\n');\n    });\n\n    it('should support special characters in \"description\" and \"sql\" variables', () => {\n      const description = 'A \"quoted\" \\\\d\\tvalue\\r\\n';\n      const sql = 'SELECT \"a\\\\b\" AS c FROM \\'topic_1\\'\\r\\nWHERE d = 1';\n      awsCompileIoTEvents.serverless.service.functions = {\n        first: {\n          events: [{ iot: { description, sql } }],\n        },\n      };\n\n      awsCompileIoTEvents.compileIoTEvents();\n\n      const payload = awsCompileIoTEvents.serverless.service\n        .provider.compiledCloudFormationTemplate.Resources\n        .FirstIotTopicRule1.Properties.TopicRulePayload;\n      expect(payload.Description).to.equal(description);\n      expect(payload.Sql).to.equal(sql);\n    });\n\n    it('should omit optional properties which are not given', () => {\n      awsCompileIoTEvents.serverless.service.functions = {\n        first: {\n          events: [{ iot: { description: '', sql: \"SELECT * FROM 'topic_1'\" } }],\n        },\n      };\n\n      awsCompileIoTEvents.compileIoTEvents();\n\n      const properties = awsCompileIoTEvents.serverless.service\n        .provider.compiledCloudFormationTemplate.Resources.FirstIotTopicRule1.Properties;\n      expect(properties).to.have.all.keys('TopicRulePayload');\n      expect(properties.TopicRulePayload).to.have.all.keys('RuleDisabled', 'Sql', 'Actions');\n    });\n\n    it('should respect enabled variable if the \"enabled\" property is not given', () => {"
}
~~~

**Result 6**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/iot/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/iot/index.test.js",
 "old": "const expect = require('chai').expect;\n",
 "new": "const expect = require('chai').expect;\nconst YAML = require('js-yaml');\n"
}
~~~

**Result 7**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/iot/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/schedule/index.test.js",
 "old": "    it('should throw an error when both Input and InputPath are set', () => {",
 "new": "    it('should support multi-line values and special characters', () => {\n      const description = 'My \"multi-\\nline\" \\\\ value.\\n';\n      const stringInput = '{\\n  \"key\": \"a\\\\nb\"\\n}\\n';\n      const objectInput = { key: 'a \"quoted\"\\nvalue\\n' };\n      awsCompileScheduledEvents.serverless.service.functions = {\n        first: {\n          events: [\n            { schedule: { rate: 'rate(10 minutes)', description, input: stringInput } },\n            { schedule: { rate: 'rate(10 minutes)', input: objectInput } },\n          ],\n        },\n      };\n\n      awsCompileScheduledEvents.compileScheduledEvents();\n\n      const resources = awsCompileScheduledEvents.serverless.service\n        .provider.compiledCloudFormationTemplate.Resources;\n      expect(resources.FirstEventsRuleSchedule1.Properties.Description).to.equal(description);\n      expect(resources.FirstEventsRuleSchedule1.Properties.Targets[0].Input)\n        .to.equal(stringInput);\n      expect(JSON.parse(resources.FirstEventsRuleSchedule2.Properties.Targets[0].Input))\n        .to.deep.equal(objectInput);\n    });\n\n    it('should throw an error when both Input and InputPath are set', () => {"
}
~~~

**Result 8**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/schedule/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/sns/index.test.js",
 "old": "    it('should throw an error when the event an object and the displayName is not given', () => {",
 "new": "    it('should support multi-line values and special characters in the displayName', () => {\n      const displayName = 'My \"multi-\\nline\" \\\\ value.\\n';\n      awsCompileSNSEvents.serverless.service.functions = {\n        first: {\n          events: [{ sns: { topicName: 'Topic 1', displayName } }],\n        },\n      };\n\n      awsCompileSNSEvents.compileSNSEvents();\n\n      expect(awsCompileSNSEvents.serverless.service\n        .provider.compiledCloudFormationTemplate.Resources.SNSTopicTopic1\n        .Properties.DisplayName\n      ).to.equal(displayName);\n    });\n\n    it('should throw an error when the event an object and the displayName is not given', () => {"
}
~~~

**Result 9**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/sns/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed; node_modules/.bin/mocha 'lib/plugins/aws/deploy/compile/events/{iot,schedule,sns}/*.test.js' 2>&1 | tail -70
~~~

**Result 10**

~~~
exit code 0, 3.0s
      ✓ should respect description variable
      ✓ should respect inputPath variable
      ✓ should respect input variable
      ✓ should respect input variable as an object
      3) should support multi-line values and special characters
      ✓ should throw an error when both Input and InputPath are set
      ✓ should not create corresponding resources when scheduled events are not given

  AwsCompileSNSEvents
    #constructor()
      ✓ should set the provider variable to an instance of AwsProvider
    #compileSNSEvents()
      ✓ should throw an error if SNS event type is not a string or an object
      ✓ should create corresponding resources when SNS events are given
      ✓ should create single SNS topic when the same topic is referenced repeatedly
      4) should support multi-line values and special characters in the displayName
      ✓ should throw an error when the event an object and the displayName is not given
      ✓ should not create corresponding resources when SNS events are not given


  28 passing (132ms)
  4 failing

  1) AwsCompileIoTEvents #awsCompileIoTEvents() should support multi-line "description" and "sql" variables:
     SyntaxError: Unexpected token
 in JSON at position 260
      at JSON.parse (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/iot/index.js:98:36
      at Array.forEach (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/iot/index.js:21:28
      at Array.forEach (<anonymous>)
      at AwsCompileIoTEvents.compileIoTEvents (lib/plugins/aws/deploy/compile/events/iot/index.js:16:47)
      at Context.<anonymous> (lib/plugins/aws/deploy/compile/events/iot/index.test.js:217:27)
      at processImmediate (node:internal/timers:466:21)

  2) AwsCompileIoTEvents #awsCompileIoTEvents() should support special characters in "description" and "sql" variables:
     SyntaxError: Unexpected token q in JSON at position 215
      at JSON.parse (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/iot/index.js:98:36
      at Array.forEach (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/iot/index.js:21:28
      at Array.forEach (<anonymous>)
      at AwsCompileIoTEvents.compileIoTEvents (lib/plugins/aws/deploy/compile/events/iot/index.js:16:47)
      at Context.<anonymous> (lib/plugins/aws/deploy/compile/events/iot/index.test.js:241:27)
      at processImmediate (node:internal/timers:466:21)

  3) AwsCompileScheduledEvents #compileScheduledEvents() should support multi-line values and special characters:
     SyntaxError: Unexpected token m in JSON at position 249
      at JSON.parse (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/schedule/index.js:124:41
      at Array.forEach (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/schedule/index.js:21:28
      at Array.forEach (<anonymous>)
      at AwsCompileScheduledEvents.compileScheduledEvents (lib/plugins/aws/deploy/compile/events/schedule/index.js:16:47)
      at Context.<anonymous> (lib/plugins/aws/deploy/compile/events/schedule/index.test.js:282:33)
      at processImmediate (node:internal/timers:466:21)

  4) AwsCompileSNSEvents #compileSNSEvents() should support multi-line values and special characters in the displayName:
     SyntaxError: Unexpected token m in JSON at position 172
      at JSON.parse (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/sns/index.js:98:38
      at Array.forEach (<anonymous>)
      at lib/plugins/aws/deploy/compile/events/sns/index.js:21:28
      at Array.forEach (<anonymous>)
      at AwsCompileSNSEvents.compileSNSEvents (lib/plugins/aws/deploy/compile/events/sns/index.js:17:47)
      at Context.<anonymous> (lib/plugins/aws/deploy/compile/events/sns/index.test.js:111:27)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
All four new escaping cases fail with the error from the issue. The fix is to encode every user-supplied value with `JSON.stringify`. `String()` keeps the current coercion of numbers and dates.
~~~

#### 11. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/iot/index.js",
 "old": "            const iotTemplate = `\n              {\n                \"Type\": \"AWS::IoT::TopicRule\",\n                \"Properties\": {\n                  ${RuleName ? `\"RuleName\": \"${RuleName}\",` : ''}\n                  \"TopicRulePayload\": {\n                    ${AwsIotSqlVersion ? `\"AwsIotSqlVersion\": \"${AwsIotSqlVersion}\",` : ''}\n                    ${Description ? `\"Description\": \"${Description}\",` : ''}\n                    \"RuleDisabled\": \"${RuleDisabled}\",\n                    \"Sql\": \"${Sql}\",",
 "new": "            // user-supplied values may contain newlines, quotes etc. so encode them as JSON strings\n            const toJsonString = (value) => JSON.stringify(String(value));\n            const iotTemplate = `\n              {\n                \"Type\": \"AWS::IoT::TopicRule\",\n                \"Properties\": {\n                  ${RuleName ? `\"RuleName\": ${toJsonString(RuleName)},` : ''}\n                  \"TopicRulePayload\": {\n                    ${AwsIotSqlVersion\n                      ? `\"AwsIotSqlVersion\": ${toJsonString(AwsIotSqlVersion)},` : ''}\n                    ${Description ? `\"Description\": ${toJsonString(Description)},` : ''}\n                    \"RuleDisabled\": \"${RuleDisabled}\",\n                    \"Sql\": ${toJsonString(Sql)},"
}
~~~

**Result 11**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/iot/index.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/schedule/index.js",
 "old": "              if (Input && typeof Input === 'string') {\n                // escape quotes to favor JSON.parse\n                Input = Input.replace(/\\\"/g, '\\\\\"'); // eslint-disable-line\n              }\n",
 "new": ""
}
~~~

**Result 12**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/schedule/index.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/schedule/index.js",
 "old": "            const scheduleTemplate = `\n              {\n                \"Type\": \"AWS::Events::Rule\",\n                \"Properties\": {\n                  \"ScheduleExpression\": \"${ScheduleExpression}\",\n                  \"State\": \"${State}\",\n                  ${Name ? `\"Name\": \"${Name}\",` : ''}\n                  ${Description ? `\"Description\": \"${Description}\",` : ''}\n                  \"Targets\": [{\n                    ${Input ? `\"Input\": \"${Input}\",` : ''}\n                    ${InputPath ? `\"InputPath\": \"${InputPath}\",` : ''}",
 "new": "            // user-supplied values may contain newlines, quotes etc. so encode them as JSON strings\n            const toJsonString = (value) => JSON.stringify(String(value));\n            const scheduleTemplate = `\n              {\n                \"Type\": \"AWS::Events::Rule\",\n                \"Properties\": {\n                  \"ScheduleExpression\": ${toJsonString(ScheduleExpression)},\n                  \"State\": \"${State}\",\n                  ${Name ? `\"Name\": ${toJsonString(Name)},` : ''}\n                  ${Description ? `\"Description\": ${toJsonString(Description)},` : ''}\n                  \"Targets\": [{\n                    ${Input ? `\"Input\": ${toJsonString(Input)},` : ''}\n                    ${InputPath ? `\"InputPath\": ${toJsonString(InputPath)},` : ''}"
}
~~~

**Result 13**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/schedule/index.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/sns/index.js",
 "old": "            const snsTemplate = `\n              {\n                \"Type\": \"AWS::SNS::Topic\",\n                \"Properties\": {\n                  \"TopicName\": \"${topicName}\",\n                  \"DisplayName\": \"${displayName}\",",
 "new": "            // user-supplied values may contain newlines, quotes etc. so encode them as JSON strings\n            const toJsonString = (value) => JSON.stringify(String(value));\n            const snsTemplate = `\n              {\n                \"Type\": \"AWS::SNS::Topic\",\n                \"Properties\": {\n                  \"TopicName\": ${toJsonString(topicName)},\n                  \"DisplayName\": ${toJsonString(displayName)},"
}
~~~

**Result 14**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/sns/index.js",
 "old": "                      \"${topicName}\"]",
 "new": "                      ${toJsonString(topicName)}]"
}
~~~

**Result 15**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/sns/index.js (1 replacement(s)).
~~~

#### 16. bash

~~~
cd /testbed; node_modules/.bin/eslint lib/plugins/aws/deploy/compile/events; node_modules/.bin/mocha 'lib/plugins/aws/**/*.test.js' 2>&1 | grep -A60 "passing"; git status --short
~~~

**Result 16**

~~~
exit code 0, 18.8s
(node:349) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:349) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:349) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  530 passing (12s)
  3 failing

  1) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)



 M lib/plugins/aws/deploy/compile/events/iot/index.js
 M lib/plugins/aws/deploy/compile/events/iot/index.test.js
 M lib/plugins/aws/deploy/compile/events/schedule/index.js
 M lib/plugins/aws/deploy/compile/events/schedule/index.test.js
 M lib/plugins/aws/deploy/compile/events/sns/index.js
 M lib/plugins/aws/deploy/compile/events/sns/index.test.js
 M npm-shrinkwrap.json
?? artifact.zip
?? test.zip

~~~

**Assistant**

~~~
The three failures are in `invoke` tests that wait on stdin, so I'll check whether that is just how my shell runs them. I'll also remove the two zip files the test run left behind.
~~~

#### 17. bash

~~~
cd /testbed; node_modules/.bin/mocha 'lib/plugins/aws/{invoke,invokeLocal}/*.test.js' 'lib/plugins/aws/deploy/compile/events/**/*.test.js' </dev/null 2>&1 | grep -A20 " passing"; rm -f artifact.zip test.zip; git status --short; git diff -- '*/index.js'
~~~

**Result 17**

~~~
exit code 0, 8.6s
  192 passing (7s)
  3 failing

  1) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)



 M lib/plugins/aws/deploy/compile/events/iot/index.js
 M lib/plugins/aws/deploy/compile/events/iot/index.test.js
 M lib/plugins/aws/deploy/compile/events/schedule/index.js
 M lib/plugins/aws/deploy/compile/events/schedule/index.test.js
 M lib/plugins/aws/deploy/compile/events/sns/index.js
 M lib/plugins/aws/deploy/compile/events/sns/index.test.js
 M npm-shrinkwrap.json
diff --git a/lib/plugins/aws/deploy/compile/events/iot/index.js b/lib/plugins/aws/deploy/compile/events/iot/index.js
index 0d6b01f0..24ce035f 100644
--- a/lib/plugins/aws/deploy/compile/events/iot/index.js
+++ b/lib/plugins/aws/deploy/compile/events/iot/index.js
@@ -51,16 +51,19 @@ class AwsCompileIoTEvents {
               .getIotLogicalId(functionName, iotNumberInFunction);
             const lambdaPermissionLogicalId = this.provider.naming
               .getLambdaIotPermissionLogicalId(functionName, iotNumberInFunction);
+            // user-supplied values may contain newlines, quotes etc. so encode them as JSON strings
+            const toJsonString = (value) => JSON.stringify(String(value));
             const iotTemplate = `
               {
                 "Type": "AWS::IoT::TopicRule",
                 "Properties": {
-                  ${RuleName ? `"RuleName": "${RuleName}",` : ''}
+                  ${RuleName ? `"RuleName": ${toJsonString(RuleName)},` : ''}
                   "TopicRulePayload": {
-                    ${AwsIotSqlVersion ? `"AwsIotSqlVersion": "${AwsIotSqlVersion}",` : ''}
-                    ${Description ? `"Description": "${Description}",` : ''}
+                    ${AwsIotSqlVersion
+                      ? `"AwsIotSqlVersion": ${toJsonString(AwsIotSqlVersion)},` : ''}
+                    ${Description ? `"Description": ${toJsonString(Description)},` : ''}
                     "RuleDisabled": "${RuleDisabled}",
-                    "Sql": "${Sql}",
+                    "Sql": ${toJsonString(Sql)},
                     "Actions": [
                       {
                         "Lambda": {
diff --git a/lib/plugins/aws/deploy/compile/events/schedule/index.js b/lib/plugins/aws/deploy/compile/events/schedule/index.js
index 02344a25..59eee4a0 100644
--- a/lib/plugins/aws/deploy/compile/events/schedule/index.js
+++ b/lib/plugins/aws/deploy/compile/events/schedule/index.js
@@ -63,10 +63,6 @@ class AwsCompileScheduledEvents {
               if (Input && typeof Input === 'object') {
                 Input = JSON.stringify(Input);
               }
-              if (Input && typeof Input === 'string') {
-                // escape quotes to favor JSON.parse
-                Input = Input.replace(/\"/g, '\\"'); // eslint-disable-line
-              }
             } else if (typeof event.schedule === 'string') {
               ScheduleExpression = event.schedule;
               State = 'ENABLED';
@@ -89,17 +85,19 @@ class AwsCompileScheduledEvents {
               .getLambdaSchedulePermissionLogicalId(functionName, scheduleNumberInFunction);
             const scheduleId = this.provider.naming.getScheduleId(functionName);

+            // user-supplied values may contain newlines, quotes etc. so encode them as JSON strings
+            const toJsonString = (value) => JSON.stringify(String(value));
             const scheduleTemplate = `
               {
                 "Type": "AWS::Events::Rule",
                 "Properties": {
-                  "ScheduleExpression": "${ScheduleExpression}",
+                  "ScheduleExpression": ${toJsonString(ScheduleExpression)},
                   "State": "${State}",
-                  ${Name ? `"Name": "${Name}",` : ''}
-                  ${Description ? `"Description": "${Description}",` : ''}
+                  ${Name ? `"Name": ${toJsonString(Name)},` : ''}
+                  ${Description ? `"Description": ${toJsonString(Description)},` : ''}
                   "Targets": [{
-                    ${Input ? `"Input": "${Input}",` : ''}
-                    ${InputPath ? `"InputPath": "${InputPath}",` : ''}
+                    ${Input ? `"Input": ${toJsonString(Input)},` : ''}
+                    ${InputPath ? `"InputPath": ${toJsonString(InputPath)},` : ''}
                     "Arn": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
                     "Id": "${scheduleId}"
                   }]
diff --git a/lib/plugins/aws/deploy/compile/events/sns/index.js b/lib/plugins/aws/deploy/compile/events/sns/index.js
index abcc11c6..e0a6f406 100644
--- a/lib/plugins/aws/deploy/compile/events/sns/index.js
+++ b/lib/plugins/aws/deploy/compile/events/sns/index.js
@@ -57,12 +57,14 @@ class AwsCompileSNSEvents {
             const lambdaPermissionLogicalId = this.provider.naming
               .getLambdaSnsPermissionLogicalId(functionName, topicName);

+            // user-supplied values may contain newlines, quotes etc. so encode them as JSON strings
+            const toJsonString = (value) => JSON.stringify(String(value));
             const snsTemplate = `
               {
                 "Type": "AWS::SNS::Topic",
                 "Properties": {
-                  "TopicName": "${topicName}",
-                  "DisplayName": "${displayName}",
+                  "TopicName": ${toJsonString(topicName)},
+                  "DisplayName": ${toJsonString(displayName)},
                   "Subscription": [
                     {
                       "Endpoint": { "Fn::GetAtt": ["${lambdaLogicalId}", "Arn"] },
@@ -87,7 +89,7 @@ class AwsCompileSNSEvents {
                       ":",
                       { "Ref": "AWS::AccountId"},
                       ":",
-                      "${topicName}"]
+                      ${toJsonString(topicName)}]
                      ]
                   }
                 }

~~~

**Assistant**

~~~
I still need to know whether those three fail without my change, so I'll run them on a clean copy of HEAD.
~~~

#### 18. bash

~~~
cd /testbed; mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && node_modules/.bin/mocha 'lib/plugins/aws/{invoke,invokeLocal}/*.test.js' </dev/null 2>&1 | grep -A12 " passing"; rm -rf /tmp/base; cd /testbed; git status --short
~~~

**Result 18**

~~~
exit code 0, 8.3s
  39 passing (6s)
  3 failing

  1) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

 M lib/plugins/aws/deploy/compile/events/iot/index.js
 M lib/plugins/aws/deploy/compile/events/iot/index.test.js
 M lib/plugins/aws/deploy/compile/events/schedule/index.js
 M lib/plugins/aws/deploy/compile/events/schedule/index.test.js
 M lib/plugins/aws/deploy/compile/events/sns/index.js
 M lib/plugins/aws/deploy/compile/events/sns/index.test.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
Multi-line `description` and `sql` values in an IoT event now compile correctly, including the exact YAML from the issue. All tests for the event compilers pass and lint is clean. In the wider AWS plugin tests, three `invoke`/`invokeLocal` tests time out, and the same number time out in those files on a clean checkout without my change.

**Cause:** the IoT compiler pasted raw values between quotes in a JSON text template and then parsed it. A line break, double quote or backslash in a value made the JSON invalid.

**Fix:** each value the user supplies is now properly encoded as a JSON string before it goes into the template. I applied this in three places:
- **`iot/index.js`**: name, SQL version, description and SQL.
- **`schedule/index.js`**: rate, name, description, input and input path. This had the same bug, and the new encoding replaces its old workaround that escaped only quotes in `input`.
- **`sns/index.js`**: topic name and display name, which also had the same bug.

**Behaviour to know about:**
- **Line breaks are kept, not stripped.** The trailing line break that YAML's `>` adds reaches CloudFormation as written, as already happens for function descriptions. Removing line breaks could also join SQL words together (`SELECT *` + `FROM`). I couldn't check here how AWS itself treats them; `>-` in the YAML drops the trailing one.
- **Manual escapes are now literal.** Anyone who worked around the bug by adding backslashes, such as `\"` inside a value, should remove them.

I left `stream` events alone: they build JSON the same way, but only from ARNs and fixed keywords, not free text.

I added tests for the issue's example, `|` blocks, Windows line endings, quotes and backslashes, and omitted optional fields. `npm-shrinkwrap.json` was already modified before I started, and I didn't touch it.
~~~

Session completed.
