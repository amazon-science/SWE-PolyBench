# serverless__serverless-6534

Local evaluation result: unresolved.

Submitted patch SHA-256: `2fafff8a2b30394418656ecbe3fda429d909e532ebe2f74b22d83945c9c3e4d7`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd lib/plugins/aws/package/lib; cat mergeIamTemplates.js mergeIamTemplates.test.js; git log --oneline -8 -- mergeIamTemplates.js; git status --short
~~~

**Result 1**

~~~
exit code 0, 0.5s
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const path = require('path');

module.exports = {
  mergeIamTemplates() {
    this.validateStatements(this.serverless.service.provider.iamRoleStatements);
    this.validateManagedPolicies(this.serverless.service.provider.iamManagedPolicies);
    return this.merge();
  },

  merge() {
    // resolve early if no functions are provided
    if (!this.serverless.service.getAllFunctions().length) {
      return BbPromise.resolve();
    }

    // create log group resources
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObject = this.serverless.service.getFunction(functionName);
      const logGroupLogicalId = this.provider.naming.getLogGroupLogicalId(functionName);
      const newLogGroup = {
        [logGroupLogicalId]: {
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: this.provider.naming.getLogGroupName(functionObject.name),
          },
        },
      };

      if (_.has(this.serverless.service.provider, 'logRetentionInDays')) {
        const rawRetentionInDays = this.serverless.service.provider.logRetentionInDays;
        const retentionInDays = parseInt(rawRetentionInDays, 10);
        if (_.isInteger(retentionInDays) && retentionInDays > 0) {
          newLogGroup[logGroupLogicalId].Properties.RetentionInDays = retentionInDays;
        } else {
          const errorMessage = `logRetentionInDays should be an integer over 0 but ${rawRetentionInDays}`;
          throw new this.serverless.classes.Error(errorMessage);
        }
      }

      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        newLogGroup
      );
    });

    // resolve early if provider level role is provided
    if ('role' in this.serverless.service.provider) {
      return BbPromise.resolve();
    }

    // resolve early if all functions contain a custom role
    const customRolesProvided = [];
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObject = this.serverless.service.getFunction(functionName);
      customRolesProvided.push('role' in functionObject);
    });
    if (_.isEqual(_.uniq(customRolesProvided), [true])) {
      return BbPromise.resolve();
    }

    // merge in the iamRoleLambdaTemplate
    const iamRoleLambdaExecutionTemplate = this.serverless.utils.readFileSync(
      path.join(
        this.serverless.config.serverlessPath,
        'plugins',
        'aws',
        'package',
        'lib',
        'iam-role-lambda-execution-template.json'
      )
    );
    iamRoleLambdaExecutionTemplate.Properties.Path = this.provider.naming.getRolePath();
    iamRoleLambdaExecutionTemplate.Properties.RoleName = this.provider.naming.getRoleName();
    iamRoleLambdaExecutionTemplate.Properties.Policies[0].PolicyName = this.provider.naming.getPolicyName();

    _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
      [this.provider.naming.getRoleLogicalId()]: iamRoleLambdaExecutionTemplate,
    });

    const canonicalFunctionNamePrefix = `${
      this.provider.serverless.service.service
    }-${this.provider.getStage()}`;
    const logGroupsPrefix = this.provider.naming.getLogGroupName(canonicalFunctionNamePrefix);

    const policyDocumentStatements = this.serverless.service.provider.compiledCloudFormationTemplate
      .Resources[this.provider.naming.getRoleLogicalId()].Properties.Policies[0].PolicyDocument
      .Statement;

    // Ensure general polices for functions with default name resolution
    policyDocumentStatements[0].Resource.push({
      'Fn::Sub':
        'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
        `:log-group:${logGroupsPrefix}*:*`,
    });

    policyDocumentStatements[1].Resource.push({
      'Fn::Sub':
        'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
        `:log-group:${logGroupsPrefix}*:*:*`,
    });

    // Ensure policies for functions with custom name resolution
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const { name: resolvedFunctionName } = this.serverless.service.getFunction(functionName);
      if (!resolvedFunctionName || resolvedFunctionName.startsWith(canonicalFunctionNamePrefix)) {
        return;
      }

      const customFunctionNamelogGroupsPrefix = this.provider.naming.getLogGroupName(
        resolvedFunctionName
      );

      policyDocumentStatements[0].Resource.push({
        'Fn::Sub':
          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
          `:log-group:${customFunctionNamelogGroupsPrefix}:*`,
      });

      policyDocumentStatements[1].Resource.push({
        'Fn::Sub':
          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
          `:log-group:${customFunctionNamelogGroupsPrefix}:*:*`,
      });
    });

    if (this.serverless.service.provider.iamRoleStatements) {
      // add custom iam role statements
      this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
        this.provider.naming.getRoleLogicalId()
      ].Properties.Policies[0].PolicyDocument.Statement = policyDocumentStatements.concat(
        this.serverless.service.provider.iamRoleStatements
      );
    }

    if (this.serverless.service.provider.iamManagedPolicies) {
      // add iam managed policies
      const iamManagedPolicies = this.serverless.service.provider.iamManagedPolicies;
      if (iamManagedPolicies.length > 0) {
        this.mergeManagedPolicies(iamManagedPolicies);
      }
    }

    // check if one of the functions contains vpc configuration
    const vpcConfigProvided = [];
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const functionObject = this.serverless.service.getFunction(functionName);
      if ('vpc' in functionObject) {
        vpcConfigProvided.push(true);
      }
    });

    if (_.includes(vpcConfigP
...[14194 characters omitted]...
  expect(() => awsPackage.mergeIamTemplates()).to.throw(
      /statement 0 is missing.*Resource; statement 2 is missing.*Effect, Action/
    );
  });

  it('should throw error if managed policies is not an array', () => {
    awsPackage.serverless.service.provider.iamManagedPolicies = 'a string';
    expect(() => awsPackage.mergeIamTemplates()).to.throw(
      'iamManagedPolicies should be an array of arns'
    );
  });

  it('should add a CloudWatch LogGroup resource', () => {
    const normalizedName = awsPackage.provider.naming.getLogGroupLogicalId(functionName);
    return awsPackage.mergeIamTemplates().then(() => {
      expect(
        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          normalizedName
        ]
      ).to.deep.equal({
        Type: 'AWS::Logs::LogGroup',
        Properties: {
          LogGroupName: awsPackage.provider.naming.getLogGroupName(resolvedFunctionName),
        },
      });
    });
  });

  it('should add RetentionInDays to a CloudWatch LogGroup resource if logRetentionInDays is given', () =>
    Promise.all(
      [5, '5'].map(logRetentionInDays => {
        awsPackage.serverless.service.provider.logRetentionInDays = logRetentionInDays;
        const normalizedName = awsPackage.provider.naming.getLogGroupLogicalId(functionName);
        return awsPackage.mergeIamTemplates().then(() => {
          expect(
            awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
              normalizedName
            ]
          ).to.deep.equal({
            Type: 'AWS::Logs::LogGroup',
            Properties: {
              LogGroupName: awsPackage.provider.naming.getLogGroupName(resolvedFunctionName),
              RetentionInDays: 5,
            },
          });
        });
      })
    ));

  it('should throw error if RetentionInDays is 0 or not an integer', () => {
    awsPackage.serverless.service.provider.logRetentionInDays = 0;
    expect(() => awsPackage.mergeIamTemplates()).to.throw('should be an integer');
    awsPackage.serverless.service.provider.logRetentionInDays = 'string';
    expect(() => awsPackage.mergeIamTemplates()).to.throw('should be an integer');
    awsPackage.serverless.service.provider.logRetentionInDays = [];
    expect(() => awsPackage.mergeIamTemplates()).to.throw('should be an integer');
    awsPackage.serverless.service.provider.logRetentionInDays = {};
    expect(() => awsPackage.mergeIamTemplates()).to.throw('should be an integer');
    awsPackage.serverless.service.provider.logRetentionInDays = undefined;
    expect(() => awsPackage.mergeIamTemplates()).to.throw('should be an integer');
    awsPackage.serverless.service.provider.logRetentionInDays = null;
    expect(() => awsPackage.mergeIamTemplates()).to.throw('should be an integer');
  });

  it('should add a CloudWatch LogGroup resource if all functions use custom roles', () => {
    awsPackage.serverless.service.functions[functionName].role = 'something';
    awsPackage.serverless.service.functions = {
      func0: {
        handler: 'func.function.handler',
        name: 'func0',
      },
      func1: {
        handler: 'func.function.handler',
        name: 'func1',
      },
    };
    const f = awsPackage.serverless.service.functions;
    const normalizedNames = [
      awsPackage.provider.naming.getLogGroupLogicalId(f.func0.name),
      awsPackage.provider.naming.getLogGroupLogicalId(f.func1.name),
    ];
    return awsPackage.mergeIamTemplates().then(() => {
      expect(
        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          normalizedNames[0]
        ]
      ).to.deep.equal({
        Type: 'AWS::Logs::LogGroup',
        Properties: {
          LogGroupName: awsPackage.provider.naming.getLogGroupName(f.func0.name),
        },
      });
      expect(
        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          normalizedNames[1]
        ]
      ).to.deep.equal({
        Type: 'AWS::Logs::LogGroup',
        Properties: {
          LogGroupName: awsPackage.provider.naming.getLogGroupName(f.func1.name),
        },
      });
    });
  });

  it('should add default role if one of the functions has an ARN role', () => {
    awsPackage.serverless.service.functions = {
      func0: {
        handler: 'func.function.handler',
        name: 'new-service-dev-func0',
        // obtain role from provider
      },
      func1: {
        handler: 'func.function.handler',
        name: 'new-service-dev-func1',
        role: 'some:aws:arn:xx1:*:*',
      },
    };

    return awsPackage
      .mergeIamTemplates()
      .then(
        () =>
          expect(
            awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
              awsPackage.provider.naming.getRoleLogicalId()
            ]
          ).to.exist
      );
  });

  it('should not add the default role if role is defined on a provider level', () => {
    awsPackage.serverless.service.provider.role = 'some:aws:arn:xxx:*:*';
    awsPackage.serverless.service.functions = {
      func0: {
        handler: 'func.function.handler',
        name: 'new-service-dev-func0',
      },
      func1: {
        handler: 'func.function.handler',
        name: 'new-service-dev-func1',
      },
    };

    return awsPackage
      .mergeIamTemplates()
      .then(
        () =>
          expect(
            awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
              awsPackage.provider.naming.getRoleLogicalId()
            ]
          ).to.not.exist
      );
  });

  it('should not add the default role if all functions have an ARN role', () => {
    awsPackage.serverless.service.functions = {
      func0: {
        handler: 'func.function.handler',
        name: 'new-service-dev-func0',
        role: 'some:aws:arn:xx0:*:*',
      },
      func1: {
        handler: 'func.function.handler',
        name: 'new-service-dev-func1',
        role: 'some:aws:arn:xx1:*:*',
      },
    };

    return awsPackage
      .mergeIamTemplates()
      .then(
        () =>
          expect(
            awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
              awsPackage.provider.naming.getRoleLogicalId()
            ]
          ).to.not.exist
      );
  });

  describe('ManagedPolicyArns property', () => {
    it('should not be added by default', () => {
      awsPackage.serverless.service.functions = {
        func0: {
          handler: 'func.function.handler',
          name: 'new-service-dev-func0',
        },
      };

      return awsPackage
        .mergeIamTemplates()
        .then(
          () =>
            expect(
              awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
                awsPackage.provider.naming.getRoleLogicalId()
              ].Properties.ManagedPolicyArns
            ).to.not.exist
        );
    });

    it('should be added if vpc config is defined on a provider level', () => {
      awsPackage.serverless.service.provider.vpc = {
        securityGroupIds: ['xxx'],
        subnetIds: ['xxx'],
      };

      return awsPackage.mergeIamTemplates().then(() => {
        expect(
          awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
            awsPackage.provider.naming.getRoleLogicalId()
          ].Properties.ManagedPolicyArns
        ).to.deep.equal([
          {
            'Fn::Join': [
              '',
              [
                'arn:',
                { Ref: 'AWS::Partition' },
                ':iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole',
              ],
            ],
          },
        ]);
      });
    });

    it('should be added if vpc config is defined on function level', () => {
      awsPackage.serverless.service.functions = {
        func0: {
          handler: 'func.function.handler',
          name: 'new-service-dev-func0',
        },
        func1: {
          handler: 'func.function.handler',
          name: 'new-service-dev-func1',
          vpc: {
            securityGroupIds: ['xxx'],
            subnetIds: ['xxx'],
          },
        },
      };

      return awsPackage.mergeIamTemplates().then(() => {
        expect(
          awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
            awsPackage.provider.naming.getRoleLogicalId()
          ].Properties.ManagedPolicyArns
        ).to.deep.equal([
          {
            'Fn::Join': [
              '',
              [
                'arn:',
                { Ref: 'AWS::Partition' },
                ':iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole',
              ],
            ],
          },
        ]);
      });
    });

    it('should not be added if vpc config is defined with role on function level', () => {
      awsPackage.serverless.service.functions = {
        func1: {
          handler: 'func.function.handler',
          name: 'new-service-dev-func1',
          role: 'some:aws:arn:xx1:*:*',
          vpc: {
            securityGroupIds: ['xxx'],
            subnetIds: ['xxx'],
          },
        },
      };

      return awsPackage
        .mergeIamTemplates()
        .then(
          () =>
            expect(
              awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
                awsPackage.provider.naming.getRoleLogicalId()
              ]
            ).to.not.exist
        );
    });
  });
});
4944f471b Prettify
093881b6a Add code comments
025d58579 Fix setup of IAM policies for functions with custom names
d417a0fc4 Seclude canonicalFunctionNamePrefix var
490e714cc Obtain path to statements once
c393d4b22 feat(iam): use common prefix loggroup prefix to reduce size of iamRoleLambdaExecution to avoid reaching 10240 bytes limit
f12989439 Fix lint error.
57ccc6856 Error message should show actual value.
 M ../../../../../Dockerfile

