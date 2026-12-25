# serverless__serverless-2945

Local evaluation result: resolved.

Submitted patch SHA-256: `68d0525e4fbf2300c4a1df1bf98d52ffbbf8eacb5c39156b67cebe4cfacb8e0a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rn "iamRoleStatements" --include=*.js --include=*.md . --exclude-dir=node_modules | head -60; cat package.json | head -60
~~~

**Result 1**

~~~
exit code 0, 0.5s
5a3e0c2b Merge pull request #2941 from serverless/mthenw-patch-1
41a3ea60 fix typo
ed591ffd Merge pull request #2935 from TheMcMurder/patch-1
 M npm-shrinkwrap.json
./docs/providers/aws/guide/functions.md:103:Every AWS Lambda function needs permission to interact with other AWS infrastructure resources within your account.  These permissions are set via an AWS IAM Role.  You can set permission policy statements within this role via the `provider.iamRoleStatements` property.
./docs/providers/aws/guide/functions.md:112:  iamRoleStatements: # permissions for all of your functions can be set here
./docs/providers/aws/guide/functions.md:137:  iamRoleStatements:
./docs/providers/aws/guide/serverless.yml.md:42:  iamRoleStatements: # IAM role statements so that services can be accessed in the AWS account
./docs/providers/aws/guide/iam.md:21:To add specific rights to this service-wide Role, define statements in `provider.iamRoleStatements` which will be merged into the generated policy.  As those statements will be merged into the CloudFormation template you can use `Join`, `Ref` or any other CloudFormation method or feature.
./docs/providers/aws/guide/iam.md:28:  iamRoleStatements:
./docs/providers/aws/guide/iam.md:52:That means that `iamRoleStatements` you've defined on the `provider` level won't be applied anymore. Furthermore, you need to provide the corresponding permissions for your Lambdas `logs` and [`stream`](../events/streams.md) events.
./lib/plugins/aws/deploy/lib/mergeIamTemplates.js:123:      if (this.serverless.service.provider.iamRoleStatements &&
./lib/plugins/aws/deploy/lib/mergeIamTemplates.js:124:        this.serverless.service.provider.iamRoleStatements instanceof Array) {
./lib/plugins/aws/deploy/lib/mergeIamTemplates.js:133:          .Statement.concat(this.serverless.service.provider.iamRoleStatements);
./lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:107:    awsDeploy.serverless.service.provider.iamRoleStatements = [
./lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:125:        ).to.deep.equal(awsDeploy.serverless.service.provider.iamRoleStatements[0]);
./lib/plugins/aws/deploy/compile/events/stream/index.test.js:282:        const iamRoleStatements = [
./lib/plugins/aws/deploy/compile/events/stream/index.test.js:301:        ).to.deep.equal(iamRoleStatements);
./lib/plugins/aws/deploy/compile/events/stream/index.test.js:437:        const iamRoleStatements = [
./lib/plugins/aws/deploy/compile/events/stream/index.test.js:456:        ).to.deep.equal(iamRoleStatements);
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

~~~

#### 2. bash

~~~
ls -R lib/plugins/aws/deploy | head -120; cat lib/plugins/aws/deploy/lib/mergeIamTemplates.js lib/plugins/aws/deploy/index.js; cat lib/plugins/aws/deploy/tests/mergeIamTemplates.js lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js 2>/dev/null
~~~

**Result 2**

~~~
exit code 1, 0.2s
lib/plugins/aws/deploy:
compile
index.js
index.test.js
lib

lib/plugins/aws/deploy/compile:
events
functions

lib/plugins/aws/deploy/compile/events:
apiGateway
s3
schedule
sns
stream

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
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const path = require('path');

module.exports = {
  mergeIamTemplates() {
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

      // add custom iam role statements
      if (this.serverless.service.provider.iamRoleStatements &&

...[3836 characters omitted]...
resources = awsDeploy.serverless.service.provider
          .compiledCloudFormationTemplate.Resources;

        expect(resources[awsDeploy.provider.naming.getRoleLogicalId()]).to.equal(undefined);
        expect(resources[awsDeploy.provider.naming.getPolicyLogicalId()]).to.equal(undefined);
      });
  });

  it('should merge the IamRoleLambdaExecution template into the CloudFormation template', () => {
    const IamRoleLambdaExecutionTemplate = awsDeploy.serverless.utils.readFileSync(
      path.join(
        __dirname,
        '..',
        'lib',
        'iam-role-lambda-execution-template.json'
      )
    );
    IamRoleLambdaExecutionTemplate.Properties.Path = awsDeploy.provider.naming.getRolePath();
    IamRoleLambdaExecutionTemplate.Properties.RoleName = awsDeploy.provider.naming.getRoleName();

    return awsDeploy.mergeIamTemplates()
      .then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[awsDeploy.provider.naming.getRoleLogicalId()]
        ).to.deep.equal(
          IamRoleLambdaExecutionTemplate
        );
      });
  });

  it('should merge IamPolicyLambdaExecution template into the CloudFormation template',
    () => awsDeploy.mergeIamTemplates()
      .then(() => {
        // we check for the type here because a deep equality check will error out due to
        // the updates which are made after the merge (they are tested in a separate test)
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
          .Type
        ).to.deep.equal('AWS::IAM::Policy');
      })
  );

  it('should update the necessary variables for the IamPolicyLambdaExecution',
    () => awsDeploy.mergeIamTemplates()
      .then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
          .Properties
          .PolicyName
        ).to.eql(
          {
            'Fn::Join': [
              '-',
              [
                awsDeploy.options.stage,
                awsDeploy.serverless.service.service,
                'lambda',
              ],
            ],
          }
        );
      })
  );

  it('should add custom IAM policy statements', () => {
    awsDeploy.serverless.service.provider.iamRoleStatements = [
      {
        Effect: 'Allow',
        Action: [
          'something:SomethingElse',
        ],
        Resource: 'some:aws:arn:xxx:*:*',
      },
    ];


    return awsDeploy.mergeIamTemplates()
      .then(() => {
        expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
          .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
          .Properties
          .PolicyDocument
          .Statement[2]
        ).to.deep.equal(awsDeploy.serverless.service.provider.iamRoleStatements[0]);
      });
  });

  it('should add a CloudWatch LogGroup resource', () => {
    awsDeploy.serverless.service.provider.cfLogs = true;
    const normalizedName = awsDeploy.provider.naming.getLogGroupLogicalId(functionName);
    return awsDeploy.mergeIamTemplates().then(() => {
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[normalizedName]
      ).to.deep.equal(
        {
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: awsDeploy.provider.naming.getLogGroupName(functionName),
          },
        }
      );
    });
  });

  it('should update IamPolicyLambdaExecution with a logging resource for the function', () => {
    awsDeploy.serverless.service.provider.cfLogs = true;
    awsDeploy.serverless.service.functions = {
      func0: {
        handler: 'func.function.handler',
        name: 'func0',
      },
      func1: {
        handler: 'func.function.handler',
        name: 'func1',
      },
    };
    const f = awsDeploy.serverless.service.functions;
    const normalizedNames = [
      awsDeploy.provider.naming.getLogGroupLogicalId(f.func0.name),
      awsDeploy.provider.naming.getLogGroupLogicalId(f.func1.name),
    ];
    return awsDeploy.mergeIamTemplates().then(() => {
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[normalizedNames[0]]
      ).to.deep.equal(
        {
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: awsDeploy.provider.naming.getLogGroupName(f.func0.name),
          },
        }
      );
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[normalizedNames[1]]
      ).to.deep.equal(
        {
          Type: 'AWS::Logs::LogGroup',
          Properties: {
            LogGroupName: awsDeploy.provider.naming.getLogGroupName(f.func1.name),
          },
        }
      );
    });
  });

  it('should update IamPolicyLambdaExecution with a logging resource for the function', () => {
    awsDeploy.serverless.service.provider.cfLogs = true;
    const normalizedName = awsDeploy.provider.naming.getLogGroupLogicalId(functionName);
    return awsDeploy.mergeIamTemplates().then(() => {
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
        .Properties
        .PolicyDocument
        .Statement[0]
        .Resource
      ).to.deep.equal([{ 'Fn::GetAtt': [normalizedName, 'Arn'] }]);
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
        .Properties
        .PolicyDocument
        .Statement[1]
        .Resource
      ).to.deep.equal([{ 'Fn::Join': [':', [{ 'Fn::GetAtt': [normalizedName, 'Arn'] }, '*']] }]);
    });
  });

  it('should update IamPolicyLambdaExecution with each function\'s logging resources', () => {
    awsDeploy.serverless.service.provider.cfLogs = true;
    awsDeploy.serverless.service.functions = {
      func0: {
        handler: 'func.function.handler',
        name: 'func0',
      },
      func1: {
        handler: 'func.function.handler',
        name: 'func1',
      },
    };
    const f = awsDeploy.serverless.service.functions; // avoid 100 char lines below
    const normalizedNames = [
      awsDeploy.provider.naming.getLogGroupLogicalId(f.func0.name),
      awsDeploy.provider.naming.getLogGroupLogicalId(f.func1.name),
    ];
    return awsDeploy.mergeIamTemplates().then(() => {
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
        .Properties
        .PolicyDocument
        .Statement[0]
        .Resource
      ).to.deep.equal(
        [
          { 'Fn::GetAtt': [normalizedNames[0], 'Arn'] },
          { 'Fn::GetAtt': [normalizedNames[1], 'Arn'] },
        ]
      );
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
        .Properties
        .PolicyDocument
        .Statement[1]
        .Resource
      ).to.deep.equal(
        [
          { 'Fn::Join': [':', [{ 'Fn::GetAtt': [normalizedNames[0], 'Arn'] }, '*']] },
          { 'Fn::Join': [':', [{ 'Fn::GetAtt': [normalizedNames[1], 'Arn'] }, '*']] },
        ]
      );
    });
  });

  it('should not add the default role and policy if all functions have an ARN role', () => {
    awsDeploy.serverless.service.functions = {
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

    awsDeploy.mergeIamTemplates().then(() => {
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
      ).to.equal(undefined);
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getRoleLogicalId()]
      ).to.equal(undefined);
    });
  });

  it('should not add default role / policy if all functions have an ARN role', () => {
    awsDeploy.serverless.service.provider.role = 'some:aws:arn:xxx:*:*';
    awsDeploy.serverless.service.functions = {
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

    awsDeploy.mergeIamTemplates().then(() => {
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
      ).to.equal(undefined);
      expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getRoleLogicalId()]
      ).to.equal(undefined);
    });
  });

  it('should not add the IamPolicyLambdaExecution if role is defined on the provider level', () => {
    awsDeploy.serverless.service.provider.role = 'some:aws:arn:xxx:*:*';

    return awsDeploy.mergeIamTemplates()
      .then(() => expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]
      ).to.not.exist);
  });


  it('should not add the IamRoleLambdaExecution if role is defined on the provider level', () => {
    awsDeploy.serverless.service.provider.role = 'some:aws:arn:xxx:*:*';

    return awsDeploy.mergeIamTemplates()
      .then(() => expect(awsDeploy.serverless.service.provider.compiledCloudFormationTemplate
        .Resources[awsDeploy.provider.naming.getRoleLogicalId()]
      ).to.not.exist);
  });
});

~~~

#### 3. bash

~~~
sed -n 115,150p lib/plugins/aws/deploy/lib/mergeIamTemplates.js; sed -n 1,50p lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js; cat lib/plugins/aws/deploy/index.js; sed -n 15,60p docs/providers/aws/guide/iam.md; sed -n 98,170p docs/providers/aws/guide/functions.md; sed -n 35,60p docs/providers/aws/guide/serverless.yml.md
~~~

**Result 3**

~~~
exit code 0, 0.3s
                  '*',
                ],
              ],
            });
        });
      }

      // add custom iam role statements
      if (this.serverless.service.provider.iamRoleStatements &&
        this.serverless.service.provider.iamRoleStatements instanceof Array) {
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

};
'use strict';

const path = require('path');
const expect = require('chai').expect;

const Serverless = require('../../../../Serverless');
const AwsProvider = require('../../provider/awsProvider');
const AwsDeploy = require('../index');

describe('#mergeIamTemplates()', () => {
  let awsDeploy;
  let serverless;
  const functionName = 'test';

  beforeEach(() => {
    serverless = new Serverless();
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    serverless.setProvider('aws', new AwsProvider(serverless));
    awsDeploy = new AwsDeploy(serverless, options);
    awsDeploy.serverless.cli = new serverless.classes.CLI();
    awsDeploy.serverless.service.provider.compiledCloudFormationTemplate = {
      Resources: {},
    };
    awsDeploy.serverless.service.service = 'new-service';
    awsDeploy.serverless.service.functions = {
      [functionName]: {
        name: 'test',
        artifact: 'test.zip',
        handler: 'handler.hello',
      },
    };
  });

  it('should not merge there are no functions', () => {
    awsDeploy.serverless.service.functions = {};

    return awsDeploy.mergeIamTemplates()
      .then(() => {
        const resources = awsDeploy.serverless.service.provider
          .compiledCloudFormationTemplate.Resources;

        expect(resources[awsDeploy.provider.naming.getRoleLogicalId()]).to.equal(undefined);
        expect(resources[awsDeploy.provider.naming.getPolicyLogicalId()]).to.equal(undefined);
      });
  });

  it('should merge the IamRoleLambdaExecution template into the CloudFormation template', () => {
'use strict';

const BbPromise = require('bluebird');
const validate = require('../lib/validate');
const monitorStack = require('../lib/monitorStack');
const createStack = require('./lib/createStack');
const mergeCustomProviderResources = require('./lib/mergeCustomProviderResources');
const generateArtifactDirectoryName = require('./lib/generateArtifactDirectoryName');
const setBucketName = require('../lib/setBucketName');
const cleanupS3Bucket = require('./lib/cleanupS3Bucket');
const uploadArtifacts = require('./lib/uploadArtifacts');
const updateStack = require('../lib/updateStack');
const configureStack = require('./lib/configureStack');
const mergeIamTemplates = require('./lib/mergeIamTemplates');

class AwsDeploy {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');

    Object.assign(
      this,
      validate,
      createStack,
      generateArtifactDirectoryName,
      mergeCustomProviderResources,
      setBucketName,
      cleanupS3Bucket,
      uploadArtifacts,
      updateStack,
      monitorStack,
      configureStack,
      mergeIamTemplates
    );

    this.hooks = {
      'before:deploy:initialize': () => BbPromise.bind(this)
        .then(this.validate),

      'deploy:initialize': () => BbPromise.bind(this)
        .then(this.configureStack),

      'deploy:setupProviderConfiguration': () => BbPromise.bind(this)
        .then(this.createStack)
        .then(this.mergeIamTemplates),

      'before:deploy:compileFunctions': () => BbPromise.bind(this)
        .then(this.generateArtifactDirectoryName),

      'deploy:deploy': () => BbPromise.bind(this)
        .then(this.mergeCustomProviderResources)
        .then(this.setBucketName)
        .then(this.uploadArtifacts)
        .then(this.updateStack)
        .then(this.cleanupS3Bucket)
        .then(() => {
          if (this.options.noDeploy) this.serverless.cli.log('Did not deploy due to --noDeploy');
        }),
    };
  }
}

module.exports = AwsDeploy;
Every AWS Lambda function needs permission to interact with other AWS infrastructure resources within your account.  These permissions are set via an AWS IAM Role which the Serverless Framework automatically creates for each Serverless Service, and is shared by all of your Functions.  The Framework allows you to modify this Role or create Function-specific Roles, easily.

## The Default IAM Role

By default, one IAM Role is shared by all of the Lambda functions in your service. An IAM Policy is also created and is attached to that Role.  Also by default, your Lambda functions have permission create and write to CloudWatch logs, and if you have specified VPC security groups and subnets for your Functions to use then the EC2 rights necessary to attach to the VPC via an ENI will be added into the default IAM Policy.

To add specific rights to this service-wide Role, define statements in `provider.iamRoleStatements` which will be merged into the generated policy.  As those statements will be merged into the CloudFormation template you can use `Join`, `Ref` or any other CloudFormation method or feature.

```yml
service: new-service

