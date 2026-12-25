# serverless__serverless-3457

Local evaluation result: resolved.

Submitted patch SHA-256: `45de9bd617d613e84ca4f54815b4ea97efc71b123571941eb41401ca1cf31315`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "IamPolicyLambdaExecution\|IamRoleLambdaExecution" lib --include=*.js --include=*.json | grep -v test; cat lib/plugins/aws/deploy/compile/events/stream/index.js; grep -n '"scripts"' -A12 package.json
~~~

**Result 1**

~~~
exit code 0, 0.3s
fea26994 Merge pull request #3454 from jthomas/master
ded0df60 Fix runtime
c345e9a9 Merge pull request #3344 from serverless/package-plugin
 M Dockerfile
 M npm-shrinkwrap.json
lib/plugins/aws/package/compile/events/stream/index.js:122:            let dependsOn = '"IamRoleLambdaExecution"';
lib/plugins/aws/package/compile/events/stream/index.js:189:          .Resources.IamRoleLambdaExecution) {
lib/plugins/aws/package/compile/events/stream/index.js:192:            .IamRoleLambdaExecution
lib/plugins/aws/package/compile/functions/index.js:53:        } else if (role === 'IamRoleLambdaExecution') {
lib/plugins/aws/package/compile/functions/index.js:57:            'IamRoleLambdaExecution',
lib/plugins/aws/package/compile/functions/index.js:154:      this.compileRole(newFunction, 'IamRoleLambdaExecution');
lib/plugins/aws/lib/naming.js:90:    return 'IamRoleLambdaExecution';
/usr/bin/cat: lib/plugins/aws/deploy/compile/events/stream/index.js: No such file or directory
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

~~~

#### 2. bash

~~~
cd /testbed; ls lib/plugins/aws/deploy/compile/events/stream lib/plugins/aws/deploy/lib; cat lib/plugins/aws/deploy/compile/events/stream/index.test.js; cat lib/plugins/aws/deploy/lib/mergeIamTemplates.js; cat lib/plugins/aws/deploy/compile/functions/index.js; git log --oneline -8 -- lib/plugins/aws/deploy/compile/events/stream
~~~

**Result 2**

~~~
exit code 0, 0.3s
/usr/bin/ls: cannot access 'lib/plugins/aws/deploy/compile/events/stream': No such file or directory
lib/plugins/aws/deploy/lib:
cleanupS3Bucket.js
cleanupS3Bucket.test.js
createStack.js
createStack.test.js
extendedValidate.js
uploadArtifacts.js
uploadArtifacts.test.js
/usr/bin/cat: lib/plugins/aws/deploy/compile/events/stream/index.test.js: No such file or directory
/usr/bin/cat: lib/plugins/aws/deploy/lib/mergeIamTemplates.js: No such file or directory
/usr/bin/cat: lib/plugins/aws/deploy/compile/functions/index.js: No such file or directory
e38f2258 seperated packaging and deployment
8f7584b3 Enforce schema on dynamic stream ARNs
2c01c06d LINT FOR THE LINTING GODS
9ca9baab Add tests for dynamic ARNs
b42585f5 Fix lint errors
9ab56970 Patch DynamoDB and kinesis stream detection to allow use of GetAtt/ImportValue
6ee79305 Replace remaning IamPolicyLambdaExecution’s with IamRoleLambdaExecution
c8632dde Migrated IamPolicyLambdaExecution resource statements towards inline polices within the IamRoleLambdaExecution resource

~~~

#### 3. bash

~~~
cd /testbed/lib/plugins/aws/package; cat compile/events/stream/index.js; sed -n 1,175p compile/functions/index.js; cat lib/mergeIamTemplates.js; grep -rn "DependsOn\|dependsOn" /testbed/lib/plugins/aws --include=*.js | grep -v "test.js"
~~~

**Result 3**

~~~
exit code 0, 0.2s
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
              if (typeof event.stream.arn !== 'string') {
                // for dynamic arns (GetAtt/ImportValue)
                if (!event.stream.type) {
                  const errorMessage = [
                    `Missing "type" property for stream event in function "${functionName}"`,
                    ' If the "arn" property on a stream is a complex type (such as Fn::GetAtt)',
                    ' then a "type" must be provided for the stream, either "kinesis" or,',
                    ' "dynamodb". Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes
                    .Error(errorMessage);
                }
                if (Object.keys(event.stream.arn).length !== 1
                    || !(_.has(event.stream.arn, 'Fn::ImportValue')
                          || _.has(event.stream.arn, 'Fn::GetAtt'))) {
                  const errorMessage = [
                    `Bad dynamic ARN property on stream event in function "${functionName}"`,
                    ' If you use a dynamic "arn" (such as with Fn::GetAtt or Fn::ImportValue)',
                    ' there must only be one key (either Fn::GetAtt or Fn::ImportValue) in the arn',
                    ' object. Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes
                    .Error(errorMessage);
                }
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

            const streamType = event.stream.type || EventSourceArn.split(':')[2];
            const streamName = (function () {
              if (EventSourceArn['Fn::GetAtt']) {
                return EventSourceArn['Fn::GetAtt'][0];
              } else if (EventSourceArn['Fn::ImportValue']) {
                return EventSourceArn['Fn::ImportValue'];
              }
              return EventSourceArn.split('/')[1];
            }());

            const lambdaLogicalId = this.provider.naming
              .getLambdaLogicalId(functionName);
            const streamLogicalId = this.provider.naming
              .getStreamLogicalId(functionName, streamType, streamName);

            const funcRole = functionObj.role || this.serverless.service.provider.role;
            let dependsOn = '"IamRoleLambdaExecution"';
            if (funcRole) {
              if ( // check whether the custom role is an ARN
                typeof funcRole === 'string' &&
                funcRole.indexOf(':') !== -1
              ) {
                dependsOn = '[]';
              } else if ( // otherwise, check if we have an in-service reference to a role ARN
                typeof funcRole === 'object' &&
                'Fn::GetAtt' in funcRole &&
                Array.isArray(funcRole['Fn::GetAtt']) &&
                funcRole['Fn::GetAtt'].length === 2 &&
                typeof funcRole['Fn::GetAtt'][0] === 'string' &&
                typeof funcRole['Fn::GetAtt'][1] === 'string' &&
                funcRole['Fn::GetAtt'][1] === 'Arn'
              ) {
                dependsOn = `"${funcRole['Fn::GetAtt'][0]}"`;
              }
            }
            const streamTemplate = `
              {
                "Type": "AWS:
...[6545 characters omitted]...
ze)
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

    newFunction.DependsOn = [this.provider.naming.getLogGroupLogicalId(functionName)]
      .concat(newFunction.DependsOn || []);

    const functionLogicalId = this.provider.naming
      .getLambdaLogicalId(functionName);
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
    // resolve early if no functions are provided
    if (!this.serverless.service.getAllFunctions().length) {
      return BbPromise.resolve();
    }

    // create log group resources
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
    });

    // resolve early if provider level role is provided
    if ('role' in this.serverless.service.provider) {
      return BbPromise.resolve();
    }

    // resolve early if all functions contain a custom role
    const customRolesProvided = [];
    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObject = this.serverless.service.getFunction(functionName);
      customRolesProvided.push('role' in functionObject);
    });
    if (_.isEqual(_.uniq(customRolesProvided), [true])) {
      return BbPromise.resolve();
    }

    // merge in the iamRoleLambdaTemplate
    const iamRoleLambdaExecutionTemplate = this.serverless.utils.readFileSync(
      path.join(this.serverless.config.serverlessPath,
        'plugins',
        'aws',
        'package',
        'lib',
        'iam-role-lambda-execution-template.json')
    );
    iamRoleLambdaExecutionTemplate.Properties.Path = this.provider.naming.getRolePath();
    iamRoleLambdaExecutionTemplate.Properties.RoleName = this.provider.naming.getRoleName();
    iamRoleLambdaExecutionTemplate.Properties.Policies[0]
      .PolicyName = this.provider.naming.getPolicyName();

    _.merge(
      this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
      {
        [this.provider.naming.getRoleLogicalId()]: iamRoleLambdaExecutionTemplate,
      }
    );

    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObject = this.serverless.service.getFunction(functionName);

      this.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[this.provider.naming.getRoleLogicalId()]
        .Properties
        .Policies[0]
        .PolicyDocument
        .Statement[0]
        .Resource
        .push({ 'Fn::Sub': 'arn:aws:logs:${AWS::Region}:${AWS::AccountId}' +
          `:log-group:${this.provider.naming.getLogGroupName(functionObject.name)}:*` });

      this.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[this.provider.naming.getRoleLogicalId()]
        .Properties
        .Policies[0]
        .PolicyDocument
        .Statement[1]
        .Resource
        .push({ 'Fn::Sub': 'arn:aws:logs:${AWS::Region}:${AWS::AccountId}' +
          `:log-group:${this.provider.naming.getLogGroupName(functionObject.name)}:*:*` });
    });

    if (this.serverless.service.provider.iamRoleStatements) {
      // add custom iam role statements
      this.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[this.provider.naming.getRoleLogicalId()]
        .Properties
        .Policies[0]
        .PolicyDocument
        .Statement = this.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[this.provider.naming.getRoleLogicalId()]
          .Properties
          .Policies[0]
          .PolicyDocument
          .Statement.concat(this.serverless.service.provider.iamRoleStatements);
    }

    // check if one of the functions contains vpc configuration
    const vpcConfigProvided = [];
    this.serverless.service.getAllFunctions().forEach((functionName) => {
      const functionObject = this.serverless.service.getFunction(functionName);
      if ('vpc' in functionObject) {
        vpcConfigProvided.push(true);
      }
    });

    if (_.includes(vpcConfigProvided, true) || this.serverless.service.provider.vpc) {
      // add managed iam policy to allow ENI management
      this.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[this.provider.naming.getRoleLogicalId()]
        .Properties
        .ManagedPolicyArns = [
          'arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole',
        ];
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
/testbed/lib/plugins/aws/package/compile/events/stream/index.js:122:            let dependsOn = '"IamRoleLambdaExecution"';
/testbed/lib/plugins/aws/package/compile/events/stream/index.js:128:                dependsOn = '[]';
/testbed/lib/plugins/aws/package/compile/events/stream/index.js:138:                dependsOn = `"${funcRole['Fn::GetAtt'][0]}"`;
/testbed/lib/plugins/aws/package/compile/events/stream/index.js:144:                "DependsOn": ${dependsOn},
/testbed/lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:84:                "DependsOn": "${lambdaPermissionLogicalId}",
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/deployment.js:18:        DependsOn: this.apiGatewayMethodLogicalIds,
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/apiKeys.js:34:            DependsOn: this.apiGatewayDeploymentLogicalId,
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/authorization.js:22:        DependsOn: authorizerLogicalId,
/testbed/lib/plugins/aws/package/compile/functions/index.js:41:          compiledFunction.DependsOn = [role['Fn::GetAtt'][0]];
/testbed/lib/plugins/aws/package/compile/functions/index.js:56:          compiledFunction.DependsOn = [
/testbed/lib/plugins/aws/package/compile/functions/index.js:62:          compiledFunction.DependsOn = [role];
/testbed/lib/plugins/aws/package/compile/functions/index.js:171:    newFunction.DependsOn = [this.provider.naming.getLogGroupLogicalId(functionName)]
/testbed/lib/plugins/aws/package/compile/functions/index.js:172:      .concat(newFunction.DependsOn || []);

~~~

#### 4. bash

~~~
cd /testbed/lib/plugins/aws/package; sed -n 1,420p compile/events/stream/index.test.js; grep -n "role" -r compile/functions/index.test.js | head -60; grep -rn "role" /testbed/docs/providers/aws/guide/iam.md /testbed/docs/providers/aws/events/streams.md
~~~

**Result 4**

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
        IamRoleLambdaExecution: {
          Properties: {
            Policies: [
              {
                PolicyDocument: {
                  Statement: [],
                },
              },
            ],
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

    it('should throw an error if the "arn" property contains an unsupported stream type', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [
            {
              stream: {
                arn: 'arn:aws:NOT-SUPPORTED:us-east-1:123456789012:stream/myStream',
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

      // pretend that the default IamRoleLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamRoleLambdaExecution = null;

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamRoleLambdaExecution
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

      // pretend that the default IamRoleLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamRoleLambdaExecution = null;

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn).to.be.instanceof(Array);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn.length).to.equal(0);
      expect(awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamRoleLambdaExecution
      ).to.equal(null);
    });

    it('should not throw error if custom IAM role reference is set in function', () => {
      const roleLogicalId = 'RoleLogicalId';
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          role: { 'Fn::GetAtt': [roleLogicalId, 'Arn'] },
          events: [
            {
              // doesn't matter if DynamoDB or Kinesis stream
              stream: 'arn:aws:dynamodb:region:account:table/foo/stream/1',
            },
          ],
        },
      };

      // pretend that the default IamRoleLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.IamRoleLambdaExecution = null;

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn).to.equal(roleLogicalId);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.IamRoleLambdaExecution).to.equal(null);
    });

    it('should not throw error if custom IAM role is set in provider', () => {
      awsCompileStreamEvents.serverless.service.functions = {
        first: {
          events: [
            {
              // doesn't matter if DynamoDB or Kinesis stream

...[6742 characters omitted]...
expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingDynamodbBaz
          .Properties.EventSourceArn
        ).to.equal(
          awsCompileStreamEvents.serverless.service.functions.first.events[2]
          .stream
        );
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingDynamodbBaz
          .Properties.BatchSize
        ).to.equal(10);
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingDynamodbBaz
          .Properties.StartingPosition
        ).to.equal('TRIM_HORIZON');
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.FirstEventSourceMappingDynamodbBaz
          .Properties.Enabled
        ).to.equal('True');
      });

      it('should allow specifying DynamoDB and Kinesis streams as CFN reference types', () => {
        awsCompileStreamEvents.serverless.service.functions = {
          first: {
            events: [
              {
                stream: {
                  arn: { 'Fn::GetAtt': ['SomeDdbTable', 'StreamArn'] },
                  type: 'dynamodb',
                },
              },
              {
                stream: {
                  arn: { 'Fn::ImportValue': 'ForeignKinesis' },
                  type: 'kinesis',
                },
              },
            ],
          },
        };

        awsCompileStreamEvents.compileStreamEvents();

        // dynamodb version
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources
          .FirstEventSourceMappingDynamodbSomeDdbTable.Properties.EventSourceArn
        ).to.deep.equal(
          { 'Fn::GetAtt': ['SomeDdbTable', 'StreamArn'] }
        );
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources.IamRoleLambdaExecution
          .Properties.Policies[0].PolicyDocument.Statement[0]
        ).to.deep.equal(
          {
            Action: [
              'dynamodb:GetRecords',
              'dynamodb:GetShardIterator',
              'dynamodb:DescribeStream',
              'dynamodb:ListStreams',
            ],
            Effect: 'Allow',
            Resource: [
              {
                'Fn::GetAtt': [
                  'SomeDdbTable',
                  'StreamArn',
                ],
              },
            ],
          }
        );
        // and now kinesis
        expect(awsCompileStreamEvents.serverless.service
          .provider.compiledCloudFormationTemplate.Resources
          .FirstEventSourceMappingKinesisForeignKinesis.Properties.EventSourceArn
        ).to.deep.equal(
          { 'Fn::ImportValue': 'ForeignKinesis' }
        );
      });

      it('fails if Fn::GetAtt/dynamic stream ARN is used without a type', () => {
        awsCompileStreamEvents.serverless.service.functions = {
          first: {
            events: [
              {
                stream: {
                  arn: { 'Fn::GetAtt': ['SomeDdbTable', 'StreamArn'] },
                },
              },
            ],
          },
        };

        expect(() => awsCompileStreamEvents.compileStreamEvents()).to.throw(Error);
      });

      it('fails if keys other than Fn::GetAtt/ImportValue are used for dynamic stream ARN', () => {
        awsCompileStreamEvents.serverless.service.functions = {
110:    it('should add an ARN provider role', () => {
112:      awsCompileFunctions.serverless.service.provider.role = 'arn:aws:xxx:*:*';
126:      ).to.deep.equal(awsCompileFunctions.serverless.service.provider.role);
129:    it('should add a logical role name provider role', () => {
131:      awsCompileFunctions.serverless.service.provider.role = 'LogicalNameRole';
148:          awsCompileFunctions.serverless.service.provider.role,
154:    it('should add a "Fn::GetAtt" Object provider role', () => {
156:      awsCompileFunctions.serverless.service.provider.role = {
176:      ).to.deep.equal(awsCompileFunctions.serverless.service.provider.role);
179:    it('should add an ARN function role', () => {
185:          role: 'arn:aws:xxx:*:*',
195:      ).to.deep.equal(awsCompileFunctions.serverless.service.functions.func.role);
198:    it('should add a logical role name function role', () => {
204:          role: 'LogicalRoleName',
217:          awsCompileFunctions.serverless.service.functions.func.role,
223:    it('should add a "Fn::GetAtt" Object function role', () => {
229:          role: {
245:      ).to.deep.equal(awsCompileFunctions.serverless.service.functions.func.role);
248:    it('should add a "Fn::ImportValue" Object function role', () => {
254:          role: {
266:      ).to.deep.equal(awsCompileFunctions.serverless.service.functions.func.role);
269:    it('should prefer function declared role over provider declared role', () => {
271:      awsCompileFunctions.serverless.service.provider.role = 'arn:aws:xxx:*:*';
276:          role: 'arn:aws:xxx:*:*',
286:      ).to.equal(awsCompileFunctions.serverless.service.functions.func.role);
289:    it('should add function declared roles', () => {
295:          role: 'arn:aws:xx0:*:*',
300:          role: 'arn:aws:xx1:*:*',
310:      ).to.deep.equal(awsCompileFunctions.serverless.service.functions.func0.role);
316:      ).to.deep.equal(awsCompileFunctions.serverless.service.functions.func1.role);
319:    it('should add function declared role and fill in with provider role', () => {
321:      awsCompileFunctions.serverless.service.provider.role = 'arn:aws:xxx:*:*';
330:          role: 'arn:aws:xx1:*:*',
340:      ).to.deep.equal(awsCompileFunctions.serverless.service.provider.role);
346:      ).to.deep.equal(awsCompileFunctions.serverless.service.functions.func1.role);
1011:    it('adds the default role with DependsOn values', () => {
1012:      const role = 'IamRoleLambdaExecution';
1014:      awsCompileFunctions.compileRole(resource, role);
1018:          role,
1023:              role,
1031:    it('adds a role based on a logical name with DependsOn values', () => {
1032:      const role = 'LogicalRoleName';
1034:      awsCompileFunctions.compileRole(resource, role);
1038:          role,
1043:              role,
1051:    it('adds a role based on a Fn::GetAtt with DependsOn values', () => {
1052:      const role = { 'Fn::GetAtt': ['Foo', 'Arn'] };
1054:      awsCompileFunctions.compileRole(resource, role);
1061:          Role: role,
1066:    it('adds a role based on a Fn::ImportValue', () => {
1067:      const role = { 'Fn::ImportValue': 'Foo' };
1069:      awsCompileFunctions.compileRole(resource, role);
1073:          Role: role,
1078:    it('adds a role based on a predefined arn string', () => {
1079:      const role = 'arn:aws:xxx:*:*';
1081:      awsCompileFunctions.compileRole(resource, role);
1085:          Role: role,
1092:        const role = { Ref: 'Foo' };
1096:          awsCompileFunctions.compileRole(resource, role)
1101:        const role = new Buffer('Foo');
/testbed/docs/providers/aws/guide/iam.md:51:**WARNING:** You need to take care of the overall role setup as soon as you define custom roles.
/testbed/docs/providers/aws/guide/iam.md:55:Serverless empowers you to define custom roles and apply them to your functions on a provider or individual function basis. To do this, you must declare a `role` attribute at the level at which you would like the role to be applied.
/testbed/docs/providers/aws/guide/iam.md:57:Defining it on the provider will make the role referenced by the `role` value the default role for any Lambda without its own `role` declared. This is to say that defining a `role` attribute on individual functions will override any provider level declared role. If every function within your service has a role assigned to it (either via provider level `role` declaration, individual declarations, or a mix of the two) then the default role and policy will not be generated and added to your Cloud Formation Template.
/testbed/docs/providers/aws/guide/iam.md:59:The `role` attribute can have a value of the logical name of the role, the ARN of the role, or an object that will resolve in the ARN of the role. The declaration `{ function: { role: 'myRole' } }` will result in `{ 'Fn::GetAtt': ['myRole', 'Arn'] }`. You can of course just declare an ARN like so `{ function: { role: 'an:aws:arn:xxx:*:*' } }`. This use case is primarily for those who must create their roles and / or policies via a means outside of Serverless.
/testbed/docs/providers/aws/guide/iam.md:61:Here are some examples of using these capabilities to specify Lambda roles.
/testbed/docs/providers/aws/guide/iam.md:71:  role: myDefaultRole                                                  # must validly reference a role defined in the service
/testbed/docs/providers/aws/guide/iam.md:72:  role: arn:aws:iam::0123456789:role//my/default/path/roleInMyAccount  # must validly reference a role defined in your account
/testbed/docs/providers/aws/guide/iam.md:73:  role:                                                                # must validly resolve to the ARN of a role you have the rights to use
/testbed/docs/providers/aws/guide/iam.md:80:    ... # does not define role
/testbed/docs/providers/aws/guide/iam.md:82:    ... # does not define role
/testbed/docs/providers/aws/guide/iam.md:101:          - arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole
/testbed/docs/providers/aws/guide/iam.md:130:  ... # does not define role
/testbed/docs/providers/aws/guide/iam.md:134:    role: myCustRole0
/testbed/docs/providers/aws/guide/iam.md:137:    role: myCustRole1
/testbed/docs/providers/aws/guide/iam.md:214:  role: myDefaultRole
/testbed/docs/providers/aws/guide/iam.md:218:    role: myCustRole0
/testbed/docs/providers/aws/guide/iam.md:221:    ... # does not define role

~~~

#### 5. bash

~~~
cd /testbed/lib/plugins/aws/package; sed -n 118,215p compile/events/stream/index.js; sed -n 1,75p compile/functions/index.js;  sed -n 148,240p compile/events/stream/index.test.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
            const streamLogicalId = this.provider.naming
              .getStreamLogicalId(functionName, streamType, streamName);

            const funcRole = functionObj.role || this.serverless.service.provider.role;
            let dependsOn = '"IamRoleLambdaExecution"';
            if (funcRole) {
              if ( // check whether the custom role is an ARN
                typeof funcRole === 'string' &&
                funcRole.indexOf(':') !== -1
              ) {
                dependsOn = '[]';
              } else if ( // otherwise, check if we have an in-service reference to a role ARN
                typeof funcRole === 'object' &&
                'Fn::GetAtt' in funcRole &&
                Array.isArray(funcRole['Fn::GetAtt']) &&
                funcRole['Fn::GetAtt'].length === 2 &&
                typeof funcRole['Fn::GetAtt'][0] === 'string' &&
                typeof funcRole['Fn::GetAtt'][1] === 'string' &&
                funcRole['Fn::GetAtt'][1] === 'Arn'
              ) {
                dependsOn = `"${funcRole['Fn::GetAtt'][0]}"`;
              }
            }
            const streamTemplate = `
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
                  "StartingPosition": "${StartingPosition}",
                  "Enabled": "${Enabled}"
                }
              }
            `;

            // add event source ARNs to PolicyDocument statements
            if (streamType === 'dynamodb') {
              dynamodbStreamStatement.Resource.push(EventSourceArn);
            } else if (streamType === 'kinesis') {
              kinesisStreamStatement.Resource.push(EventSourceArn);
            } else {
              const errorMessage = [
                `Stream event of function '${functionName}' had unsupported stream type of`,
                ` '${streamType}'. Valid stream event source types include 'dynamodb' and`,
                ' \'kinesis\'. Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes
                .Properties
                .Policies[0]
                .PolicyDocument
                .Error(errorMessage);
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
          .Resources.IamRoleLambdaExecution) {
          const statement = this.serverless.service.provider.compiledCloudFormationTemplate
            .Resources
            .IamRoleLambdaExecution
            .Properties
            .Policies[0]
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
'use strict';

const crypto = require('crypto');
const fs = require('fs');
const _ = require('lodash');
const path = require('path');

class AwsCompileFunctions {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    const servicePath = this.serverless.config.servicePath || '';
    this.packagePath = this.serverless.service.package.path ||
      path.join(servicePath || '.', '.serverless');

    this.provider = this.serverless.getProvider('aws');

    this.compileFunctions = this.compileFunctions.bind(this);
    this.compileFunction = this.compileFunction.bind(this);

    if (this.serverless.service.provider.versionFunctions === undefined ||
        this.serverless.service.provider.versionFunctions === null) {
      this.serverless.service.provider.versionFunctions = true;
    }

    this.hooks = {
      'package:compileFunctions': this.compileFunctions,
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
    functionObject.package = functionObject.package || {};

    const serviceArtifactFileName = this.provider.naming.getServiceArtifactName();
            },
          ],
        },
      };

      // pretend that the default IamRoleLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.IamRoleLambdaExecution = null;

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn).to.equal(roleLogicalId);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.IamRoleLambdaExecution).to.equal(null);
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

      // pretend that the default IamRoleLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamRoleLambdaExecution = null;

      awsCompileStreamEvents.serverless.service.provider
        .role = 'arn:aws:iam::account:role/foo';

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn).to.be.instanceof(Array);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn.length).to.equal(0);
      expect(awsCompileStreamEvents.serverless.service.provider
        .compiledCloudFormationTemplate.Resources
        .IamRoleLambdaExecution
      ).to.equal(null);
    });

    it('should not throw error if custom IAM role reference is set in provider', () => {
      const roleLogicalId = 'RoleLogicalId';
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

      // pretend that the default IamRoleLambdaExecution is not in place
      awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.IamRoleLambdaExecution = null;

      awsCompileStreamEvents.serverless.service.provider
        .role = { 'Fn::GetAtt': [roleLogicalId, 'Arn'] };

      expect(() => { awsCompileStreamEvents.compileStreamEvents(); }).to.not.throw(Error);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.FirstEventSourceMappingDynamodbFoo.DependsOn).to.equal(roleLogicalId);
      expect(awsCompileStreamEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.IamRoleLambdaExecution).to.equal(null);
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
                  arn: 'arn:aws:dynamodb:region:account:table/bar/stream/2',
                },
              },
              {

~~~

#### 6. bash

~~~
cd /testbed/lib/plugins/aws/package; sed -n 1045,1115p compile/functions/index.test.js; sed -n 80,95p ../lib/naming.js; grep -n "ImportValue" -B4 -A4 /testbed/docs/providers/aws/guide/iam.md; sed -n 70,78p /testbed/docs/providers/aws/guide/iam.md; cd /testbed; node -v; node_modules/.bin/mocha --require=sinon-bluebird lib/plugins/aws/package/compile/events/stream/index.test.js 2>&1 | tail -40
~~~

**Result 6**

~~~
exit code 0, 1.8s
            ],
          },
        },
      });
    });

    it('adds a role based on a Fn::GetAtt with DependsOn values', () => {
      const role = { 'Fn::GetAtt': ['Foo', 'Arn'] };
      const resource = { Properties: {} };
      awsCompileFunctions.compileRole(resource, role);

      expect(resource).to.deep.equal({
        DependsOn: [
          'Foo',
        ],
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
          Role: role,
        },
      });
    });

    describe('Errors if unsupported object type is provided', () => {
      it('should throw for object type { Ref: "Foo" }', () => {
        const role = { Ref: 'Foo' };
        const resource = { Properties: {} };

        expect(() =>
          awsCompileFunctions.compileRole(resource, role)
        ).to.throw(Error);
      });

      it('should throw for object type Buffer', () => {
        const role = new Buffer('Foo');
        const resource = { Properties: {} };

        expect(() =>
          awsCompileFunctions.compileRole(resource, role)
        ).to.throw(Error);
      });

      it('should throw for object type Array', () => {
        const role = [1, 2, 3];
        const resource = { Properties: {} };

        expect(() =>
          awsCompileFunctions.compileRole(resource, role)
        ).to.throw(Error);
        [
          this.provider.serverless.service.service,
          this.provider.getStage(),
          this.provider.getRegion(),
          'lambdaRole',
        ],
      ],
    };
  },
  getRoleLogicalId() {
    return 'IamRoleLambdaExecution';
  },

  // Policy
  getPolicyName() {
    return { // TODO should probably have name ordered and altered as above - see AWS docs
  # declare one of the following...
  role: myDefaultRole                                                  # must validly reference a role defined in the service
  role: arn:aws:iam::0123456789:role//my/default/path/roleInMyAccount  # must validly reference a role defined in your account
  role:                                                                # must validly resolve to the ARN of a role you have the rights to use
    Fn::GetAtt:
      - myRole
      - Arn

functions:
v16.20.2


  AwsCompileStreamEvents
    #constructor()
      ✓ should set the provider variable to be an instance of AwsProvider
    #compileStreamEvents()
      ✓ should throw an error if stream event type is not a string or an object
      ✓ should throw an error if the "arn" property is not given
      ✓ should throw an error if the "arn" property contains an unsupported stream type
      ✓ should not throw error or merge role statements if default policy is not present
      ✓ should not throw error if custom IAM role is set in function
      ✓ should not throw error if custom IAM role reference is set in function
      ✓ should not throw error if custom IAM role is set in provider
      ✓ should not throw error if custom IAM role reference is set in provider
      ✓ should not create event source mapping when stream events are not given
      ✓ should not add the IAM role statements when stream events are not given
      ✓ should remove all non-alphanumerics from stream names for the resource logical ids
      when a DynamoDB stream ARN is given
        ✓ should create event source mappings when a DynamoDB stream ARN is given
        ✓ should allow specifying DynamoDB and Kinesis streams as CFN reference types
        ✓ fails if Fn::GetAtt/dynamic stream ARN is used without a type
        ✓ fails if keys other than Fn::GetAtt/ImportValue are used for dynamic stream ARN
        ✓ should add the necessary IAM role statements
      when a Kinesis stream ARN is given
        ✓ should create event source mappings when a Kinesis stream ARN is given
        ✓ should add the necessary IAM role statements


  19 passing (116ms)


~~~

**Solver note**

~~~
The stream compiler only honours ARN and Fn::GetAtt roles, so logical names and Fn::ImportValue fall back to the default role. I'm writing tests for that case first.


~~~

#### 7. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/stream/index.test.js",
 "old": "    describe('when a DynamoDB stream ARN is given', () => {\n",
 "new": "    describe('when a custom role is not an ARN', () => {\n      const compileDependsOn = (functionRole, providerRole) => {\n        const service = awsCompileStreamEvents.serverless.service;\n        service.functions = {\n          first: {\n            events: [\n              {\n                stream: {\n                  arn: 'arn:aws:kinesis:ap-southeast-1:XXXXXXXXXXX:stream/StreamTest',\n                  batchSize: 100,\n                  startingPosition: 'LATEST',\n                  enabled: false,\n                },\n              },\n            ],\n          },\n        };\n        if (functionRole) service.functions.first.role = functionRole;\n        if (providerRole) service.provider.role = providerRole;\n\n        // pretend that the default IamRoleLambdaExecution is not in place\n        service.provider.compiledCloudFormationTemplate.Resources.IamRoleLambdaExecution = null;\n\n        awsCompileStreamEvents.compileStreamEvents();\n\n        const resources = service.provider.compiledCloudFormationTemplate.Resources;\n        expect(resources.IamRoleLambdaExecution).to.equal(null);\n        return resources.FirstEventSourceMappingKinesisStreamTest.DependsOn;\n      };\n\n      it('should depend on the role if its logical name is set in provider', () => {\n        expect(compileDependsOn(null, 'testKinesisStream')).to.equal('testKinesisStream');\n      });\n\n      it('should depend on the role if its logical name is set in function', () => {\n        expect(compileDependsOn('testKinesisStream')).to.equal('testKinesisStream');\n      });\n\n      it('should prefer the logical name set in function over the one in provider', () => {\n        expect(compileDependsOn('functionRole', 'providerRole')).to.equal('functionRole');\n      });\n\n      it('should not depend on a role if a Fn::ImportValue is set in provider', () => {\n        expect(compileDependsOn(null, { 'Fn::ImportValue': 'Foo' })).to.deep.equal([]);\n      });\n\n      it('should not depend on a role if a Fn::ImportValue is set in function', () => {\n        expect(compileDependsOn({ 'Fn::ImportValue': 'Foo' })).to.deep.equal([]);\n      });\n\n      it('should depend on the default role if no custom role is set', () => {\n        expect(compileDependsOn()).to.equal('IamRoleLambdaExecution');\n      });\n    });\n\n    describe('when a DynamoDB stream ARN is given', () => {\n"
}
~~~

**Result 7**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/stream/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; node_modules/.bin/mocha --require=sinon-bluebird lib/plugins/aws/package/compile/events/stream/index.test.js 2>&1 | grep -A60 "passing" | grep -v "  at "
~~~

**Result 8**

~~~
exit code 0, 1.6s
  20 passing (121ms)
  5 failing

  1) AwsCompileStreamEvents #compileStreamEvents() when a custom role is not an ARN should depend on the role if its logical name is set in provider:

      AssertionError: expected 'IamRoleLambdaExecution' to equal 'testKinesisStream'
      + expected - actual

      -IamRoleLambdaExecution
      +testKinesisStream


  2) AwsCompileStreamEvents #compileStreamEvents() when a custom role is not an ARN should depend on the role if its logical name is set in function:

      AssertionError: expected 'IamRoleLambdaExecution' to equal 'testKinesisStream'
      + expected - actual

      -IamRoleLambdaExecution
      +testKinesisStream


  3) AwsCompileStreamEvents #compileStreamEvents() when a custom role is not an ARN should prefer the logical name set in function over the one in provider:

      AssertionError: expected 'IamRoleLambdaExecution' to equal 'functionRole'
      + expected - actual

      -IamRoleLambdaExecution
      +functionRole


  4) AwsCompileStreamEvents #compileStreamEvents() when a custom role is not an ARN should not depend on a role if a Fn::ImportValue is set in provider:
     AssertionError: expected 'IamRoleLambdaExecution' to deeply equal []

  5) AwsCompileStreamEvents #compileStreamEvents() when a custom role is not an ARN should not depend on a role if a Fn::ImportValue is set in function:
     AssertionError: expected 'IamRoleLambdaExecution' to deeply equal []




~~~

**Assistant**

~~~
All five new-behaviour cases fail for the issue's reason, and the default-role case passes. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/package/compile/events/stream/index.js",
 "old": "            let dependsOn = '\"IamRoleLambdaExecution\"';\n            if (funcRole) {\n              if ( // check whether the custom role is an ARN\n                typeof funcRole === 'string' &&\n                funcRole.indexOf(':') !== -1\n              ) {\n                dependsOn = '[]';\n              } else if ( // otherwise, check if we have an in-service reference to a role ARN\n                typeof funcRole === 'object' &&\n                'Fn::GetAtt' in funcRole &&\n                Array.isArray(funcRole['Fn::GetAtt']) &&\n                funcRole['Fn::GetAtt'].length === 2 &&\n                typeof funcRole['Fn::GetAtt'][0] === 'string' &&\n                typeof funcRole['Fn::GetAtt'][1] === 'string' &&\n                funcRole['Fn::GetAtt'][1] === 'Arn'\n              ) {\n                dependsOn = `\"${funcRole['Fn::GetAtt'][0]}\"`;\n              }\n            }\n            const streamTemplate = `\n              {\n                \"Type\": \"AWS::Lambda::EventSourceMapping\",\n                \"DependsOn\": ${dependsOn},",
 "new": "            // the default role is only part of the template if no custom role is used\n            let dependsOn = 'IamRoleLambdaExecution';\n            if (funcRole) {\n              if (typeof funcRole === 'string' && funcRole.indexOf(':') === -1) {\n                // logical name of a role which is defined in the service\n                dependsOn = funcRole;\n              } else if (Array.isArray(funcRole['Fn::GetAtt'])) {\n                // in-service reference to a role ARN\n                dependsOn = funcRole['Fn::GetAtt'][0];\n              } else {\n                // role is defined outside of the service (ARN or Fn::ImportValue)\n                dependsOn = [];\n              }\n            }\n            const streamTemplate = `\n              {\n                \"Type\": \"AWS::Lambda::EventSourceMapping\",\n                \"DependsOn\": ${JSON.stringify(dependsOn)},"
}
~~~

**Result 9**

~~~
Edited /testbed/lib/plugins/aws/package/compile/events/stream/index.js (1 replacement(s)).
~~~

#### 10. bash

~~~
cd /testbed; node_modules/.bin/eslint lib/plugins/aws/package/compile/events/stream; node_modules/.bin/mocha --require=sinon-bluebird -R dot --recursive 'lib/plugins/aws/**/*.test.js' 2>&1 | tail -40; git status --short
~~~

**Result 10**

~~~
exit code 0, 22.5s
(node:254) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:254) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:254) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․/bin/sh: 1: npm: not found
․/bin/sh: 1: npm: not found
․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․Serverless: Packaging service...
․Serverless: Packaging service...
․Serverless: Packaging service...
․․․․․․․․․․․․․․․․․Serverless: 'Too many requests' received, sleeping 5 seconds
․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․Serverless: Getting all objects in S3 bucket...
․Serverless: Getting all objects in S3 bucket...
․Serverless: Removing objects in S3 bucket...
․Serverless: Removing objects in S3 bucket...
․․Serverless: Removing Stack...
․Serverless: Removing Stack...
․․․․․․․․․․․․․

  644 passing (20s)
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



 M Dockerfile
 M lib/plugins/aws/package/compile/events/stream/index.js
 M lib/plugins/aws/package/compile/events/stream/index.test.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