~~~

#### 2. bash

~~~
grep -rn "canonicalFunctionNamePrefix\|log-group:" lib docs --include=*.js --include=*.json --include=*.md | grep -v "mergeIamTemplates"; grep -n '"test\|"lint\|mocha\|"prettier' package.json; grep -n "log" docs/providers/aws/guide/iam.md; cat lib/plugins/aws/package/lib/*iam-role*.json
~~~

**Result 2**

~~~
exit code 0, 0.3s
lib/plugins/aws/package/compile/events/cloudWatchLog/index.js:124:                  ":log-group:",
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js:94:          value: 'arn:aws:logs:us-east-1:123456:log-group:/aws/api-gateway/my-service-dev',
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.test.js:352:          value: 'arn:aws:logs:us-east-1:123456:log-group:/aws/api-gateway/my-service-dev',
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:197:      value: `arn:aws:logs:${region}:${this.accountId}:log-group:${logGroupName}`,
lib/plugins/aws/package/compile/events/websockets/lib/stage.test.js:85:                  'arn:aws:logs:${AWS::Region}:${AWS::AccountId}:log-group:${WebsocketsLogGroup}',
lib/plugins/aws/package/compile/events/websockets/lib/stage.js:37:            'Fn::Sub': `arn:aws:logs:\${AWS::Region}:\${AWS::AccountId}:log-group:\${${logGroupLogicalId}}`,
docs/providers/aws/guide/variables.md:636:        - 'log-group:/aws/lambda/*:*:*'
docs/providers/aws/guide/iam.md:133:                        - 'log-group:/aws/lambda/*:*:*'
docs/providers/aws/guide/iam.md:193:                        - 'log-group:/aws/lambda/*:*:*'
docs/providers/aws/guide/iam.md:231:                        - 'log-group:/aws/lambda/*:*:*'
docs/providers/aws/guide/iam.md:290:                        - 'log-group:/aws/lambda/*:*:*'
docs/providers/aws/guide/iam.md:329:                        - 'log-group:/aws/lambda/*:*:*'
54:    "test": "mocha \"!(node_modules)/**/*.test.js\"",
55:    "test-ci": "npm run prettier-check-updated && npm run lint-updated && npm run test-isolated",
56:    "test-isolated": "node scripts/test-isolated.js",
58:    "lint": "eslint . --cache",
59:    "lint:fix": "npm run lint -- --fix",
60:    "lint-updated": "pipe-git-updated --ext=js -- eslint --cache",
62:    "integration-test-run-basic": "mocha tests/integration-basic/tests.js",
66:    "prettier-check": "prettier -c --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
67:    "prettier-check-updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier -c",
68:    "prettify": "prettier --write --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
78:  "mocha": {
79:    "reporter": "tests/mocha-reporter",
92:    "mocha": "^6.2.0",
93:    "mocha-lcov-reporter": "^1.3.0",
97:    "prettier": "^1.18.2",
21:By default, one IAM Role is shared by all of the Lambda functions in your service. Also by default, your Lambda functions have permission to create and write to CloudWatch logs. When VPC configuration is provided the default AWS `AWSLambdaVPCAccessExecutionRole` will be associated in order to communicate with your VPC resources.
67:That means that `iamRoleStatements` you've defined on the `provider` level won't be applied anymore. Furthermore, you need to provide the corresponding permissions for your Lambdas `logs` and [`stream`](../events/streams.md) events.
73:The `role` attribute can have a value of the logical name of the role, the ARN of the role, or an object that will resolve in the ARN of the role. The declaration `{ function: { role: 'myRole' } }` will result in `{ 'Fn::GetAtt': ['myRole', 'Arn'] }`. You can of course just declare an ARN like so `{ function: { role: 'an:aws:arn:xxx:*:*' } }`. This use case is primarily for those who must create their roles and / or policies via a means outside of Serverless.
121:                - Effect: Allow # note that these rights are given in the default policy and are required if you want logs out of your lambda(s)
123:                    - logs:CreateLogGroup
124:                    - logs:CreateLogStream
125:                    - logs:PutLogEvents
130:                        - 'arn:aws:logs'
133:                        - 'log-group:/aws/lambda/*:*:*'
183:                    - logs:CreateLogGroup
184:                    - logs:CreateLogStream
185:                    - logs:PutLogEvents
190:                        - 'arn:aws:logs'
193:                        - 'log-group:/aws/lambda/*:*:*'
219:                - Effect: Allow # note that these rights are given in the default policy and are required if you want logs out of your lambda(s)
221:                    - logs:CreateLogGroup
222:                    - logs:CreateLogStream
223:                    - logs:PutLogEvents
228:                        - 'arn:aws:logs'
231:                        - 'log-group:/aws/lambda/*:*:*'
278:                - Effect: Allow # note that these rights are given in the default policy and are required if you want logs out of your lambda(s)
280:                    - logs:CreateLogGroup
281:                    - logs:CreateLogStream
282:                    - logs:PutLogEvents
287:                        - 'arn:aws:logs'
290:                        - 'log-group:/aws/lambda/*:*:*'
319:                    - logs:CreateLogGroup
320:                    - logs:CreateLogStream
321:                    - logs:PutLogEvents
326:                        - 'arn:aws:logs'
329:                        - 'log-group:/aws/lambda/*:*:*'
{
  "Type": "AWS::IAM::Role",
  "Properties": {
    "AssumeRolePolicyDocument": {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "Service": ["lambda.amazonaws.com"]
          },
          "Action": ["sts:AssumeRole"]
        }
      ]
    },
    "Policies": [
      {
        "PolicyName": "[TO BE REPLACED]",
        "PolicyDocument": {
          "Version": "2012-10-17",
          "Statement": [
            {
              "Effect": "Allow",
              "Action": ["logs:CreateLogStream"],
              "Resource": []
            },
            {
              "Effect": "Allow",
              "Action": ["logs:PutLogEvents"],
              "Resource": []
            }
          ]
        }
      }
    ]
  }
}