provider:
  name: aws
  iamRoleStatements:
    -  Effect: "Allow"
       Action:
         - "s3:ListBucket"
       Resource:
         Fn::Join:
           - ""
           - - "arn:aws:s3:::"
             - Ref: ServerlessDeploymentBucket
    -  Effect: "Allow"
       Action:
         - "s3:PutObject"
       Resource:
         Fn::Join:
           - ""
           - - "arn:aws:s3:::"
             - Ref : "ServerlessDeploymentBucket"

```

## Custom IAM Roles

**WARNING:** You need to take care of the overall role setup as soon as you define custom roles.

That means that `iamRoleStatements` you've defined on the `provider` level won't be applied anymore. Furthermore, you need to provide the corresponding permissions for your Lambdas `logs` and [`stream`](../events/streams.md) events.

Serverless empowers you to define custom roles and apply them to your functions on a provider or individual function basis. To do this you must declare a `role` attribute at the level at which you would like the role to be applied.

Defining it on the provider will make the role referenced by the `role` value the default role for any Lambda without its own `role` declared. This is to say that defining a `role` attribute on individual functions will override any provider level declared role. If every function within your service has a role assigned to it (either via provider level `role` declaration, individual declarations, or a mix of the two) then the default role and policy will not be generated and added to your Cloud Formation Template.

The `role` attribute can have a value of the logical name of the role, the ARN of the role, or an object that will resolve in the ARN of the role. The declaration `{ function: { role: 'myRole' } }` will result in `{ 'Fn::GetAtt': ['myRole', 'Arn'] }`. You can of course just declare an ARN like so `{ function: { role: 'an:aws:arn:xxx:*:*' } }`. This use case is primarily for those who must create their roles and / or policies via a means outside of Serverless.

Here are some examples of using these capabilities to specify Lambda roles.
    memorySize: 512 # function specific
```