The three timeouts are in `invoke` tests, which look like they wait on stdin. I'll check that by closing stdin.
~~~

#### 11. bash

~~~
cd /testbed; node_modules/.bin/mocha --require=sinon-bluebird -R dot lib/plugins/aws/invoke/index.test.js lib/plugins/aws/invokeLocal/index.test.js lib/plugins/aws/package/compile/events/stream/index.test.js </dev/null 2>&1 | grep -A8 passing
~~~

**Result 11**

~~~
exit code 0, 7.1s
  71 passing (6s)
  3 failing

  1) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:

~~~

**Assistant**

~~~
Closing stdin made no difference, so I'll run the same tests on the untouched code, in a copy outside the repo.
~~~

#### 12. bash

~~~
cd /testbed; mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules; cd /tmp/base && node_modules/.bin/mocha --require=sinon-bluebird -R dot lib/plugins/aws/invoke/index.test.js lib/plugins/aws/invokeLocal/index.test.js 2>&1 | grep -A20 passing; rm -rf /tmp/base
~~~

**Result 12**

~~~
exit code 0, 7.8s
  46 passing (6s)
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




~~~

**Assistant**

~~~
I fixed the deployment failure from the issue: a stream event now depends on the custom role you set, not on the default role that isn't in the template. I checked this through unit tests of the generated template, not a real AWS deployment.

**Cause:** when compiling stream events, Serverless only recognised a custom `role` given as an ARN or as `Fn::GetAtt`. A plain role name, like `role: testKinesisStream` in the issue, was treated as if no role had been set. The stream resource then depended on `IamRoleLambdaExecution` (called `IamPolicyLambdaExecution` in 1.4.0), which isn't generated when every function has a custom role. `Fn::ImportValue` roles had the same problem.

**Fix**, in `lib/plugins/aws/package/compile/events/stream/index.js`:

| `role` on the function or provider | Stream resource depends on |
|---|---|
| Role name | that role |
| `Fn::GetAtt` | the role it refers to |
| ARN or `Fn::ImportValue` | nothing, as the role is defined outside the service |
| Not set | the default role, as before |

This matches how the function compiler already handles roles. A role on the function still takes priority over one on the provider.

**Tests:** I added six cases to the stream `index.test.js`, using the issue's stream settings. Five failed before the fix; the sixth checks that the default role still works. All the stream tests now pass and lint is clean.

In the full AWS plugin test run, 644 tests pass and 3 fail. The failures are timeouts in the `AwsInvoke` and `AwsInvokeLocal` tests, and the same three fail on the original code without my change.
~~~

Session completed.