~~~

#### 3. view

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "end": 330
}
~~~

**Result 3**

~~~
lib/plugins/aws/package/lib/mergeIamTemplates.test.js, lines 1-330 of 659
1	'use strict';
2
3	const expect = require('chai').expect;
4
5	const Serverless = require('../../../../Serverless');
6	const AwsProvider = require('../../provider/awsProvider');
7	const AwsPackage = require('../index');
8
9	describe('#mergeIamTemplates()', () => {
10	  let awsPackage;
11	  let serverless;
12	  const serviceName = 'new-service';
13	  const functionName = 'test';
14	  const stage = 'dev';
15	  const resolvedFunctionName = `${serviceName}-${stage}-${functionName}`;
16
17	  beforeEach(() => {
18	    serverless = new Serverless();
19	    const options = {
20	      stage,
21	      region: 'us-east-1',
22	    };
23	    serverless.setProvider('aws', new AwsProvider(serverless, options));
24	    awsPackage = new AwsPackage(serverless, options);
25	    awsPackage.serverless.cli = new serverless.classes.CLI();
26	    awsPackage.serverless.service.provider.compiledCloudFormationTemplate = {
27	      Resources: {},
28	    };
29	    awsPackage.serverless.service.service = serviceName;
30	    awsPackage.serverless.service.functions = {
31	      [functionName]: {
32	        artifact: 'test.zip',
33	        handler: 'handler.hello',
34	      },
35	    };
36	    serverless.service.setFunctionNames(); // Ensure to resolve function names
37	  });
38
39	  it('should not merge if there are no functions', () => {
40	    awsPackage.serverless.service.functions = {};
41
42	    return awsPackage.mergeIamTemplates().then(() => {
43	      const resources =
44	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources;
45
46	      return expect(resources[awsPackage.provider.naming.getRoleLogicalId()]).to.not.exist;
47	    });
48	  });
49
50	  it('should merge the IamRoleLambdaExecution template into the CloudFormation template', () =>
51	    awsPackage.mergeIamTemplates().then(() => {
52	      const canonicalFunctionsPrefix = `${
53	        awsPackage.serverless.service.service
54	      }-${awsPackage.provider.getStage()}`;
55
56	      expect(
57	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
58	          awsPackage.provider.naming.getRoleLogicalId()
59	        ]
60	      ).to.deep.equal({
61	        Type: 'AWS::IAM::Role',
62	        Properties: {
63	          AssumeRolePolicyDocument: {
64	            Version: '2012-10-17',
65	            Statement: [
66	              {
67	                Effect: 'Allow',
68	                Principal: {
69	                  Service: ['lambda.amazonaws.com'],
70	                },
71	                Action: ['sts:AssumeRole'],
72	              },
73	            ],
74	          },
75	          Path: '/',
76	          Policies: [
77	            {
78	              PolicyName: {
79	                'Fn::Join': [
80	                  '-',
81	                  [awsPackage.provider.getStage(), awsPackage.serverless.service.service, 'lambda'],
82	                ],
83	              },
84	              PolicyDocument: {
85	                Version: '2012-10-17',
86	                Statement: [
87	                  {
88	                    Effect: 'Allow',
89	                    Action: ['logs:CreateLogStream'],
90	                    Resource: [
91	                      {
92	                        'Fn::Sub':
93	                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +
94	                          `log-group:/aws/lambda/${canonicalFunctionsPrefix}*:*`,
95	                      },
96	                    ],
97	                  },
98	                  {
99	                    Effect: 'Allow',
100	                    Action: ['logs:PutLogEvents'],
101	                    Resource: [
102	                      {
103	                        'Fn::Sub':
104	                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +
105	                          `log-group:/aws/lambda/${canonicalFunctionsPrefix}*:*:*`,
106	                      },
107	                    ],
108	                  },
109	                ],
110	              },
111	            },
112	          ],
113	          RoleName: {
114	            'Fn::Join': [
115	              '-',
116	              [
117	                awsPackage.serverless.service.service,
118	                awsPackage.provider.getStage(),
119	                {
120	                  Ref: 'AWS::Region',
121	                },
122	                'lambdaRole',
123	              ],
124	            ],
125	          },
126	        },
127	      });
128	    }));
129
130	  it('should ensure IAM policies for custom named functions', () => {
131	    const customFunctionName = 'foo-bar';
132	    awsPackage.serverless.service.functions = {
133	      [functionName]: {
134	        name: customFunctionName,
135	        artifact: 'test.zip',
136	        handler: 'handler.hello',
137	      },
138	    };
139	    serverless.service.setFunctionNames(); // Ensure to resolve function names
140
141	    return awsPackage.mergeIamTemplates().then(() => {
142	      const canonicalFunctionsPrefix = `${
143	        awsPackage.serverless.service.service
144	      }-${awsPackage.provider.getStage()}`;
145
146	      expect(
147	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
148	          awsPackage.provider.naming.getRoleLogicalId()
149	        ]
150	      ).to.deep.equal({
151	        Type: 'AWS::IAM::Role',
152	        Properties: {
153	          AssumeRolePolicyDocument: {
154	            Version: '2012-10-17',
155	            Statement: [
156	              {
157	                Effect: 'Allow',
158	                Principal: {
159	                  Service: ['lambda.amazonaws.com'],
160	                },
161	                Action: ['sts:AssumeRole'],
162	              },
163	            ],
164	          },
165	          Path: '/',
166	          Policies: [
167	            {
168	              PolicyName: {
169	                'Fn::Join': [
170	                  '-',
171	                  [awsPackage.provider.getStage(), awsPackage.serverless.service.service, 'lambda'],
172	                ],
173	              },
174	              PolicyDocument: {
175	                Version: '2012-10-17',
176	                Statement: [
177	                  {
178	                    Effect: 'Allow',
179	                    Action: ['logs:CreateLogStream'],
180	                    Resource: [
181	                      {
182	                        'Fn::Sub':
183	                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +
184	                          `log-group:/aws/lambda/${canonicalFunctionsPrefix}*:*`,
185	                      },
186	                      {
187	                        'Fn::Sub':
188	                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +
189	                          `log-group:/aws/lambda/${customFunctionName}:*`,
190	                      },
191	                    ],
192	                  },
193	                  {
194	                    Effect: 'Allow',
195	                    Action: ['logs:PutLogEvents'],
196	                    Resource: [
197	                      {
198	                        'Fn::Sub':
199	                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +
200	                          `log-group:/aws/lambda/${canonicalFunctionsPrefix}*:*:*`,
201	                      },
202	                      {
203	                        'Fn::Sub':
204	                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +
205	                          `log-group:/aws/lambda/${customFunctionName}:*:*`,
206	                      },
207	                    ],
208	                  },
209	                ],
210	              },
211	            },
212	          ],
213	          RoleName: {
214	            'Fn::Join': [
215	              '-',
216	              [
217	                awsPackage.serverless.service.service,
218	                awsPackage.provider.getStage(),
219	                {
220	                  Ref: 'AWS::Region',
221	                },
222	                'lambdaRole',
223	              ],
224	            ],
225	          },
226	        },
227	      });
228	    });
229	  });
230
231	  it('should add custom IAM policy statements', () => {
232	    awsPackage.serverless.service.provider.iamRoleStatements = [
233	      {
234	        Effect: 'Allow',
235	        Action: ['something:SomethingElse'],
236	        Resource: 'some:aws:arn:xxx:*:*',
237	      },
238	    ];
239
240	    return awsPackage.mergeIamTemplates().then(() => {
241	      expect(
242	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
243	          awsPackage.provider.naming.getRoleLogicalId()
244	        ].Properties.Policies[0].PolicyDocument.Statement[2]
245	      ).to.deep.equal(awsPackage.serverless.service.provider.iamRoleStatements[0]);
246	    });
247	  });
248
249	  it('should add managed policy arns', () => {
250	    awsPackage.serverless.service.provider.iamManagedPolicies = [
251	      'some:aws:arn:xxx:*:*',
252	      'someOther:aws:arn:xxx:*:*',
253	      { 'Fn::Join': [':', ['arn:aws:iam:', { Ref: 'AWSAccountId' }, 'some/path']] },
254	    ];
255	    return awsPackage.mergeIamTemplates().then(() => {
256	      expect(
257	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
258	          awsPackage.provider.naming.getRoleLogicalId()
259	        ].Properties.ManagedPolicyArns
260	      ).to.deep.equal(awsPackage.serverless.service.provider.iamManagedPolicies);
261	    });
262	  });
263
264	  it('should merge managed policy arns when vpc config supplied', () => {
265	    awsPackage.serverless.service.provider.vpc = {
266	      securityGroupIds: ['xxx'],
267	      subnetIds: ['xxx'],
268	    };
269	    const iamManagedPolicies = [
270	      'some:aws:arn:xxx:*:*',
271	      'someOther:aws:arn:xxx:*:*',
272	      { 'Fn::Join': [':', ['arn:aws:iam:', { Ref: 'AWSAccountId' }, 'some/path']] },
273	    ];
274	    awsPackage.serverless.service.provider.iamManagedPolicies = iamManagedPolicies;
275	    const expectedManagedPolicyArns = [
276	      'some:aws:arn:xxx:*:*',
277	      'someOther:aws:arn:xxx:*:*',
278	      { 'Fn::Join': [':', ['arn:aws:iam:', { Ref: 'AWSAccountId' }, 'some/path']] },
279	      {
280	        'Fn::Join': [
281	          '',
282	          [
283	            'arn:',
284	            { Ref: 'AWS::Partition' },
285	            ':iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole',
286	          ],
287	        ],
288	      },
289	    ];
290	    return awsPackage.mergeIamTemplates().then(() => {
291	      expect(
292	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
293	          awsPackage.provider.naming.getRoleLogicalId()
294	        ].Properties.ManagedPolicyArns
295	      ).to.deep.equal(expectedManagedPolicyArns);
296	    });
297	  });
298
299	  it('should throw error if custom IAM policy statements is not an array', () => {
300	    awsPackage.serverless.service.provider.iamRoleStatements = {
301	      policy: 'some_value',
302	      statments: [
303	        {
304	          Effect: 'Allow',
305	          Action: ['something:SomethingElse'],
306	          Resource: 'some:aws:arn:xxx:*:*',
307	        },
308	      ],
309	    };
310
311	    expect(() => awsPackage.mergeIamTemplates()).to.throw('not an array');
312	  });
313
314	  it('should throw error if a custom IAM policy statement does not have an Effect field', () => {
315	    awsPackage.serverless.service.provider.iamRoleStatements = [
316	      {
317	        Action: ['something:SomethingElse'],
318	        Resource: '*',
319	      },
320	    ];
321
322	    expect(() => awsPackage.mergeIamTemplates()).to.throw(
323	      'missing the following properties: Effect'
324	    );
325	  });
326
327	  it('should throw error if a custom IAM policy statement does not have an Action field', () => {
328	    awsPackage.serverless.service.provider.iamRoleStatements = [
329	      {
330	        Effect: 'Allow',
~~~

#### 4. bash

~~~
sed -n 150,220p lib/plugins/aws/package/lib/mergeIamTemplates.js; git log -3 --format='%H %ad %s'; grep -n "\.name" lib/classes/Service.js; git show 025d58579 --stat; grep -rln "PolicyDocument.Statement\|PutLogEvents" lib tests --include=*.js
~~~

**Result 4**

~~~
exit code 0, 0.4s
      const functionObject = this.serverless.service.getFunction(functionName);
      if ('vpc' in functionObject) {
        vpcConfigProvided.push(true);
      }
    });

    if (_.includes(vpcConfigProvided, true) || this.serverless.service.provider.vpc) {
      // add managed iam policy to allow ENI management
      this.mergeManagedPolicies([
        {
          'Fn::Join': [
            '',
            [
              'arn:',
              { Ref: 'AWS::Partition' },
              ':iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole',
            ],
          ],
        },
      ]);
    }

    return BbPromise.resolve();
  },

  mergeManagedPolicies(managedPolicies) {
    const resource = this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
      this.provider.naming.getRoleLogicalId()
    ].Properties;
    if (!_.has(resource, 'ManagedPolicyArns') || _.isEmpty(resource.ManagedPolicyArns)) {
      resource.ManagedPolicyArns = [];
    }
    resource.ManagedPolicyArns = resource.ManagedPolicyArns.concat(managedPolicies);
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
          prop => statement[prop] === undefined
        );
        return missing.length === 0
          ? null
          : `statement ${i} is missing the following properties: ${missing.join(', ')}`;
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

  validateManagedPolicies(iamManagedPolicies) {
    // Verify that iamManagedPolicies (if present) is an array
d4c8bc1450d31275596b26bb7464a6f1b28392af Tue Aug 13 17:02:52 2019 +0200 Merge pull request #6535 from serverless/fix-codecov-setup
8a683a6845a3ea9af106336204a433a7bb74d1e3 Tue Aug 13 16:00:16 2019 +0200 Do not crash on coveralls error
bf8ef9bdea5ec5586b0c9071900561a73224d5ba Tue Aug 13 09:53:07 2019 +0200 Merge pull request #6526 from stephaneseng/fix/GITHUB-6525
74:    if (_.isObject(serverlessFile.service) && !serverlessFile.service.name) {
100:      that.service = serverlessFile.service.name;
127:    if (that.provider.name === 'aws') {
142:    // setup function.name property
149:      if (!functionObj.name) {
152:        ].name = `${that.service}-${stageNameForFunction}-${functionName}`;
209:    return this.serviceObject.name;
225:    return this.getAllFunctions().map(func => this.getFunction(func).name);
commit 025d58579e20cb68f16e516f781f51479416482b
Author: [author removed]
Date:   Wed Jun 12 15:55:01 2019 +0200

    Fix setup of IAM policies for functions with custom names

 lib/plugins/aws/package/lib/mergeIamTemplates.js | 24 ++++++++++++++++++++++++
 1 file changed, 24 insertions(+)
lib/plugins/aws/package/lib/mergeIamTemplates.js
lib/plugins/aws/package/lib/mergeIamTemplates.test.js
lib/plugins/aws/package/compile/events/stream/index.js
lib/plugins/aws/package/compile/events/stream/index.test.js
lib/plugins/aws/package/compile/events/sqs/index.js
lib/plugins/aws/package/compile/events/sqs/index.test.js
lib/plugins/aws/package/compile/events/websockets/lib/api.js
lib/plugins/aws/package/compile/functions/index.js
lib/plugins/aws/package/compile/functions/index.test.js
lib/plugins/aws/customResources/index.test.js

~~~

**Solver note**

~~~
The role always gets the `<service>-<stage>*` wildcard, so I'm writing the tests first and updating the custom-name test, whose current expectation matches the reported bug.


~~~

#### 5. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "old": "    return awsPackage.mergeIamTemplates().then(() => {\n      const canonicalFunctionsPrefix = `${\n        awsPackage.serverless.service.service\n      }-${awsPackage.provider.getStage()}`;\n\n      expect(",
 "new": "    return awsPackage.mergeIamTemplates().then(() => {\n      expect("
}
~~~

**Result 5**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "old": "                      {\n                        'Fn::Sub':\n                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +\n                          `log-group:/aws/lambda/${canonicalFunctionsPrefix}*:*`,\n                      },\n                      {\n                        'Fn::Sub':\n                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +\n                          `log-group:/aws/lambda/${customFunctionName}:*`,",
 "new": "                      {\n                        'Fn::Sub':\n                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +\n                          `log-group:/aws/lambda/${customFunctionName}:*`,"
}
~~~

**Result 6**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "old": "                      {\n                        'Fn::Sub':\n                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +\n                          `log-group:/aws/lambda/${canonicalFunctionsPrefix}*:*:*`,\n                      },\n                      {\n                        'Fn::Sub':\n                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +\n                          `log-group:/aws/lambda/${customFunctionName}:*:*`,",
 "new": "                      {\n                        'Fn::Sub':\n                          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:' +\n                          `log-group:/aws/lambda/${customFunctionName}:*:*`,"
}
~~~