## Permissions

Every AWS Lambda function needs permission to interact with other AWS infrastructure resources within your account.  These permissions are set via an AWS IAM Role.  You can set permission policy statements within this role via the `provider.iamRoleStatements` property.

```yml
# serverless.yml
service: myService

provider:
  name: aws
  runtime: nodejs4.3
  iamRoleStatements: # permissions for all of your functions can be set here
    - Effect: Allow
      Action: # Gives permission to DynamoDB tables in a specific region
        - dynamodb:DescribeTable
        - dynamodb:Query
        - dynamodb:Scan
        - dynamodb:GetItem
        - dynamodb:PutItem
        - dynamodb:UpdateItem
        - dynamodb:DeleteItem
      Resource: "arn:aws:dynamodb:us-east-1:*:*"

functions:
  functionOne:
    handler: handler.functionOne
    memorySize: 512
```

Another example:

```yml
# serverless.yml
service: myService
provider:
  name: aws
  iamRoleStatements:
      -  Effect: "Allow"
         Action:
           - "s3:ListBucket"
         Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket"} ] ] } # You can put CloudFormation syntax in here.  No one will judge you.  Remember, this all gets translated to CloudFormation.
      -  Effect: "Allow"
         Action:
           - "s3:PutObject"
         Resource:
           Fn::Join:
             - ""
             - - "arn:aws:s3:::"
               - "Ref" : "ServerlessDeploymentBucket"

functions:
  functionOne:
    handler: handler.functionOne
    memorySize: 512
```

