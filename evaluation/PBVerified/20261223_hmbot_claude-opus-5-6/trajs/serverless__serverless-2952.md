# serverless__serverless-2952

Local evaluation result: resolved.

Submitted patch SHA-256: `1825d61a5b0c4eb61d3a3fe29a9179a673e3d9b83159f7d9d345f9dd514486e5`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short; cat package.json | head -60; grep -rln "PolicyLambdaExecution\|PolicyDocument" lib docs tests | head -50; cat lib/plugins/aws/deploy/compile/events/stream/index.js
~~~

**Result 1**

~~~
exit code 0, 0.4s
f78fee91 Merge pull request #2885 from serverless/add-alexa-event-source
24d47e3e removed debug console.log
c1b1e960 Merge pull request #2947 from serverless/fix-examples-link-in-docs
9292b37e update the docs
5a9d9fee fix tests
 M npm-shrinkwrap.json
{
  "name": "serverless",
  "version": "1.3.0",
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
    "docs": "node scripts/generate-readme.js",
    "simple-integration-test": "mocha tests/integration/simple-integration-test",
    "complex-integration-test": "mocha tests/integration/all"
  },
  "devDependencies": {
    "chai": "^3.5.0",
    "coveralls": "^2.11.12",
    "eslint": "^3.3.1",
    "eslint-config-airbnb": "^10.0.1",
lib/plugins/aws/lib/naming.js
lib/plugins/aws/lib/naming.test.js
lib/plugins/aws/deploy/lib/iam-role-lambda-execution-template.json
lib/plugins/aws/deploy/lib/mergeIamTemplates.js
lib/plugins/aws/deploy/lib/iam-policy-lambda-execution-template.json
lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js
lib/plugins/aws/deploy/compile/events/stream/index.js
lib/plugins/aws/deploy/compile/events/stream/index.test.js
lib/plugins/aws/deploy/compile/functions/index.js
lib/plugins/aws/deploy/compile/functions/index.test.js
docs/providers/aws/guide/resources.md
docs/providers/aws/guide/iam.md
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

            // create type specific PolicyDocument statements
            let streamStatement = {};
            if (streamType === 'dynamodb') {
              streamStatement = {
                Effect: 'Allow',
                Action: [
                  'dynamodb:GetRecords',
                  'dynamodb:GetShardIterator',
                  'dynamodb:DescribeStream',
                  'dynamodb:ListStreams',
                ],
                Resource: EventSourceArn,
              };
            } else {
              streamStatement = {
                Effect: 'Allow',
                Action: [
                  'kinesis:GetRecords',
                  'kinesis:GetShardIterator',
                  'kinesis:DescribeStream',
                  'kinesis:ListStreams',
                ],
                Resource: EventSourceArn,
              };
            }

            // update the PolicyDocument statements (if default policy is used)
            if (this.serverless.service.provider.compiledCloudFormationTemplate
              .Resources.IamPolicyLambdaExecution) {
              const statement = this.serverless.service.provider.compiledCloudFormationTemplate
                .Resources
                .IamPolicyLambdaExecution
                .Properties
                .PolicyDocument
                .Statement;

              this.serverless.service.provider.compiledCloudFormationTemplate
                .Resources
                .IamPolicyLambdaExecution
                .Properties
                .PolicyDocument
                .Statement = statement.concat([streamStatement]);
            }

            const newStreamObject = {
              [streamLogicalId]: JSON.parse(streamTemplate),
            };

            _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
              newStreamObject);
          }
        });
      }
    });
  }
}

module.exports = AwsCompileStreamEvents;

~~~

#### 2. bash