**Result 7**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "old": "  it('should add custom IAM policy statements', () => {",
 "new": "  describe('log group permissions', () => {\n    const arnPrefix =\n      'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/';\n\n    const expectLogGroups = (functions, logGroups) => {\n      awsPackage.serverless.service.functions = functions;\n      serverless.service.setFunctionNames(); // Ensure to resolve function names\n\n      return awsPackage.mergeIamTemplates().then(() => {\n        const statements =\n          awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[\n            awsPackage.provider.naming.getRoleLogicalId()\n          ].Properties.Policies[0].PolicyDocument.Statement;\n\n        expect(statements[0]).to.deep.equal({\n          Effect: 'Allow',\n          Action: ['logs:CreateLogStream'],\n          Resource: logGroups.map(logGroup => ({ 'Fn::Sub': `${arnPrefix}${logGroup}:*` })),\n        });\n        expect(statements[1]).to.deep.equal({\n          Effect: 'Allow',\n          Action: ['logs:PutLogEvents'],\n          Resource: logGroups.map(logGroup => ({ 'Fn::Sub': `${arnPrefix}${logGroup}:*:*` })),\n        });\n      });\n    };\n\n    it('should not cover canonical names if the only function has a custom name', () => {\n      awsPackage.serverless.service.service = 'log-group-policy';\n      return expectLogGroups(\n        { testFunction: { name: 'log-group-policy-custom-named-fn', handler: 'index.handler' } },\n        ['log-group-policy-custom-named-fn']\n      );\n    });\n\n    it('should list each function if all have custom names', () =>\n      expectLogGroups(\n        {\n          func0: { name: 'foo', handler: 'index.handler' },\n          func1: { name: 'bar', handler: 'index.handler' },\n        },\n        ['foo', 'bar']\n      ));\n\n    it('should cover both canonically and custom named functions', () =>\n      expectLogGroups(\n        {\n          func0: { name: 'foo', handler: 'index.handler' },\n          func1: { handler: 'index.handler' },\n        },\n        [`${serviceName}-${stage}*`, 'foo']\n      ));\n\n    it('should use a single wildcard for multiple canonically named functions', () =>\n      expectLogGroups({ func0: { handler: 'index.handler' }, func1: { handler: 'index.handler' } }, [\n        `${serviceName}-${stage}*`,\n      ]));\n\n    it('should use the wildcard for a custom name which starts with the canonical prefix', () =>\n      expectLogGroups(\n        { func0: { name: `${serviceName}-${stage}-custom`, handler: 'index.handler' } },\n        [`${serviceName}-${stage}*`]\n      ));\n  });\n\n  it('should add custom IAM policy statements', () => {"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
