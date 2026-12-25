# serverless__serverless-6842

Local evaluation result: resolved.

Submitted patch SHA-256: `079f6e677285aad11fea4daff2f1d4c87a8318bb3e4b56b279d3f9e6c7d152c7`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; grep -rnE "NotAction|NotResource|NotPrincipal|iamRoleStatements" --include=*.js --include=*.md --include=*.ts . --exclude-dir=node_modules | head -80; grep -n '"scripts"' -A25 package.json
~~~

**Result 1**

~~~
exit code 0, 0.4s
6e5572350 Merge pull request #6827 from bgaillard/master
3fb3ba327 Merge pull request #6809 from serverless/custom-spans-docs
637b856e2 Update README.md
 M Dockerfile
./docs/dashboard/safeguards/README.md:77:   2) Failed - iamRoleStatement granting Resource='*'. Wildcard resources in iamRoleStatements are not permitted.
./docs/providers/aws/cli-reference/invoke.md:130:Lambda functions assume an _IAM role_ during execution: the framework creates this role, and set all the permission provided in the `iamRoleStatements` section of `serverless.yml`.
./docs/providers/aws/cli-reference/invoke-local.md:132:Lambda functions assume an _IAM role_ during execution: the framework creates this role, and set all the permission provided in the `iamRoleStatements` section of `serverless.yml`.
./docs/providers/aws/guide/functions.md:128:Every AWS Lambda function needs permission to interact with other AWS infrastructure resources within your account. These permissions are set via an AWS IAM Role. You can set permission policy statements within this role via the `provider.iamRoleStatements` property.
./docs/providers/aws/guide/functions.md:137:  iamRoleStatements: # permissions for all of your functions can be set here
./docs/providers/aws/guide/functions.md:162:  iamRoleStatements:
./docs/providers/aws/guide/serverless.yml.md:89:  iamRoleStatements: # IAM role statements so that services can be accessed in the AWS account
./docs/providers/aws/guide/iam.md:23:To add specific rights to this service-wide Role, define statements in `provider.iamRoleStatements` which will be merged into the generated policy. As those statements will be merged into the CloudFormation template, you can use `Join`, `Ref` or any other CloudFormation method or feature.
./docs/providers/aws/guide/iam.md:30:  iamRoleStatements:
./docs/providers/aws/guide/iam.md:50:Alongside `provider.iamRoleStatements` managed policies can also be added to this service-wide Role, define managed policies in `provider.iamManagedPolicies`. These will also be merged into the generated IAM Role so you can use `Join`, `Ref` or any other CloudFormation method or feature here too.
./docs/providers/aws/guide/iam.md:67:That means that `iamRoleStatements` you've defined on the `provider` level won't be applied anymore. Furthermore, you need to provide the corresponding permissions for your Lambdas `logs` and [`stream`](../events/streams.md) events.
./lib/plugins/aws/package/lib/mergeIamTemplates.js:9:    this.validateStatements(this.serverless.service.provider.iamRoleStatements);
./lib/plugins/aws/package/lib/mergeIamTemplates.js:129:    if (this.serverless.service.provider.iamRoleStatements) {
./lib/plugins/aws/package/lib/mergeIamTemplates.js:134:        this.serverless.service.provider.iamRoleStatements
./lib/plugins/aws/package/lib/mergeIamTemplates.js:185:    // Verify that iamRoleStatements (if present) is an array of { Effect: ...,
./lib/plugins/aws/package/lib/mergeIamTemplates.js:210:        'iamRoleStatements should be an array of objects,',
./lib/plugins/aws/package/lib/mergeIamTemplates.test.js:412:    awsPackage.serverless.service.provider.iamRoleStatements = [
./lib/plugins/aws/package/lib/mergeIamTemplates.test.js:425:      ).to.deep.equal(awsPackage.serverless.service.provider.iamRoleStatements[0]);
./lib/plugins/aws/package/lib/mergeIamTemplates.test.js:480:    awsPackage.serverless.service.provider.iamRoleStatements = {
./lib/plugins/aws/package/lib/mergeIamTemplates.test.js:495:    awsPackage.serverless.service.provider.iamRoleStatements = [
./lib/plugins/aws/package/lib/mergeIamTemplates.test.js:508:    awsPackage.serverless.service.provider.iamRoleStatements = [
./lib/plugins/aws/package/lib/mergeIamTemplates.test.js:521:    awsPackage.serverless.service.provider.iamRoleStatements = [
./lib/plugins/aws/package/lib/mergeIamTemplates.test.js:534:    awsPackage.serverless.service.provider.iamRoleStatements = [
./lib/plugins/aws/package/compile/events/eventBridge/index.js:21:    const iamRoleStatements = [];
./lib/plugins/aws/package/compile/events/eventBridge/index.js:146:                iamRoleStatements.push({
./lib/plugins/aws/package/compile/events/eventBridge/index.js:153:              iamRoleStatements.push({
./lib/plugins/aws/package/compile/events/eventBridge/index.js:175:        iamRoleStatements.push({
./lib/plugins/aws/package/compile/events/eventBridge/index.js:194:    if (iamRoleStatements.length) {
./lib/plugins/aws/package/compile/events/eventBridge/index.js:195:      return addCustomResourceToService(this.provider, 'eventBridge', iamRoleStatements);
./lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:114:    const iamRoleStatements = [];
./lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:181:              iamRoleStatements.push({
./lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:202:        iamRoleStatements.push({
./lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:226:    if (iamRoleStatements.length) {
./lib/plugins/aws/package/compile/events/cognitoUserPool/index.js:227:      return addCustomResourceToService(this.provider, 'cognitoUserPool', iamRoleStatements);
./lib/plugins/aws/package/compile/events/stream/index.test.js:592:        const iamRoleStatements = [
./lib/plugins/aws/package/compile/events/stream/index.test.js:613:        ).to.deep.equal(iamRoleStatements);
./lib/plugins/aws/package/compile/events/stream/index.test.js:747:        const iamRoleStatements = [
./lib/plugins/aws/package/compile/events/stream/index.test.js:768:        ).to.deep.equal(iamRoleStatements);
./lib/plugins/aws/package/compile/events/sqs/index.test.js:535:        const iamRoleStatements = [
./lib/plugins/aws/package/compile/events/sqs/index.test.js:551:        ).to.deep.equal(iamRoleStatements);
./lib/plugins/aws/package/compile/events/s3/index.js:204:    const iamRoleStatements = [];
./lib/plugins/aws/package/compile/events/s3/index.js:284:              iamRoleStatements.push({
./lib/plugins/aws/package/compile/events/s3/index.js:304:        iamRoleStatements.push({
./lib/plugins/aws/package/compile/events/s3/index.js:341:    if (iamRoleStatements.length) {
./lib/plugins/aws/package/compile/events/s3/index.js:342:      return addCustomResourceToService(this.provider, 's3', iamRoleStatements);
./lib/plugins/aws/customResources/index.js:19:function addCustomResourceToService(awsProvider, resourceName, iamRoleStatements) {
./lib/plugins/aws/customResources/index.js:156:      iamRoleStatements.forEach(newStmt => {
./lib/plugins/aws/customResources/index.test.js:27:  const iamRoleStatements = [
./lib/plugins/aws/customResources/index.test.js:64:          ...iamRoleStatements,
./lib/plugins/aws/customResources/index.test.js:73:          ...iamRoleStatements,
./lib/plugins/aws/customResources/index.test.js:86:          ...iamRoleStatements,
./lib/plugins/aws/customResources/index.test.js:229:        ...iamRoleStatements,
./lib/plugins/aws/customResources/index.test.js:238:        ...iamRoleStatements,
./lib/plugins/aws/customResources/index.test.js:251:        ...iamRoleStatements,
./lib/plugins/aws/customResources/index.test.js:325:          ...iamRoleStatements,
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

~~~

#### 2. bash

~~~
cat lib/plugins/aws/package/lib/mergeIamTemplates.js; cat lib/plugins/aws/package/lib/mergeIamTemplates.test.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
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

      const logRetentionInDays = this.provider.getLogRetentionInDays();
      if (logRetentionInDays) {
        newLogGroup[logGroupLogicalId].Properties.RetentionInDays = logRetentionInDays;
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

    let hasOneOrMoreCanonicallyNamedFunctions = false;

    // Ensure policies for functions with custom name resolution
    this.serverless.service.getAllFunctions().forEach(functionName => {
      const { name: resolvedFunctionName } = this.serverless.service.getFunction(functionName);
      if (!resolvedFunctionName || resolvedFunctionName.startsWith(canonicalFunctionNamePrefix)) {
        hasOneOrMoreCanonicallyNamedFunctions = true;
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

    if (hasOneOrMoreCanonicallyNamedFunctions) {
      // Ensure general policies for functions with default name resolution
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
    }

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

    if (_.includes(vpcConfigProvided, true) || this.serverless.service.provider.vpc) {
      // add managed iam policy to allow ENI management
      this.mergeManagedPolicies([
        {
          'Fn::Join': [
            '',

...[19178 characters omitted]...
properties: Resource'
    );
  });

  it('should throw an error describing all problematics custom IAM policy statements', () => {
    awsPackage.serverless.service.provider.iamRoleStatements = [
      {
        Action: ['something:SomethingElse'],
        Effect: 'Allow',
      },
      {
        Action: ['something:SomethingElse'],
        Resource: '*',
        Effect: 'Allow',
      },
      {
        Resource: '*',
      },
    ];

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

~~~

#### 3. view

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.js",
 "start": 150
}
~~~

**Result 3**

~~~
lib/plugins/aws/package/lib/mergeIamTemplates.js, lines 150-227 of 227
150	      if ('vpc' in functionObject) {
151	        vpcConfigProvided.push(true);
152	      }
153	    });
154
155	    if (_.includes(vpcConfigProvided, true) || this.serverless.service.provider.vpc) {
156	      // add managed iam policy to allow ENI management
157	      this.mergeManagedPolicies([
158	        {
159	          'Fn::Join': [
160	            '',
161	            [
162	              'arn:',
163	              { Ref: 'AWS::Partition' },
164	              ':iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole',
165	            ],
166	          ],
167	        },
168	      ]);
169	    }
170
171	    return BbPromise.resolve();
172	  },
173
174	  mergeManagedPolicies(managedPolicies) {
175	    const resource = this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
176	      this.provider.naming.getRoleLogicalId()
177	    ].Properties;
178	    if (!_.has(resource, 'ManagedPolicyArns') || _.isEmpty(resource.ManagedPolicyArns)) {
179	      resource.ManagedPolicyArns = [];
180	    }
181	    resource.ManagedPolicyArns = resource.ManagedPolicyArns.concat(managedPolicies);
182	  },
183
184	  validateStatements(statements) {
185	    // Verify that iamRoleStatements (if present) is an array of { Effect: ...,
186	    // Action: ..., Resource: ... } objects.
187	    if (!statements) {
188	      return;
189	    }
190	    let violationsFound;
191	    if (!(statements instanceof Array)) {
192	      violationsFound = 'it is not an array';
193	    } else {
194	      const descriptions = statements.map((statement, i) => {
195	        const missing = ['Effect', 'Action', 'Resource'].filter(
196	          prop => statement[prop] === undefined
197	        );
198	        return missing.length === 0
199	          ? null
200	          : `statement ${i} is missing the following properties: ${missing.join(', ')}`;
201	      });
202	      const flawed = descriptions.filter(curr => curr);
203	      if (flawed.length) {
204	        violationsFound = flawed.join('; ');
205	      }
206	    }
207
208	    if (violationsFound) {
209	      const errorMessage = [
210	        'iamRoleStatements should be an array of objects,',
211	        ' where each object has Effect, Action, Resource fields.',
212	        ` Specifically, ${violationsFound}`,
213	      ].join('');
214	      throw new this.serverless.classes.Error(errorMessage);
215	    }
216	  },
217
218	  validateManagedPolicies(iamManagedPolicies) {
219	    // Verify that iamManagedPolicies (if present) is an array
220	    if (!iamManagedPolicies) {
221	      return;
222	    }
223	    if (!_.isArray(iamManagedPolicies)) {
224	      throw new this.serverless.classes.Error('iamManagedPolicies should be an array of arns');
225	    }
226	  },
227	};
~~~

#### 4. view

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "start": 405,
 "end": 575
}
~~~

**Result 4**

~~~
lib/plugins/aws/package/lib/mergeIamTemplates.test.js, lines 405-575 of 839
405	          },
406	        },
407	      });
408	    });
409	  });
410
411	  it('should add custom IAM policy statements', () => {
412	    awsPackage.serverless.service.provider.iamRoleStatements = [
413	      {
414	        Effect: 'Allow',
415	        Action: ['something:SomethingElse'],
416	        Resource: 'some:aws:arn:xxx:*:*',
417	      },
418	    ];
419
420	    return awsPackage.mergeIamTemplates().then(() => {
421	      expect(
422	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
423	          awsPackage.provider.naming.getRoleLogicalId()
424	        ].Properties.Policies[0].PolicyDocument.Statement[2]
425	      ).to.deep.equal(awsPackage.serverless.service.provider.iamRoleStatements[0]);
426	    });
427	  });
428
429	  it('should add managed policy arns', () => {
430	    awsPackage.serverless.service.provider.iamManagedPolicies = [
431	      'some:aws:arn:xxx:*:*',
432	      'someOther:aws:arn:xxx:*:*',
433	      { 'Fn::Join': [':', ['arn:aws:iam:', { Ref: 'AWSAccountId' }, 'some/path']] },
434	    ];
435	    return awsPackage.mergeIamTemplates().then(() => {
436	      expect(
437	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
438	          awsPackage.provider.naming.getRoleLogicalId()
439	        ].Properties.ManagedPolicyArns
440	      ).to.deep.equal(awsPackage.serverless.service.provider.iamManagedPolicies);
441	    });
442	  });
443
444	  it('should merge managed policy arns when vpc config supplied', () => {
445	    awsPackage.serverless.service.provider.vpc = {
446	      securityGroupIds: ['xxx'],
447	      subnetIds: ['xxx'],
448	    };
449	    const iamManagedPolicies = [
450	      'some:aws:arn:xxx:*:*',
451	      'someOther:aws:arn:xxx:*:*',
452	      { 'Fn::Join': [':', ['arn:aws:iam:', { Ref: 'AWSAccountId' }, 'some/path']] },
453	    ];
454	    awsPackage.serverless.service.provider.iamManagedPolicies = iamManagedPolicies;
455	    const expectedManagedPolicyArns = [
456	      'some:aws:arn:xxx:*:*',
457	      'someOther:aws:arn:xxx:*:*',
458	      { 'Fn::Join': [':', ['arn:aws:iam:', { Ref: 'AWSAccountId' }, 'some/path']] },
459	      {
460	        'Fn::Join': [
461	          '',
462	          [
463	            'arn:',
464	            { Ref: 'AWS::Partition' },
465	            ':iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole',
466	          ],
467	        ],
468	      },
469	    ];
470	    return awsPackage.mergeIamTemplates().then(() => {
471	      expect(
472	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
473	          awsPackage.provider.naming.getRoleLogicalId()
474	        ].Properties.ManagedPolicyArns
475	      ).to.deep.equal(expectedManagedPolicyArns);
476	    });
477	  });
478
479	  it('should throw error if custom IAM policy statements is not an array', () => {
480	    awsPackage.serverless.service.provider.iamRoleStatements = {
481	      policy: 'some_value',
482	      statments: [
483	        {
484	          Effect: 'Allow',
485	          Action: ['something:SomethingElse'],
486	          Resource: 'some:aws:arn:xxx:*:*',
487	        },
488	      ],
489	    };
490
491	    expect(() => awsPackage.mergeIamTemplates()).to.throw('not an array');
492	  });
493
494	  it('should throw error if a custom IAM policy statement does not have an Effect field', () => {
495	    awsPackage.serverless.service.provider.iamRoleStatements = [
496	      {
497	        Action: ['something:SomethingElse'],
498	        Resource: '*',
499	      },
500	    ];
501
502	    expect(() => awsPackage.mergeIamTemplates()).to.throw(
503	      'missing the following properties: Effect'
504	    );
505	  });
506
507	  it('should throw error if a custom IAM policy statement does not have an Action field', () => {
508	    awsPackage.serverless.service.provider.iamRoleStatements = [
509	      {
510	        Effect: 'Allow',
511	        Resource: '*',
512	      },
513	    ];
514
515	    expect(() => awsPackage.mergeIamTemplates()).to.throw(
516	      'missing the following properties: Action'
517	    );
518	  });
519
520	  it('should throw error if a custom IAM policy statement does not have a Resource field', () => {
521	    awsPackage.serverless.service.provider.iamRoleStatements = [
522	      {
523	        Action: ['something:SomethingElse'],
524	        Effect: 'Allow',
525	      },
526	    ];
527
528	    expect(() => awsPackage.mergeIamTemplates()).to.throw(
529	      'missing the following properties: Resource'
530	    );
531	  });
532
533	  it('should throw an error describing all problematics custom IAM policy statements', () => {
534	    awsPackage.serverless.service.provider.iamRoleStatements = [
535	      {
536	        Action: ['something:SomethingElse'],
537	        Effect: 'Allow',
538	      },
539	      {
540	        Action: ['something:SomethingElse'],
541	        Resource: '*',
542	        Effect: 'Allow',
543	      },
544	      {
545	        Resource: '*',
546	      },
547	    ];
548
549	    expect(() => awsPackage.mergeIamTemplates()).to.throw(
550	      /statement 0 is missing.*Resource; statement 2 is missing.*Effect, Action/
551	    );
552	  });
553
554	  it('should throw error if managed policies is not an array', () => {
555	    awsPackage.serverless.service.provider.iamManagedPolicies = 'a string';
556	    expect(() => awsPackage.mergeIamTemplates()).to.throw(
557	      'iamManagedPolicies should be an array of arns'
558	    );
559	  });
560
561	  it('should add a CloudWatch LogGroup resource', () => {
562	    const normalizedName = awsPackage.provider.naming.getLogGroupLogicalId(functionName);
563	    return awsPackage.mergeIamTemplates().then(() => {
564	      expect(
565	        awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[
566	          normalizedName
567	        ]
568	      ).to.deep.equal({
569	        Type: 'AWS::Logs::LogGroup',
570	        Properties: {
571	          LogGroupName: awsPackage.provider.naming.getLogGroupName(resolvedFunctionName),
572	        },
573	      });
574	    });
575	  });
~~~

#### 5. bash

~~~
sed -n 15,60p docs/providers/aws/guide/iam.md; sed -n 80,110p docs/providers/aws/guide/serverless.yml.md; sed -n 120,215p docs/providers/aws/guide/functions.md; grep -rn "\.Resource\b\|\.Action\b\|\.Statement\b" lib --include=*.js | grep -v test.js; git log --oneline -8 -- lib/plugins/aws/package/lib/mergeIamTemplates.js; git log --oneline -S'is missing the following properties' | cat
~~~

**Result 5**

~~~
exit code 0, 1.5s
# IAM

Every AWS Lambda function needs permission to interact with other AWS infrastructure resources within your account. These permissions are set via an AWS IAM Role which the Serverless Framework automatically creates for each Serverless Service, and is shared by all of your Functions. The Framework allows you to modify this Role or create Function-specific Roles, easily.

## The Default IAM Role

By default, one IAM Role is shared by all of the Lambda functions in your service. Also by default, your Lambda functions have permission to create and write to CloudWatch logs. When VPC configuration is provided the default AWS `AWSLambdaVPCAccessExecutionRole` will be associated in order to communicate with your VPC resources.

To add specific rights to this service-wide Role, define statements in `provider.iamRoleStatements` which will be merged into the generated policy. As those statements will be merged into the CloudFormation template, you can use `Join`, `Ref` or any other CloudFormation method or feature.

```yml
service: new-service

provider:
  name: aws
  iamRoleStatements:
    - Effect: 'Allow'
      Action:
        - 's3:ListBucket'
      Resource:
        Fn::Join:
          - ''
          - - 'arn:aws:s3:::'
            - Ref: ServerlessDeploymentBucket
    - Effect: 'Allow'
      Action:
        - 's3:PutObject'
      Resource:
        Fn::Join:
          - ''
          - - 'arn:aws:s3:::'
            - Ref: ServerlessDeploymentBucket
            - '/*'
```

Alongside `provider.iamRoleStatements` managed policies can also be added to this service-wide Role, define managed policies in `provider.iamManagedPolicies`. These will also be merged into the generated IAM Role so you can use `Join`, `Ref` or any other CloudFormation method or feature here too.

```yml
service: new-service

provider:
  name: aws
  iamManagedPolicies:
    - 'some:aws:arn:xxx:*:*'
    - 'someOther:aws:arn:xxx:*:*'
    - { 'Fn::Join': [':', ['arn:aws:iam:', { Ref: 'AWSAccountId' }, 'some/path']] }
      offset: 2
      period: MONTH
    throttle:
      burstLimit: 200
      rateLimit: 100
  stackTags: # Optional CF stack tags
    key: value
  iamManagedPolicies: # Optional IAM Managed Policies, which allows to include the policies into IAM Role
    - arn:aws:iam:*****:policy/some-managed-policy
  iamRoleStatements: # IAM role statements so that services can be accessed in the AWS account
    - Effect: 'Allow'
      Action:
        - 's3:ListBucket'
      Resource:
        Fn::Join:
          - ''
          - - 'arn:aws:s3:::'
            - Ref: ServerlessDeploymentBucket
  stackPolicy: # Optional CF stack policy. The example below allows updates to all resources except deleting/replacing EC2 instances (use with caution!)
    - Effect: Allow
      Principal: '*'
      Action: 'Update:*'
      Resource: '*'
    - Effect: Deny
      Principal: '*'
      Resource: '*'
      Action:
        - Update:Replace
        - Update:Delete
      Condition:
        StringEquals:
getFoo:
  handler: handler.foo
deleteFoo:
  handler: handler.foo
```

## Permissions

Every AWS Lambda function needs permission to interact with other AWS infrastructure resources within your account. These permissions are set via an AWS IAM Role. You can set permission policy statements within this role via the `provider.iamRoleStatements` property.

```yml
# serverless.yml
service: myService

provider:
  name: aws
  runtime: nodejs10.x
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
      Resource: 'arn:aws:dynamodb:us-east-1:*:*'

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
    - Effect: 'Allow'
      Action:
        - 's3:ListBucket'
      # You can put CloudFormation syntax in here.  No one will judge you.
      # Remember, this all gets translated to CloudFormation.
      Resource: { 'Fn::Join': ['', ['arn:aws:s3:::', { 'Ref': 'ServerlessDeploymentBucket' }]] }
    - Effect: 'Allow'
      Action:
        - 's3:PutObject'
      Resource:
        Fn::Join:
          - ''
          - - 'arn:aws:s3:::'
            - 'Ref': 'ServerlessDeploymentBucket'
            - '/*'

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

You can add VPC configuration to a specific function in `serverless.yml` by adding a `vpc` object property in the function configuration. This object should contain the `securityGroupIds` and `subnetIds` array properties needed to construct VPC for this function. Here's an example configuration:

```yml
# serverless.yml
service: service-name
provider: aws

functions:
  hello:
    handler: handler.hello
    vpc:
      securityGroupIds:
        - securityGroupId1
        - securityGroupId2
      subnetIds:
        - subnetId1
        - subnetId2
lib/plugins/aws/package/lib/mergeIamTemplates.js:85:      .Statement;
lib/plugins/aws/package/lib/mergeIamTemplates.js:101:      policyDocumentStatements[0].Resource.push({
lib/plugins/aws/package/lib/mergeIamTemplates.js:107:      policyDocumentStatements[1].Resource.push({
lib/plugins/aws/package/lib/mergeIamTemplates.js:116:      policyDocumentStatements[0].Resource.push({
lib/plugins/aws/package/lib/mergeIamTemplates.js:122:      policyDocumentStatements[1].Resource.push({
lib/plugins/aws/package/lib/mergeIamTemplates.js:133:      ].Properties.Policies[0].PolicyDocument.Statement = policyDocumentStatements.concat(
lib/plugins/aws/package/compile/events/cloudFront/index.js:278:        const lambdaAssumeStatement = Resources.IamRoleLambdaExecution.Properties.AssumeRolePolicyDocument.Statement.find(
lib/plugins/aws/package/compile/events/cloudFront/index.js:292:        Resources.IamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement.push({
lib/plugins/aws/package/compile/events/stream/index.js:180:              dynamodbStreamStatement.Resource.push(EventSourceArn);
lib/plugins/aws/package/compile/events/stream/index.js:182:              kinesisStreamStatement.Resource.push(EventSourceArn);
lib/plugins/aws/package/compile/events/stream/index.js:217:            .Resources.IamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement;
lib/plugins/aws/package/compile/events/stream/index.js:218:          if (dynamodbStreamStatement.Resource.length) {
lib/plugins/aws/package/compile/events/stream/index.js:221:          if (kinesisStreamStatement.Resource.length) {
lib/plugins/aws/package/compile/events/sqs/index.js:143:            sqsStatement.Resource.push(EventSourceArn);
lib/plugins/aws/package/compile/events/sqs/index.js:162:            .Resources.IamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement;
lib/plugins/aws/package/compile/events/sqs/index.js:163:          if (sqsStatement.Resource.length) {
lib/plugins/aws/package/compile/events/websockets/lib/api.js:47:      ].Properties.Policies[0].PolicyDocument.Statement.push(websocketsPolicy);
lib/plugins/aws/package/compile/functions/index.js:238:            iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement.push(stmt);
lib/plugins/aws/package/compile/functions/index.js:284:            iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement = _.unionWith(
lib/plugins/aws/package/compile/functions/index.js:285:              iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement,
lib/plugins/aws/package/compile/functions/index.js:327:          iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement = _.unionWith(
lib/plugins/aws/package/compile/functions/index.js:328:            iamRoleLambdaExecution.Properties.Policies[0].PolicyDocument.Statement,
lib/plugins/aws/customResources/index.js:129:          customResourceRole.Properties.Policies[0].PolicyDocument.Statement.push(
lib/plugins/aws/customResources/index.js:157:        if (!Statement.find(existingStmt => existingStmt.Resource === newStmt.Resource)) {
b069e09e9 Updated logRetentionInDays checks
a1d2f7d09 getLogRetentionInDays now returns null if config value is unset
462c936e7 Set AWS API Gateway RetentionInDays to value of provider.logRetentionInDays
56d96c4af Only add merged IAM policies for Lambda when they will be used (#6262)
4944f471b Prettify
093881b6a Add code comments
025d58579 Fix setup of IAM policies for functions with custom names
d417a0fc4 Seclude canonicalFunctionNamePrefix var
f1eacc96a change the text of the failure message

~~~

**Assistant**

~~~
The validation is in one place, `validateStatements`. I'll write the tests first.
~~~

#### 6. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.test.js",
 "old": "  it('should add managed policy arns', () => {",
 "new": "  [\n    {\n      description: 'NotResource',\n      statement: { Effect: 'Allow', Action: 'sns:Publish', NotResource: 'arn:aws:sns:*:*:*' },\n    },\n    {\n      description: 'NotAction',\n      statement: { Effect: 'Allow', NotAction: ['iam:*'], Resource: '*' },\n    },\n    {\n      description: 'both NotAction and NotResource',\n      statement: {\n        Effect: 'Deny',\n        NotAction: 'iam:*',\n        NotResource: [{ 'Fn::Join': ['', ['arn:aws:s3:::', { Ref: 'Bucket' }]] }],\n      },\n    },\n  ].forEach(({ description, statement }) => {\n    it(`should add custom IAM policy statements with ${description}`, () => {\n      awsPackage.serverless.service.provider.iamRoleStatements = [statement];\n\n      return awsPackage.mergeIamTemplates().then(() => {\n        expect(\n          awsPackage.serverless.service.provider.compiledCloudFormationTemplate.Resources[\n            awsPackage.provider.naming.getRoleLogicalId()\n          ].Properties.Policies[0].PolicyDocument.Statement[2]\n        ).to.deep.equal(statement);\n      });\n    });\n  });\n\n  it('should add managed policy arns', () => {"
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
 "old": "  it('should throw an error describing all problematics custom IAM policy statements', () => {",
 "new": "  it('should throw error if a statement with NotAction has neither Resource nor NotResource', () => {\n    awsPackage.serverless.service.provider.iamRoleStatements = [\n      { Effect: 'Allow', NotAction: 'iam:*' },\n    ];\n\n    expect(() => awsPackage.mergeIamTemplates()).to.throw(\n      /missing the following properties: Resource.*NotResource/\n    );\n  });\n\n  it('should throw error if a statement with NotResource has neither Action nor NotAction', () => {\n    awsPackage.serverless.service.provider.iamRoleStatements = [\n      { Effect: 'Allow', NotResource: '*' },\n    ];\n\n    expect(() => awsPackage.mergeIamTemplates()).to.throw(\n      /missing the following properties: Action.*NotAction/\n    );\n  });\n\n  it('should throw error if a statement with NotAction and NotResource has no Effect', () => {\n    awsPackage.serverless.service.provider.iamRoleStatements = [\n      { NotAction: 'iam:*', NotResource: '*' },\n    ];\n\n    expect(() => awsPackage.mergeIamTemplates()).to.throw(\n      /missing the following properties: Effect$/\n    );\n  });\n\n  it('should throw an error describing all problematics custom IAM policy statements', () => {"
}
~~~

**Result 7**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
npx mocha lib/plugins/aws/package/lib/mergeIamTemplates.test.js 2>&1 | tail -90
~~~

**Result 8**

~~~
exit code 0, 3.1s


  #mergeIamTemplates()
(node:206) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
    ✓ should not merge if there are no functions
    ✓ should merge the IamRoleLambdaExecution template into the CloudFormation template
    ✓ should ensure IAM policies when service contains only custom named functions
    ✓ should ensure IAM policies when service contains only canonically named functions
    ✓ should ensure IAM policies for custom and canonically named functions
    ✓ should add custom IAM policy statements
    1) should add custom IAM policy statements with NotResource
    2) should add custom IAM policy statements with NotAction
    3) should add custom IAM policy statements with both NotAction and NotResource
    ✓ should add managed policy arns
    ✓ should merge managed policy arns when vpc config supplied
    ✓ should throw error if custom IAM policy statements is not an array
    ✓ should throw error if a custom IAM policy statement does not have an Effect field
    ✓ should throw error if a custom IAM policy statement does not have an Action field
    ✓ should throw error if a custom IAM policy statement does not have a Resource field
    4) should throw error if a statement with NotAction has neither Resource nor NotResource
    5) should throw error if a statement with NotResource has neither Action nor NotAction
    6) should throw error if a statement with NotAction and NotResource has no Effect
    ✓ should throw an error describing all problematics custom IAM policy statements
    ✓ should throw error if managed policies is not an array
    ✓ should add a CloudWatch LogGroup resource
    ✓ should add RetentionInDays to a CloudWatch LogGroup resource if logRetentionInDays is given
    ✓ should throw error if RetentionInDays is 0 or not an integer
    ✓ should add a CloudWatch LogGroup resource if all functions use custom roles
    ✓ should add default role if one of the functions has an ARN role
    ✓ should not add the default role if role is defined on a provider level
    ✓ should not add the default role if all functions have an ARN role
    ManagedPolicyArns property
      ✓ should not be added by default
      ✓ should be added if vpc config is defined on a provider level
      ✓ should be added if vpc config is defined on function level
      ✓ should not be added if vpc config is defined with role on function level


  25 passing (206ms)
  6 failing

  1) #mergeIamTemplates()
       should add custom IAM policy statements with NotResource:
     ServerlessError: iamRoleStatements should be an array of objects, where each object has Effect, Action, Resource fields. Specifically, statement 0 is missing the following properties: Resource
      at AwsPackage.validateStatements (lib/plugins/aws/package/lib/mergeIamTemplates.js:214:13)
      at AwsPackage.mergeIamTemplates (lib/plugins/aws/package/lib/mergeIamTemplates.js:9:10)
      at Context.<anonymous> (lib/plugins/aws/package/lib/mergeIamTemplates.test.js:450:25)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  2) #mergeIamTemplates()
       should add custom IAM policy statements with NotAction:
     ServerlessError: iamRoleStatements should be an array of objects, where each object has Effect, Action, Resource fields. Specifically, statement 0 is missing the following properties: Action
      at AwsPackage.validateStatements (lib/plugins/aws/package/lib/mergeIamTemplates.js:214:13)
      at AwsPackage.mergeIamTemplates (lib/plugins/aws/package/lib/mergeIamTemplates.js:9:10)
      at Context.<anonymous> (lib/plugins/aws/package/lib/mergeIamTemplates.test.js:450:25)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  3) #mergeIamTemplates()
       should add custom IAM policy statements with both NotAction and NotResource:
     ServerlessError: iamRoleStatements should be an array of objects, where each object has Effect, Action, Resource fields. Specifically, statement 0 is missing the following properties: Action, Resource
      at AwsPackage.validateStatements (lib/plugins/aws/package/lib/mergeIamTemplates.js:214:13)
      at AwsPackage.mergeIamTemplates (lib/plugins/aws/package/lib/mergeIamTemplates.js:9:10)
      at Context.<anonymous> (lib/plugins/aws/package/lib/mergeIamTemplates.test.js:450:25)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  4) #mergeIamTemplates()
       should throw error if a statement with NotAction has neither Resource nor NotResource:
     AssertionError: expected [Function] to throw error matching /missing the following properties: Res…/ but got 'iamRoleStatements should be an array …'
      at Context.<anonymous> (lib/plugins/aws/package/lib/mergeIamTemplates.test.js:569:58)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  5) #mergeIamTemplates()
       should throw error if a statement with NotResource has neither Action nor NotAction:
     AssertionError: expected [Function] to throw error matching /missing the following properties: Act…/ but got 'iamRoleStatements should be an array …'
      at Context.<anonymous> (lib/plugins/aws/package/lib/mergeIamTemplates.test.js:579:58)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  6) #mergeIamTemplates()
       should throw error if a statement with NotAction and NotResource has no Effect:
     AssertionError: expected [Function] to throw error matching /missing the following properties: Eff…/ but got 'iamRoleStatements should be an array …'
      at Context.<anonymous> (lib/plugins/aws/package/lib/mergeIamTemplates.test.js:589:58)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)




~~~

**Assistant**

~~~
All six fail for the issue's reason, so I'll make the fix and update the docs.
~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.js",
 "old": "        const missing = ['Effect', 'Action', 'Resource'].filter(\n          prop => statement[prop] === undefined\n        );\n        return missing.length === 0\n          ? null\n          : `statement ${i} is missing the following properties: ${missing.join(', ')}`;",
 "new": "        // Each entry lists alternative properties, of which at least one has to be provided\n        const missing = [\n          ['Effect'],\n          ['Action', 'NotAction'],\n          ['Resource', 'NotResource'],\n        ].filter(props => props.every(prop => statement[prop] === undefined));\n        return missing.length === 0\n          ? null\n          : `statement ${i} is missing the following properties: ${missing\n              .map(props => props.join(' / '))\n              .join(', ')}`;"
}
~~~

**Result 9**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.js",
 "old": "    // Action: ..., Resource: ... } objects.",
 "new": "    // Action: ..., Resource: ... } objects (where NotAction and NotResource are\n    // accepted in place of Action and Resource respectively)."
}
~~~

**Result 10**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "lib/plugins/aws/package/lib/mergeIamTemplates.js",
 "old": "has Effect, Action, Resource fields.'",
 "new": "has Effect, Action / NotAction, Resource / NotResource fields.'"
}
~~~

**Result 11**

~~~
Edited lib/plugins/aws/package/lib/mergeIamTemplates.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "docs/providers/aws/guide/iam.md",
 "old": "Alongside `provider.iamRoleStatements` managed policies",
 "new": "[`NotAction`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_notaction.html) and [`NotResource`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_notresource.html) can be used in place of `Action` and `Resource`. For example, to allow sending text messages, but not publishing to any SNS topic:\n\n```yml\nservice: new-service\n\nprovider:\n  name: aws\n  iamRoleStatements:\n    - Effect: 'Allow'\n      Action: 'sns:Publish'\n      NotResource: 'arn:aws:sns:*:*:*'\n```\n\nAlongside `provider.iamRoleStatements` managed policies"
}
~~~

**Result 12**

~~~
Edited docs/providers/aws/guide/iam.md (1 replacement(s)).
~~~

#### 13. bash

~~~
npx mocha "lib/plugins/aws/package/**/*.test.js" 2>&1 | grep -A60 -E "^  [0-9]+ passing"; F="lib/plugins/aws/package/lib/mergeIamTemplates.js lib/plugins/aws/package/lib/mergeIamTemplates.test.js"; npx eslint $F; npx prettier -c $F docs/providers/aws/guide/iam.md; git stash list; git diff -- lib/plugins/aws/package/lib/mergeIamTemplates.js
~~~

**Result 13**

~~~
exit code 0, 9.5s
  612 passing (2s)
  5 pending

Checking formatting...
All matched files use Prettier code style!
diff --git a/lib/plugins/aws/package/lib/mergeIamTemplates.js b/lib/plugins/aws/package/lib/mergeIamTemplates.js
index 2d97671ad..b55f7533b 100644
--- a/lib/plugins/aws/package/lib/mergeIamTemplates.js
+++ b/lib/plugins/aws/package/lib/mergeIamTemplates.js
@@ -183,7 +183,8 @@ module.exports = {

   validateStatements(statements) {
     // Verify that iamRoleStatements (if present) is an array of { Effect: ...,
-    // Action: ..., Resource: ... } objects.
+    // Action: ..., Resource: ... } objects (where NotAction and NotResource are
+    // accepted in place of Action and Resource respectively).
     if (!statements) {
       return;
     }
@@ -192,12 +193,17 @@ module.exports = {
       violationsFound = 'it is not an array';
     } else {
       const descriptions = statements.map((statement, i) => {
-        const missing = ['Effect', 'Action', 'Resource'].filter(
-          prop => statement[prop] === undefined
-        );
+        // Each entry lists alternative properties, of which at least one has to be provided
+        const missing = [
+          ['Effect'],
+          ['Action', 'NotAction'],
+          ['Resource', 'NotResource'],
+        ].filter(props => props.every(prop => statement[prop] === undefined));
         return missing.length === 0
           ? null
-          : `statement ${i} is missing the following properties: ${missing.join(', ')}`;
+          : `statement ${i} is missing the following properties: ${missing
+              .map(props => props.join(' / '))
+              .join(', ')}`;
       });
       const flawed = descriptions.filter(curr => curr);
       if (flawed.length) {
@@ -208,7 +214,7 @@ module.exports = {
     if (violationsFound) {
       const errorMessage = [
         'iamRoleStatements should be an array of objects,',
-        ' where each object has Effect, Action, Resource fields.',
+        ' where each object has Effect, Action / NotAction, Resource / NotResource fields.',
         ` Specifically, ${violationsFound}`,
       ].join('');
       throw new this.serverless.classes.Error(errorMessage);

~~~

**Assistant**

~~~
Serverless now accepts `NotAction` and `NotResource` in `provider.iamRoleStatements`, so the `sns:Publish` example from the issue builds. All 612 AWS packaging tests pass, and lint and formatting are clean; I didn't run the rest of the repo's test suite.

- **The fix:** the validation in `lib/plugins/aws/package/lib/mergeIamTemplates.js` still requires `Effect`. It now needs either `Action` or `NotAction`, and either `Resource` or `NotResource`. Statements are copied into the generated role unchanged, as before.
- **Error messages:** these now name both options, e.g. `missing the following properties: Resource / NotResource`. The existing tests that check this wording still pass.
- **Docs:** I added a short note and the issue's example to `docs/providers/aws/guide/iam.md`.
- **Tests:** I added six cases to `mergeIamTemplates.test.js`. They cover each new property alone, both together, and statements that are still incomplete. All six failed before the fix.

A statement that has both `Action` and `NotAction` (or both `Resource` and `NotResource`) isn't rejected by Serverless. The validation only looks for missing properties, as it did before, so AWS would report that mistake at deploy time.
~~~

Session completed.