~~~
cat lib/plugins/aws/deploy/compile/events/stream/tests/*.js lib/plugins/aws/deploy/compile/events/stream/*.test.js 2>/dev/null; ls -R lib/plugins/aws/deploy | head -120
~~~

**Result 2**

~~~
exit code 0, 0.2s
'use strict';

const expect = require('chai').expect;
const AwsProvider = require('../../../../provider/awsProvider');
const AwsCompileStreamEvents = require('./index');
const Serverless = require('../../../../../../Serverless');

describe('AwsCompileStreamEvents', () => {
  let serverless;
  let awsCompileStreamEvents;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.service.provider.compiledCloudFormationTemplate = {
      Resources: {
        IamPolicyLambdaExecution: {
          Properties: {
            PolicyDocument: {
              Statement: [],
            },
          },
        },
      },
    };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsCompileStreamEvents = new AwsCompileStreamEvents(serverless);
    awsCompileStreamEvents.serverless.service.service = 'new-service';
  });

  describe('#constructor()', () => {
    it('should set the provider variable to be an instance of AwsProvider', () =>
      expect(awsCompileStreamEvents.provider).to.be.instanceof(AwsProvider));
  });

  describe('#compileStreamEvents()', () => {
    it('should throw an error if stream event type is not a string or an object', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [
            {
              stream: 42,
            },
          ],
        },
      };

      expect(() => awsCompileStreamEvents.compileStreamEvents()).to.throw(Error);
    });

    it('should throw an error if the "arn" property is not given', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [
            {
              stream: {
                arn: null,
              },
            },
          ],
        },
      };

      expect(() => awsCompileStreamEvents.compileStreamEvents()).to.throw(Error);
    });

    it('should not throw error or merge role statements if default policy is not present', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [
            {
              // doesn't matter if DynamoDB or Kinesis stream
              stream: 'arn:aws:dynamodb:region:account:table/foo/stream/1',
            },
          ],
        },
      };

      // pretend that the default IamPolicyLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamPolicyLambdaExecution = null;

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamPolicyLambdaExecution
      ).to.equal(null);
    });

    it('should not throw error if custom IAM role is set in function', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          role: 'arn:aws:iam::account:role/foo',
          events: [
            {
              // doesn't matter if DynamoDB or Kinesis stream
              stream: 'arn:aws:dynamodb:region:account:table/foo/stream/1',
            },
          ],
        },
      };

      // pretend that the default IamPolicyLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamPolicyLambdaExecution = null;

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn).to.be.instanceof(Array);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn.length).to.equal(0);
      expect(awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamPolicyLambdaExecution
      ).to.equal(null);
    });

    it('should not throw error if custom IAM role is set in provider', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [
            {
              // doesn't matter if DynamoDB or Kinesis stream
              stream: 'arn:aws:dynamodb:region:account:table/foo/stream/1',
            },
          ],
        },
      };

      // pretend that the default IamPolicyLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamPolicyLambdaExecution = null;

      awsCompileStreamEvents.serverless.service.provider
        .role = 'arn:aws:iam::account:role/foo';

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn).to.be.instanceof(Array);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn.length).to.equal(0);
      expect(awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamPolicyLambdaExecution
      ).to.equal(null);
    });

    describe('when a DynamoDB stream ARN is given', () => {
      it('should create event source mappings when a DynamoDB stream ARN is given', () => {
        awsCompileStreamEvents.serverless.service.functions = {
          first: {
            events: [
              {
                stream: {
                  arn: 'arn:aws:dynamodb:region:account:table/foo/stream/1',
                  batchSize: 1,
                  startingPosition: 'STARTING_POSITION_ONE',
                  enabled: false,
                },
              },
              {
                stream: {
                  arn
...[5459 characters omitted]...
amodb:region:account:table/foo/stream/1',
          },
        ];

        awsCompileStreamEvents.compileStreamEvents();

        expect(awsCompileStreamEvents.serverless.service.provider
          .compiledCloudFormationTemplate.Resources
          .IamPolicyLambdaExecution.Properties
          .PolicyDocument.Statement
        ).to.deep.equal(iamRoleStatements);
      });
    });

    describe('when a Kinesis stream ARN is given', () => {
      it('should create event source mappings when a Kinesis stream ARN is given', () => {
        awsCompileStreamEvents.serverless.service.functions = {
          first: {
            events: [
              {
                stream: {
                  arn: 'arn:aws:kinesis:region:account:stream/foo',
                  batchSize: 1,
                  startingPosition: 'STARTING_POSITION_ONE',
                  enabled: false,
                },
              },
              {
                stream: {
                  arn: 'arn:aws:kinesis:region:account:stream/bar',
                },
              },
              {
                stream: 'arn:aws:kinesis:region:account:stream/baz',
              },
            ],
          },
        };

        awsCompileStreamEvents.compileStreamEvents();

        // event 1
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisFoo
          .Type
        ).to.equal('AWS::Lambda::EventSourceMapping');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisFoo
          .DependsOn
        ).to.equal('IamPolicyLambdaExecution');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisFoo
          .Properties.EventSourceArn
        ).to.equal(
          awsCompileStreamEvents.serverless.service.functions.first.events[0]
          .stream.arn
        );
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisFoo
          .Properties.BatchSize
        ).to.equal(
          awsCompileStreamEvents.serverless.service.functions.first.events[0]
          .stream.batchSize
        );
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisFoo
          .Properties.StartingPosition
        ).to.equal(
          awsCompileStreamEvents.serverless.service.functions.first.events[0]
          .stream.startingPosition
        );
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisFoo
          .Properties.Enabled
        ).to.equal('False');

        // event 2
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBar
          .Type
        ).to.equal('AWS::Lambda::EventSourceMapping');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBar
          .DependsOn
        ).to.equal('IamPolicyLambdaExecution');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBar
          .Properties.EventSourceArn
        ).to.equal(
          awsCompileStreamEvents.serverless.service.functions.first.events[1]
          .stream.arn
        );
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBar
          .Properties.BatchSize
        ).to.equal(10);
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBar
          .Properties.StartingPosition
        ).to.equal('TRIM_HORIZON');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBar
          .Properties.Enabled
        ).to.equal('True');

        // event 3
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBaz
          .Type
        ).to.equal('AWS::Lambda::EventSourceMapping');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBaz
          .DependsOn
        ).to.equal('IamPolicyLambdaExecution');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBaz
          .Properties.EventSourceArn
        ).to.equal(
          awsCompileStreamEvents.serverless.service.functions.first.events[2]
          .stream
        );
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBaz
          .Properties.BatchSize
        ).to.equal(10);
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBaz
          .Properties.StartingPosition
        ).to.equal('TRIM_HORIZON');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingKinesisBaz
          .Properties.Enabled
        ).to.equal('True');
      });

      it('should add the necessary IAM role statements', () => {
        awsCompileStreamEvents.serverless.service.functions = {
          first: {
            events: [
              {
                stream: 'arn:aws:kinesis:region:account:stream/foo',
              },
            ],
          },
        };

        const iamRoleStatements = [
          {
            Effect: 'Allow',
            Action: [
              'kinesis:GetRecords',
              'kinesis:GetShardIterator',
              'kinesis:DescribeStream',
              'kinesis:ListStreams',
            ],
            Resource: 'arn:aws:kinesis:region:account:stream/foo',
          },
        ];

        awsCompileStreamEvents.compileStreamEvents();

        expect(awsCompileStreamEvents.serverless.service.provider
          .compiledCloudFormationTemplate.Resources
          .IamPolicyLambdaExecution.Properties
          .PolicyDocument.Statement
        ).to.deep.equal(iamRoleStatements);
      });
    });

    it('should not create event source mapping when stream events are not given', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [],
        },
      };

      awsCompileStreamEvents.compileStreamEvents();

      // should be 1 because we've mocked the IamPolicyLambdaExecution above
      expect(
        Object.keys(awsCompileStreamEvents.serverless.service.provider
          .compiledCloudFormationTemplate.Resources).length
      ).to.equal(1);
    });

    it('should not add the IAM role statements when stream events are not given', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [],
        },
      };

      awsCompileStreamEvents.compileStreamEvents();

      expect(
        awsCompileStreamEvents.serverless.service.provider
          .compiledCloudFormationTemplate.Resources
          .IamPolicyLambdaExecution.Properties
          .PolicyDocument.Statement.length
      ).to.equal(0);
    });

    it('should remove all non-alphanumerics from stream names for the resource logical ids', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [
            {
              stream: 'arn:aws:kinesis:region:account:stream/some-long-name',
            },
          ],
        },
      };

      awsCompileStreamEvents.compileStreamEvents();

      expect(awsCompileStreamEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
      ).to.have.any.keys('FirstEventSourceMappingKinesisSomelongname');
    });
  });
});
lib/plugins/aws/deploy:
compile
index.js
index.test.js
lib

lib/plugins/aws/deploy/compile:
events
functions

lib/plugins/aws/deploy/compile/events:
alexaSkill
apiGateway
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

lib/plugins/aws/deploy/compile/events/apiGateway/lib:
apiKeys.js
apiKeys.test.js
authorizers.js
authorizers.test.js
cors.js
cors.test.js
deployment.js
deployment.test.js
method
permissions.js
permissions.test.js
resources.js
resources.test.js
restApi.js
restApi.test.js
validate.js
validate.test.js

lib/plugins/aws/deploy/compile/events/apiGateway/lib/method:
authorization.js
index.js
index.test.js
integration.js
responses.js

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

lib/plugins/aws/deploy/compile/functions:
index.js
index.test.js

lib/plugins/aws/deploy/lib:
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

~~~

#### 3. bash

~~~
cat lib/plugins/aws/deploy/compile/functions/index.js; cat lib/plugins/aws/deploy/lib/mergeIamTemplates.js; cat lib/plugins/aws/deploy/lib/iam-policy*.json
~~~

**Result 3**

~~~
exit code 0, 0.2s
'use strict';

const crypto = require('crypto');
const fs = require('fs');
const _ = require('lodash');
const path = require('path');

class AwsCompileFunctions {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');

    this.compileFunctions = this.compileFunctions.bind(this);
    this.compileFunction = this.compileFunction.bind(this);

    this.hooks = {
      'deploy:compileFunctions': this.compileFunctions,
    };
  }

  compileRole(newFunction, role) {
    const compiledFunction = newFunction;
    const unnsupportedRoleError = new this.serverless.classes
      .Error(`Unsupported role provided: "${JSON.stringify(role)}"`);

    switch (typeof role) {
      case 'object':
        if ('Fn::GetAtt' in role) {
          // role is an "Fn::GetAtt" object
          compiledFunction.Properties.Role = role;
          compiledFunction.DependsOn = [role['Fn::GetAtt'][0]];
        } else if ('Fn::ImportValue' in role) {
          // role is an "Fn::ImportValue" object
          compiledFunction.Properties.Role = role;
        } else {
          throw unnsupportedRoleError;
        }
        break;
      case 'string':
        if (role.startsWith('arn:aws')) {
          // role is a statically definied iam arn
          compiledFunction.Properties.Role = role;
        } else if (role === 'IamRoleLambdaExecution') {
          // role is the default role generated by the framework
          compiledFunction.Properties.Role = { 'Fn::GetAtt': [role, 'Arn'] };
          compiledFunction.DependsOn = [
            'IamPolicyLambdaExecution',
            'IamRoleLambdaExecution',
          ];
        } else {
          // role is a Logical Role Name
          compiledFunction.Properties.Role = { 'Fn::GetAtt': [role, 'Arn'] };
          compiledFunction.DependsOn = [role];
        }
        break;
      default:
        throw unnsupportedRoleError;
    }
  }

  compileFunction(functionName) {
    const newFunction = this.cfLambdaFunctionTemplate();
    const functionObject = this.serverless.service.getFunction(functionName);

    const artifactFilePath = this.serverless.service.package.individually ?
      functionObject.artifact :
      this.serverless.service.package.artifact;

    if (!artifactFilePath) {
      throw new Error(`No artifact path is set for function: "${functionName}"`);
    }

    if (this.serverless.service.package.deploymentBucket) {
      newFunction.Properties.Code.S3Bucket = this.serverless.service.package.deploymentBucket;
    }

    const s3Folder = this.serverless.service.package.artifactDirectoryName;
    const s3FileName = artifactFilePath.split(path.sep).pop();
    newFunction.Properties.Code.S3Key = `${s3Folder}/${s3FileName}`;

    if (!functionObject.handler) {
      const errorMessage = [
        `Missing "handler" property in function ""${functionName}".`,
        ' Please make sure you point to the correct lambda handler.',
        ' For example: handler.hello.',
        ' Please check the docs for more info',
      ].join('');
      throw new this.serverless.classes
        .Error(errorMessage);
    }

    const Handler = functionObject.handler;
    const FunctionName = functionObject.name;
    const MemorySize = Number(functionObject.memorySize)
      || Number(this.serverless.service.provider.memorySize)
      || 1024;
    const Timeout = Number(functionObject.timeout)
      || Number(this.serverless.service.provider.timeout)
      || 6;
    const Runtime = functionObject.runtime
      || this.serverless.service.provider.runtime
      || 'nodejs4.3';

    newFunction.Properties.Handler = Handler;
    newFunction.Properties.FunctionName = FunctionName;
    newFunction.Properties.MemorySize = MemorySize;
    newFunction.Properties.Timeout = Timeout;
    newFunction.Properties.Runtime = Runtime;

    if (functionObject.description) {
      newFunction.Properties.Description = functionObject.description;
    }

    if (functionObject.environment || this.serverless.service.provider.environment) {
      newFunction.Properties.Environment = {};
      newFunction.Properties.Environment.Variables = Object.assign(
        {},
        this.serverless.service.provider.environment,
        functionObject.environment
      );

      Object.keys(newFunction.Properties.Environment.Variables).forEach((key) => {
        // taken from the bash man pages
        if (!key.match(/^[A-Za-z_][a-zA-Z0-9_]*$/)) {
          const errorMessage = 'Invalid characters in environment variable';
          throw new this.serverless.classes.Error(errorMessage);
        }
      });
    }

    if ('role' in functionObject) {
      this.compileRole(newFunction, functionObject.role);
    } else if ('role' in this.serverless.service.provider) {
      this.compileRole(newFunction, this.serverless.service.provider.role);
    } else {
      this.compileRole(newFunction, 'IamRoleLambdaExecution');
    }

    if (!functionObject.vpc) functionObject.vpc = {};
    if (!this.serverless.service.provider.vpc) this.serverless.service.provider.vpc = {};

    newFunction.Properties.VpcConfig = {
      SecurityGroupIds: functionObject.vpc.securityGroupIds ||
      this.serverless.service.provider.vpc.securityGroupIds,
      SubnetIds: functionObject.vpc.subnetIds || this.serverless.service.provider.vpc.subnetIds,
    };

    if (!newFunction.Properties.VpcConfig.SecurityGroupIds
      || !newFunction.Properties.VpcConfig.SubnetIds) {
      delete newFunction.Properties.VpcConfig;
    }

    const functionLogicalId = this.provider.naming
      .getLambdaLogicalId(functionName);
    const functionOutputLogicalId = this.provider.naming
      .getLambdaOutputLogicalId(functionName);
    const newFunctionObject = {
      [functionLogicalId]: newFunction,
    };

    _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
      newFunctionObject);

    const newVersion = this.cfLambdaVersionTemplate();

    const content = fs.readFileSync(artifactFilePath);
    const hash = crypto.createHash('sha256');
    hash.setEncoding('base64');
    hash.write(content);
    hash.end();

    newVersion.Properties.CodeSha256 = hash.read();
    newVersion.Properties.FunctionName = { Ref: functionLogicalId };

    // use the SHA in the logical resource ID of the version because
    // AWS::Lambda::Version resource will not support updates
    const versionLogicalId = this.provider.naming.getLambdaVersionLogicalId(
            functionName, newVersion.Properties.CodeSha256);
    const newVersionObject = {
      [versionLogicalId]: newVersion,
    };

    _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
      newVersionObject);

    // Add function to Outputs section
    const newOutput = this.cfOutputDescriptionTemplate();
    newOutput.Value = { 'Fn::GetAtt': [functionLogicalId, 'Arn'] };

    const newOutputObject = {
      [functionOutputLogicalId]: newOutput,
    };

    _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Outputs,
      newOutputObject);

    const functionVersionOutputLogicalId = this.provider.naming
      .getLambdaVersionOutputLogicalId(functionName);
    const newVersionOutput = this.cfOutputLatestVersionTemplate();

    newVersionOutput.Value = { Ref: versionLogicalId };

    _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Outputs, {
      [functionVersionOutputLogicalId]: newVersionOutput,
    });
  }

  compileFunctions() {
    this.serverless.service
      .getAllFunctions()
      .forEach((functionName) => this.compileFunction(functionName));
  }

  // helper functions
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

  cfOutputDescriptionTemplate() {
    return {
      Description: 'Lambda function info',
      Value: 'Value',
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
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const path = require('path');

module.exports = {
  mergeIamTemplates() {
    this.validateStatements(this.serverless.service.provider.iamRoleStatements);
    return this.merge();
  },

  merge() {
    if (!this.serverless.service.getAllFunctions().length) {
      return BbPromise.resolve();
    }

    let anyFunctionHasNoRole = false;
    if (!('role' in this.serverless.service.provider)) {
      this.serverless.service.getAllFunctions().forEach((functionName) => {
        const functionObject = this.serverless.service.getFunction(functionName);
        if (!('role' in functionObject)) {
          anyFunctionHasNoRole = true;
        }
      });
    }
    if (!anyFunctionHasNoRole) return BbPromise.resolve();

    if (typeof this.serverless.service.provider.role !== 'string') {
      // merge in the iamRoleLambdaTemplate
      const iamRoleLambdaExecutionTemplate = this.serverless.utils.readFileSync(
        path.join(this.serverless.config.serverlessPath,
          'plugins',
          'aws',
          'deploy',
          'lib',
          'iam-role-lambda-execution-template.json')
      );
      iamRoleLambdaExecutionTemplate.Properties.Path = this.provider.naming.getRolePath();
      iamRoleLambdaExecutionTemplate.Properties.RoleName = this.provider.naming.getRoleName();

      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        {
          [this.provider.naming.getRoleLogicalId()]: iamRoleLambdaExecutionTemplate,
        }
      );

      // merge in the iamPolicyLambdaTemplate
      const iamPolicyLambdaExecutionTemplate = this.serverless.utils.readFileSync(
        path.join(this.serverless.config.serverlessPath,
          'plugins',
          'aws',
          'deploy',
          'lib',
          'iam-policy-lambda-execution-template.json')
      );

      // set the necessary variables for the IamPolicyLambda
      iamPolicyLambdaExecutionTemplate.Properties.PolicyName = this.provider.naming.getPolicyName();
      iamPolicyLambdaExecutionTemplate.Properties.Roles[0].Ref = this.provider.naming
        .getRoleLogicalId();

      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        {
          [this.provider.naming.getPolicyLogicalId()]: iamPolicyLambdaExecutionTemplate,
        }
      );

      if (!this.serverless.service.provider.cfLogs) {
        this.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[this.provider.naming.getPolicyLogicalId()]
          .Properties
          .PolicyDocument
          .Statement[0]
          .Resource = `arn:aws:logs:${this.options.region}:*:*`;

        this.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[this.provider.naming.getPolicyLogicalId()]
          .Properties
          .PolicyDocument
          .Statement[1]
          .Resource = `arn:aws:logs:${this.options.region}:*:*`;
      } else {
        this.serverless.service.getAllFunctions().forEach((functionName) => {
          const functionObject = this.serverless.service.getFunction(functionName);
          const logGroupLogicalId = this.provider.naming
            .getLogGroupLogicalId(functionName);
          const newLogGroup = {
            [logGroupLogicalId]: {
              Type: 'AWS::Logs::LogGroup',
              Properties: {
                LogGroupName: this.provider.naming.getLogGroupName(functionObject.name),
              },
            },
          };
          _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
            newLogGroup);

          this.serverless.service.provider.compiledCloudFormationTemplate
            .Resources[this.provider.naming.getPolicyLogicalId()]
            .Properties
            .PolicyDocument
            .Statement[0]
            .Resource
            .push({ 'Fn::GetAtt': [`${logGroupLogicalId}`, 'Arn'] });

          this.serverless.service.provider.compiledCloudFormationTemplate
            .Resources[this.provider.naming.getPolicyLogicalId()]
            .Properties
            .PolicyDocument
            .Statement[1]
            .Resource
            .push({
              'Fn::Join': [
                ':',
                [
                  { 'Fn::GetAtt': [`${logGroupLogicalId}`, 'Arn'] },
                  '*',
                ],
              ],
            });
        });
      }

      if (this.serverless.service.provider.iamRoleStatements) {
        // add custom iam role statements
        this.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[this.provider.naming.getPolicyLogicalId()]
          .Properties
          .PolicyDocument
          .Statement = this.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[this.provider.naming.getPolicyLogicalId()]
          .Properties
          .PolicyDocument
          .Statement.concat(this.serverless.service.provider.iamRoleStatements);
      }
    }

    return BbPromise.resolve();
  },

  validateStatements(statements) {
    // Verify that iamRoleStatements (if present) is an array of { Effect: ...,
    // Action: ..., Resource: ... } objects.
    if (!statements) {
      return;
    }
    let violationsFound;
    if (!(statements instanceof Array)) {
      violationsFound = 'it is not an array';
    } else {
      const descriptions = statements.map((statement, i) => {
        const missing = ['Effect', 'Action', 'Resource'].filter(
            prop => statement[prop] === undefined);
        return missing.length === 0 ? null :
          `statement ${i} is missing the following properties: ${missing.join(', ')}`;
      });
      const flawed = descriptions.filter(curr => curr);
      if (flawed.length) {
        violationsFound = flawed.join('; ');
      }
    }

    if (violationsFound) {
      const errorMessage = [
        'iamRoleStatements should be an array of objects,',
        ' where each object has Effect, Action, Resource fields.',
        ` Specifically, ${violationsFound}`,
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }
  },
};

{
  "Type": "AWS::IAM::Policy",
  "DependsOn": [
    "IamRoleLambdaExecution"
  ],
  "Properties": {
    "PolicyName": "",
    "PolicyDocument": {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": [
            "logs:CreateLogGroup",
            "logs:CreateLogStream"
          ],
          "Resource": []
        },
        {
          "Effect": "Allow",
          "Action": [
            "logs:PutLogEvents"
          ],
          "Resource": []
        }
      ]
    },
    "Roles": [
      {
        "Ref": "[TO BE REPLACED]"
      }
    ]
  }
}

~~~

#### 4. bash

~~~
grep -n "Statement" -r lib --include=*.js | grep -v "test.js" ; grep -n "IAM role statements" -A32 lib/plugins/aws/deploy/compile/events/stream/index.test.js; grep -rn -i "statement\|policy" docs/providers/aws/guide/iam.md docs/providers/aws/events/streams.md; cat docs/providers/aws/events/streams.md; git log --oneline -- lib/plugins/aws/deploy/compile/events/stream | head; head -20 CHANGELOG.md
~~~

**Result 4**

~~~
exit code 0, 0.5s
lib/plugins/aws/lib/updateStack.js:75:        Statement: this.serverless.service.provider.stackPolicy,
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:9:    this.validateStatements(this.serverless.service.provider.iamRoleStatements);
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:76:          .Statement[0]
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:83:          .Statement[1]
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:105:            .Statement[0]
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:113:            .Statement[1]
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:127:      if (this.serverless.service.provider.iamRoleStatements) {
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:133:          .Statement = this.serverless.service.provider.compiledCloudFormationTemplate
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:137:          .Statement.concat(this.serverless.service.provider.iamRoleStatements);
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:144:  validateStatements(statements) {
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:145:    // Verify that iamRoleStatements (if present) is an array of { Effect: ...,
lib/plugins/aws/deploy/lib/mergeIamTemplates.js:168:        'iamRoleStatements should be an array of objects,',
lib/plugins/aws/deploy/compile/events/stream/index.js:95:            let streamStatement = {};
lib/plugins/aws/deploy/compile/events/stream/index.js:97:              streamStatement = {
lib/plugins/aws/deploy/compile/events/stream/index.js:108:              streamStatement = {
lib/plugins/aws/deploy/compile/events/stream/index.js:128:                .Statement;
lib/plugins/aws/deploy/compile/events/stream/index.js:135:                .Statement = statement.concat([streamStatement]);
271:      it('should add the necessary IAM role statements', () => {
272-        awsCompileStreamEvents.serverless.service.functions = {
273-          first: {
274-            events: [
275-              {
276-                stream: 'arn:aws:dynamodb:region:account:table/foo/stream/1',
277-              },
278-            ],
279-          },
280-        };
281-
282-        const iamRoleStatements = [
283-          {
284-            Effect: 'Allow',
285-            Action: [
286-              'dynamodb:GetRecords',
287-              'dynamodb:GetShardIterator',
288-              'dynamodb:DescribeStream',
289-              'dynamodb:ListStreams',
290-            ],
291-            Resource: 'arn:aws:dynamodb:region:account:table/foo/stream/1',
292-          },
293-        ];
294-
295-        awsCompileStreamEvents.compileStreamEvents();
296-
297-        expect(awsCompileStreamEvents.serverless.service.provider
298-          .compiledCloudFormationTemplate.Resources
299-          .IamPolicyLambdaExecution.Properties
300-          .PolicyDocument.Statement
301-        ).to.deep.equal(iamRoleStatements);
302-      });
303-    });
--
426:      it('should add the necessary IAM role statements', () => {
427-        awsCompileStreamEvents.serverless.service.functions = {
428-          first: {
429-            events: [
430-              {
431-                stream: 'arn:aws:kinesis:region:account:stream/foo',
432-              },
433-            ],
434-          },
435-        };
436-
437-        const iamRoleStatements = [
438-          {
439-            Effect: 'Allow',
440-            Action: [
441-              'kinesis:GetRecords',
442-              'kinesis:GetShardIterator',
443-              'kinesis:DescribeStream',
444-              'kinesis:ListStreams',
445-            ],
446-            Resource: 'arn:aws:kinesis:region:account:stream/foo',
447-          },
448-        ];
449-
450-        awsCompileStreamEvents.compileStreamEvents();
451-
452-        expect(awsCompileStreamEvents.serverless.service.provider
453-          .compiledCloudFormationTemplate.Resources
454-          .IamPolicyLambdaExecution.Properties
455-          .PolicyDocument.Statement
456-        ).to.deep.equal(iamRoleStatements);
457-      });
458-    });
--
476:    it('should not add the IAM role statements when stream events are not given', () => {
477-      awsCompileStreamEvents.serverless.service.functions = {
478-        first: {
479-          events: [],
480-        },
481-      };
482-
483-      awsCompileStreamEvents.compileStreamEvents();
484-
485-      expect(
486-        awsCompileStreamEvents.serverless.service.provider
487-          .compiledCloudFormationTemplate.Resources
488-          .IamPolicyLambdaExecution.Properties
489-          .PolicyDocument.Statement.length
490-      ).to.equal(0);
491-    });
492-
493-    it('should remove all non-alphanumerics from stream names for the resource logical ids', () => {
494-      awsCompileStreamEvents.serverless.service.functions = {
495-        first: {
496-          events: [
497-            {
498-              stream: 'arn:aws:kinesis:region:account:stream/some-long-name',
499-            },
500-          ],
501-        },
502-      };
503-
504-      awsCompileStreamEvents.compileStreamEvents();
505-
506-      expect(awsCompileStreamEvents.serverless.service
507-        .provider.compiledCloudFormationTemplate.Resources
508-      ).to.have.any.keys('FirstEventSourceMappingKinesisSomelongname');
docs/providers/aws/guide/iam.md:19:By default, one IAM Role is shared by all of the Lambda functions in your service. An IAM Policy is also created and is attached to that Role.  Also by default, your Lambda functions have permission create and write to CloudWatch logs, and if you have specified VPC security groups and subnets for your Functions to use then the EC2 rights necessary to attach to the VPC via an ENI will be added into the default IAM Policy.
docs/providers/aws/guide/iam.md:21:To add specific rights to this service-wide Role, define statements in `provider.iamRoleStatements` which will be merged into the generated policy.  As those statements will be merged into the CloudFormation template you can use `Join`, `Ref` or any other CloudFormation method or feature.
docs/providers/aws/guide/iam.md:28:  iamRoleStatements:
docs/providers/aws/guide/iam.md:52:That means that `iamRoleStatements` you've defined on the `provider` level won't be applied anymore. Furthermore, you need to provide the corresponding permissions for your Lambdas `logs` and [`stream`](../events/streams.md) events.
docs/providers/aws/guide/iam.md:56:Defining it on the provider will make the role referenced by the `role` value the default role for any Lambda without its own `role` declared. This is to say that defining a `role` attribute on individual functions will override any provider level declared role. If every function within your service has a role assigned to it (either via provider level `role` declaration, individual declarations, or a mix of the two) then the default role and policy will not be generated and added to your Cloud Formation Template.
docs/providers/aws/guide/iam.md:90:        AssumeRolePolicyDocument:
docs/providers/aws/guide/iam.md:92:          Statement:
docs/providers/aws/guide/iam.md:99:          - PolicyName: myPolicyName
docs/providers/aws/guide/iam.md:100:            PolicyDocument:
docs/providers/aws/guide/iam.md:102:              Statement:
docs/providers/aws/guide/iam.md:103:                - Effect: Allow # note that these rights are given in the default policy and are required if you want logs out of your lambda(s)
docs/providers/aws/guide/iam.md:143:        AssumeRolePolicyDocument:
docs/providers/aws/guide/iam.md:145:          Statement:
docs/providers/aws/guide/iam.md:152:          - PolicyName: myPolicyName
docs/providers/aws/guide/iam.md:153:            PolicyDocument:
docs/providers/aws/guide/iam.md:155:              Statement:
docs/providers/aws/guide/iam.md:174:        AssumeRolePolicyDocument:
docs/providers/aws/guide/iam.md:176:          Statement:
docs/providers/aws/guide/iam.md:183:          - PolicyName: myPolicyName
docs/providers/aws/guide/iam.md:184:            PolicyDocument:
docs/providers/aws/guide/iam.md:186:              Statement:
docs/providers/aws/guide/iam.md:187:                - Effect: Allow # note that these rights are given in the default policy and are required if you want logs out of your lambda(s)
docs/providers/aws/guide/iam.md:226:        AssumeRolePolicyDocument:
docs/providers/aws/guide/iam.md:228:          Statement:
docs/providers/aws/guide/iam.md:235:          - PolicyName: myPolicyName
docs/providers/aws/guide/iam.md:236:            PolicyDocument:
docs/providers/aws/guide/iam.md:238:              Statement:
docs/providers/aws/guide/iam.md:239:                - Effect: Allow # note that these rights are given in the default policy and are required if you want logs out of your lambda(s)
docs/providers/aws/guide/iam.md:258:        AssumeRolePolicyDocument:
docs/providers/aws/guide/iam.md:260:          Statement:
docs/providers/aws/guide/iam.md:267:          - PolicyName: myPolicyName
docs/providers/aws/guide/iam.md:268:            PolicyDocument:
docs/providers/aws/guide/iam.md:270:              Statement:
<!--
title: Serverless Framework - AWS Lambda Events - Kinesis & DynamoDB Streams
menuText: Kinesis & DynamoDB
menuOrder: 2
description:  Setting up AWS Kinesis Streams and AWS DynamoDB Streams Events with AWS Lambda via the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/streams)
<!-- DOCS-SITE-LINK:END -->

# DynamoDB / Kinesis Streams

This setup specifies that the `compute` function should be triggered whenever the corresponding DynamoDB table is modified (e.g. a new entry is added).

**Note:** The `stream` event will hook up your existing streams to a Lambda function. Serverless won't create a new stream for you.

```yml
functions:
  compute:
    handler: handler.compute
    events:
      - stream: arn:aws:dynamodb:region:XXXXXX:table/foo/stream/1970-01-01T00:00:00.000
      - stream:
          arn:
            Fn::GetAtt:
              - MyKinesisStream
              - Arn
```

## Setting the BatchSize and StartingPosition

This configuration sets up a disabled Kinesis stream event for the `preprocess` function which has a batch size of `100`. The starting position is
`LATEST`.

**Note:** The `stream` event will hook up your existing streams to a Lambda function. Serverless won't create a new stream for you.

```yml
functions:
  preprocess:
    handler: handler.preprocess
    events:
      - stream:
          arn: arn:aws:kinesis:region:XXXXXX:stream/foo
          batchSize: 100
          startingPosition: LATEST
          enabled: false
```
486df0c0 simplified the IAM role check + added tests
edd923f5 fix bug in event source mapping with custom IAM role
8aad2372 Refactor test structure
fef9b68e refactored naming-js method naming
61efd358 added logical id names in naming-js file
33c05f53 Add tests for stream events to not error out when default policy is not present
e76706fb Check if default policy is available when merging PolicyDocument statements for streams
c64a3b3b fix AWS event stream deploy fails if name contains underscore #2474
c273abec Move AwsProvider plugin into aws directory
c7b7472a Update provider properties in plugins
# 1.3.0 (02.12.2016)

## Features
* [Metrics support](https://serverless.com/framework/docs/providers/aws/cli-reference/metrics/) (#1650)
* [AWS credential setup command](https://serverless.com/framework/docs/providers/aws/cli-reference/config/) (#2623)
* Lambda versioning on each deploy (#2676)

## Improvements
* Documentation improvements with `serverless.yml` file reference (#2703)
* Display info how to use SLS_DEBUG (#2690)
* Drop `event.json` file on service creation (#2786)
* Refactored test structure (#2464)
* Automatic test detection (#1337)

## Bug Fixes
* Add DependsOn for Lamda functions and IamPolicyLambdaExecution (#2743)
* Add JSON data parsing for invoke command (#2685)
* Internal refactoring

## Meta

~~~

**Solver note**

~~~
Each stream event gets its own policy statement, and every function shares one policy, so I'm writing the tests first while keeping the plain string `Resource` for a single stream.


~~~

#### 5. edit

~~~
{
 "path": "lib/plugins/aws/deploy/compile/events/stream/index.test.js",
 "old": "    it('should not create event source mapping when stream events are not given', () => {",
 "new": "    describe('when multiple streams are given', () => {\n      const getStatements = () => awsCompileStreamEvents.serverless.service.provider\n        .compiledCloudFormationTemplate.Resources\n        .IamPolicyLambdaExecution.Properties\n        .PolicyDocument.Statement;\n\n      const getStatement = (service, resource) => ({\n        Effect: 'Allow',\n        Action: [\n          `${service}:GetRecords`,\n          `${service}:GetShardIterator`,\n          `${service}:DescribeStream`,\n          `${service}:ListStreams`,\n        ],\n        Resource: resource,\n      });\n\n      const table1 = 'arn:aws:dynamodb:us-east-1:***:table/table-1/stream/2016-01-01T00:00:00.000';\n      const table2 = 'arn:aws:dynamodb:us-east-1:***:table/table-2/stream/2016-01-01T00:00:00.000';\n      const kinesis1 = 'arn:aws:kinesis:region:account:stream/foo';\n      const kinesis2 = 'arn:aws:kinesis:region:account:stream/bar';\n\n      it('should create a single IAM role statement for all DynamoDB streams', () => {\n        awsCompileStreamEvents.serverless.service.functions = {\n          backup: { events: [{ stream: table1 }, { stream: { arn: table2 } }] },\n        };\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        expect(getStatements()).to.deep.equal([getStatement('dynamodb', [table1, table2])]);\n      });\n\n      it('should create a single IAM role statement for all Kinesis streams', () => {\n        awsCompileStreamEvents.serverless.service.functions = {\n          first: { events: [{ stream: kinesis1 }, { stream: { arn: kinesis2 } }] },\n        };\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        expect(getStatements()).to.deep.equal([getStatement('kinesis', [kinesis1, kinesis2])]);\n      });\n\n      it('should create one IAM role statement per stream type', () => {\n        awsCompileStreamEvents.serverless.service.functions = {\n          first: {\n            events: [\n              { stream: table1 },\n              { stream: kinesis1 },\n              { stream: table2 },\n              { stream: kinesis2 },\n            ],\n          },\n        };\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        expect(getStatements()).to.deep.equal([\n          getStatement('dynamodb', [table1, table2]),\n          getStatement('kinesis', [kinesis1, kinesis2]),\n        ]);\n      });\n\n      it('should share the IAM role statement between functions', () => {\n        awsCompileStreamEvents.serverless.service.functions = {\n          first: { events: [{ stream: table1 }] },\n          second: { events: [{ stream: table2 }] },\n        };\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        expect(getStatements()).to.deep.equal([getStatement('dynamodb', [table1, table2])]);\n      });\n\n      it('should list a stream which is used by multiple functions only once', () => {\n        awsCompileStreamEvents.serverless.service.functions = {\n          first: { events: [{ stream: table1 }] },\n          second: { events: [{ stream: table1 }, { stream: table2 }] },\n        };\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        expect(getStatements()).to.deep.equal([getStatement('dynamodb', [table1, table2])]);\n        expect(awsCompileStreamEvents.serverless.service.provider\n          .compiledCloudFormationTemplate.Resources\n        ).to.include.keys(\n          'FirstEventSourceMappingDynamodbTable1',\n          'SecondEventSourceMappingDynamodbTable1',\n          'SecondEventSourceMappingDynamodbTable2'\n        );\n      });\n\n      it('should keep the IAM role statements which are already in the policy', () => {\n        const customStatement = getStatement('dynamodb', ['*']);\n        awsCompileStreamEvents.serverless.service.provider\n          .compiledCloudFormationTemplate.Resources\n          .IamPolicyLambdaExecution.Properties\n          .PolicyDocument.Statement = [customStatement];\n        awsCompileStreamEvents.serverless.service.functions = {\n          first: { events: [{ stream: table1 }, { stream: table2 }] },\n        };\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        expect(getStatements()).to.deep.equal([\n          getStatement('dynamodb', ['*']),\n          getStatement('dynamodb', [table1, table2]),\n        ]);\n      });\n\n      it('should not exceed the maximum policy size with more than 50 streams', () => {\n        const events = [];\n        for (let i = 1; i <= 60; i++) {\n          events.push({ stream: table1.replace('table-1', `table-${i}`) });\n        }\n        awsCompileStreamEvents.serverless.service.functions = { backup: { events } };\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        expect(getStatements()[0].Resource).to.deep.equal(events.map(event => event.stream));\n        expect(JSON.stringify(getStatements()).length).to.be.below(10240);\n      });\n    });\n\n    it('should not create event source mapping when stream events are not given', () => {"
}
~~~

**Result 5**

~~~
Edited lib/plugins/aws/deploy/compile/events/stream/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
node_modules/.bin/mocha lib/plugins/aws/deploy/compile/events/stream/index.test.js 2>&1 | head -60
~~~

**Result 6**

~~~
exit code 0, 2.4s


  AwsCompileStreamEvents
    #constructor()
      ✓ should set the provider variable to be an instance of AwsProvider
    #compileStreamEvents()
      ✓ should throw an error if stream event type is not a string or an object
      ✓ should throw an error if the "arn" property is not given
      ✓ should not throw error or merge role statements if default policy is not present
      ✓ should not throw error if custom IAM role is set in function
      ✓ should not throw error if custom IAM role is set in provider
      ✓ should not create event source mapping when stream events are not given
      ✓ should not add the IAM role statements when stream events are not given
      ✓ should remove all non-alphanumerics from stream names for the resource logical ids
      when a DynamoDB stream ARN is given
        ✓ should create event source mappings when a DynamoDB stream ARN is given
        ✓ should add the necessary IAM role statements
      when a Kinesis stream ARN is given
        ✓ should create event source mappings when a Kinesis stream ARN is given
        ✓ should add the necessary IAM role statements
      when multiple streams are given
        1) should create a single IAM role statement for all DynamoDB streams
        2) should create a single IAM role statement for all Kinesis streams
        3) should create one IAM role statement per stream type
        4) should share the IAM role statement between functions
        5) should list a stream which is used by multiple functions only once
        6) should keep the IAM role statements which are already in the policy
        7) should not exceed the maximum policy size with more than 50 streams


  13 passing (172ms)
  7 failing

  1) AwsCompileStreamEvents #compileStreamEvents() when multiple streams are given should create a single IAM role statement for all DynamoDB streams:

      AssertionError: expected [ Array(2) ] to deeply equal [ Array(1) ]
      + expected - actual

             "dynamodb:DescribeStream"
             "dynamodb:ListStreams"
           ]
           "Effect": "Allow"
      -    "Resource": "arn:aws:dynamodb:us-east-1:***:table/table-1/stream/2016-01-01T00:00:00.000"
      -  }
      -  {
      -    "Action": [
      -      "dynamodb:GetRecords"
      -      "dynamodb:GetShardIterator"
      -      "dynamodb:DescribeStream"
      -      "dynamodb:ListStreams"
      +    "Resource": [
      +      "arn:aws:dynamodb:us-east-1:***:table/table-1/stream/2016-01-01T00:00:00.000"
      +      "arn:aws:dynamodb:us-east-1:***:table/table-2/stream/2016-01-01T00:00:00.000"
           ]
      -    "Effect": "Allow"
      -    "Resource": "arn:aws:dynamodb:us-east-1:***:table/table-2/stream/2016-01-01T00:00:00.000"
         }
       ]

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)

~~~

**Assistant**

~~~
All seven new tests fail for the reason in the issue. Now the fix.
~~~

#### 7. edit

~~~
{
 "path": "lib/plugins/aws/deploy/compile/events/stream/index.js",
 "old": "            // create type specific PolicyDocument statements\n            let streamStatement = {};\n            if (streamType === 'dynamodb') {\n              streamStatement = {\n                Effect: 'Allow',\n                Action: [\n                  'dynamodb:GetRecords',\n                  'dynamodb:GetShardIterator',\n                  'dynamodb:DescribeStream',\n                  'dynamodb:ListStreams',\n                ],\n                Resource: EventSourceArn,\n              };\n            } else {\n              streamStatement = {\n                Effect: 'Allow',\n                Action: [\n                  'kinesis:GetRecords',\n                  'kinesis:GetShardIterator',\n                  'kinesis:DescribeStream',\n                  'kinesis:ListStreams',\n                ],\n                Resource: EventSourceArn,\n              };\n            }\n\n            // update the PolicyDocument statements (if default policy is used)\n            if (this.serverless.service.provider.compiledCloudFormationTemplate\n              .Resources.IamPolicyLambdaExecution) {\n              const statement = this.serverless.service.provider.compiledCloudFormationTemplate\n                .Resources\n                .IamPolicyLambdaExecution\n                .Properties\n                .PolicyDocument\n                .Statement;\n\n              this.serverless.service.provider.compiledCloudFormationTemplate\n                .Resources\n                .IamPolicyLambdaExecution\n                .Properties\n                .PolicyDocument\n                .Statement = statement.concat([streamStatement]);\n            }\n",
 "new": "            // collect the ARNs so that each stream type only needs one PolicyDocument statement\n            const streamArns = streamType === 'dynamodb' ? dynamodbStreamArns : kinesisStreamArns;\n            streamArns.push(EventSourceArn);\n"
}
~~~

**Result 7**

~~~
Edited lib/plugins/aws/deploy/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/deploy/compile/events/stream/index.js",
 "old": "        });\n      }\n    });\n  }\n}\n",
 "new": "        });\n      }\n    });\n\n    this.addStreamStatement('dynamodb', dynamodbStreamArns);\n    this.addStreamStatement('kinesis', kinesisStreamArns);\n  }\n\n  // adds one statement which covers all the given streams to the default policy (if it's used)\n  addStreamStatement(service, streamArns) {\n    const policy = this.serverless.service.provider.compiledCloudFormationTemplate\n      .Resources.IamPolicyLambdaExecution;\n    const resources = _.uniq(streamArns);\n\n    if (!policy || !resources.length) {\n      return;\n    }\n\n    const policyDocument = policy.Properties.PolicyDocument;\n    policyDocument.Statement = policyDocument.Statement.concat([{\n      Effect: 'Allow',\n      Action: [\n        `${service}:GetRecords`,\n        `${service}:GetShardIterator`,\n        `${service}:DescribeStream`,\n        `${service}:ListStreams`,\n      ],\n      Resource: resources.length === 1 ? resources[0] : resources,\n    }]);\n  }\n}\n"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/deploy/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/aws/deploy/compile/events/stream/index.js",
 "old": "  compileStreamEvents() {\n",
 "new": "  compileStreamEvents() {\n    const dynamodbStreamArns = [];\n    const kinesisStreamArns = [];\n\n"
}
~~~

**Result 9**

~~~
Edited lib/plugins/aws/deploy/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 10. bash

~~~
{
 "command": "node_modules/.bin/mocha lib/plugins/aws/deploy/compile/events/stream/index.test.js 2>&1 | tail -40; node_modules/.bin/eslint lib/plugins/aws/deploy/compile/events/stream; node_modules/.bin/mocha 'lib/plugins/aws/**/*.test.js' -R dot 2>&1 | tail -30; git status --short",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 0, 18.8s


  AwsCompileStreamEvents
    #constructor()
      ✓ should set the provider variable to be an instance of AwsProvider
    #compileStreamEvents()
      ✓ should throw an error if stream event type is not a string or an object
      ✓ should throw an error if the "arn" property is not given
      ✓ should not throw error or merge role statements if default policy is not present
      ✓ should not throw error if custom IAM role is set in function
      ✓ should not throw error if custom IAM role is set in provider
      ✓ should not create event source mapping when stream events are not given
      ✓ should not add the IAM role statements when stream events are not given
      ✓ should remove all non-alphanumerics from stream names for the resource logical ids
      when a DynamoDB stream ARN is given
        ✓ should create event source mappings when a DynamoDB stream ARN is given
        ✓ should add the necessary IAM role statements
      when a Kinesis stream ARN is given
        ✓ should create event source mappings when a Kinesis stream ARN is given
        ✓ should add the necessary IAM role statements
      when multiple streams are given
        ✓ should create a single IAM role statement for all DynamoDB streams
        ✓ should create a single IAM role statement for all Kinesis streams
        ✓ should create one IAM role statement per stream type
        ✓ should share the IAM role statement between functions
        ✓ should list a stream which is used by multiple functions only once
        ✓ should keep the IAM role statements which are already in the policy
        ✓ should not exceed the maximum policy size with more than 50 streams


  20 passing (220ms)