npx mocha lib/plugins/aws/package/lib/mergeIamTemplates.test.js 2>&1 | head -120
~~~

**Result 9**

~~~
exit code 0, 4.4s


  #mergeIamTemplates()
(node:227) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
    ✓ should not merge if there are no functions
    ✓ should merge the IamRoleLambdaExecution template into the CloudFormation template
    1) should ensure IAM policies for custom named functions
    ✓ should add custom IAM policy statements
    ✓ should add managed policy arns
    ✓ should merge managed policy arns when vpc config supplied
    ✓ should throw error if custom IAM policy statements is not an array
    ✓ should throw error if a custom IAM policy statement does not have an Effect field
    ✓ should throw error if a custom IAM policy statement does not have an Action field
    ✓ should throw error if a custom IAM policy statement does not have a Resource field
    ✓ should throw an error describing all problematics custom IAM policy statements
    ✓ should throw error if managed policies is not an array
    ✓ should add a CloudWatch LogGroup resource
    ✓ should add RetentionInDays to a CloudWatch LogGroup resource if logRetentionInDays is given
    ✓ should throw error if RetentionInDays is 0 or not an integer
    ✓ should add a CloudWatch LogGroup resource if all functions use custom roles
    ✓ should add default role if one of the functions has an ARN role
    ✓ should not add the default role if role is defined on a provider level
    ✓ should not add the default role if all functions have an ARN role
    log group permissions
      2) should not cover canonical names if the only function has a custom name
      3) should list each function if all have custom names
      ✓ should cover both canonically and custom named functions
      ✓ should use a single wildcard for multiple canonically named functions
      ✓ should use the wildcard for a custom name which starts with the canonical prefix
    ManagedPolicyArns property
      ✓ should not be added by default
      ✓ should be added if vpc config is defined on a provider level
      ✓ should be added if vpc config is defined on function level
      ✓ should not be added if vpc config is defined with role on function level


  25 passing (198ms)
  3 failing

  1) #mergeIamTemplates()
       should ensure IAM policies for custom named functions:

      AssertionError: expected { Type: 'AWS::IAM::Role', …(1) } to deeply equal { Type: 'AWS::IAM::Role', …(1) }
      + expected - actual

                     ]
                     "Effect": "Allow"
                     "Resource": [
                       {
      -                  "Fn::Sub": "arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/new-service-dev*:*"
      -                }
      -                {
                         "Fn::Sub": "arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/foo-bar:*"
                       }
                     ]
                   }