You can also use an existing IAM role by adding your IAM Role ARN in the `role` property. For example:

```yml
# serverless.yml
service: new-service
provider:
  name: aws
  role: arn:aws:iam::YourAccountNumber:role/YourIamRole
```

See the documentation about [IAM](./iam.md) for function level IAM roles.

## VPC Configuration

    serviceEnvVar: 123456789
  apiKeys: # List of API keys to be used by your service API Gateway REST API
    - myFirstKey
    - ${opt:stage}-myFirstKey
    - ${env:MY_API_KEY} # you can hide it in a serverless variable
  stackTags: # Optional CF stack tags
   key: value
  iamRoleStatements: # IAM role statements so that services can be accessed in the AWS account
    -  Effect: 'Allow'
       Action:
         - 's3:ListBucket'
       Resource:
         Fn::Join:
           - ''
           - - 'arn:aws:s3:::'
           - Ref: ServerlessDeploymentBucket
  stackPolicy: # Optional CF stack policy. The example below allows updates to all resources except deleting/replacing EC2 instances (use with caution!)
    - Effect: Allow
      Principal: "*"
      Action: "Update:*"
      Resource: "*"
    - Effect: Deny
      Principal: "*"
      Action:
        - Update:Replace
        - Update:Delete

~~~

#### 4. bash