(node:262) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:262) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:262) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․testtest․testtest․․․․․․․․․․
  ․․․․․․․․․․․․․․Serverless: 'Too many requests' received, sleeping 5 seconds
․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․Serverless: Getting all objects in S3 bucket...
․Serverless: Getting all objects in S3 bucket...
․Serverless: Removing objects in S3 bucket...
․Serverless: Removing objects in S3 bucket...
․․Serverless: Removing Stack...
․․․․․
  ․․․․․․․․

  509 passing (12s)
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



 M lib/plugins/aws/deploy/compile/events/stream/index.js
 M lib/plugins/aws/deploy/compile/events/stream/index.test.js
 M npm-shrinkwrap.json
?? artifact.zip
?? test.zip

~~~

**Assistant**

~~~
The three failures are timeouts in the invoke tests, which wait on stdin. I'll rerun those with stdin closed, and remove the zip files the test run left behind.
~~~

#### 11. bash

~~~
node_modules/.bin/mocha 'lib/plugins/aws/invoke*/**/*.test.js' -R dot </dev/null 2>&1 | grep -v Warning | tail -20; rm -f artifact.zip test.zip; git status --short; git diff lib/plugins/aws/deploy/compile/events/stream/index.js
~~~

**Result 11**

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

  3) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)



 M lib/plugins/aws/deploy/compile/events/stream/index.js
 M lib/plugins/aws/deploy/compile/events/stream/index.test.js
 M npm-shrinkwrap.json