--
                     ]
                     "Effect": "Allow"
                     "Resource": [
                       {
      -                  "Fn::Sub": "arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/new-service-dev*:*:*"
      -                }
      -                {
                         "Fn::Sub": "arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/foo-bar:*:*"
                       }
                     ]
                   }

      at /testbed/lib/plugins/aws/package/lib/mergeIamTemplates.test.js:146:17
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:641:10)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:97:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  2) #mergeIamTemplates()
       log group permissions
         should not cover canonical names if the only function has a custom name:

      AssertionError: expected { Effect: 'Allow', …(2) } to deeply equal { Effect: 'Allow', …(2) }
      + expected - actual

         ]
         "Effect": "Allow"
         "Resource": [
           {
      -      "Fn::Sub": "arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/log-group-policy-dev*:*"
      -    }
      -    {
             "Fn::Sub": "arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/log-group-policy-custom-named-fn:*"
           }
         ]
       }

      at /testbed/lib/plugins/aws/package/lib/mergeIamTemplates.test.js:231:39
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:641:10)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:97:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  3) #mergeIamTemplates()
       log group permissions
         should list each function if all have custom names:

      AssertionError: expected { Effect: 'Allow', …(2) } to deeply equal { Effect: 'Allow', …(2) }

~~~