~~~
grep -rn "classes.Error(\|classes$" -B14 lib/plugins/aws/deploy/compile/events/stream/index.js lib/plugins/aws/deploy/compile/events/sns/index.js lib/plugins/aws/deploy/lib/*.js | head -150; grep -rn "to.throw(" lib/plugins/aws | head -30; grep -rn "PolicyDocument\|\.Statement" lib --include=*.js -l; head -30 CHANGELOG.md; git log --oneline -8 -- lib/plugins/aws/deploy/lib/mergeIamTemplates.js; grep -rn "iamRoleStatements" -A8 tests lib docs --include=*.yml --include=*.md | head -80
~~~

**Result 4**

~~~
exit code 0, 0.4s
lib/plugins/aws/deploy/compile/events/stream/index.js-22-            let EventSourceArn;
lib/plugins/aws/deploy/compile/events/stream/index.js-23-            let BatchSize = 10;
lib/plugins/aws/deploy/compile/events/stream/index.js-24-            let StartingPosition = 'TRIM_HORIZON';
lib/plugins/aws/deploy/compile/events/stream/index.js-25-            let Enabled = 'True';
lib/plugins/aws/deploy/compile/events/stream/index.js-26-
lib/plugins/aws/deploy/compile/events/stream/index.js-27-            // TODO validate arn syntax
lib/plugins/aws/deploy/compile/events/stream/index.js-28-            if (typeof event.stream === 'object') {
lib/plugins/aws/deploy/compile/events/stream/index.js-29-              if (!event.stream.arn) {
lib/plugins/aws/deploy/compile/events/stream/index.js-30-                const errorMessage = [
lib/plugins/aws/deploy/compile/events/stream/index.js-31-                  `Missing "arn" property for stream event in function "${functionName}"`,
lib/plugins/aws/deploy/compile/events/stream/index.js-32-                  ' The correct syntax is: stream: <StreamArn>',
lib/plugins/aws/deploy/compile/events/stream/index.js-33-                  ' OR an object with an "arn" property.',
lib/plugins/aws/deploy/compile/events/stream/index.js-34-                  ' Please check the docs for more info.',
lib/plugins/aws/deploy/compile/events/stream/index.js-35-                ].join('');
lib/plugins/aws/deploy/compile/events/stream/index.js:36:                throw new this.serverless.classes
--
lib/plugins/aws/deploy/compile/events/stream/index.js-42-              StartingPosition = event.stream.startingPosition
lib/plugins/aws/deploy/compile/events/stream/index.js-43-                || StartingPosition;
lib/plugins/aws/deploy/compile/events/stream/index.js-44-              if (typeof event.stream.enabled !== 'undefined') {
lib/plugins/aws/deploy/compile/events/stream/index.js-45-                Enabled = event.stream.enabled ? 'True' : 'False';
lib/plugins/aws/deploy/compile/events/stream/index.js-46-              }
lib/plugins/aws/deploy/compile/events/stream/index.js-47-            } else if (typeof event.stream === 'string') {
lib/plugins/aws/deploy/compile/events/stream/index.js-48-              EventSourceArn = event.stream;
lib/plugins/aws/deploy/compile/events/stream/index.js-49-            } else {
lib/plugins/aws/deploy/compile/events/stream/index.js-50-              const errorMessage = [
lib/plugins/aws/deploy/compile/events/stream/index.js-51-                `Stream event of function "${functionName}" is not an object nor a string`,
lib/plugins/aws/deploy/compile/events/stream/index.js-52-                ' The correct syntax is: stream: <StreamArn>',
lib/plugins/aws/deploy/compile/events/stream/index.js-53-                ' OR an object with an "arn" property.',
lib/plugins/aws/deploy/compile/events/stream/index.js-54-                ' Please check the docs for more info.',
lib/plugins/aws/deploy/compile/events/stream/index.js-55-              ].join('');
lib/plugins/aws/deploy/compile/events/stream/index.js:56:              throw new this.serverless.classes
--
lib/plugins/aws/deploy/compile/events/sns/index.js-20-      if (functionObj.events) {
lib/plugins/aws/deploy/compile/events/sns/index.js-21-        functionObj.events.forEach(event => {
lib/plugins/aws/deploy/compile/events/sns/index.js-22-          if (event.sns) {
lib/plugins/aws/deploy/compile/events/sns/index.js-23-            let topicName;
lib/plugins/aws/deploy/compile/events/sns/index.js-24-            let displayName = '';
lib/plugins/aws/deploy/compile/events/sns/index.js-25-
lib/plugins/aws/deploy/compile/events/sns/index.js-26-            if (typeof event.sns === 'object') {
lib/plugins/aws/deploy/compile/events/sns/index.js-27-              if (!event.sns.topicName || !event.sns.displayName) {
lib/plugins/aws/deploy/compile/events/sns/index.js-28-                const errorMessage = [
lib/plugins/aws/deploy/compile/events/sns/index.js-29-                  `Missing "topicName" property for sns event in function ${functionName}`,
lib/plugins/aws/deploy/compile/events/sns/index.js-30-                  ' The correct syntax is: sns: topic-name',
lib/plugins/aws/deploy/compile/events/sns/index.js-31-                  ' OR an object with "topicName" AND "displayName" properties.',
lib/plugins/aws/deploy/compile/events/sns/index.js-32-                  ' Please check the docs for more info.',
lib/plugins/aws/deploy/compile/events/sns/index.js-33-                ].join('');
lib/plugins/aws/deploy/compile/events/sns/index.js:34:                throw new this.serverless.classes
lib/plugins/aws/deploy/compile/events/sns/index.js-35-                  .Error(errorMessage);
lib/plugins/aws/deploy/compile/events/sns/index.js-36-              } else {
lib/plugins/aws/deploy/compile/events/sns/index.js-37-                topicName = event.sns.topicName;
lib/plugins/aws/deploy/compile/events/sns/index.js-38-                displayName = event.sns.displayName;
lib/plugins/aws/deploy/compile/events/sns/index.js-39-              }
lib/plugins/aws/deploy/compile/events/sns/index.js-40-            } else if (typeof event.sns === 'string') {
lib/plugins/aws/deploy/compile/events/sns/index.js-41-              topicName = event.sns;
lib/plugins/aws/deploy/compile/events/sns/index.js-42-            } else {
lib/plugins/aws/deploy/compile/events/sns/index.js-43-              const errorMessage = [
lib/plugins/aws/deploy/compile/events/sns/index.js-44-                `SNS event of function ${functionName} is not an object nor a string`,
lib/plugins/aws/deploy/compile/events/sns/index.js-45-                ' The correct syntax is: sns: topic-name',
lib/plugins/aws/deploy/compile/events/sns/index.js-46-                ' OR an object with "topicName" AND "displayName" properties.',
lib/plugins/aws/deploy/compile/events/sns/index.js-47-                ' Please check the docs for more info.',
lib/plugins/aws/deploy/compile/events
...[7659 characters omitted]...
validate.test.js:93:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:152:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:218:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:236:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:398:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:419:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:440:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:459:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:480:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:500:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:700:    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
lib/plugins/aws/deploy/lib/mergeIamTemplates.js
lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js
lib/plugins/aws/deploy/compile/events/stream/index.js
lib/plugins/aws/deploy/compile/events/stream/index.test.js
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
* [Github Milestone](https://github.com/serverless/serverless/milestone/17?closed=1)
* [Comparison since last release](https://github.com/serverless/serverless/compare/v1.2.1...v1.3.0)

# 1.2.0 (22.11.2016)

## Features
* [Lambda environment variables support](https://serverless.com/framework/docs/providers/aws/guide/functions#environment-variables) (#2748)
* [Load Serverless variables from javascript files](https://serverless.com/framework/docs/providers/aws/guide/variables#reference-variables-in-javascript-files) (#2495)
* [Add support for setting custom IAM roles for functions](https://serverless.com/framework/docs/providers/aws/guide/iam#custom-iam-roles-for-each-function) (#1807)
* Lambda environment variables support in Invoke Local (#2757)
6cc5d136 Merge branch 'master' into logical-ids-missed-details
7e2a2573 removed cflogs deprecation notice
749204d9 Logical IDs Centralization Missed Details
fef9b68e refactored naming-js method naming
61efd358 added logical id names in naming-js file
f3c478b5 Remove iamRoleARN support
fddc4db0 Merge branch 'master' into add-custom-per-function-roles
ff0ded2c Skip IAM resources if there are no functions
lib/plugins/create/templates/aws-csharp/serverless.yml:29:#  iamRoleStatements:
lib/plugins/create/templates/aws-csharp/serverless.yml-30-#    - Effect: "Allow"
lib/plugins/create/templates/aws-csharp/serverless.yml-31-#      Action:
lib/plugins/create/templates/aws-csharp/serverless.yml-32-#        - "s3:ListBucket"
lib/plugins/create/templates/aws-csharp/serverless.yml-33-#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-csharp/serverless.yml-34-#    - Effect: "Allow"
lib/plugins/create/templates/aws-csharp/serverless.yml-35-#      Action:
lib/plugins/create/templates/aws-csharp/serverless.yml-36-#        - "s3:PutObject"
lib/plugins/create/templates/aws-csharp/serverless.yml-37-#      Resource:
--
lib/plugins/create/templates/aws-java-maven/serverless.yml:29:#  iamRoleStatements:
lib/plugins/create/templates/aws-java-maven/serverless.yml-30-#    - Effect: "Allow"
lib/plugins/create/templates/aws-java-maven/serverless.yml-31-#      Action:
lib/plugins/create/templates/aws-java-maven/serverless.yml-32-#        - "s3:ListBucket"
lib/plugins/create/templates/aws-java-maven/serverless.yml-33-#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-java-maven/serverless.yml-34-#    - Effect: "Allow"
lib/plugins/create/templates/aws-java-maven/serverless.yml-35-#      Action:
lib/plugins/create/templates/aws-java-maven/serverless.yml-36-#        - "s3:PutObject"
lib/plugins/create/templates/aws-java-maven/serverless.yml-37-#      Resource:
--
lib/plugins/create/templates/aws-java-gradle/serverless.yml:29:#  iamRoleStatements:
lib/plugins/create/templates/aws-java-gradle/serverless.yml-30-#    - Effect: "Allow"
lib/plugins/create/templates/aws-java-gradle/serverless.yml-31-#      Action:
lib/plugins/create/templates/aws-java-gradle/serverless.yml-32-#        - "s3:ListBucket"
lib/plugins/create/templates/aws-java-gradle/serverless.yml-33-#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-java-gradle/serverless.yml-34-#    - Effect: "Allow"
lib/plugins/create/templates/aws-java-gradle/serverless.yml-35-#      Action:
lib/plugins/create/templates/aws-java-gradle/serverless.yml-36-#        - "s3:PutObject"
lib/plugins/create/templates/aws-java-gradle/serverless.yml-37-#      Resource:
--
lib/plugins/create/templates/aws-nodejs/serverless.yml:29:#  iamRoleStatements:
lib/plugins/create/templates/aws-nodejs/serverless.yml-30-#    - Effect: "Allow"
lib/plugins/create/templates/aws-nodejs/serverless.yml-31-#      Action:
lib/plugins/create/templates/aws-nodejs/serverless.yml-32-#        - "s3:ListBucket"
lib/plugins/create/templates/aws-nodejs/serverless.yml-33-#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-nodejs/serverless.yml-34-#    - Effect: "Allow"
lib/plugins/create/templates/aws-nodejs/serverless.yml-35-#      Action:
lib/plugins/create/templates/aws-nodejs/serverless.yml-36-#        - "s3:PutObject"
lib/plugins/create/templates/aws-nodejs/serverless.yml-37-#      Resource:
--
lib/plugins/create/templates/aws-python/serverless.yml:29:#  iamRoleStatements:
lib/plugins/create/templates/aws-python/serverless.yml-30-#    - Effect: "Allow"
lib/plugins/create/templates/aws-python/serverless.yml-31-#      Action:
lib/plugins/create/templates/aws-python/serverless.yml-32-#        - "s3:ListBucket"
lib/plugins/create/templates/aws-python/serverless.yml-33-#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-python/serverless.yml-34-#    - Effect: "Allow"
lib/plugins/create/templates/aws-python/serverless.yml-35-#      Action:
lib/plugins/create/templates/aws-python/serverless.yml-36-#        - "s3:PutObject"
lib/plugins/create/templates/aws-python/serverless.yml-37-#      Resource:
--
lib/plugins/create/templates/aws-scala-sbt/serverless.yml:29:#  iamRoleStatements:
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-30-#    - Effect: "Allow"
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-31-#      Action:
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-32-#        - "s3:ListBucket"
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-33-#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-34-#    - Effect: "Allow"
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-35-#      Action:
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-36-#        - "s3:PutObject"
lib/plugins/create/templates/aws-scala-sbt/serverless.yml-37-#      Resource:
--
docs/providers/aws/guide/functions.md:103:Every AWS Lambda function needs permission to interact with other AWS infrastructure resources within your account.  These permissions are set via an AWS IAM Role.  You can set permission policy statements within this role via the `provider.iamRoleStatements` property.
docs/providers/aws/guide/functions.md-104-
docs/providers/aws/guide/functions.md-105-```yml
docs/providers/aws/guide/functions.md-106-# serverless.yml
docs/providers/aws/guide/functions.md-107-service: myService
docs/providers/aws/guide/functions.md-108-
docs/providers/aws/guide/functions.md-109-provider:
docs/providers/aws/guide/functions.md-110-  name: aws
docs/providers/aws/guide/functions.md-111-  runtime: nodejs4.3
docs/providers/aws/guide/functions.md:112:  iamRoleStatements: # permissions for all of your functions can be set here
docs/providers/aws/guide/functions.md-113-    - Effect: Allow
docs/providers/aws/guide/functions.md-114-      Action: # Gives permission to DynamoDB tables in a specific region
docs/providers/aws/guide/functions.md-115-        - dynamodb:DescribeTable
docs/providers/aws/guide/functions.md-116-        - dynamodb:Query
docs/providers/aws/guide/functions.md-117-        - dynamodb:Scan
docs/providers/aws/guide/functions.md-118-        - dynamodb:GetItem
docs/providers/aws/guide/functions.md-119-        - dynamodb:PutItem
docs/providers/aws/guide/functions.md-120-        - dynamodb:UpdateItem
--
docs/providers/aws/guide/functions.md:137:  iamRoleStatements:

~~~

**Solver note**

~~~
I'm writing the tests first, basing the expectations on the issue, the IAM docs, and sibling validators that throw `serverless.classes.Error`.


~~~

#### 5. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js",
 "old": "        ).to.deep.equal(awsDeploy.serverless.service.provider.iamRoleStatements[0]);\n      });\n  });\n",
 "new": "        ).to.deep.equal(awsDeploy.serverless.service.provider.iamRoleStatements[0]);\n      });\n  });\n\n  describe('when validating custom IAM policy statements', () => {\n    const validStatement = {\n      Effect: 'Allow',\n      Action: ['lambda:InvokeFunction'],\n      Resource: '*',\n    };\n    const getStatements = () => awsDeploy.serverless.service.provider\n      .compiledCloudFormationTemplate\n      .Resources[awsDeploy.provider.naming.getPolicyLogicalId()]\n      .Properties\n      .PolicyDocument\n      .Statement;\n    const setStatements = (statements) => {\n      awsDeploy.serverless.service.provider.iamRoleStatements = statements;\n    };\n\n    it('should throw an error if the statements are a policy resource', () => {\n      setStatements({\n        IamPolicyLambdaInvocationAndDynamoDBStream: {\n          Type: 'AWS::IAM::Policy',\n          Properties: {\n            PolicyName: 'iam-policy-lambda-dynamo-dev',\n            PolicyDocument: {\n              Version: '2012-10-17',\n              Statement: [\n                { Effect: 'Allow', Action: ['lambda:InvokeFunction'], Resource: '*' },\n                { Effect: 'Allow', Action: ['dynamodb:*'], Resource: '*' },\n              ],\n            },\n            Roles: [{ Ref: 'IamRoleLambda' }],\n          },\n        },\n      });\n\n      expect(() => awsDeploy.mergeIamTemplates())\n        .to.throw(serverless.classes.Error, /iamRoleStatements.*not an array/);\n    });\n\n    it('should throw an error if the statements are a single statement or a string', () => {\n      [validStatement, './roleStatements.json'].forEach((statements) => {\n        setStatements(statements);\n        expect(() => awsDeploy.mergeIamTemplates())\n          .to.throw(serverless.classes.Error, /not an array/);\n      });\n    });\n\n    ['Effect', 'Action', 'Resource'].forEach((property) => {\n      it(`should throw an error if a statement has no \"${property}\" property`, () => {\n        const statement = Object.assign({}, validStatement);\n        delete statement[property];\n        setStatements([validStatement, statement]);\n\n        expect(() => awsDeploy.mergeIamTemplates()).to.throw(\n          serverless.classes.Error,\n          new RegExp(`statement 1 is missing the following properties: ${property}`)\n        );\n      });\n    });\n\n    it('should report every incorrect statement', () => {\n      setStatements([{ Action: ['s3:*'] }, validStatement, { Effect: 'Allow' }]);\n\n      expect(() => awsDeploy.mergeIamTemplates())\n        .to.throw(serverless.classes.Error, /statement 0 .*Effect, Resource.*statement 2 .*Action/);\n    });\n\n    it('should throw an error if a statement is not an object', () => {\n      [null, 'dynamodb:*', [validStatement]].forEach((statement) => {\n        setStatements([statement]);\n        expect(() => awsDeploy.mergeIamTemplates())\n          .to.throw(serverless.classes.Error, /statement 0 is not an object/);\n      });\n    });\n\n    it('should add all statements if they are correct', () => {\n      const statements = [\n        validStatement,\n        { Effect: 'Allow', Action: ['dynamodb:*'], Resource: '*' },\n        { Effect: 'Deny', NotAction: 'iam:*', NotResource: 'some:aws:arn:xxx:*:*' },\n        { 'Fn::If': ['SomeCondition', validStatement, { Ref: 'AWS::NoValue' }] },\n      ];\n      setStatements(statements);\n\n      return awsDeploy.mergeIamTemplates().then(() => {\n        expect(getStatements().slice(2)).to.deep.equal(statements);\n      });\n    });\n\n    it('should only add the default statements if there are no custom ones', () => {\n      [undefined, null, []].forEach((statements) => {\n        awsDeploy.serverless.service.provider.compiledCloudFormationTemplate.Resources = {};\n        setStatements(statements);\n        awsDeploy.mergeIamTemplates();\n        expect(getStatements().length).to.equal(2);\n      });\n    });\n  });\n"
}
~~~

**Result 5**

~~~
Edited lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
node_modules/.bin/mocha lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js 2>&1 | head -80
~~~

**Result 6**

~~~
exit code 0, 1.8s


  #mergeIamTemplates()
    ✓ should not merge there are no functions
    ✓ should merge the IamRoleLambdaExecution template into the CloudFormation template
    ✓ should merge IamPolicyLambdaExecution template into the CloudFormation template
    ✓ should update the necessary variables for the IamPolicyLambdaExecution
    ✓ should add custom IAM policy statements
    ✓ should add a CloudWatch LogGroup resource
    ✓ should update IamPolicyLambdaExecution with a logging resource for the function
    ✓ should update IamPolicyLambdaExecution with a logging resource for the function
    ✓ should update IamPolicyLambdaExecution with each function's logging resources
    ✓ should not add the default role and policy if all functions have an ARN role
    ✓ should not add default role / policy if all functions have an ARN role
    ✓ should not add the IamPolicyLambdaExecution if role is defined on the provider level
    ✓ should not add the IamRoleLambdaExecution if role is defined on the provider level
    when validating custom IAM policy statements
      1) should throw an error if the statements are a policy resource
      2) should throw an error if the statements are a single statement or a string
      3) should throw an error if a statement has no "Effect" property
      4) should throw an error if a statement has no "Action" property
      5) should throw an error if a statement has no "Resource" property
      6) should report every incorrect statement
      7) should throw an error if a statement is not an object
      ✓ should add all statements if they are correct
      ✓ should only add the default statements if there are no custom ones


  15 passing (177ms)
  7 failing

  1) #mergeIamTemplates() when validating custom IAM policy statements should throw an error if the statements are a policy resource:
     AssertionError: expected [Function] to throw ServerlessError
      at Context.<anonymous> (lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:164:18)
      at processImmediate (node:internal/timers:466:21)

  2) #mergeIamTemplates() when validating custom IAM policy statements should throw an error if the statements are a single statement or a string:
     AssertionError: expected [Function] to throw ServerlessError
      at lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:171:20
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:168:49)
      at processImmediate (node:internal/timers:466:21)

  3) #mergeIamTemplates() when validating custom IAM policy statements should throw an error if a statement has no "Effect" property:
     AssertionError: expected [Function] to throw ServerlessError
      at Context.<anonymous> (lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:181:61)
      at processImmediate (node:internal/timers:466:21)

  4) #mergeIamTemplates() when validating custom IAM policy statements should throw an error if a statement has no "Action" property:
     AssertionError: expected [Function] to throw ServerlessError
      at Context.<anonymous> (lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:181:61)
      at processImmediate (node:internal/timers:466:21)

  5) #mergeIamTemplates() when validating custom IAM policy statements should throw an error if a statement has no "Resource" property:
     AssertionError: expected [Function] to throw ServerlessError
      at Context.<anonymous> (lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:181:61)
      at processImmediate (node:internal/timers:466:21)

  6) #mergeIamTemplates() when validating custom IAM policy statements should report every incorrect statement:
     AssertionError: expected [Function] to throw ServerlessError
      at Context.<anonymous> (lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:192:18)
      at processImmediate (node:internal/timers:466:21)

  7) #mergeIamTemplates() when validating custom IAM policy statements should throw an error if a statement is not an object:
     AssertionError: expected [Function] to throw ServerlessError
      at lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:199:20
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js:196:46)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
The seven failures are the silent acceptance the issue describes, and the "must stay the same" cases already pass. Now the fix.
~~~

#### 7. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/mergeIamTemplates.js",
 "old": "const path = require('path');\n\nmodule.exports = {",
 "new": "const path = require('path');\n\n// every statement needs one property out of each of these groups\nconst requiredStatementProperties = [\n  ['Effect'],\n  ['Action', 'NotAction'],\n  ['Resource', 'NotResource'],\n];\n\n// e.g. { \"Fn::If\": [...] }, which CloudFormation resolves to a statement\nconst isIntrinsicFunction = (value) => {\n  const keys = Object.keys(value);\n  return keys.length === 1 && /^(Ref$|Fn::)/.test(keys[0]);\n};\n\n// returns a description of what is wrong with the statements (empty if they are correct)\nconst getStatementsViolations = (statements) => {\n  if (!Array.isArray(statements)) return 'it is not an array';\n\n  return statements.map((statement, index) => {\n    if (!_.isPlainObject(statement)) return `statement ${index} is not an object`;\n    if (isIntrinsicFunction(statement)) return null;\n\n    const missing = requiredStatementProperties\n      .filter(names => names.every(name => statement[name] === undefined\n        || statement[name] === null))\n      .map(names => names[0]);\n    return missing.length\n      ? `statement ${index} is missing the following properties: ${missing.join(', ')}`\n      : null;\n  }).filter(Boolean).join('; ');\n};\n\nmodule.exports = {"
}
~~~

**Result 7**

~~~
Edited lib/plugins/aws/deploy/lib/mergeIamTemplates.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/mergeIamTemplates.js",
 "old": "    if (typeof this.serverless.service.provider.role !== 'string') {\n",
 "new": "    if (typeof this.serverless.service.provider.role !== 'string') {\n      if (this.serverless.service.provider.iamRoleStatements) {\n        const violations = getStatementsViolations(\n          this.serverless.service.provider.iamRoleStatements);\n        if (violations) {\n          const errorMessage = [\n            'The \"iamRoleStatements\" property of the provider should be an array of objects,',\n            ' where each object has \"Effect\", \"Action\" and \"Resource\" properties.',\n            ` Specifically, ${violations}.`,\n            ' Please check the docs for more info.',\n          ].join('');\n          throw new this.serverless.classes.Error(errorMessage);\n        }\n      }\n\n"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/deploy/lib/mergeIamTemplates.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/mergeIamTemplates.js",
 "old": "      if (this.serverless.service.provider.iamRoleStatements &&\n        this.serverless.service.provider.iamRoleStatements instanceof Array) {",
 "new": "      if (this.serverless.service.provider.iamRoleStatements) {"
}
~~~

**Result 9**

~~~
Edited lib/plugins/aws/deploy/lib/mergeIamTemplates.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/providers/aws/guide/iam.md",
 "old": "             - Ref : \"ServerlessDeploymentBucket\"\n\n```\n\n## Custom IAM Roles",
 "new": "             - Ref : \"ServerlessDeploymentBucket\"\n\n```\n\n`iamRoleStatements` must be an array of statements, each with an `Effect`, an `Action` (or `NotAction`) and a `Resource` (or `NotResource`). This also applies if you include the statements from another file. The deployment stops with an error if the format is incorrect.\n\n## Custom IAM Roles"
}
~~~

**Result 10**

~~~
Edited docs/providers/aws/guide/iam.md (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "node_modules/.bin/mocha lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js 2>&1 | tail -30; node_modules/.bin/eslint lib/plugins/aws/deploy; node_modules/.bin/mocha '!(node_modules)/**/*.test.js' -R dot --recursive 2>&1 | tail -60; git status --short",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 19.2s


  #mergeIamTemplates()
    ✓ should not merge there are no functions
    ✓ should merge the IamRoleLambdaExecution template into the CloudFormation template
    ✓ should merge IamPolicyLambdaExecution template into the CloudFormation template
    ✓ should update the necessary variables for the IamPolicyLambdaExecution
    ✓ should add custom IAM policy statements
    ✓ should add a CloudWatch LogGroup resource
    ✓ should update IamPolicyLambdaExecution with a logging resource for the function
    ✓ should update IamPolicyLambdaExecution with a logging resource for the function
    ✓ should update IamPolicyLambdaExecution with each function's logging resources
    ✓ should not add the default role and policy if all functions have an ARN role
    ✓ should not add default role / policy if all functions have an ARN role
    ✓ should not add the IamPolicyLambdaExecution if role is defined on the provider level
    ✓ should not add the IamRoleLambdaExecution if role is defined on the provider level
    when validating custom IAM policy statements
      ✓ should throw an error if the statements are a policy resource
      ✓ should throw an error if the statements are a single statement or a string
      ✓ should throw an error if a statement has no "Effect" property
      ✓ should throw an error if a statement has no "Action" property
      ✓ should throw an error if a statement has no "Resource" property
      ✓ should report every incorrect statement
      ✓ should throw an error if a statement is not an object
      ✓ should add all statements if they are correct
      ✓ should only add the default statements if there are no custom ones


  22 passing (101ms)