diff --git a/lib/plugins/aws/deploy/compile/events/stream/index.js b/lib/plugins/aws/deploy/compile/events/stream/index.js
index 41dab7cc..fc174975 100644
--- a/lib/plugins/aws/deploy/compile/events/stream/index.js
+++ b/lib/plugins/aws/deploy/compile/events/stream/index.js
@@ -13,6 +13,9 @@ class AwsCompileStreamEvents {
   }

   compileStreamEvents() {
+    const dynamodbStreamArns = [];
+    const kinesisStreamArns = [];
+
     this.serverless.service.getAllFunctions().forEach((functionName) => {
       const functionObj = this.serverless.service.getFunction(functionName);

@@ -91,49 +94,9 @@ class AwsCompileStreamEvents {
               }
             `;

-            // create type specific PolicyDocument statements
-            let streamStatement = {};
-            if (streamType === 'dynamodb') {
-              streamStatement = {
-                Effect: 'Allow',
-                Action: [
-                  'dynamodb:GetRecords',
-                  'dynamodb:GetShardIterator',
-                  'dynamodb:DescribeStream',
-                  'dynamodb:ListStreams',
-                ],
-                Resource: EventSourceArn,
-              };
-            } else {
-              streamStatement = {
-                Effect: 'Allow',
-                Action: [
-                  'kinesis:GetRecords',
-                  'kinesis:GetShardIterator',
-                  'kinesis:DescribeStream',
-                  'kinesis:ListStreams',
-                ],
-                Resource: EventSourceArn,
-              };
-            }
-
-            // update the PolicyDocument statements (if default policy is used)
-            if (this.serverless.service.provider.compiledCloudFormationTemplate
-              .Resources.IamPolicyLambdaExecution) {
-              const statement = this.serverless.service.provider.compiledCloudFormationTemplate
-                .Resources
-                .IamPolicyLambdaExecution
-                .Properties
-                .PolicyDocument
-                .Statement;
-
-              this.serverless.service.provider.compiledCloudFormationTemplate
-                .Resources
-                .IamPolicyLambdaExecution
-                .Properties
-                .PolicyDocument
-                .Statement = statement.concat([streamStatement]);
-            }
+            // collect the ARNs so that each stream type only needs one PolicyDocument statement
+            const streamArns = streamType === 'dynamodb' ? dynamodbStreamArns : kinesisStreamArns;
+            streamArns.push(EventSourceArn);

             const newStreamObject = {
               [streamLogicalId]: JSON.parse(streamTemplate),
@@ -145,6 +108,32 @@ class AwsCompileStreamEvents {
         });
       }
     });
+
+    this.addStreamStatement('dynamodb', dynamodbStreamArns);
+    this.addStreamStatement('kinesis', kinesisStreamArns);
+  }
+
+  // adds one statement which covers all the given streams to the default policy (if it's used)
+  addStreamStatement(service, streamArns) {
+    const policy = this.serverless.service.provider.compiledCloudFormationTemplate
+      .Resources.IamPolicyLambdaExecution;
+    const resources = _.uniq(streamArns);
+
+    if (!policy || !resources.length) {
+      return;
+    }
+
+    const policyDocument = policy.Properties.PolicyDocument;
+    policyDocument.Statement = policyDocument.Statement.concat([{
+      Effect: 'Allow',
+      Action: [
+        `${service}:GetRecords`,
+        `${service}:GetShardIterator`,
+        `${service}:DescribeStream`,
+        `${service}:ListStreams`,
+      ],
+      Resource: resources.length === 1 ? resources[0] : resources,
+    }]);
   }
 }


~~~

**Assistant**

~~~
Closing stdin didn't help, so I'll run the same tests on a copy of the original code to see whether these failures were there before my change.
~~~

#### 12. bash

~~~
d=$(mktemp -d); git archive HEAD | tar x -C $d; ln -s $PWD/node_modules $d/node_modules; cd $d && node_modules/.bin/mocha 'lib/plugins/aws/invoke*/**/*.test.js' -R dot 2>&1 | grep -E "passing|failing|^  [0-9]\)"; rm -rf $d
~~~

**Result 12**

~~~
exit code 0, 9.2s
  39 passing (6s)
  3 failing
  1) AwsInvoke #extendedValidate() should resolve if path is not given:
  2) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
  3) AwsInvokeLocal #extendedValidate() should resolve if path is not given:

~~~

**Assistant**

~~~
Serverless now writes one policy statement per stream type (DynamoDB or Kinesis) that lists all the stream ARNs, instead of one statement per stream. In the new test with 60 DynamoDB streams, the generated stream statement stays under the 10,240-byte limit. I haven't run a real AWS deploy.

**What changed** (`lib/plugins/aws/deploy/compile/events/stream/index.js`)
- **Across functions:** all functions using the default role share one policy, so their streams are combined too. A stream used by several functions is listed once.
- **Unchanged:** event source mappings, your own `iamRoleStatements`, and services with a custom role and no default policy.
- **Single stream:** if there is only one stream of a type, `Resource` is still a plain string, because the existing tests expect that. IAM treats it the same as a one-item list.

**Turning it off (the issue's second suggestion):** I didn't add a new option. Setting a custom `role` on the provider, or on every function, already stops Serverless from generating the default policy. The size limit still exists, so a service with a very large number of streams could reach it, and a custom role with a wildcard is the way around that.

**Tests:** I added seven cases to the stream test file, covering:
- several streams of each type, and both types mixed
- streams shared between functions, and duplicates
- existing statements being kept
- the 60-stream size check

All seven failed before the fix and pass now, along with the existing stream tests, and lint is clean on the stream folder.

Of the wider AWS plugin tests, 509 pass and 3 fail. The failures are timeouts in the `AwsInvoke` and `AwsInvokeLocal` tests, and the same three fail on the original code. I didn't run tests outside the AWS plugin.
~~~

Session completed.