**Assistant**

~~~
The three failures are the issue's bug, and the cases that should stay the same already pass. Now the fix.
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.js",
 "old": "    // Ensure general polices for functions with default name resolution\n    policyDocumentStatements[0].Resource.push({\n      'Fn::Sub':\n        'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +\n        `:log-group:${logGroupsPrefix}*:*`,\n    });\n\n    policyDocumentStatements[1].Resource.push({\n      'Fn::Sub':\n        'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +\n        `:log-group:${logGroupsPrefix}*:*:*`,\n    });\n\n    // Ensure policies for functions with custom name resolution\n    this.serverless.service.getAllFunctions().forEach(functionName => {\n      const { name: resolvedFunctionName } = this.serverless.service.getFunction(functionName);\n      if (!resolvedFunctionName || resolvedFunctionName.startsWith(canonicalFunctionNamePrefix)) {\n        return;\n      }\n\n      const",
 "new": "    const [canonicallyNamedFunctions, customNamedFunctions] = _.partition(\n      this.serverless.service.getAllFunctionsNames(),\n      resolvedFunctionName =>\n        !resolvedFunctionName || resolvedFunctionName.startsWith(canonicalFunctionNamePrefix)\n    );\n\n    // Ensure general policies for functions with default name resolution (only if there are any)\n    if (canonicallyNamedFunctions.length) {\n      policyDocumentStatements[0].Resource.push({\n        'Fn::Sub':\n          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +\n          `:log-group:${logGroupsPrefix}*:*`,\n      });\n\n      policyDocumentStatements[1].Resource.push({\n        'Fn::Sub':\n          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +\n          `:log-group:${logGroupsPrefix}*:*:*`,\n      });\n    }\n\n    // Ensure policies for functions with custom name resolution\n    customNamedFunctions.forEach(resolvedFunctionName => {\n      const"
}
~~~

**Result 10**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.js (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "sed -n 200,230p lib/classes/Service.js; F=\"lib/plugins/aws/package/lib/mergeIamTemplates.js lib/plugins/aws/package/lib/mergeIamTemplates.test.js\"; npx prettier -c $F; npx eslint $F; npx mocha \"lib/plugins/aws/**/*.test.js\" 2>&1 | grep -A60 \"passing\"; git diff lib/plugins/aws/package/lib/mergeIamTemplates.js",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 52.0s

    return this;
  }

  update(data) {
    return _.merge(this, data);
  }

  getServiceName() {
    return this.serviceObject.name;
  }

  getServiceObject() {
    return this.serviceObject;
  }

  getAllFunctions() {
    return Object.keys(this.functions);
  }

  getAllLayers() {
    return this.layers ? Object.keys(this.layers) : [];
  }

  getAllFunctionsNames() {
    return this.getAllFunctions().map(func => this.getFunction(func).name);
  }

  getFunction(functionName) {
    if (functionName in this.functions) {
      return this.functions[functionName];
Checking formatting...
lib/plugins/aws/package/lib/mergeIamTemplates.test.js
Code style issues found in the above file(s). Forgot to run Prettier?
  1211 passing (41s)
  8 pending
  7 failing

  1) checkForChanges
       #checkLogGroupSubscriptionFilterResourceLimitExceeded
         option to force update is set
           should not call delete if there are no subscriptionFilters:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/deploy/lib/checkForChanges.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) checkForChanges
       #checkLogGroupSubscriptionFilterResourceLimitExceeded
         option to force update is set
           should not call delete if there is a subFilter and the ARNs/logical IDs are the same:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/deploy/lib/checkForChanges.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) checkForChanges
       #checkLogGroupSubscriptionFilterResourceLimitExceeded
         option to force update is set
           should call delete if there is a subFilter but the ARNs are not the same:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/deploy/lib/checkForChanges.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) checkForChanges
       #checkLogGroupSubscriptionFilterResourceLimitExceeded
         option to force update is set
           should call delete if there is a subFilter but the logical IDs are not the same:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/deploy/lib/checkForChanges.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) checkForChanges
       #checkLogGroupSubscriptionFilterResourceLimitExceeded
         option to force update is set
           should not call delete if there is a subFilter and the ARNs/logical IDs are the same with custom function name:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/deploy/lib/checkForChanges.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) checkForChanges
       #checkLogGroupSubscriptionFilterResourceLimitExceeded
         option to force update is set
           should not call delete when ARN/logical IDs are the same accounting for non-standard partitions:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/deploy/lib/checkForChanges.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  7) checkForChanges
       #checkLogGroupSubscriptionFilterResourceLimitExceeded
         option to force update is set
           should call delete if there is a subFilter but the ARNs are not the same with custom function name:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/deploy/lib/checkForChanges.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)