(node:286) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:286) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:286) Warning: Accessing non-existent property 'which' of module exports inside circular dependency

  759 passing (15s)
  6 failing

  1) Utils "before each" hook:
     Uncaught ServerlessError: Provider "invalid" is not supported. Valid values for provider are: aws, azure, google, openwhisk. Please provide one of those values to the "provider" property in serverless.yml.
      at lib/classes/Service.js:86:17

  2) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) Serverless #run() should resolve if help is displayed or no commands are entered:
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
      at lib/classes/PluginManager.js:59:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:58:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:86:10)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:54:10)
      at lib/Serverless.js:64:28
      at runMicrotasks (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  6) Serverless #getProvider() should return the provider object:
     AssertionError: expected false to deeply equal undefined
      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/Serverless.test.js:226:40)
      at processImmediate (node:internal/timers:466:21)



 M docs/providers/aws/guide/iam.md
 M lib/plugins/aws/deploy/lib/mergeIamTemplates.js
 M lib/plugins/aws/deploy/lib/mergeIamTemplates.test.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
Six failures remain in other suites. I'll run the original source in a scratch copy to see whether they were already there.
~~~

#### 12. bash

~~~
{
 "command": "d=$(mktemp -d) && git archive HEAD | tar x -C $d && ln -s /testbed/node_modules $d/node_modules && cd $d && node_modules/.bin/mocha '!(node_modules)/**/*.test.js' -R dot --recursive 2>&1 | grep -E \"passing|failing|^  [0-9]+\\)\"; rm -rf $d",
 "timeout_s": 600
}
~~~

**Result 12**

~~~
exit code 0, 16.3s
  750 passing (15s)
  6 failing
  1) Utils "before each" hook:
  2) AwsInvoke #extendedValidate() should resolve if path is not given:
  3) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
  4) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
  5) Serverless #run() should resolve if help is displayed or no commands are entered:
  6) Serverless #getProvider() should return the provider object:

~~~

**Assistant**

~~~
Deploying with incorrectly formatted `iamRoleStatements` now stops with an error instead of silently leaving the statements out. My nine new tests and the existing tests for this file pass, and lint is clean. The full suite still has six failures in other files, and the same six appear on the original code.

**The fix** (`lib/plugins/aws/deploy/lib/mergeIamTemplates.js`): before the default role and policy are built, the statements are checked, wherever they were loaded from. An error is raised when:
- the value isn't an array, such as the policy resource in the issue, a single statement or a string;
- an entry isn't an object;
- an entry is missing `Effect`, `Action` or `Resource`.

The message lists every problem by position, counting from 0, for example `statement 1 is missing the following properties: Effect`.

**Still accepted:**
- `NotAction` and `NotResource`, which are valid in IAM.
- CloudFormation functions used as a statement, such as `Fn::If`, since the docs allow them.
- Empty or unset `iamRoleStatements`, which still gives just the default statements.

**Behaviour to know about:**
- **Error, not warning:** the issue allowed either. I chose an error because the stream and SNS event checks already do that, and a warning would still deploy functions without their permissions.
- **Custom roles:** if the provider or every function has its own `role`, the statements aren't checked. They aren't used in that case, as the docs already say.

I also added a short note on the required format to `docs/providers/aws/guide/iam.md`. `npm-shrinkwrap.json` was already modified when I started, and I left it alone.
~~~

Session completed.