diff --git a/lib/plugins/aws/package/lib/mergeIamTemplates.js b/lib/plugins/aws/package/lib/mergeIamTemplates.js
index 945312b69..ab245b935 100644
--- a/lib/plugins/aws/package/lib/mergeIamTemplates.js
+++ b/lib/plugins/aws/package/lib/mergeIamTemplates.js
@@ -90,26 +90,29 @@ module.exports = {
       .Resources[this.provider.naming.getRoleLogicalId()].Properties.Policies[0].PolicyDocument
       .Statement;

-    // Ensure general polices for functions with default name resolution
-    policyDocumentStatements[0].Resource.push({
-      'Fn::Sub':
-        'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
-        `:log-group:${logGroupsPrefix}*:*`,
-    });
+    const [canonicallyNamedFunctions, customNamedFunctions] = _.partition(
+      this.serverless.service.getAllFunctionsNames(),
+      resolvedFunctionName =>
+        !resolvedFunctionName || resolvedFunctionName.startsWith(canonicalFunctionNamePrefix)
+    );

-    policyDocumentStatements[1].Resource.push({
-      'Fn::Sub':
-        'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
-        `:log-group:${logGroupsPrefix}*:*:*`,
-    });
+    // Ensure general policies for functions with default name resolution (only if there are any)
+    if (canonicallyNamedFunctions.length) {
+      policyDocumentStatements[0].Resource.push({
+        'Fn::Sub':
+          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
+          `:log-group:${logGroupsPrefix}*:*`,
+      });

-    // Ensure policies for functions with custom name resolution
-    this.serverless.service.getAllFunctions().forEach(functionName => {
-      const { name: resolvedFunctionName } = this.serverless.service.getFunction(functionName);
-      if (!resolvedFunctionName || resolvedFunctionName.startsWith(canonicalFunctionNamePrefix)) {
-        return;
-      }
+      policyDocumentStatements[1].Resource.push({
+        'Fn::Sub':
+          'arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}' +
+          `:log-group:${logGroupsPrefix}*:*:*`,
+      });
+    }

+    // Ensure policies for functions with custom name resolution
+    customNamedFunctions.forEach(resolvedFunctionName => {
       const customFunctionNamelogGroupsPrefix = this.provider.naming.getLogGroupName(
         resolvedFunctionName
       );

~~~

**Assistant**

~~~
The target tests pass. That leaves seven timeouts in `checkForChanges`, so I'll check whether they also happen on the untouched code. I'll also sort out the formatting of my test file.
~~~

#### 12. bash

~~~
{
 "command": "mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && (cd /tmp/base && npx mocha lib/plugins/aws/deploy/lib/checkForChanges.test.js 2>&1 | grep -A3 \"passing\"); rm -rf /tmp/base\nf=lib/plugins/aws/package/lib/mergeIamTemplates.test.js; npx prettier $f | diff $f -\nnpx mocha $f 2>&1 | grep -A5 passing; git status --short",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 0, 9.2s
  33 passing (509ms)

271,273c271,274
<       expectLogGroups({ func0: { handler: 'index.handler' }, func1: { handler: 'index.handler' } }, [
<         `${serviceName}-${stage}*`,
<       ]));
---
>       expectLogGroups(
>         { func0: { handler: 'index.handler' }, func1: { handler: 'index.handler' } },
>         [`${serviceName}-${stage}*`]
>       ));
  28 passing (228ms)

 M Dockerfile
 M lib/plugins/aws/package/lib/mergeIamTemplates.js
 M lib/plugins/aws/package/lib/mergeIamTemplates.test.js

~~~

**Assistant**

~~~
On the untouched code that file passes when run alone, so this doesn't settle it. I need to compare the same runs on both sides.
~~~

#### 13. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "old": "      expectLogGroups({ func0: { handler: 'index.handler' }, func1: { handler: 'index.handler' } }, [\n        `${serviceName}-${stage}*`,\n      ]));",
 "new": "      expectLogGroups(\n        { func0: { handler: 'index.handler' }, func1: { handler: 'index.handler' } },\n        [`${serviceName}-${stage}*`]\n      ));"
}
~~~

**Result 13**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "echo \"patched, alone\"; npx mocha lib/plugins/aws/deploy/lib/checkForChanges.test.js 2>&1 | grep -A3 \"passing\"\nmkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && echo \"base, all aws\" && npx mocha \"lib/plugins/aws/**/*.test.js\" 2>&1 | grep -A200 \"passing\" | grep -E \"passing|failing|pending|^  [0-9]+\\)|should\"; rm -rf /tmp/base\ncd /testbed; npx prettier -c lib/plugins/aws/package/lib/mergeIamTemplates*.js; npx eslint lib/plugins/aws/package/lib/mergeIamTemplates*.js; npx mocha lib/plugins/aws/package/lib/mergeIamTemplates.test.js 2>&1 | grep -A3 passing",
 "timeout_s": 300
}
~~~

**Result 14**

~~~
exit code 0, 57.2s
patched, alone
  33 passing (516ms)

base, all aws
  1206 passing (41s)
  8 pending
  7 failing
  1) checkForChanges
           should not call delete if there are no subscriptionFilters:
  2) checkForChanges
           should not call delete if there is a subFilter and the ARNs/logical IDs are the same:
  3) checkForChanges
           should call delete if there is a subFilter but the ARNs are not the same:
  4) checkForChanges
           should call delete if there is a subFilter but the logical IDs are not the same:
  5) checkForChanges
           should not call delete if there is a subFilter and the ARNs/logical IDs are the same with custom function name:
  6) checkForChanges
           should not call delete when ARN/logical IDs are the same accounting for non-standard partitions:
  7) checkForChanges
           should call delete if there is a subFilter but the ARNs are not the same with custom function name:
 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)
 - AwsInvokeLocal: #invokeLocalRuby: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)
 - AwsInvokeLocal: #invokeLocalRuby: calling a class method: should execute (in: lib/plugins/aws/invokeLocal/index.test.js)
Checking formatting...
All matched files use Prettier code style!
  28 passing (248ms)


~~~

**Assistant**

~~~
A service whose functions all have custom names no longer gets the extra `/aws/lambda/<service>-<stage>*` log permissions. For the issue's config, the policy now lists only `log-group-policy-custom-named-fn`, as it did in v1.44.1.

**Fix:** in `lib/plugins/aws/package/lib/mergeIamTemplates.js`, the wildcard is now added to `logs:CreateLogStream` and `logs:PutLogEvents` only if at least one function's name starts with `<service>-<stage>`. Services that use default names, or a mix of default and custom names, get the same policy as before.

**Tests:** I added cases to `mergeIamTemplates.test.js` for:
- the issue's example
- several custom names
- a mix of custom and default names
- several default names
- a custom name that starts with `<service>-<stage>`

All 28 tests in that file pass. The existing test "should ensure IAM policies for custom named functions" expected the extra wildcard, so I changed it. The unmodified version of that test will fail against this fix, because it checks for the behaviour the issue reports.

In the full AWS plugin test run, seven `checkForChanges` tests time out. The same seven time out without my change, and that file passes when run on its own.

**Unchanged behaviour:**
- A custom name that starts with `<service>-<stage>` still gets the wildcard rather than its own entry.
- Functions with their own `role` still count when the shared role's log permissions are built.
~~~

Session completed.
