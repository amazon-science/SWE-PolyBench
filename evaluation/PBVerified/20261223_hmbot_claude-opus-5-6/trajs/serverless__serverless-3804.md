# serverless__serverless-3804

Local evaluation result: resolved.

Submitted patch SHA-256: `c226ecea50a42fc724a831d47be3324c6bca7bf5654430f6f844273556b29ced`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; cat package.json | head -60; grep -rn -i "deploymentBucket\|ServerSideEncryption\|\bSSE\b" lib docs --include=* -r | grep -v node_modules | head -80; cat lib/plugins/aws/provider/awsProvider.js
~~~

**Result 1**

~~~
exit code 0, 0.3s
6a9e9965 Merge pull request #3800 from Sequoia/patch-1
8ce70730 Merge pull request #3802 from zined/ensure_current_documentation
fba685d8 invoke + invoke local docs fixup
 M Dockerfile
 M package-lock.json
{
  "name": "serverless",
  "version": "1.15.3",
  "engines": {
    "node": ">=4.0"
  },
  "preferGlobal": true,
  "homepage": "https://github.com/serverless/serverless#readme",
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
    "apache open whisk",
    "iot",
    "internet of things",
    "serverless.com"
  ],
  "files": [
    "bin",
    "lib",
    "scripts/postinstall.js",
    "scripts/preuninstall.js",
    "package.json",
    "package-lock.json",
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
    "test": "istanbul cover -x '**/*.test.js' node_modules/mocha/bin/_mocha '!(node_modules)/**/*.test.js' -- --require=sinon-bluebird -R spec --recursive",
    "lint": "eslint . --cache",
    "docs": "node scripts/generate-readme.js",
    "simple-integration-test": "jest --maxWorkers=5 simple-suite",
    "complex-integration-test": "jest --maxWorkers=5 integration",
    "postinstall": "node ./scripts/postinstall.js"
  },
  "jest": {
lib/plugins/aws/remove/lib/bucket.test.js:25:  describe('#setServerlessDeploymentBucketName()', () => {
lib/plugins/aws/remove/lib/bucket.test.js:27:      const getServerlessDeploymentBucketNameStub = sinon
lib/plugins/aws/remove/lib/bucket.test.js:28:        .stub(awsRemove.provider, 'getServerlessDeploymentBucketName')
lib/plugins/aws/remove/lib/bucket.test.js:31:      return awsRemove.setServerlessDeploymentBucketName().then(() => {
lib/plugins/aws/remove/lib/bucket.test.js:33:        expect(getServerlessDeploymentBucketNameStub.calledOnce).to.be.equal(true);
lib/plugins/aws/remove/lib/bucket.test.js:34:        expect(getServerlessDeploymentBucketNameStub.calledWithExactly(
lib/plugins/aws/remove/lib/bucket.test.js:38:        awsRemove.provider.getServerlessDeploymentBucketName.restore();
lib/plugins/aws/remove/lib/bucket.test.js:129:      const setServerlessDeploymentBucketNameStub = sinon
lib/plugins/aws/remove/lib/bucket.test.js:130:        .stub(awsRemove, 'setServerlessDeploymentBucketName').resolves();
lib/plugins/aws/remove/lib/bucket.test.js:137:        expect(setServerlessDeploymentBucketNameStub.calledOnce).to.be.equal(true);
lib/plugins/aws/remove/lib/bucket.test.js:138:        expect(listObjectsStub.calledAfter(setServerlessDeploymentBucketNameStub))
lib/plugins/aws/remove/lib/bucket.test.js:142:        awsRemove.setServerlessDeploymentBucketName.restore();
lib/plugins/aws/remove/lib/bucket.js:6:  setServerlessDeploymentBucketName() {
lib/plugins/aws/remove/lib/bucket.js:7:    return this.provider.getServerlessDeploymentBucketName(this.options.stage, this.options.region)
lib/plugins/aws/remove/lib/bucket.js:50:      .then(this.setServerlessDeploymentBucketName)
lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js:70:          ServerlessDeploymentBucket: {
lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js:84:          .Resources.ServerlessDeploymentBucket
lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js:85:        ).to.deep.equal(customResourcesMock.Resources.ServerlessDeploymentBucket);
lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js:154:          .Resources.ServerlessDeploymentBucket
lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js:156:          coreCloudFormationTemplate.Resources.ServerlessDeploymentBucket
lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js:161:            .Outputs.ServerlessDeploymentBucketName
lib/plugins/aws/package/lib/mergeCustomProviderResources.test.js:163:          coreCloudFormationTemplate.Outputs.ServerlessDeploymentBucketName
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:50:    awsPlugin.serverless.service.provider.deploymentBucket = bucketName;
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:70:    awsPlugin.serverless.service.provider.deploymentBucket = bucketName;
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:87:    awsPlugin.serverless.service.provider.deploymentBucket = 'com.serverless.deploys';
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:101:    awsPlugin.serverless.service.provider.deploymentBucket = bucketName;
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:120:            .Outputs.ServerlessDeploymentBucketName.Value
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:125:            .Resources.ServerlessDeploymentBucket
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:144:      awsPlugin.serverless.service.provider.deploymentBucket = bucketName;
lib/plugins/aws/package/lib/generateCoreTemplate.test.js:149:              .Outputs.ServerlessDeploymentBucketName.Value
lib/plugins/aws/package/lib/core-cloudformation-template.json:5:    "ServerlessDeploymentBucket": {
lib/plugins/aws/package/lib/core-cloudformation-template.json:10:    "ServerlessDeploymentBucketName": {
lib/plugins/aws/package/lib/core-cloudformation-template.json:12:        "Ref": "ServerlessDeploymentBucket"
lib/plugins/aws/package/lib/generateCoreTemplate.js:26:    const bucketName = this.serverless.service.provider.deploymentBucket;
lib/plugins/aws/package/lib/genera
...[3323 characters omitted]...
.js:472:  describe('#getServerlessDeploymentBucketName()', () => {
lib/plugins/aws/provider/awsProvider.test.js:478:            PhysicalResourceId: 'serverlessDeploymentBucketName',
lib/plugins/aws/provider/awsProvider.test.js:482:      return awsProvider.getServerlessDeploymentBucketName()
lib/plugins/aws/provider/awsProvider.test.js:484:          expect(bucketName).to.equal('serverlessDeploymentBucketName');
lib/plugins/aws/provider/awsProvider.test.js:491:              LogicalResourceId: awsProvider.naming.getDeploymentBucketLogicalId(),
lib/plugins/aws/provider/awsProvider.test.js:499:      awsProvider.serverless.service.provider.deploymentBucket = 'custom-bucket';
lib/plugins/aws/provider/awsProvider.test.js:505:            PhysicalResourceId: 'serverlessDeploymentBucketName',
lib/plugins/aws/provider/awsProvider.test.js:509:      return awsProvider.getServerlessDeploymentBucketName()
lib/plugins/aws/provider/awsProvider.js:209:  getServerlessDeploymentBucketName() {
lib/plugins/aws/provider/awsProvider.js:210:    if (this.serverless.service.provider.deploymentBucket) {
lib/plugins/aws/provider/awsProvider.js:211:      return BbPromise.resolve(this.serverless.service.provider.deploymentBucket);
lib/plugins/aws/provider/awsProvider.js:217:        LogicalResourceId: this.naming.getDeploymentBucketLogicalId(),
lib/plugins/aws/lib/setBucketName.test.js:12:  let getServerlessDeploymentBucketNameStub;
lib/plugins/aws/lib/setBucketName.test.js:24:    getServerlessDeploymentBucketNameStub = sinon
lib/plugins/aws/lib/setBucketName.test.js:25:      .stub(awsDeploy.provider, 'getServerlessDeploymentBucketName')
lib/plugins/aws/lib/setBucketName.test.js:32:      expect(getServerlessDeploymentBucketNameStub.calledOnce).to.be.equal(true);
lib/plugins/aws/lib/setBucketName.test.js:33:      expect(getServerlessDeploymentBucketNameStub.calledWithExactly(
lib/plugins/aws/lib/setBucketName.test.js:37:      awsDeploy.provider.getServerlessDeploymentBucketName.restore();
lib/plugins/aws/lib/setBucketName.test.js:45:      .then(() => expect(getServerlessDeploymentBucketNameStub.calledOnce).to.be.false)
'use strict';

const AWS = require('aws-sdk');
const BbPromise = require('bluebird');
const HttpsProxyAgent = require('https-proxy-agent');
const url = require('url');
const _ = require('lodash');

const naming = require('../lib/naming.js');

const constants = {
  providerName: 'aws',
};

const impl = {
  /**
   * Determine whether the given credentials are valid.  It turned out that detecting invalid
   * credentials was more difficult than detecting the positive cases we know about.  Hooray for
   * whak-a-mole!
   * @param credentials The credentials to test for validity
   * @return {boolean} Whether the given credentials were valid
   */
  validCredentials: (credentials) => {
    let result = false;
    if (credentials) {
      if (
        ( // valid credentials loaded
          credentials.accessKeyId && credentials.accessKeyId !== 'undefined' &&
          credentials.secretAccessKey && credentials.secretAccessKey !== 'undefined'
        ) || (
          // a role to assume has been successfully loaded, the associated STS request has been
          // sent, and the temporary credentials will be asynchronously delivered.
          credentials.roleArn
        )
      ) {
        result = true;
      }
    }
    return result;
  },
  /**
   * Add credentials, if present, to the given results
   * @param results The results to add the given credentials to if they are valid
   * @param credentials The credentials to validate and add to the results if valid
   */
  addCredentials: (results, credentials) => {
    if (impl.validCredentials(credentials)) {
      results.credentials = credentials; // eslint-disable-line no-param-reassign
    }
  },
  /**
   * Add credentials, if present, from the environment
   * @param results The results to add environment credentials to
   * @param prefix The environment variable prefix to use in extracting credentials
   */
  addEnvironmentCredentials: (results, prefix) => {
    if (prefix) {
      const environmentCredentials = new AWS.EnvironmentCredentials(prefix);
      impl.addCredentials(results, environmentCredentials);
    }
  },
  /**
   * Add credentials from a profile, if the profile and credentials for it exists
   * @param results The results to add profile credentials to
   * @param profile The profile to load credentials from
   */
  addProfileCredentials: (results, profile) => {
    if (profile) {
      const params = { profile };
      if (process.env.AWS_SHARED_CREDENTIALS_FILE) {
        params.filename = process.env.AWS_SHARED_CREDENTIALS_FILE;
      }
      const profileCredentials = new AWS.SharedIniFileCredentials(params);
      impl.addCredentials(results, profileCredentials);
    }
  },
  /**
   * Add credentials, if present, from a profile that is specified within the environment
   * @param results The prefix of the profile's declaration in the environment
   * @param prefix The prefix for the environment variable
   */
  addEnvironmentProfile: (results, prefix) => {
    if (prefix) {
      const profile = process.env[`${prefix}_PROFILE`];
      impl.addProfileCredentials(results, profile);
    }
  },
};

class AwsProvider {
  static getProviderName() {
    return constants.providerName;
  }

  constructor(serverless, options) {
    this.naming = { provider: this };
    this.options = options;
    this.provider = this; // only load plugin in an AWS service context
    this.serverless = serverless;
    this.sdk = AWS;
    this.serverless.setProvider(constants.providerName, this);

    Object.assign(this.naming, naming);

    // Use HTTPS Proxy (Optional)
    const proxy = process.env.proxy
      || process.env.HTTP_PROXY
      || process.env.http_proxy
      || process.env.HTTPS_PROXY
      || process.env.https_proxy;

    if (proxy) {
      const proxyOptions = url.parse(proxy);
      proxyOptions.secureEndpoint = true;
      AWS.config.httpOptions.agent = new HttpsProxyAgent(proxyOptions);
    }

    // Configure the AWS Client timeout (Optional).  The default is 120000 (2 minutes)
    const timeout = process.env.AWS_CLIENT_TIMEOUT || process.env.aws_client_timeout;
    if (timeout) {
      AWS.config.httpOptions.timeout = parseInt(timeout, 10);
    }
  }

  request(service, method, params) {
    const that = this;
    const credentials = that.getCredentials();
    const persistentRequest = (f) => new BbPromise((resolve, reject) => {
      const doCall = () => {
        f()
          .then(resolve)
          .catch((e) => {
            if (e.statusCode === 429) {
              that.serverless.cli.log("'Too many requests' received, sleeping 5 seconds");
              setTimeout(doCall, 5000);
            } else {
              reject(e);
            }
          });
      };
      return doCall();
    });

    return persistentRequest(() => {
      const awsService = new that.sdk[service](credentials);
      const req = awsService[method](params);

      // TODO: Add listeners, put Debug statments here...
      // req.on('send', function (r) {console.log(r)});

      return new BbPromise((resolve, reject) => {
        req.send((errParam, data) => {
          const err = errParam;
          if (err) {
            if (err.message === 'Missing credentials in config') {
              const errorMessage = [
                'AWS provider credentials not found.',
                ' You can find more info on how to set up provider',
                ' credentials in our docs here: https://git.io/vXsdd',
              ].join('');
              err.message = errorMessage;
            }
            reject(new this.serverless.classes.Error(err.message, err.statusCode));
          } else {
            resolve(data);
          }
        });
      });
    });
  }

  /**
   * Fetch credentials directly or using a profile from serverless yml configuration or from the
   * well known environment variables
   * @returns {{region: *}}
   */
  getCredentials() {
    const result = {};
    const stageUpper = this.getStage() ? this.getStage().toUpperCase() : null;

    let profile;
    if (this.options['aws-profile']) {
      profile = this.options['aws-profile'];
    } else if (this.serverless.service.provider.profile) {
      profile = this.serverless.service.provider.profile;
    }

    // add specified credentials, overriding with more specific declarations
    impl.addCredentials(result, this.serverless.service.provider.credentials); // config creds
    impl.addProfileCredentials(result, profile);
    impl.addEnvironmentCredentials(result, 'AWS'); // creds for all stages
    impl.addEnvironmentProfile(result, 'AWS');
    impl.addEnvironmentCredentials(result, `AWS_${stageUpper}`); // stage specific creds
    impl.addEnvironmentProfile(result, `AWS_${stageUpper}`);

    result.region = this.getRegion();
    return result;
  }

  getRegion() {
    const defaultRegion = 'us-east-1';

    return _.get(this, 'options.region')
      || _.get(this, 'serverless.config.region')
      || _.get(this, 'serverless.service.provider.region')
      || defaultRegion;
  }

  getServerlessDeploymentBucketName() {
    if (this.serverless.service.provider.deploymentBucket) {
      return BbPromise.resolve(this.serverless.service.provider.deploymentBucket);
    }
    return this.request('CloudFormation',
      'describeStackResource',
      {
        StackName: this.naming.getStackName(),
        LogicalResourceId: this.naming.getDeploymentBucketLogicalId(),
      }
    ).then((result) => result.StackResourceDetail.PhysicalResourceId);
  }

  getStage() {
    const defaultStage = 'dev';

    return _.get(this, 'options.stage')
      || _.get(this, 'serverless.config.stage')
      || _.get(this, 'serverless.service.provider.stage')
      || defaultStage;
  }

  getAccountId() {
    return this.request('STS', 'getCallerIdentity', {})
      .then((result) => result.Account);
  }
}

module.exports = AwsProvider;

~~~

#### 2. bash

~~~
grep -rln "putObject\|'S3'" lib tests; cat lib/plugins/aws/deploy/lib/uploadArtifacts.js lib/plugins/aws/deploy/tests/uploadArtifacts.js lib/plugins/aws/deploy/lib/validateTemplate.js; ls lib/plugins/aws/deploy lib/plugins/aws/deploy/*
~~~

**Result 2**

~~~
exit code 0, 0.2s
lib/plugins/aws/remove/lib/bucket.test.js
lib/plugins/aws/remove/lib/bucket.js
lib/plugins/aws/deployList/index.js
lib/plugins/aws/deployList/index.test.js
lib/plugins/aws/package/lib/generateCoreTemplate.test.js
lib/plugins/aws/package/lib/generateCoreTemplate.js
lib/plugins/aws/rollback/index.js
lib/plugins/aws/rollback/index.test.js
lib/plugins/aws/provider/awsProvider.test.js
lib/plugins/aws/deploy/lib/uploadArtifacts.js
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js
lib/plugins/aws/deploy/lib/cleanupS3Bucket.js
lib/plugins/aws/deploy/lib/uploadArtifacts.test.js
lib/classes/Variables.test.js
lib/classes/Variables.js
lib/classes/CLI.test.js
tests/utils/index.js
'use strict';

const fs = require('fs');
const BbPromise = require('bluebird');
const filesize = require('filesize');
const path = require('path');

module.exports = {
  uploadCloudFormationFile() {
    this.serverless.cli.log('Uploading CloudFormation file to S3...');

    const compiledTemplateFileName = 'compiled-cloudformation-template.json';

    const body = JSON.stringify(this.serverless.service.provider.compiledCloudFormationTemplate);
    const params = {
      Bucket: this.bucketName,
      Key: `${this.serverless.service.package.artifactDirectoryName}/${compiledTemplateFileName}`,
      Body: body,
      ContentType: 'application/json',
    };

    return this.provider.request('S3',
      'putObject',
      params,
      this.options.stage,
      this.options.region);
  },

  uploadZipFile(artifactFilePath) {
    const fileName = artifactFilePath.split(path.sep).pop();

    const params = {
      Bucket: this.bucketName,
      Key: `${this.serverless.service.package.artifactDirectoryName}/${fileName}`,
      Body: fs.createReadStream(artifactFilePath),
      ContentType: 'application/zip',
    };

    return this.provider.request('S3',
      'putObject',
      params,
      this.options.stage,
      this.options.region);
  },

  uploadFunctions() {
    let shouldUploadService = false;
    this.serverless.cli.log('Uploading artifacts...');
    const functionNames = this.serverless.service.getAllFunctions();
    const uploadPromises = functionNames.map(name => {
      const functionArtifactFileName = this.provider.naming.getFunctionArtifactName(name);
      const functionObject = this.serverless.service.getFunction(name);
      functionObject.package = functionObject.package || {};
      let artifactFilePath = functionObject.package.artifact ||
        this.serverless.service.package.artifact;
      if (!artifactFilePath ||
        (this.serverless.service.artifact && !functionObject.package.artifact)) {
        if (this.serverless.service.package.individually || functionObject.package.individually) {
          const artifactFileName = functionArtifactFileName;
          artifactFilePath = path.join(this.packagePath, artifactFileName);
          return this.uploadZipFile(artifactFilePath);
        }
        shouldUploadService = true;
        return BbPromise.resolve();
      }
      return this.uploadZipFile(artifactFilePath);
    });

    return BbPromise.all(uploadPromises).then(() => {
      if (shouldUploadService) {
        const artifactFileName = this.provider.naming.getServiceArtifactName();
        const artifactFilePath = path.join(this.packagePath, artifactFileName);
        const stats = fs.statSync(artifactFilePath);
        this.serverless.cli.log(`Uploading service .zip file to S3 (${filesize(stats.size)})...`);
        return this.uploadZipFile(artifactFilePath);
      }
      return BbPromise.resolve();
    });
  },

  uploadArtifacts() {
    return BbPromise.bind(this)
      .then(this.uploadCloudFormationFile)
      .then(this.uploadFunctions);
  },
};
/usr/bin/cat: lib/plugins/aws/deploy/tests/uploadArtifacts.js'use strict';

module.exports = {
  validateTemplate() {
    const bucketName = this.bucketName;
    const artifactDirectoryName = this.serverless.service.package.artifactDirectoryName;
    const compiledTemplateFileName = 'compiled-cloudformation-template.json';

    this.serverless.cli.log('Validating template...');
    const params = {
      TemplateURL: `https://s3.amazonaws.com/${bucketName}/${artifactDirectoryName}/${compiledTemplateFileName}`,
    };

    return this.provider.request(
      'CloudFormation',
      'validateTemplate',
      params,
      this.options.stage,
      this.options.region
    ).catch((error) => {
      const errorMessage = [
        'The CloudFormation template is invalid:',
        ` ${error.message}`,
      ].join('');
      throw new Error(errorMessage);
    });
  },
};
: No such file or directory
lib/plugins/aws/deploy/index.js
lib/plugins/aws/deploy/index.test.js

lib/plugins/aws/deploy:
index.js
index.test.js
lib

lib/plugins/aws/deploy/lib:
cleanupS3Bucket.js
cleanupS3Bucket.test.js
createStack.js
createStack.test.js
extendedValidate.js
extendedValidate.test.js
uploadArtifacts.js
uploadArtifacts.test.js
validateTemplate.js
validateTemplate.test.js

~~~

#### 3. bash

~~~
grep -rn -i "deploymentBucket" lib docs tests --include=*.md --include=*.js --include=*.yml | grep -v "test.js" | cut -c1-220; grep -rniE "proxy|certificate|cafile|AWS_CLIENT_TIMEOUT|encrypt" docs lib --include=*.md --include=*.js | cut -c1-200 | head -40; head -60 CHANGELOG.md; git log --oneline -S'AWS_CLIENT_TIMEOUT' ; git log --oneline -S'deploymentBucket' | head -20; git log --oneline -8 -- lib/plugins/aws/deploy/lib/uploadArtifacts.js
~~~

#### 4. bash

~~~
cat lib/plugins/aws/deploy/lib/uploadArtifacts.test.js lib/plugins/aws/package/lib/generateCoreTemplate.js lib/plugins/aws/package/lib/generateCoreTemplate.test.js lib/classes/Service.js lib/plugins/aws/lib/setBucketName.js lib/plugins/aws/lib/validate.js
~~~

#### 5. bash

~~~
cat lib/plugins/aws/provider/awsProvider.test.js; cat lib/Serverless.js lib/plugins/aws/deploy/index.js
~~~

**Result 3**

~~~
exit code 0, 1.8s
lib/plugins/aws/remove/lib/bucket.js:6:  setServerlessDeploymentBucketName() {
lib/plugins/aws/remove/lib/bucket.js:7:    return this.provider.getServerlessDeploymentBucketName(this.options.stage, this.options.region)
lib/plugins/aws/remove/lib/bucket.js:50:      .then(this.setServerlessDeploymentBucketName)
lib/plugins/aws/package/lib/generateCoreTemplate.js:26:    const bucketName = this.serverless.service.provider.deploymentBucket;
lib/plugins/aws/package/lib/generateCoreTemplate.js:54:          this.serverless.service.package.deploymentBucket = bucketName;
lib/plugins/aws/package/lib/generateCoreTemplate.js:56:            .Outputs.ServerlessDeploymentBucketName.Value = bucketName;
lib/plugins/aws/package/lib/generateCoreTemplate.js:59:            .Resources.ServerlessDeploymentBucket;
lib/plugins/aws/package/lib/generateCoreTemplate.js:63:    if (this.serverless.service.provider.deploymentBucket) {
lib/plugins/aws/package/compile/functions/index.js:91:    if (this.serverless.service.package.deploymentBucket) {
lib/plugins/aws/package/compile/functions/index.js:92:      newFunction.Properties.Code.S3Bucket = this.serverless.service.package.deploymentBucket;
lib/plugins/aws/package/compile/functions/index.js:335:            Ref: 'ServerlessDeploymentBucket',
lib/plugins/aws/provider/awsProvider.js:209:  getServerlessDeploymentBucketName() {
lib/plugins/aws/provider/awsProvider.js:210:    if (this.serverless.service.provider.deploymentBucket) {
lib/plugins/aws/provider/awsProvider.js:211:      return BbPromise.resolve(this.serverless.service.provider.deploymentBucket);
lib/plugins/aws/provider/awsProvider.js:217:        LogicalResourceId: this.naming.getDeploymentBucketLogicalId(),
lib/plugins/aws/lib/setBucketName.js:11:    return this.provider.getServerlessDeploymentBucketName(this.options.stage, this.options.region)
lib/plugins/aws/lib/naming.js:187:  getDeploymentBucketLogicalId() {
lib/plugins/aws/lib/naming.js:188:    return 'ServerlessDeploymentBucket';
lib/plugins/aws/lib/naming.js:190:  getDeploymentBucketOutputLogicalId() {
lib/plugins/aws/lib/naming.js:191:    return 'ServerlessDeploymentBucketName';
lib/plugins/aws/deploy/lib/createStack.js:66:          if (this.serverless.service.provider.deploymentBucket) {
lib/plugins/create/templates/aws-groovy-gradle/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-groovy-gradle/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
lib/plugins/create/templates/aws-csharp/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-csharp/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
lib/plugins/create/templates/aws-java-maven/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-java-maven/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
lib/plugins/create/templates/aws-java-gradle/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-java-gradle/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
lib/plugins/create/templates/aws-python3/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-python3/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
lib/plugins/create/templates/aws-nodejs/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-nodejs/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
lib/plugins/create/templates/aws-python/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-python/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
lib/plugins/create/templates/aws-scala-sbt/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
lib/plugins/create/templates/aws-scala-sbt/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
docs/providers/aws/cli-reference/info.md:75:ServerlessDeploymentBucketName: lambda-screenshots-dev-serverlessdeploymentbucket-15b7pkc04f98a
docs/providers/aws/guide/functions.md:144:         Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket"} ] ] }
docs/providers/aws/guide/functions.md:152:               - "Ref" : "ServerlessDeploymentBucket"
docs/providers/aws/guide/services.md:97:  deploymentBucket: com.serverless.${self:provider.region}.deploys # Overwrite the default deployment bucket
docs/providers/aws/guide/serverless.yml.md:34:  deploymentBucket: com.serverless.${self:provider.region}.deploys # Deployment bucket name. Default is generated by the framework
docs/providers/aws/guide/serverless.yml.md:54:              - Ref: ServerlessDeploymentBucket
docs/providers/aws/guide/iam.md:36:             - Ref: ServerlessDeploymentBucket
docs/providers/aws/guide/iam.md:44:             - Ref: ServerlessDeploymentBucket
docs/providers/aws/guide/iam.md:127:                         - "Ref" : "ServerlessDeploymentBucket"
docs/providers/aws/guide/iam.md:211:                         - "Ref" : "ServerlessDeploymentBucket"
docs/providers/aws/guide/iam.md:263:                         - "Ref" : "ServerlessDeploymentBucket"
docs/providers/aws/examples/hello-world/csharp/serverless.yml:33:#      Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
docs/providers/aws/examples/hello-world/csharp/serverless.yml:41:#            - "Ref" : "ServerlessDeploymentBucket"
docs/providers/aws/guide/functions.md:337:AWS Lambda uses [AWS Key Management Service (KMS)](https://aws.amazon.com/kms/) to encrypt your environment variables at rest.
docs/providers/aws/guide/functions.md:339:The `awsKmsKeyArn` config variable enables you a way to define your own KMS key which should be used for encryption.
docs/providers/aws/guide/functions.md:363:When storing secrets in environment variables, AWS [strongly suggests](http://docs.aws.amazon.com/lambda/latest/dg/env_variables.html#env-storing-sensitive-da
docs/providers/aws/guide/serverless.yml.md:22:  awsKmsKeyArn: arn:aws:kms:us-east-1:XXXXXX:key/some-hash # Optional KMS key arn which will be used for encryption for all functions
docs/providers/aws/guide/serverless.yml.md:78:    awsKmsKeyArn: arn:aws:kms:us-east-1:XXXXXX:key/some-hash # Optional KMS key arn which will be used for encryption (overwrites the one defined on the s
docs/providers/aws/examples/README.md:18:| [Env Variables Encrypted In A File](https://github.com/serverless/examples/tree/master/aws-node-env-variables-encrypted-in-a-file) <br/> Serverless example m
docs/providers/aws/events/apigateway.md:18:* `lambda-proxy` / `aws-proxy` / `aws_proxy` (Recommended)
docs/providers/aws/events/apigateway.md:21:* `http-proxy` / `http_proxy`
docs/providers/aws/events/apigateway.md:24:**The Framework uses the `lambda-proxy` method (i.e., everything is passed into your Lambda) by default unless another method is supplied by the user**
docs/providers/aws/events/apigateway.md:26:The difference between these is `lambda-proxy` (alternative writing styles are `aws-proxy` and `aws_proxy` for compatibility with the standard AWS integratio
docs/providers/aws/events/apigateway.md:28:Use `http` for integrating with an HTTP back end, `http-proxy` for integrating with the HTTP proxy integration or `mock` for testing without actually invokin
docs/providers/aws/events/apigateway.md:30:## Lambda Proxy Integration
docs/providers/aws/events/apigateway.md:131:If you want to use CORS with the lambda-proxy integration, remember to include the `Access-Control-Allow-*` headers in your headers object, like this:
docs/providers/aws/events/apigateway.md:607:## Setting an HTTP Proxy on API Gateway
docs/providers/aws/events/apigateway.md:609:To set up an HTTP proxy, you'll need two CloudFormation templates, one for the endpoint (known as resource in CF), and
docs/providers/aws/events/apigateway.md:610:one for method. These two templates will work together to construct your proxy. So if you want to set `your-app.com/serverless` as a proxy for `serverless.c
docs/providers/aws/events/apigateway.md:620:    ProxyResource:
docs/providers/aws/events/apigateway.md:627:        PathPart: serverless # the endpoint in your API that is set as proxy
docs/providers/aws/events/apigateway.md:630:    ProxyMethod:
docs/providers/aws/events/apigateway.md:634:          Ref: ProxyResource
docs/providers/aws/events/apigateway.md:637:        HttpMethod: GET # the method of your proxy. Is it GET or POST or ... ?
docs/providers/aws/events/apigateway.md:643:          Uri: http://serverless.com # the URL you want to set a proxy to
docs/providers/aws/events/apigateway.md:648:There's a lot going on in these two templates, but all you need to know to set up a simple proxy is setting the method &
docs/providers/aws/events/apigateway.md:649:endpoint of your proxy, and the URI you want to set a proxy to.
docs/providers/aws/events/apigateway.md:652:`serverless deploy` and that will deploy these custom resources for you along with your service and set up a proxy on your Rest API.
docs/providers/openwhisk/guide/credentials.md:81:**Please note:** *If you are using a self-hosted platform, the `ignore_certs` property in `serverless.yaml` needs to be `true`. This allows the client
lib/plugins/aws/rollbackFunction/index.test.js:8:const proxyquire = require('proxyquire');
lib/plugins/aws/rollbackFunction/index.test.js:19:    AwsRollbackFunction = proxyquire('./index.js', {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:97:          } else if (http.integration === 'AWS_PROXY') {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:98:            // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:101:                'Warning! You\'re using the LAMBDA-PROXY in combination with request / response',
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:110:          } else if (http.integration === 'HTTP' || http.integration === 'HTTP_PROXY') {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:247:    if (integration === 'AWS_PROXY'
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:250:        'Cognito claims can\'t be retrieved when using lambda-proxy as the integration type',
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:329:        'LAMBDA_PROXY', 'LAMBDA', 'AWS', 'AWS_PROXY', 'HTTP', 'HTTP_PROXY', 'MOCK',
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:337:          ' lambda, lambda-proxy, aws, aws-proxy, http, http-proxy, mock.',
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:343:      } else if (normalizedIntegration === 'LAMBDA_PROXY') {
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:344:        return 'AWS_PROXY';
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:348:    return 'AWS_PROXY';
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js:405:    const type = http.integration || 'AWS_PROXY';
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
13533099 added tests for aws sdk
2c206877 update plugins for provider-per-service arch
9665c54e cleaned the codebase and fixed tons of linting issues
9750d82e Look for AWS_CLIENT_TIMEOUT in the environment to set AWS.config.httpOptions.timeout
72d9c520 adding test
9631fa9c fixed some tests in package plugin
b72c9904 Serverless deploy working
e38f2258 seperated packaging and deployment
df03336b add tests for #2404 covering inconsistent AWS API responses
504b95e0 add serverless.yml reference
56418942 Readd missing docs for provider config
06af417f refactor documentation
4b4fd387 added docs for bucket switching
6beb3a80 update unit tests for overwrite bug fix
402cc2c3 fixed overwrite resources bug
b97c7176 Fix issue using this.bucketName, but the bucket on the service package instead. Also added the content-type to the json file so you can read the file in the browser.
68ef4cea Move CF stack configuration to one place. The stack is now set up in one place. The S3 bucket isn't created on create if a bucket is already specified. Working on configurability for the developer. There is still the possibility of failing to deploy the stack if the iamRoleArn is set, and a deploymentBucket is specified
d490ed41 Rename to deploymentBucket as recommended by @flomotlik
f86703ad releasing 1.12
9b0d5619 Revert name of compiled CloudFormation template
67a7031c Fix naming of compiled CloudFormation template
4623e0bb final packaging fixes
7da3a1ae resovled conflicts on master
0b88ed08 Use correct artifact path on update stack
802ce605 First working separated build/deploy
b72c9904 Serverless deploy working

~~~

**Result 4**

~~~
exit code 0, 0.1s
'use strict';

const sinon = require('sinon');
const path = require('path');
const expect = require('chai').expect;
const AwsProvider = require('../../provider/awsProvider');
const AwsDeploy = require('../index');
const Serverless = require('../../../../Serverless');
const testUtils = require('../../../../../tests/utils');
const fs = require('fs');

describe('uploadArtifacts', () => {
  let serverless;
  let awsDeploy;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.config.servicePath = 'foo';
    serverless.setProvider('aws', new AwsProvider(serverless));
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    awsDeploy = new AwsDeploy(serverless, options);
    awsDeploy.bucketName = 'deployment-bucket';
    awsDeploy.serverless.service.package.artifactDirectoryName = 'somedir';
    awsDeploy.serverless.service.functions = {
      first: {
        handler: 'foo',
      },
    };

    awsDeploy.serverless.cli = new serverless.classes.CLI();
  });

  describe('#uploadCloudFormationFile()', () => {
    it('should upload the CloudFormation file to the S3 bucket', () => {
      awsDeploy.serverless.service.provider.compiledCloudFormationTemplate = { key: 'value' };

      const putObjectStub = sinon
        .stub(awsDeploy.provider, 'request').resolves();

      return awsDeploy.uploadCloudFormationFile().then(() => {
        expect(putObjectStub.calledOnce).to.be.equal(true);
        expect(putObjectStub.calledWithExactly(
          'S3',
          'putObject',
          {
            Bucket: awsDeploy.bucketName,
            Key: `${awsDeploy.serverless.service.package
              .artifactDirectoryName}/compiled-cloudformation-template.json`,
            Body: JSON.stringify(awsDeploy.serverless.service.provider
              .compiledCloudFormationTemplate),
            ContentType: 'application/json',
          },
          awsDeploy.options.stage,
          awsDeploy.options.region
        )).to.be.equal(true);
        awsDeploy.provider.request.restore();
      });
    });
  });

  describe('#uploadZipFile()', () => {
    it('should throw for null artifact paths', () => {
      sinon.stub(awsDeploy.provider, 'request').resolves();
      expect(() => awsDeploy.uploadZipFile(null)).to.throw(Error);
    });

    it('should upload the .zip file to the S3 bucket', () => {
      const tmpDirPath = testUtils.getTmpDirPath();
      const artifactFilePath = path.join(tmpDirPath, 'artifact.zip');
      serverless.utils.writeFileSync(artifactFilePath, 'artifact.zip file content');

      const putObjectStub = sinon
        .stub(awsDeploy.provider, 'request').resolves();

      return awsDeploy.uploadZipFile(artifactFilePath).then(() => {
        expect(putObjectStub.calledOnce).to.be.equal(true);
        expect(putObjectStub.calledWithExactly(
          'S3',
          'putObject',
          {
            Bucket: awsDeploy.bucketName,
            Key: `${awsDeploy.serverless.service.package.artifactDirectoryName}/artifact.zip`,
            Body: sinon.match.object.and(sinon.match.has('path', artifactFilePath)),
            ContentType: 'application/zip',
          },
          awsDeploy.options.stage,
          awsDeploy.options.region
        )).to.be.equal(true);
        awsDeploy.provider.request.restore();
      });
    });
  });

  describe('#uploadFunctions()', () => {
    it('should upload the service artifact file to the S3 bucket', () => {
      awsDeploy.serverless.config.servicePath = 'some/path';
      awsDeploy.serverless.service.service = 'new-service';

      sinon.stub(fs, 'statSync').returns({ size: 0 });

      const uploadZipFileStub = sinon
        .stub(awsDeploy, 'uploadZipFile').resolves();

      return awsDeploy.uploadFunctions().then(() => {
        expect(uploadZipFileStub.calledOnce).to.be.equal(true);
        fs.statSync.restore();
        awsDeploy.uploadZipFile.restore();
      });
    });

    it('should upload the function .zip files to the S3 bucket', () => {
      awsDeploy.serverless.service.package.individually = true;
      awsDeploy.serverless.service.functions = {
        first: {
          package: {
            artifact: 'first-artifact.zip',
          },
        },
        second: {
          package: {
            artifact: 'second-artifact.zip',
          },
        },
      };

      const uploadZipFileStub = sinon
        .stub(awsDeploy, 'uploadZipFile').resolves();

      return awsDeploy.uploadFunctions().then(() => {
        expect(uploadZipFileStub.calledTwice).to.be.equal(true);
        expect(uploadZipFileStub.args[0][0])
          .to.be.equal(awsDeploy.serverless.service.functions.first.package.artifact);
        expect(uploadZipFileStub.args[1][0])
          .to.be.equal(awsDeploy.serverless.service.functions.second.package.artifact);
        awsDeploy.uploadZipFile.restore();
      });
    });

    it('should upload single function artifact and service artifact', () => {
      awsDeploy.serverless.service.package.artifact = 'second-artifact.zip';
      awsDeploy.serverless.service.functions = {
        first: {
          handler: 'bar',
          package: {
            artifact: 'first-artifact.zip',
            individually: true,
          },
        },
        second: {
          handler: 'foo',
        },
      };

      const uploadZipFileStub = sinon
        .stub(awsDeploy, 'uploadZipFile').resolves();
      sinon.stub(fs, 'statSync').returns({ size: 1024 });

      return awsDeploy.uploadFunctions().then(() => {
        expect(uploadZipFileStub.calledTwice).to.be.equal(true);
        expect(uploadZipFileStub.args[0][0])
          .to.be.equal(awsDeploy.serverless.service.functions.first.package.artifact);
        expect(uploadZipFileStub.args[1][0])
          .to.be.equal(awsDeploy.serverless.service.package.artifact);
        awsDeploy.uploadZipFile.restore();
        fs.statSync.restore();
      });
    });

    it('should log artifact size', () => {
      awsDeploy.serverless.c
...[7271 characters omitted]...
use a custom bucket if specified', () => {
    const bucketName = 'com.serverless.deploys';

    awsPlugin.serverless.service.provider.deploymentBucket = bucketName;

    const coreCloudFormationTemplate = awsPlugin.serverless.utils.readFileSync(
      path.join(
        __dirname,
        'core-cloudformation-template.json'
      )
    );
    awsPlugin.serverless.service.provider
      .compiledCloudFormationTemplate = coreCloudFormationTemplate;

    sinon
      .stub(awsPlugin.provider, 'request')
      .resolves({ LocationConstraint: '' });

    return awsPlugin.generateCoreTemplate()
      .then(() => {
        expect(
          awsPlugin.serverless.service.provider.compiledCloudFormationTemplate
            .Outputs.ServerlessDeploymentBucketName.Value
        ).to.equal(bucketName);
        // eslint-disable-next-line no-unused-expressions
        expect(
          awsPlugin.serverless.service.provider.compiledCloudFormationTemplate
            .Resources.ServerlessDeploymentBucket
        ).to.not.exist;
      });
  });

  [
    { region: 'eu-west-1', response: 'EU' },
    { region: 'us-east-1', response: '' },
  ].forEach((value) => {
    it(`should handle inconsistent getBucketLocation responses for ${value.region} region`, () => {
      const bucketName = 'com.serverless.deploys';

      awsPlugin.options.region = value.region;

      sinon
        .stub(awsPlugin.provider, 'request').resolves({
          LocationConstraint: value.response,
        });

      awsPlugin.serverless.service.provider.deploymentBucket = bucketName;
      return awsPlugin.generateCoreTemplate()
        .then(() => {
          expect(
            awsPlugin.serverless.service.provider.compiledCloudFormationTemplate
              .Outputs.ServerlessDeploymentBucketName.Value
          ).to.equal(bucketName);
          awsPlugin.provider.request.restore();
        });
    });
  });
});
'use strict';

const ServerlessError = require('./Error').ServerlessError;
const path = require('path');
const _ = require('lodash');
const BbPromise = require('bluebird');
const semver = require('semver');

class Service {

  constructor(serverless, data) {
    this.serverless = serverless;

    // Default properties
    this.service = null;
    this.serviceObject = null;
    this.provider = {
      stage: 'dev',
      region: 'us-east-1',
      variableSyntax: '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
    };
    this.custom = {};
    this.plugins = [];
    this.functions = {};
    this.resources = {};
    this.package = {};

    if (data) this.update(data);
  }

  load(rawOptions) {
    const that = this;
    const options = rawOptions || {};
    options.stage = options.stage || options.s;
    options.region = options.region || options.r;
    const servicePath = this.serverless.config.servicePath;

    // skip if the service path is not found
    // because the user might be creating a new service
    if (!servicePath) {
      return BbPromise.resolve();
    }

    // List of supported service filename variants.
    // The order defines the precedence.
    const serviceFilenames = [
      'serverless.yaml',
      'serverless.yml',
      'serverless.json',
    ];

    const serviceFilePaths = _.map(serviceFilenames, filename => path.join(servicePath, filename));
    const serviceFileIndex = _.findIndex(serviceFilePaths,
      filename => this.serverless.utils.fileExistsSync(filename)
    );

    // Set the filename if found, otherwise set the preferred variant.
    const serviceFilePath = serviceFileIndex !== -1 ?
      serviceFilePaths[serviceFileIndex] :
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
    const stageNameForFunction = options.stage || this.provider.stage;
    _.forEach(that.functions, (functionObj, functionName) => {
      if (!functionObj.events) {
        that.functions[functionName].events = [];
      }

      if (!functionObj.name) {
        that.functions[functionName].name =
          `${that.service}-${stageNameForFunction}-${functionName}`;
      }
    });
  }

  mergeResourceArrays() {
    if (Array.isArray(this.resources)) {
      this.resources = this.resources.reduce((memo, value) => {
        if (value) {
          if (typeof value === 'object') {
            return _.merge(memo, value);
          }
          throw new Error(`Non-object value specified in resources array: ${value}`);
        }

        return memo;
      }, {});
    }
  }

  validate() {
    _.forEach(this.functions, (functionObj, functionName) => {
      if (!_.isArray(functionObj.events)) {
        throw new ServerlessError(`Events for "${functionName}" must be an array,` +
                          ` not an ${typeof functionObj.events}`);
      }
    });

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

  getAllFunctionsNames() {
    return this.getAllFunctions().map((func) => this.getFunction(func).name);
  }

  getFunction(functionName) {
    if (functionName in this.functions) {
      return this.functions[functionName];
    }
    throw new ServerlessError(`Function "${functionName}" doesn't exist in this Service`);
  }

  getEventInFunction(eventName, functionName) {
    const event = this.getFunction(functionName).events
      .find(e => Object.keys(e)[0] === eventName);
    if (event) {
      return event;
    }
    throw new ServerlessError(`Event "${eventName}" doesn't exist in function "${functionName}"`);
  }

  getAllEventsInFunction(functionName) {
    return this.getFunction(functionName).events;
  }
}

module.exports = Service;
'use strict';

const BbPromise = require('bluebird');

module.exports = {
  setBucketName() {
    if (this.bucketName) {
      return BbPromise.resolve(this.bucketName);
    }

    return this.provider.getServerlessDeploymentBucketName(this.options.stage, this.options.region)
      .then((bucketName) => {
        this.bucketName = bucketName;
      });
  },
};
'use strict';

const BbPromise = require('bluebird');

module.exports = {
  validate() {
    if (!this.serverless.config.servicePath) {
      throw new this.serverless.classes
        .Error('This command can only be run inside a service directory');
    }

    this.options.stage = this.options.stage
      || (this.serverless.service.provider && this.serverless.service.provider.stage)
      || 'dev';
    this.options.region = this.options.region
      || (this.serverless.service.provider && this.serverless.service.provider.region)
      || 'us-east-1';

    return BbPromise.resolve();
  },
};

~~~

**Result 5**

~~~
exit code 0, 0.1s
'use strict';

const expect = require('chai').expect;
const proxyquire = require('proxyquire');
const sinon = require('sinon');

const AwsProvider = require('./awsProvider');
const Serverless = require('../../../Serverless');
const testUtils = require('../../../../tests/utils');

describe('AwsProvider', () => {
  let awsProvider;
  let serverless;
  const options = {
    stage: 'dev',
    region: 'us-east-1',
  };

  beforeEach(() => {
    serverless = new Serverless(options);
    awsProvider = new AwsProvider(serverless, options);
    awsProvider.serverless.cli = new serverless.classes.CLI();
  });

  describe('#getProviderName()', () => {
    it('should return the provider name', () => {
      expect(AwsProvider.getProviderName()).to.equal('aws');
    });
  });

  describe('#constructor()', () => {
    it('should set Serverless instance', () => {
      expect(typeof awsProvider.serverless).to.not.equal('undefined');
    });

    it('should set AWS instance', () => {
      expect(typeof awsProvider.sdk).to.not.equal('undefined');
    });

    it('should set the provider property', () => {
      expect(awsProvider.provider).to.equal(awsProvider);
    });

    it('should set AWS proxy', () => {
      process.env.proxy = 'http://a.b.c.d:n';
      const newAwsProvider = new AwsProvider(serverless, options);

      expect(typeof newAwsProvider.sdk.config.httpOptions.agent).to.not.equal('undefined');

      // clear env
      delete process.env.proxy;
    });

    it('should set AWS timeout', () => {
      process.env.AWS_CLIENT_TIMEOUT = '120000';
      const newAwsProvider = new AwsProvider(serverless, options);

      expect(typeof newAwsProvider.sdk.config.httpOptions.timeout).to.not.equal('undefined');

      // clear env
      delete process.env.AWS_CLIENT_TIMEOUT;
    });
  });

  describe('#request()', () => {
    beforeEach(() => {
      sinon.stub(global, 'setTimeout', (cb) => { cb(); });
    });

    afterEach(() => {
      global.setTimeout.restore();
    });

    it('should call correct aws method', () => {
      // mocking S3 for testing
      class FakeS3 {
        constructor(credentials) {
          this.credentials = credentials;
        }

        putObject() {
          return {
            send: (cb) => cb(null, { called: true }),
          };
        }
      }
      awsProvider.sdk = {
        S3: FakeS3,
      };
      awsProvider.serverless.service.environment = {
        vars: {},
        stages: {
          dev: {
            vars: {
              profile: 'default',
            },
            regions: {},
          },
        },
      };

      return awsProvider.request('S3', 'putObject', {}).then(data => {
        expect(data.called).to.equal(true);
      });
    });

    it('should retry if error code is 429', (done) => {
      let first = true;
      const error = {
        statusCode: 429,
        message: 'Testing retry',
      };
      class FakeS3 {
        constructor(credentials) {
          this.credentials = credentials;
        }

        error() {
          return {
            send(cb) {
              if (first) {
                cb(error);
              } else {
                cb(undefined, {});
              }
              first = false;
            },
          };
        }
      }
      awsProvider.sdk = {
        S3: FakeS3,
      };
      awsProvider.request('S3', 'error', {})
        .then(data => {
          expect(data).to.exist; // eslint-disable-line no-unused-expressions
          expect(first).to.be.false; // eslint-disable-line no-unused-expressions
          done();
        })
        .catch(done);
    });

    it('should reject errors', (done) => {
      const error = {
        statusCode: 500,
        message: 'Some error message',
      };
      class FakeS3 {
        constructor(credentials) {
          this.credentials = credentials;
        }

        error() {
          return {
            send(cb) {
              cb(error);
            },
          };
        }
      }
      awsProvider.sdk = {
        S3: FakeS3,
      };
      awsProvider.request('S3', 'error', {})
        .then(() => done('Should not succeed'))
        .catch(() => done());
    });

    it('should return ref to docs for missing credentials', (done) => {
      const error = {
        statusCode: 403,
        message: 'Missing credentials in config',
      };
      class FakeS3 {
        constructor(credentials) {
          this.credentials = credentials;
        }

        error() {
          return {
            send(cb) {
              cb(error);
            },
          };
        }
      }
      awsProvider.sdk = {
        S3: FakeS3,
      };
      awsProvider.request('S3', 'error', {})
        .then(() => done('Should not succeed'))
        .catch((err) => {
          expect(err.message).to.contain('https://git.io/vXsdd');
          done();
        })
        .catch(done);
    });
  });

  describe('#getCredentials()', () => {
    const awsStub = sinon.stub().returns();
    const AwsProviderProxyquired = proxyquire('./awsProvider.js', {
      'aws-sdk': awsStub,
    });

    function replaceEnv(values) {
      const originals = {};
      for (const key of Object.keys(values)) {
        if (process.env[key]) {
          originals[key] = process.env[key];
        } else {
          originals[key] = 'undefined';
        }
        if (values[key] === 'undefined') {
          delete process.env[key];
        } else {
          process.env[key] = values[key];
        }
      }
      return originals;
    }

    // add environment variables here if you want them cleared prior to your test and restored
    // after it has completed.  Any environment variable that might alter credentials loading
    // should be added here
    const relevantEnvironment = {
      AWS_ACCESS_KEY_ID: 'undefined',
      AWS_SECRET_ACCESS_KEY: 'undefined',
      AWS_SESSION_TOKEN: 'undefined',
      AWS_TESTSTAGE_ACCESS_KEY_ID: 'undefined',
      AWS_TESTSTAGE_SECRET_ACCESS_KEY: 'u
...[12205 characters omitted]...
efer config over provider in lieu of options', () => {
        const newOptions = {};
        const config = {
          stage: 'configStage',
        };
        serverless = new Serverless(config);
        serverless.service.provider.stage = 'providerStage';
        awsProvider = new AwsProvider(serverless, newOptions);

        expect(awsProvider.getStage()).to.equal(config.stage);
      });

      it('should use provider in lieu of options and config', () => {
        const newOptions = {};
        const config = {};
        serverless = new Serverless(config);
        serverless.service.provider.stage = 'providerStage';
        awsProvider = new AwsProvider(serverless, newOptions);

        expect(awsProvider.getStage()).to.equal(serverless.service.provider.stage);
      });

      it('should use the default dev in lieu of options, config, and provider', () => {
        const newOptions = {};
        const config = {};
        serverless = new Serverless(config);
        awsProvider = new AwsProvider(serverless, newOptions);

        expect(awsProvider.getStage()).to.equal('dev');
      });
    });

    describe('#getAccountId()', () => {
      it('should return the AWS account id', () => {
        const accountId = '12345678';

        const stsGetCallerIdentityStub = sinon
          .stub(awsProvider, 'request')
          .resolves({
            ResponseMetadata: { RequestId: '12345678-1234-1234-1234-123456789012' },
            UserId: 'ABCDEFGHIJKLMNOPQRSTU:VWXYZ',
            Account: accountId,
            Arn: 'arn:aws:sts::123456789012:assumed-role/ROLE-NAME/VWXYZ',
          });

        return awsProvider.getAccountId()
          .then((result) => {
            expect(stsGetCallerIdentityStub.calledOnce).to.equal(true);
            expect(result).to.equal(accountId);
            awsProvider.request.restore();
          });
      });
    });
  });
});
'use strict';

require('shelljs/global');

const path = require('path');
const BbPromise = require('bluebird');
const os = require('os');
const CLI = require('./classes/CLI');
const Config = require('./classes/Config');
const YamlParser = require('./classes/YamlParser');
const PluginManager = require('./classes/PluginManager');
const Utils = require('./classes/Utils');
const Service = require('./classes/Service');
const Variables = require('./classes/Variables');
const ServerlessError = require('./classes/Error').ServerlessError;
const Version = require('./../package.json').version;
const initializeErrorReporter = require('./utils/sentry').initializeErrorReporter;

class Serverless {
  constructor(config) {
    // boot up error reporting via sentry
    initializeErrorReporter();

    let configObject = config;
    configObject = configObject || {};

    this.providers = {};

    this.version = Version;

    this.yamlParser = new YamlParser(this);
    this.utils = new Utils(this);
    this.service = new Service(this);
    this.variables = new Variables(this);
    this.pluginManager = new PluginManager(this);

    // use the servicePath from the options or try to find it in the CWD
    configObject.servicePath = configObject.servicePath || this.utils.findServicePath();

    this.config = new Config(this, configObject);

    this.classes = {};
    this.classes.CLI = CLI;
    this.classes.YamlParser = YamlParser;
    this.classes.Utils = Utils;
    this.classes.Service = Service;
    this.classes.Variables = Variables;
    this.classes.Error = ServerlessError;
    this.classes.PluginManager = PluginManager;

    this.serverlessDirPath = path.join(os.homedir(), '.serverless');
  }

  init() {
    // create a new CLI instance
    this.cli = new CLI(this);

    // get an array of commands and options that should be processed
    this.processedInput = this.cli.processInput();

    // set the options and commands which were processed by the CLI
    this.pluginManager.setCliOptions(this.processedInput.options);
    this.pluginManager.setCliCommands(this.processedInput.commands);

    return this.service.load(this.processedInput.options)
      .then(() => {
        // load all plugins
        this.pluginManager.loadAllPlugins(this.service.plugins);

        this.pluginManager.autoloadServerlessAlphaPlugin();

        // give the CLI the plugins and commands so that it can print out
        // information such as options when the user enters --help
        this.cli.setLoadedPlugins(this.pluginManager.getPlugins());
        this.cli.setLoadedCommands(this.pluginManager.getCommands());
        return this.pluginManager.updateAutocompleteCacheFile();
      });
  }

  run() {
    this.utils.logStat(this).catch(() => BbPromise.resolve());

    if (this.cli.displayHelp(this.processedInput)) {
      return BbPromise.resolve();
    }

    // make sure the command exists before doing anything else
    this.pluginManager.validateCommand(this.processedInput.commands);

    // populate variables after --help, otherwise help may fail to print
    // (https://github.com/serverless/serverless/issues/2041)
    return this.variables.populateService(this.pluginManager.cliOptions).then(() => {
      // populate function names after variables are loaded in case functions were externalized
      // (https://github.com/serverless/serverless/issues/2997)
      this.service.setFunctionNames(this.processedInput.options);

      // merge custom resources after variables have been populated
      // (https://github.com/serverless/serverless/issues/3511)
      this.service.mergeResourceArrays();

      // validate the service configuration, now that variables are loaded
      this.service.validate();

      // trigger the plugin lifecycle when there's something which should be processed
      return this.pluginManager.run(this.processedInput.commands);
    });
  }

  setProvider(name, provider) {
    this.providers[name] = provider;
  }

  getProvider(name) {
    return this.providers[name] ? this.providers[name] : false;
  }

  getVersion() {
    return this.version;
  }
}

module.exports = Serverless;
'use strict';

/*
 * serverless package => package in default .serverless dir
 * serverless package --package => package in custom path
 *
 * serverless deploy => package in default .serverless & deploy from default .serverless
 * serverless deploy --package => deploy from custom path
 */

const BbPromise = require('bluebird');
const extendedValidate = require('./lib/extendedValidate');
const monitorStack = require('../lib/monitorStack');
const createStack = require('./lib/createStack');
const setBucketName = require('../lib/setBucketName');
const cleanupS3Bucket = require('./lib/cleanupS3Bucket');
const uploadArtifacts = require('./lib/uploadArtifacts');
const validateTemplate = require('./lib/validateTemplate');
const updateStack = require('../lib/updateStack');
const path = require('path');

class AwsDeploy {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');
    this.servicePath = this.serverless.config.servicePath || '';
    this.packagePath = this.options.package ||
      this.serverless.service.package.path ||
      path.join(this.servicePath, '.serverless');

    Object.assign(
      this,
      extendedValidate,
      createStack,
      setBucketName,
      cleanupS3Bucket,
      uploadArtifacts,
      validateTemplate,
      updateStack,
      monitorStack
    );

    // Define the internal lifecycle model
    this.commands = {
      aws: {
        type: 'entrypoint',
        commands: {
          deploy: {
            commands: {
              deploy: {
                lifecycleEvents: [
                  'createStack',
                  'uploadArtifacts',
                  'validateTemplate',
                  'updateStack',
                ],
              },
              finalize: {
                lifecycleEvents: [
                  'cleanup',
                ],
              },
            },
          },
        },
      },
    };

    this.hooks = {
      'before:deploy:deploy': () => BbPromise.bind(this)
        .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
        .then(() => {
          if (!this.options.package && !this.serverless.service.package.path) {
            return this.extendedValidate();
          }
          return BbPromise.bind(this)
            .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToTemp'))
            .then(this.extendedValidate);
        }),

      // Deploy outer lifecycle
      'deploy:deploy': () => BbPromise.bind(this)
        .then(() => {
          if (this.options.noDeploy) {
            return BbPromise.resolve();
          }
          return this.serverless.pluginManager.spawn('aws:deploy:deploy');
        }),

      'deploy:finalize': () => this.serverless.pluginManager.spawn('aws:deploy:finalize'),

      // Deploy deploy inner lifecycle
      'aws:deploy:deploy:createStack': () => BbPromise.bind(this)
        .then(this.createStack),

      'aws:deploy:deploy:uploadArtifacts': () => BbPromise.bind(this)
        .then(this.setBucketName)
        .then(this.uploadArtifacts),

      'aws:deploy:deploy:validateTemplate': () => BbPromise.bind(this)
        .then(this.validateTemplate),

      'aws:deploy:deploy:updateStack': () => BbPromise.bind(this)
        .then(this.updateStack),

      // Deploy finalize inner lifecycle
      'aws:deploy:finalize:cleanup': () => BbPromise.bind(this)
        .then(() => {
          if (this.options.noDeploy) {
            return BbPromise.resolve();
          }
          return this.cleanupS3Bucket();
        })
        .then(() => {
          if (this.options.package || this.serverless.service.package.path) {
            return BbPromise.bind(this)
              .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir'));
          }
          return BbPromise.resolve();
        }),
    };
  }
}

module.exports = AwsDeploy;

~~~

#### 6. bash

~~~
cat lib/classes/Service.test.js | head -330; cat lib/plugins/aws/rollback/index.js lib/plugins/aws/deployList/index.js lib/plugins/aws/deploy/lib/cleanupS3Bucket.js; cat docs/providers/aws/guide/serverless.yml.md | head -60; cat docs/providers/aws/guide/credentials.md | tail -60; sed -n 1,80p docs/providers/aws/guide/deploying.md; node -v
~~~

**Result 6**

~~~
exit code 0, 0.2s
'use strict';

const path = require('path');
const YAML = require('js-yaml');
const _ = require('lodash');
const chai = require('chai');
const sinon = require('sinon');
const Service = require('../../lib/classes/Service');
const Utils = require('../../lib/classes/Utils');
const Serverless = require('../../lib/Serverless');
const testUtils = require('../../tests/utils');

// Configure chai
chai.use(require('chai-as-promised'));
const expect = require('chai').expect;

describe('Service', () => {
  describe('#constructor()', () => {
    const serverless = new Serverless();

    it('should attach serverless instance', () => {
      const serviceInstance = new Service(serverless);
      expect(typeof serviceInstance.serverless.version).to.be.equal('string');
    });

    it('should construct with defaults', () => {
      const serviceInstance = new Service(serverless);

      expect(serviceInstance.service).to.be.equal(null);
      expect(serviceInstance.serviceObject).to.be.equal(null);
      expect(serviceInstance.provider).to.deep.equal({
        stage: 'dev',
        region: 'us-east-1',
        variableSyntax: '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
      });
      expect(serviceInstance.custom).to.deep.equal({});
      expect(serviceInstance.plugins).to.deep.equal([]);
      expect(serviceInstance.functions).to.deep.equal({});
      expect(serviceInstance.resources).to.deep.equal({});
      expect(serviceInstance.package).to.deep.equal({});
    });

    it('should construct with data', () => {
      const data = {
        service: 'testService',
        provider: 'testProvider',
        custom: {
          customProp: 'value',
        },
        plugins: ['testPlugin'],
        functions: {
          functionA: {},
        },
        resources: {
          aws: {
            resourcesProp: 'value',
          },
          azure: {},
          google: {},
        },
        package: {
          exclude: ['exclude-me'],
          include: ['include-me'],
          artifact: 'some/path/foo.zip',
        },
      };

      const serviceInstance = new Service(serverless, data);

      expect(serviceInstance.service).to.be.equal('testService');
      expect(serviceInstance.provider).to.be.equal('testProvider');
      expect(serviceInstance.custom).to.deep.equal({ customProp: 'value' });
      expect(serviceInstance.plugins).to.deep.equal(['testPlugin']);
      expect(serviceInstance.functions).to.deep.equal({ functionA: {} });
      expect(serviceInstance.resources.aws).to.deep.equal({ resourcesProp: 'value' });
      expect(serviceInstance.resources.azure).to.deep.equal({});
      expect(serviceInstance.resources.google).to.deep.equal({});
      expect(serviceInstance.package.exclude.length).to.equal(1);
      expect(serviceInstance.package.exclude[0]).to.equal('exclude-me');
      expect(serviceInstance.package.include.length).to.equal(1);
      expect(serviceInstance.package.include[0]).to.equal('include-me');
      expect(serviceInstance.package.artifact).to.equal('some/path/foo.zip');
    });

    it('should support string based provider config', () => {
      const data = {
        provider: 'testProvider',
      };

      const serviceInstance = new Service(serverless, data);

      expect(serviceInstance.provider).to.be.equal('testProvider');
    });

    it('should support object based provider config', () => {
      const data = {
        provider: {
          name: 'testProvider',
          runtime: 'nodejs6.10',
        },
      };

      const serviceInstance = new Service(serverless, data);

      expect(serviceInstance.provider.name).to.be.equal('testProvider');
      expect(serviceInstance.provider.runtime).to.be.equal('nodejs6.10');
    });
  });

  describe('#load()', () => {
    let serviceInstance;
    let tmpDirPath;

    beforeEach(() => {
      tmpDirPath = testUtils.getTmpDirPath();
    });

    it('should resolve if no servicePath is found', () => {
      const serverless = new Serverless();
      const noService = new Service(serverless);

      return expect(noService.load()).to.eventually.resolve;
    });

    it('should load serverless.yml from filesystem', () => {
      const SUtils = new Utils();
      const serverlessYml = {
        service: 'new-service',
        provider: {
          name: 'aws',
          stage: 'dev',
          region: 'us-east-1',
          variableSyntax: '\\${{([\\s\\S]+?)}}',
        },
        plugins: ['testPlugin'],
        functions: {
          functionA: {},
        },
        resources: {
          aws: {
            resourcesProp: 'value',
          },
          azure: {},
          google: {},
        },
        package: {
          exclude: ['exclude-me'],
          include: ['include-me'],
          artifact: 'some/path/foo.zip',
        },
      };

      SUtils.writeFileSync(path.join(tmpDirPath, 'serverless.yml'),
        YAML.dump(serverlessYml));

      const serverless = new Serverless();
      serverless.init();
      serverless.config.update({ servicePath: tmpDirPath });
      serviceInstance = new Service(serverless);

      return expect(serviceInstance.load()).to.eventually.be.fulfilled
      .then(() => {
        expect(serviceInstance.service).to.be.equal('new-service');
        expect(serviceInstance.provider.name).to.deep.equal('aws');
        expect(serviceInstance.provider.variableSyntax).to.equal('\\${{([\\s\\S]+?)}}');
        expect(serviceInstance.plugins).to.deep.equal(['testPlugin']);
        expect(serviceInstance.resources.aws).to.deep.equal({ resourcesProp: 'value' });
        expect(serviceInstance.resources.azure).to.deep.equal({});
        expect(serviceInstance.resources.google).to.deep.equal({});
        expect(serviceInstance.package.exclude.length).to.equal(1);
        expect(serviceInstance.package.exclude[0]).to.equal('exclude-me');
        expect(serviceInstance.package.include.length).to.equal(1);
        expect(serviceInstance.package.include[0]).to.equal('include-me');
        expect(ser
...[11950 characters omitted]...
message);
    });

    return BbPromise.resolve();
  }
}

module.exports = AwsDeployList;
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');
const findAndGroupDeployments = require('../../utils/findAndGroupDeployments');
const getS3ObjectsFromStacks = require('../../utils/getS3ObjectsFromStacks');

module.exports = {
  getObjectsToRemove() {
    const stacksToKeepCount = 5;
    const service = this.serverless.service.service;
    const stage = this.options.stage;

    return this.provider.request('S3',
      'listObjectsV2',
      {
        Bucket: this.bucketName,
        Prefix: `serverless/${service}/${stage}`,
      },
      this.options.stage,
      this.options.region)
      .then((response) => {
        const stacks = findAndGroupDeployments(response, service, stage);
        const stacksToKeep = _.takeRight(stacks, stacksToKeepCount);
        const stacksToRemove = _.pullAllWith(stacks, stacksToKeep, _.isEqual);
        const objectsToRemove = getS3ObjectsFromStacks(stacksToRemove, service, stage);

        if (objectsToRemove.length) {
          return BbPromise.resolve(objectsToRemove);
        }

        return BbPromise.resolve([]);
      });
  },

  removeObjects(objectsToRemove) {
    if (objectsToRemove && objectsToRemove.length) {
      this.serverless.cli.log('Removing old service versions...');

      return this.provider.request('S3',
        'deleteObjects',
        {
          Bucket: this.bucketName,
          Delete: { Objects: objectsToRemove },
        },
        this.options.stage,
        this.options.region);
    }

    return BbPromise.resolve();
  },

  cleanupS3Bucket() {
    return BbPromise.bind(this)
      .then(this.getObjectsToRemove)
      .then(this.removeObjects);
  },
};
<!--
title: Serverless Framework - AWS Lambda Guide - Serverless.yml Reference
menuText: Serverless.yml
menuOrder: 15
description: A list of all available properties on serverless.yml for AWS
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/guide/serverless.yml)
<!-- DOCS-SITE-LINK:END -->

# Serverless.yml Reference

Here is a list of all available properties in `serverless.yml` when the provider is set to `aws`.

```yml
# serverless.yml

service:
  name: myService
  awsKmsKeyArn: arn:aws:kms:us-east-1:XXXXXX:key/some-hash # Optional KMS key arn which will be used for encryption for all functions

frameworkVersion: ">=1.0.0 <2.0.0"

provider:
  name: aws
  runtime: nodejs6.10
  stage: dev # Set the default stage used. Default is dev
  region: us-east-1 # Overwrite the default region used. Default is us-east-1
  profile: production # The default profile to use with this service
  memorySize: 512 # Overwrite the default memory size. Default is 1024
  timeout: 10 # The default is 6
  deploymentBucket: com.serverless.${self:provider.region}.deploys # Deployment bucket name. Default is generated by the framework
  role: arn:aws:iam::XXXXXX:role/role # Overwrite the default IAM role which is used for all functions
  cfnRole: arn:aws:iam::XXXXXX:role/role # ARN of an IAM role for CloudFormation service. If specified, CloudFormation uses the role's credentials
  versionFunctions: false # Optional function versioning
  environment: # Service wide environment variables
    serviceEnvVar: 123456789
  apiKeys: # List of API keys to be used by your service API Gateway REST API
    - myFirstKey
    - ${opt:stage}-myFirstKey
    - ${env:MY_API_KEY} # you can hide it in a serverless variable
  stackTags: # Optional CF stack tags
    key: value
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
      Principal: "*"
      Action: "Update:*"
      Resource: "*"
    - Effect: Deny
  stage: dev
  profile: devProfile
```

##### Use an existing AWS Profile

To easily switch between projects without the need to do `aws configure` every time you can use environment variables.
For example you define different profiles in `~/.aws/credentials`

```ini
[profileName1]
aws_access_key_id=***************
aws_secret_access_key=***************

[profileName2]
aws_access_key_id=***************
aws_secret_access_key=***************
```

Now you can switch per project (/ API) by executing once when you start your project:

`export AWS_PROFILE="profileName2" && export AWS_REGION=eu-west-1`.

in the Terminal. Now everything is set to execute all the `serverless` CLI options like `sls deploy`.
The AWS region setting is to prevent issues with specific services, so adapt if you need another default region.

##### Using the `aws-profile` option

You can always speficy the profile which should be used via the `aws-profile` option like this:

```bash
serverless deploy --aws-profile devProfile
```

#### Per Stage Profiles

As an advanced use-case, you can deploy different stages to different accounts by using different profiles per stage. In order to use different profiles per stage, you must leverage [variables](https://serverless.com/framework/docs/providers/aws/guide/variables) and the provider profile setting.

This example `serverless.yml` snippet will load the profile depending upon the stage specified in the command line options (or default to 'dev' if unspecified);

```yml
service: new-service
provider:
  name: aws
  runtime: nodejs6.10
  stage: ${opt:stage, self:custom.defaultStage}
  profile: ${self:custom.profiles.${self:provider.stage}}
custom:
  defaultStage: dev
  profiles:
    dev: devProfile
    prod: prodProfile
```

#### Profile in place with the 'invoke local' command

**Be aware!** Due to the way AWS IAM and the local environment works, if you invoke your lambda functions locally using the CLI command `serverless invoke local -f ...` the IAM role/profile could be (and probably is) different from the one set in the `serverless.yml` configuration file.
Thus, most likely, a different set of permissions will be in place, altering the interaction between your lambda functions and others AWS resources.

*Please, refer to the `invoke local` CLI command documentation for more details.*
<!--
title: Serverless Framework - AWS Lambda Guide - Deploying
menuText: Deploying
menuOrder: 8
description: How to deploy your AWS Lambda functions and their required infrastructure
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/guide/deploying)
<!-- DOCS-SITE-LINK:END -->

# AWS - Deploying

The Serverless Framework was designed to provision your AWS Lambda Functions, Events and infrastructure Resources safely and quickly.  It does this via a couple of methods designed for different types of deployments.

## Deploy All

This is the main method for doing deployments with the Serverless Framework:

```bash
serverless deploy
```

Use this method when you have updated your Function, Event or Resource configuration in `serverless.yml` and you want to deploy that change (or multiple changes at the same time) to Amazon Web Services.

### How It Works

The Serverless Framework translates all syntax in `serverless.yml` to a single AWS CloudFormation template.  By depending on CloudFormation for deployments, users of the Serverless Framework get the safety and reliability of CloudFormation.

* An AWS CloudFormation template is created from your `serverless.yml`.
* If a Stack has not yet been created, then it is created with no resources except for an S3 Bucket, which will store zip files of your Function code.
* The code of your Functions is then packaged into zip files.
* Zip files of your Functions' code are uploaded to your Code S3 Bucket.
* Any IAM Roles, Functions, Events and Resources are added to the AWS CloudFormation template.
* The CloudFormation Stack is updated with the new CloudFormation template.
* Each deployment publishes a new version for each function in your service.

### Tips

* Use this in your CI/CD systems, as it is the safest method of deployment.
* You can print the progress during the deployment if you use `verbose` mode, like this:
  ```
  serverless deploy --verbose
  ```
* This method uses the AWS CloudFormation Stack Update method.  CloudFormation is slow, so this method is slower.  If you want to develop more quickly, use the `serverless deploy function` command (described below)

* This method defaults to `dev` stage and `us-east-1` region.  You can change the default stage and region in your `serverless.yml` file by setting the `stage` and `region` properties inside a `provider` object as the following example shows:
  ```yml
  # serverless.yml

  service: service-name
  provider:
    name: aws
    stage: beta
    region: us-west-2
  ```

* You can also deploy to different stages and regions by passing in flags to the command:
  ```
  serverless deploy --stage production --region eu-central-1
  ```

Check out the [deploy command docs](../cli-reference/deploy.md) for all details and options.

## Deploy Function

This deployment method does not touch your AWS CloudFormation Stack.  Instead, it simply overwrites the zip file of the current function on AWS.  This method is much faster, since it does not rely on CloudFormation.

```bash
serverless deploy function --function myFunction
```

### How It Works

* The Framework packages up the targeted AWS Lambda Function into a zip file.
* That zip file is uploaded to your S3 bucket using the same name as the previous function, which the CloudFormation stack is pointing to.

### Tips

v16.20.2

~~~

#### 7. bash

~~~
cat node_modules/https-proxy-agent/https-proxy-agent.js node_modules/https-proxy-agent/index.js 2>/dev/null; grep '"version"' node_modules/https-proxy-agent/package.json node_modules/agent-base/package.json node_modules/aws-sdk/package.json; cat node_modules/agent-base/agent.js node_modules/agent-base/index.js 2>/dev/null; cat node_modules/agent-base/patch-core.js; grep -rn "CA_BUNDLE\|rootCert\|sslAgent" node_modules/aws-sdk/lib | head; cat node_modules/aws-sdk/lib/http/node.js | head -130
~~~

**Result 7**

~~~
exit code 0, 0.2s

/**
 * Module dependencies.
 */

var net = require('net');
var tls = require('tls');
var url = require('url');
var extend = require('extend');
var Agent = require('agent-base');
var inherits = require('util').inherits;
var debug = require('debug')('https-proxy-agent');

/**
 * Module exports.
 */

module.exports = HttpsProxyAgent;

/**
 * The `HttpsProxyAgent` implements an HTTP Agent subclass that connects to the
 * specified "HTTP(s) proxy server" in order to proxy HTTPS requests.
 *
 * @api public
 */

function HttpsProxyAgent (opts) {
  if (!(this instanceof HttpsProxyAgent)) return new HttpsProxyAgent(opts);
  if ('string' == typeof opts) opts = url.parse(opts);
  if (!opts) throw new Error('an HTTP(S) proxy server `host` and `port` must be specified!');
  debug('creating new HttpsProxyAgent instance: %o', opts);
  Agent.call(this, connect);

  var proxy = extend({}, opts);

  // if `true`, then connect to the proxy server over TLS. defaults to `false`.
  this.secureProxy = proxy.protocol ? /^https:?$/i.test(proxy.protocol) : false;

  // prefer `hostname` over `host`, and set the `port` if needed
  proxy.host = proxy.hostname || proxy.host;
  proxy.port = +proxy.port || (this.secureProxy ? 443 : 80);

  if (proxy.host && proxy.path) {
    // if both a `host` and `path` are specified then it's most likely the
    // result of a `url.parse()` call... we need to remove the `path` portion so
    // that `net.connect()` doesn't attempt to open that as a unix socket file.
    delete proxy.path;
    delete proxy.pathname;
  }

  this.proxy = proxy;
}
inherits(HttpsProxyAgent, Agent);

/**
 * Called when the node-core HTTP client library is creating a new HTTP request.
 *
 * @api public
 */

function connect (req, opts, fn) {

  var proxy = this.proxy;

  // create a socket connection to the proxy server
  var socket;
  if (this.secureProxy) {
    socket = tls.connect(proxy);
  } else {
    socket = net.connect(proxy);
  }

  // we need to buffer any HTTP traffic that happens with the proxy before we get
  // the CONNECT response, so that if the response is anything other than an "200"
  // response code, then we can re-play the "data" events on the socket once the
  // HTTP parser is hooked up...
  var buffers = [];
  var buffersLength = 0;

  function read () {
    var b = socket.read();
    if (b) ondata(b);
    else socket.once('readable', read);
  }

  function cleanup () {
    socket.removeListener('data', ondata);
    socket.removeListener('end', onend);
    socket.removeListener('error', onerror);
    socket.removeListener('close', onclose);
    socket.removeListener('readable', read);
  }

  function onclose (err) {
    debug('onclose had error %o', err);
  }

  function onend () {
    debug('onend');
  }

  function onerror (err) {
    cleanup();
    fn(err);
  }

  function ondata (b) {
    buffers.push(b);
    buffersLength += b.length;
    var buffered = Buffer.concat(buffers, buffersLength);
    var str = buffered.toString('ascii');

    if (!~str.indexOf('\r\n\r\n')) {
      // keep buffering
      debug('have not received end of HTTP headers yet...');
      if (socket.read) {
        read();
      } else {
        socket.once('data', ondata);
      }
      return;
    }

    var firstLine = str.substring(0, str.indexOf('\r\n'));
    var statusCode = +firstLine.split(' ')[1];
    debug('got proxy server response: %o', firstLine);

    if (200 == statusCode) {
      // 200 Connected status code!
      var sock = socket;

      // nullify the buffered data since we won't be needing it
      buffers = buffered = null;

      if (opts.secureEndpoint) {
        // since the proxy is connecting to an SSL server, we have
        // to upgrade this socket connection to an SSL connection
        debug('upgrading proxy-connected socket to TLS connection: %o', opts.host);
        opts.socket = socket;
        opts.servername = opts.host;
        opts.host = null;
        opts.hostname = null;
        opts.port = null;
        sock = tls.connect(opts);
      }

      cleanup();
      fn(null, sock);
    } else {
      // some other status code that's not 200... need to re-play the HTTP header
      // "data" events onto the socket once the HTTP machinery is attached so that
      // the user can parse and handle the error status code
      cleanup();

      // save a reference to the concat'd Buffer for the `onsocket` callback
      buffers = buffered;

      // need to wait for the "socket" event to re-play the "data" events
      req.once('socket', onsocket);
      fn(null, socket);
    }
  }

  function onsocket (socket) {
    // replay the "buffers" Buffer onto the `socket`, since at this point
    // the HTTP module machinery has been hooked up for the user
    if ('function' == typeof socket.ondata) {
      // node <= v0.11.3, the `ondata` function is set on the socket
      socket.ondata(buffers, 0, buffers.length);
    } else if (socket.listeners('data').length > 0) {
      // node > v0.11.3, the "data" event is listened for directly
      socket.emit('data', buffers);
    } else {
      // never?
      throw new Error('should not happen...');
    }

    // nullify the cached Buffer instance
    buffers = null;
  }

  socket.on('error', onerror);
  socket.on('close', onclose);
  socket.on('end', onend);

  if (socket.read) {
    read();
  } else {
    socket.once('data', ondata);
  }

  var hostname = opts.host + ':' + opts.port;
  var msg = 'CONNECT ' + hostname + ' HTTP/1.1\r\n';
  var auth = proxy.auth;
  if (auth) {
    msg += 'Proxy-Authorization: Basic ' + new Buffer(auth).toString('base64') + '\r\n';
  }
  msg += 'Host: ' + hostname + '\r\n' +
         'Connection: close\r\n' +
         '\r\n';
  socket.write(msg);
};
node_modules/https-proxy-agent/package.json:  "version": "1.0.0",
node_modules/agent-base/package.json:  "version": "2.1.1",
node_modules/aws-sdk/package.json:  "version": "2.67.0",

/**
 * Module dependencies.
 */

require('./patch-core');
var extend = require('extend');
var inherits = require('util').inherits;
var EventEmitter = require('events').EventEmitter;

/**
 * Module exports.
 */

module.exports = Agent;

/**
 * Base `http.Agent` implementation.
 * No pooling/keep-alive is implemented by default.
 *
 * @param {Function} callback
 * @api public
 */

function Agent (callback) {
  if (!(this instanceof Agent)) return new Agent(callback);
  EventEmitter.call(this);
  if ('function' === typeof callback) {
    this.callback = callback;
  }
}
inherits(Agent, EventEmitter);

Agent.prototype.callback = function callback (req, opts, fn) {
  fn(new Error('"agent-base" has no default implementation, you must subclass and override `callback()`'));
};

/**
 * Called by node-core's "_http_client.js" module when creating
 * a new HTTP request with this Agent instance.
 *
 * @api public
 */

Agent.prototype.addRequest = function addRequest (req, host, port, localAddress) {
  var opts;
  if ('object' == typeof host) {
    // >= v0.11.x API
    opts = extend({}, req._options, host);
  } else {
    // <= v0.10.x API
    opts = extend({}, req._options, { host: host, port: port });
    if (null != localAddress) {
      opts.localAddress = localAddress;
    }
  }

  if (opts.host && opts.path) {
    // if both a `host` and `path` are specified then it's most likely the
    // result of a `url.parse()` call... we need to remove the `path` portion so
    // that `net.connect()` doesn't attempt to open that as a unix socket file.
    delete opts.path;
  }

  // set default `port` if none was explicitly specified
  if (null == opts.port) {
    opts.port = opts.secureEndpoint ? 443 : 80;
  }

  delete opts.agent;
  delete opts.hostname;
  delete opts._defaultAgent;
  delete opts.defaultPort;
  delete opts.createConnection;

  // hint to use "Connection: close"
  // XXX: non-documented `http` module API :(
  req._last = true;
  req.shouldKeepAlive = false;

  // clean up a bit of memory since we're no longer using this
  req._options = null;

  // create the `net.Socket` instance
  var sync = true;
  this.callback(req, opts, function (err, socket) {
    function emitErr () {
      req.emit('error', err);
      // For Safety. Some additional errors might fire later on
      // and we need to make sure we don't double-fire the error event.
      req._hadError = true;
    }
    if (err) {
      if (sync) {
        // need to defer the "error" event, when sync, because by now the `req`
        // instance hasn't event been passed back to the user yet...
        process.nextTick(emitErr);
      } else {
        emitErr();
      }
    } else {
      req.onSocket(socket);
    }
  });
  sync = false;
};
var url = require('url');
var http = require('http');
var https = require('https');
var semver = require('semver');
var inherits = require('util').inherits;


// we only need to patch the `http.request()` and
// `http.ClientRequest` on older versions of Node.js
if (semver.lt(process.version, '0.11.8')) {
  // subclass the native ClientRequest to include the
  // passed in `options` object.
  http.ClientRequest = (function (_ClientRequest) {
    function ClientRequest (options, cb) {
      this._options = options;
      _ClientRequest.call(this, options, cb);
    }
    inherits(ClientRequest, _ClientRequest);

    return ClientRequest;
  })(http.ClientRequest);


  // need to re-define the `request()` method, since on node v0.8/v0.10
  // the closure-local ClientRequest is used, rather than the monkey
  // patched version we have created here.
  http.request = (function (request) {
    return function (options, cb) {
      if (typeof options === 'string') {
        options = url.parse(options);
      }
      if (options.protocol && options.protocol !== 'http:') {
        throw new Error('Protocol:' + options.protocol + ' not supported.');
      }
      return new http.ClientRequest(options, cb);
    };
  })(http.request);
}


// this currently needs to be applied to all Node.js versions
// (v0.8.x, v0.10.x, v0.12.x), in order to determine if the `req`
// is an HTTP or HTTPS request. There is currently no PR attempting
// to move this property upstream.
https.request = (function (request) {
  return function (options, cb) {
    if (typeof options === 'string') {
      options = url.parse(options);
    }
    if (null == options.port) options.port = 443;
    options.secureEndpoint = true;
    return request.call(https, options, cb);
  };
})(https.request);
node_modules/aws-sdk/lib/http/node.js:35:      options.agent = this.sslAgent();
node_modules/aws-sdk/lib/http/node.js:137:  sslAgent: function sslAgent() {
node_modules/aws-sdk/lib/http/node.js:140:    if (!AWS.NodeHttpClient.sslAgent) {
node_modules/aws-sdk/lib/http/node.js:141:      AWS.NodeHttpClient.sslAgent = new https.Agent({rejectUnauthorized: true});
node_modules/aws-sdk/lib/http/node.js:142:      AWS.NodeHttpClient.sslAgent.setMaxListeners(0);
node_modules/aws-sdk/lib/http/node.js:146:      Object.defineProperty(AWS.NodeHttpClient.sslAgent, 'maxSockets', {
node_modules/aws-sdk/lib/http/node.js:158:    return AWS.NodeHttpClient.sslAgent;
var AWS = require('../core');
var Stream = AWS.util.stream.Stream;
var TransformStream = AWS.util.stream.Transform;
var ReadableStream = AWS.util.stream.Readable;
require('../http');

/**
 * @api private
 */
AWS.NodeHttpClient = AWS.util.inherit({
  handleRequest: function handleRequest(httpRequest, httpOptions, callback, errCallback) {
    var self = this;
    var endpoint = httpRequest.endpoint;
    var pathPrefix = '';
    if (!httpOptions) httpOptions = {};
    if (httpOptions.proxy) {
      pathPrefix = endpoint.protocol + '//' + endpoint.hostname;
      if (endpoint.port !== 80 && endpoint.port !== 443) {
        pathPrefix += ':' + endpoint.port;
      }
      endpoint = new AWS.Endpoint(httpOptions.proxy);
    }

    var useSSL = endpoint.protocol === 'https:';
    var http = useSSL ? require('https') : require('http');
    var options = {
      host: endpoint.hostname,
      port: endpoint.port,
      method: httpRequest.method,
      headers: httpRequest.headers,
      path: pathPrefix + httpRequest.path
    };

    if (useSSL && !httpOptions.agent) {
      options.agent = this.sslAgent();
    }

    AWS.util.update(options, httpOptions);
    delete options.proxy; // proxy isn't an HTTP option
    delete options.timeout; // timeout isn't an HTTP option

    var stream = http.request(options, function (httpResp) {
      if (stream.didCallback) return;

      callback(httpResp);
      httpResp.emit(
        'headers',
        httpResp.statusCode,
        httpResp.headers,
        httpResp.statusMessage
      );
    });
    httpRequest.stream = stream; // attach stream to httpRequest
    stream.didCallback = false;

    // connection timeout support
    if (httpOptions.connectTimeout) {
      stream.on('socket', function(socket) {
        if (socket.connecting) {
          var timeoutId = setTimeout(function connectTimeout() {
            if (stream.didCallback) return; stream.didCallback = true;

            stream.abort();
            errCallback(AWS.util.error(
              new Error('Socket timed out without establishing a connection'),
              {code: 'TimeoutError'}
            ));
          }, httpOptions.connectTimeout);
          socket.on('connect', (function(tId) {
            return function () {
              clearTimeout(tId);
            };
          })(timeoutId));
        }
      });
    }

    // timeout support
    stream.setTimeout(httpOptions.timeout || 0, function() {
      if (stream.didCallback) return; stream.didCallback = true;

      var msg = 'Connection timed out after ' + httpOptions.timeout + 'ms';
      errCallback(AWS.util.error(new Error(msg), {code: 'TimeoutError'}));
      stream.abort();
    });

    stream.on('error', function() {
      if (stream.didCallback) return; stream.didCallback = true;
      errCallback.apply(stream, arguments);
    });

    var expect = httpRequest.headers.Expect || httpRequest.headers.expect;
    if (expect === '100-continue') {
      stream.on('continue', function() {
        self.writeBody(stream, httpRequest);
      });
    } else {
      this.writeBody(stream, httpRequest);
    }

    return stream;
  },

  writeBody: function writeBody(stream, httpRequest) {
    var body = httpRequest.body;
    var totalBytes = parseInt(httpRequest.headers['Content-Length'], 10);

    if (body instanceof Stream) {
      // For progress support of streaming content -
      // pipe the data through a transform stream to emit 'sendProgress' events
      var progressStream = this.progressStream(stream, totalBytes);
      if (progressStream) {
        body.pipe(progressStream).pipe(stream);
      } else {
        body.pipe(stream);
      }
    } else if (body) {
      // The provided body is a buffer/string and is already fully available in memory -
      // For performance it's best to send it as a whole by calling stream.end(body),
      // Callers expect a 'sendProgress' event which is best emitted once
      // the http request stream has been fully written and all data flushed.
      // The use of totalBytes is important over body.length for strings where
      // length is char length and not byte length.
      stream.once('finish', function() {
        stream.emit('sendProgress', {
          loaded: totalBytes,
          total: totalBytes
        });
      });
      stream.end(body);

~~~

#### 8. bash

~~~
cat lib/plugins/aws/lib/validate.test.js; cat lib/plugins/aws/deploy/lib/extendedValidate.js lib/plugins/aws/deploy/lib/createStack.js lib/plugins/aws/package/lib/generateCoreTemplate.js; grep -rn "lib/validate'" lib/plugins/aws | grep -v test; sed -n 80,125p docs/providers/aws/guide/services.md; sed -n 60,110p docs/providers/aws/guide/deploying.md; grep -n "^#" docs/providers/aws/guide/credentials.md; sed -n 465,520p lib/plugins/aws/provider/awsProvider.test.js; cat lib/plugins/aws/package/lib/saveServiceState.js
~~~

**Result 8**

~~~
exit code 0, 0.2s
'use strict';

const expect = require('chai').expect;
const validate = require('../lib/validate');
const Serverless = require('../../../Serverless');

describe('#validate', () => {
  const serverless = new Serverless();
  const awsPlugin = {};

  beforeEach(() => {
    awsPlugin.serverless = serverless;
    awsPlugin.options = {
      stage: 'dev',
      region: 'us-east-1',
    };

    awsPlugin.serverless.config.servicePath = true;

    Object.assign(awsPlugin, validate);
  });

  describe('#validate()', () => {
    it('should succeed if inside service (servicePath defined)', () => {
      expect(() => awsPlugin.validate()).to.not.throw(Error);
    });

    it('should throw error if not inside service (servicePath not defined)', () => {
      awsPlugin.serverless.config.servicePath = false;
      expect(() => awsPlugin.validate()).to.throw(Error);
    });

    // NOTE: starting here, test order is important

    it('should default to "dev" if stage is not provided', () => {
      awsPlugin.options.stage = false;
      return awsPlugin.validate().then(() => {
        expect(awsPlugin.options.stage).to.equal('dev');
      });
    });

    it('should use the service.provider stage if present', () => {
      awsPlugin.options.stage = false;
      awsPlugin.serverless.service.provider = {
        stage: 'some-stage',
      };

      return awsPlugin.validate().then(() => {
        expect(awsPlugin.options.stage).to.equal('some-stage');
      });
    });

    it('should default to "us-east-1" region if region is not provided', () => {
      awsPlugin.options.region = false;
      return awsPlugin.validate().then(() => {
        expect(awsPlugin.options.region).to.equal('us-east-1');
      });
    });

    it('should use the service.provider region if present', () => {
      awsPlugin.options.region = false;
      awsPlugin.serverless.service.provider = {
        region: 'some-region',
      };

      return awsPlugin.validate().then(() => {
        expect(awsPlugin.options.region).to.equal('some-region');
      });
    });
  });
});
'use strict';

const path = require('path');
const BbPromise = require('bluebird');
const _ = require('lodash');
const findReferences = require('../../utils/findReferences');

module.exports = {
  extendedValidate() {
    // Restore state
    const serviceStateFileName = this.provider.naming.getServiceStateFileName();
    const serviceStateFilePath = path.join(this.serverless.config.servicePath,
      '.serverless',
      serviceStateFileName);
    if (!this.serverless.utils.fileExistsSync(serviceStateFilePath)) {
      throw new this.serverless.classes
        .Error(`No ${serviceStateFileName} file found in the package path you provided.`);
    }
    const state = this.serverless
      .utils.readFileSync(serviceStateFilePath);
    const selfReferences = findReferences(state.service, '${self:}');
    _.forEach(selfReferences, ref => _.set(state.service, ref, this.serverless.service));

    _.assign(this.serverless.service, state.service);

    this.serverless.service.package.artifactDirectoryName = state.package.artifactDirectoryName;
    // only restore the default artifact path if the user is not using a custom path
    if (!_.isEmpty(state.package.artifact) && this.serverless.service.artifact) {
      this.serverless.service.package.artifact = path
        .join(this.serverless.config.servicePath, '.serverless', state.package.artifact);
    }
    if (!_.isEmpty(this.serverless.service.functions) &&
        this.serverless.service.package.individually) {
      // artifact file validation (multiple function artifacts)
      this.serverless.service.getAllFunctions().forEach(functionName => {
        const artifactFileName = this.provider.naming.getFunctionArtifactName(functionName);
        const artifactFilePath = path.join(this.packagePath, artifactFileName);
        if (!this.serverless.utils.fileExistsSync(artifactFilePath)) {
          throw new this.serverless.classes
            .Error(`No ${artifactFileName} file found in the package path you provided.`);
        }
      });
    } else if (!_.isEmpty(this.serverless.service.functions)) {
      // artifact file validation (single service artifact)
      const artifactFileName = this.provider.naming.getServiceArtifactName();
      const artifactFilePath = path.join(this.packagePath, artifactFileName);
      if (!this.serverless.utils.fileExistsSync(artifactFilePath)) {
        throw new this.serverless.classes
          .Error(`No ${artifactFileName} file found in the package path you provided.`);
      }
    }

    return BbPromise.resolve();
  },
};
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  create() {
    // Note: using three dots instead of ellipsis to support non uni-code consoles.
    this.serverless.cli.log('Creating Stack...');
    const stackName = this.provider.naming.getStackName();

    let stackTags = { STAGE: this.options.stage };

    // Merge additional stack tags
    if (typeof this.serverless.service.provider.stackTags === 'object') {
      stackTags = _.extend(stackTags, this.serverless.service.provider.stackTags);
    }

    const params = {
      StackName: stackName,
      OnFailure: 'ROLLBACK',
      Capabilities: [
        'CAPABILITY_IAM',
        'CAPABILITY_NAMED_IAM',
      ],
      Parameters: [],
      TemplateBody: JSON.stringify(this.serverless.service.provider.coreCloudFormationTemplate),
      Tags: Object.keys(stackTags).map((key) => ({ Key: key, Value: stackTags[key] })),
    };

    if (this.serverless.service.provider.cfnRole) {
      params.RoleARN = this.serverless.service.provider.cfnRole;
    }

    return this.provider.request(
      'CloudFormation',
      'createStack',
      params,
      this.options.stage,
      this.options.region
    ).then((cfData) => this.monitorStack('create', cfData));
  },

  createStack() {
    const stackName = this.provider.naming.getStackName();
    if (/^[^a-zA-Z].+|.*
...[2061 characters omitted]...
     this.options.region
        ))
        .catch(err => {
          throw new this.serverless.classes.Error(
            `Could not locate deployment bucket. Error: ${err.message}`
          );
        })
        .then(resultParam => {
          const result = resultParam;
          if (result.LocationConstraint === '') result.LocationConstraint = 'us-east-1';
          if (result.LocationConstraint === 'EU') result.LocationConstraint = 'eu-west-1';
          if (result.LocationConstraint !== this.options.region) {
            throw new this.serverless.classes.Error(
              'Deployment bucket is not in the same region as the lambda function'
            );
          }
          this.bucketName = bucketName;
          this.serverless.service.package.deploymentBucket = bucketName;
          this.serverless.service.provider.compiledCloudFormationTemplate
            .Outputs.ServerlessDeploymentBucketName.Value = bucketName;

          delete this.serverless.service.provider.compiledCloudFormationTemplate
            .Resources.ServerlessDeploymentBucket;
        });
    }

    if (this.serverless.service.provider.deploymentBucket) {
      return BbPromise.resolve();
    }

    const coreTemplateFileName = this.provider.naming.getCoreTemplateFileName();

    const coreTemplateFilePath = path.join(this.serverless.config.servicePath,
      '.serverless',
      coreTemplateFileName);

    this.serverless.utils.writeFileSync(coreTemplateFilePath,
      this.serverless.service.provider.compiledCloudFormationTemplate);

    this.serverless.service.provider.coreCloudFormationTemplate =
      _.cloneDeep(this.serverless.service.provider.compiledCloudFormationTemplate);

    return BbPromise.resolve();
  },

};
lib/plugins/aws/metrics/awsMetrics.js:7:const validate = require('../lib/validate');
lib/plugins/aws/rollbackFunction/index.js:4:const validate = require('../lib/validate');
lib/plugins/aws/remove/index.js:4:const validate = require('../lib/validate');
lib/plugins/aws/deployFunction/index.js:6:const validate = require('../lib/validate');
lib/plugins/aws/deployList/index.js:4:const validate = require('../lib/validate');
lib/plugins/aws/package/compile/events/apiGateway/index.js:5:const validate = require('./lib/validate');
lib/plugins/aws/rollback/index.js:5:const validate = require('../lib/validate');
lib/plugins/aws/common/index.js:10:const validate = require('../lib/validate');
lib/plugins/aws/invokeLocal/index.js:6:const validate = require('../lib/validate');
lib/plugins/aws/invoke/index.js:6:const validate = require('../lib/validate');
lib/plugins/aws/logs/index.js:6:const validate = require('../lib/validate');
lib/plugins/aws/info/index.js:4:const validate = require('../lib/validate');
  - Allow events listed in the `events` section to automatically create the resources required for the event upon deployment
  - Allow flexible configuration using Serverless Variables

You can see the name of the service, the provider configuration and the first function inside the `functions` definition which points to the `handler.js` file. Any further service configuration will be done in this file.

```yml
# serverless.yml

service: users

provider:
  name: aws
  runtime: nodejs6.10
  stage: dev # Set the default stage used. Default is dev
  region: us-east-1 # Overwrite the default region used. Default is us-east-1
  profile: production # The default profile to use with this service
  memorySize: 512 # Overwrite the default memory size. Default is 1024
  deploymentBucket: com.serverless.${self:provider.region}.deploys # Overwrite the default deployment bucket
  versionFunctions: false # Optional function versioning
  stackTags: # Optional CF stack tags
   key: value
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
      Condition:
        StringEquals:
          ResourceType:
            - AWS::EC2::Instance

functions:
  usersCreate: # A Function
    handler: users.create
    events: # The Events that trigger this Function
      - http: post users/create
  usersDelete: # A Function
    handler: users.delete
    events:  # The Events that trigger this Function
      - http: delete users/delete

  ```
  serverless deploy --stage production --region eu-central-1
  ```

Check out the [deploy command docs](../cli-reference/deploy.md) for all details and options.

## Deploy Function

This deployment method does not touch your AWS CloudFormation Stack.  Instead, it simply overwrites the zip file of the current function on AWS.  This method is much faster, since it does not rely on CloudFormation.

```bash
serverless deploy function --function myFunction
```

### How It Works

* The Framework packages up the targeted AWS Lambda Function into a zip file.
* That zip file is uploaded to your S3 bucket using the same name as the previous function, which the CloudFormation stack is pointing to.

### Tips

* Use this when you are developing and want to test on AWS because it's much faster.
* During development, people will often run this command several times, as opposed to `serverless deploy` which is only run when larger infrastructure provisioning is required.

Check out the [deploy command docs](../cli-reference/deploy.md) for all details and options.

## Deploying a package

This deployment option takes a deployment directory that has already been created with `serverless package` and deploys it to the cloud provider. This allows you to easier integrate CI / CD workflows with the Serverless Framework.

```bash
serverless deploy --package path-to-package
```

### How It Works

- The argument to the `--package` flag is a directory that has been previously packaged by Serverless (with `serverless package`).
- The deploy process bypasses the package step and uses the existing package to deploy and update CloudFormation stacks.
10:### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/guide/credentials)
13:# AWS - Credentials
23:## Amazon Web Services
41:### Creating AWS Access Keys
53:### Using AWS Access Keys
57:#### Quick Setup
64:# AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY are now available for serverless to use
68:#### Using AWS Profiles
72:##### Setup with `serverless config credentials` command
84:##### Setup with the `aws-cli`
109:##### Use an existing AWS Profile
131:##### Using the `aws-profile` option
139:#### Per Stage Profiles
159:#### Profile in place with the 'invoke local' command
      serverless = new Serverless(config);
      newAwsProvider = new AwsProvider(serverless, newOptions);

      expect(newAwsProvider.getRegion()).to.equal('us-east-1');
    });
  });

  describe('#getServerlessDeploymentBucketName()', () => {
    it('should return the name of the serverless deployment bucket', () => {
      const describeStackResourcesStub = sinon
        .stub(awsProvider, 'request')
        .resolves({
          StackResourceDetail: {
            PhysicalResourceId: 'serverlessDeploymentBucketName',
          },
        });

      return awsProvider.getServerlessDeploymentBucketName()
        .then((bucketName) => {
          expect(bucketName).to.equal('serverlessDeploymentBucketName');
          expect(describeStackResourcesStub.calledOnce).to.be.equal(true);
          expect(describeStackResourcesStub.calledWithExactly(
            'CloudFormation',
            'describeStackResource',
            {
              StackName: awsProvider.naming.getStackName(),
              LogicalResourceId: awsProvider.naming.getDeploymentBucketLogicalId(),
            }
          )).to.be.equal(true);
          awsProvider.request.restore();
        });
    });

    it('should return the name of the custom deployment bucket', () => {
      awsProvider.serverless.service.provider.deploymentBucket = 'custom-bucket';

      const describeStackResourcesStub = sinon
        .stub(awsProvider, 'request')
        .resolves({
          StackResourceDetail: {
            PhysicalResourceId: 'serverlessDeploymentBucketName',
          },
        });

      return awsProvider.getServerlessDeploymentBucketName()
        .then((bucketName) => {
          expect(describeStackResourcesStub.called).to.be.equal(false);
          expect(bucketName).to.equal('custom-bucket');
          awsProvider.request.restore();
        });
    });

    describe('#getStage()', () => {
      it('should prefer options over config or provider', () => {
        const newOptions = {
          stage: 'optionsStage',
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

**Solver note**

~~~
Two things need doing: SSE settings for `deploymentBucket`, and a way to trust a custom CA, which the SDK lacks here and Node 7.2.1 can't handle via `NODE_EXTRA_CA_CERTS`. I'm writing tests first.


~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.test.js",
 "old": "      // clear env\n      delete process.env.AWS_CLIENT_TIMEOUT;\n    });\n  });\n",
 "new": "      // clear env\n      delete process.env.AWS_CLIENT_TIMEOUT;\n    });\n\n    describe('custom certificate authorities', () => {\n      const cert = (name) => `-----BEGIN CERTIFICATE-----\\n${name}\\n-----END CERTIFICATE-----`;\n      const names = ['ca', 'HTTPS_CA', 'https_ca', 'cafile', 'HTTPS_CAFILE', 'https_cafile'];\n      const proxyNames = ['proxy', 'HTTP_PROXY', 'http_proxy', 'HTTPS_PROXY', 'https_proxy'];\n      let originalEnv;\n      let originalAgent;\n\n      const getCa = () => new AwsProvider(serverless, options).sdk.config.httpOptions.ca;\n      const writeCert = (fileName, content) => {\n        const filePath = path.join(testUtils.getTmpDirPath(), fileName);\n        serverless.utils.writeFileSync(filePath, content);\n        return filePath;\n      };\n\n      beforeEach(() => {\n        originalEnv = Object.assign({}, process.env);\n        names.concat(proxyNames).forEach((name) => { delete process.env[name]; });\n        originalAgent = awsProvider.sdk.config.httpOptions.agent;\n        delete awsProvider.sdk.config.httpOptions.agent;\n        delete awsProvider.sdk.config.httpOptions.ca;\n      });\n\n      afterEach(() => {\n        names.concat(proxyNames).forEach((name) => {\n          delete process.env[name];\n          if (name in originalEnv) process.env[name] = originalEnv[name];\n        });\n        delete awsProvider.sdk.config.httpOptions.ca;\n        awsProvider.sdk.config.httpOptions.agent = originalAgent;\n      });\n\n      it('should keep the default authorities if nothing is configured', () => {\n        expect(getCa()).to.equal(undefined);\n      });\n\n      ['ca', 'HTTPS_CA', 'https_ca'].forEach((name) => {\n        it(`should use a certificate given in ${name}`, () => {\n          process.env[name] = cert('one');\n          expect(getCa()).to.deep.equal([cert('one')]);\n        });\n      });\n\n      it('should support multiple certificates and escaped newlines', () => {\n        process.env.ca = `${cert('one')},${cert('two')}`.replace(/\\n/g, '\\\\n');\n        expect(getCa()).to.deep.equal([cert('one'), cert('two')]);\n      });\n\n      ['cafile', 'HTTPS_CAFILE', 'https_cafile'].forEach((name) => {\n        it(`should use a certificate file given in ${name}`, () => {\n          process.env[name] = writeCert('ca.pem', cert('one'));\n          expect(getCa()).to.deep.equal([cert('one')]);\n        });\n      });\n\n      it('should support multiple files and bundles', () => {\n        const bundle = writeCert('bundle.pem', `${cert('one')}\\n${cert('two')}\\n`);\n        const single = writeCert('single.pem', cert('three'));\n        process.env.cafile = `${bundle}, ${single}`;\n        expect(getCa()).to.deep.equal([cert('one'), cert('two'), cert('three')]);\n      });\n\n      it('should combine ca and cafile', () => {\n        process.env.ca = cert('one');\n        process.env.cafile = writeCert('ca.pem', cert('two'));\n        expect(getCa()).to.deep.equal([cert('one'), cert('two')]);\n      });\n\n      it('should also use the certificates for the connection to a proxy', () => {\n        process.env.proxy = 'https://localhost:8080';\n        process.env.ca = cert('one');\n        expect(getCa()).to.deep.equal([cert('one')]);\n        expect(awsProvider.sdk.config.httpOptions.agent.proxy.ca).to.deep.equal([cert('one')]);\n      });\n    });\n\n    describe('deploymentBucket configuration', () => {\n      const configure = (deploymentBucket) => {\n        serverless.service.provider.deploymentBucket = deploymentBucket;\n        return new AwsProvider(serverless, options).serverless.service.provider;\n      };\n\n      it('should do nothing if not defined', () => {\n        const provider = configure(undefined);\n        expect(provider.deploymentBucket).to.equal(undefined);\n        expect(provider.deploymentBucketObject).to.equal(undefined);\n      });\n\n      it('should do nothing if the value is a string', () => {\n        const provider = configure('my-cool-bucket');\n        expect(provider.deploymentBucket).to.equal('my-cool-bucket');\n        expect(provider.deploymentBucketObject).to.equal(undefined);\n      });\n\n      it('should save a given object and use the name from it', () => {\n        const bucket = { name: 'my-cool-bucket', serverSideEncryption: 'AES256' };\n        const provider = configure(bucket);\n        expect(provider.deploymentBucket).to.equal('my-cool-bucket');\n        expect(provider.deploymentBucketObject).to.deep.equal(bucket);\n      });\n\n      it('should save a given object and unset the bucket if it has no name', () => {\n        const bucket = { serverSideEncryption: 'AES256' };\n        const provider = configure(bucket);\n        expect(provider.deploymentBucket).to.equal(null);\n        expect(provider.deploymentBucketObject).to.deep.equal(bucket);\n      });\n    });\n  });\n"
}
~~~

**Result 9**

~~~
Edited lib/plugins/aws/provider/awsProvider.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.test.js",
 "old": "const expect = require('chai').expect;\nconst proxyquire",
 "new": "const path = require('path');\nconst expect = require('chai').expect;\nconst proxyquire"
}
~~~

**Result 10**

~~~
Edited lib/plugins/aws/provider/awsProvider.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.test.js",
 "old": "        expect(awsPlugin.options.region).to.equal('some-region');\n      });\n    });\n",
 "new": "        expect(awsPlugin.options.region).to.equal('some-region');\n      });\n    });\n\n    it('should normalize a deploymentBucket object which came from a variable', () => {\n      const bucket = { name: 'my-cool-bucket', serverSideEncryption: 'AES256' };\n      awsPlugin.serverless.service.provider = { deploymentBucket: bucket };\n\n      return awsPlugin.validate().then(() => {\n        const provider = awsPlugin.serverless.service.provider;\n        expect(provider.deploymentBucket).to.equal('my-cool-bucket');\n        expect(provider.deploymentBucketObject).to.deep.equal(bucket);\n      });\n    });\n"
}
~~~

**Result 11**

~~~
Edited lib/plugins/aws/lib/validate.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/uploadArtifacts.test.js",
 "old": "  describe('#uploadFunctions()', () => {",
 "new": "  describe('server side encryption', () => {\n    const encryptionCases = [\n      [{ name: 'b' }, {}],\n      [{ serverSideEncryption: 'AES256' }, { ServerSideEncryption: 'AES256' }],\n      [\n        { serverSideEncryption: 'aws:kms', sseKMSKeyId: 'key-id' },\n        { ServerSideEncryption: 'aws:kms', SSEKMSKeyId: 'key-id' },\n      ],\n      [\n        { sseCustomerAlgorithm: 'AES256', sseCustomerKey: 'key', sseCustomerKeyMD5: 'md5' },\n        { SSECustomerAlgorithm: 'AES256', SSECustomerKey: 'key', SSECustomerKeyMD5: 'md5' },\n      ],\n    ];\n\n    encryptionCases.forEach((encryptionCase) => {\n      const config = encryptionCase[0];\n      const expected = encryptionCase[1];\n\n      it(`should apply ${JSON.stringify(config)} to all uploads`, () => {\n        const artifactFilePath = path.join(testUtils.getTmpDirPath(), 'artifact.zip');\n        serverless.utils.writeFileSync(artifactFilePath, 'artifact.zip file content');\n        awsDeploy.serverless.service.provider.compiledCloudFormationTemplate = { key: 'value' };\n        awsDeploy.serverless.service.provider.deploymentBucketObject = config;\n        const requestStub = sinon.stub(awsDeploy.provider, 'request').resolves();\n\n        return awsDeploy.uploadCloudFormationFile()\n          .then(() => awsDeploy.uploadZipFile(artifactFilePath))\n          .then(() => {\n            expect(requestStub.calledTwice).to.equal(true);\n            [\n              ['compiled-cloudformation-template.json', 'application/json'],\n              ['artifact.zip', 'application/zip'],\n            ].forEach((file, index) => {\n              const params = requestStub.args[index][2];\n              expect(params).to.deep.equal(Object.assign({\n                Bucket: 'deployment-bucket',\n                Key: `somedir/${file[0]}`,\n                Body: params.Body,\n                ContentType: file[1],\n              }, expected));\n            });\n            awsDeploy.provider.request.restore();\n          });\n      });\n    });\n  });\n\n  describe('#uploadFunctions()', () => {"
}
~~~

**Result 12**

~~~
Edited lib/plugins/aws/deploy/lib/uploadArtifacts.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
node_modules/.bin/mocha --require=sinon-bluebird -R dot lib/plugins/aws/provider/awsProvider.test.js lib/plugins/aws/lib/validate.test.js lib/plugins/aws/deploy/lib/uploadArtifacts.test.js 2>&1 | grep -vE "^\s+at " | head -120
~~~

**Result 13**

~~~
exit code 0, 1.3s


  ․․․․․․․!!!!!!!!!!․․!!․Serverless: 'Too many requests' received, sleeping 5 seconds
․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․!Serverless: Uploading CloudFormation file to S3...
․․․Serverless: Uploading CloudFormation file to S3...
․Serverless: Uploading CloudFormation file to S3...
!Serverless: Uploading CloudFormation file to S3...
!Serverless: Uploading CloudFormation file to S3...
!Serverless: Uploading artifacts...
Serverless: Uploading service .zip file to S3 (0 B)...
․Serverless: Uploading artifacts...
․Serverless: Uploading artifacts...
․Serverless: Uploading artifacts...
Serverless: Uploading service .zip file to S3 (1 KB)...
․․

  56 passing (193ms)
  16 failing

  1) AwsProvider #constructor() custom certificate authorities should use a certificate given in ca:
     AssertionError: expected undefined to deeply equal [ Array(1) ]

  2) AwsProvider #constructor() custom certificate authorities should use a certificate given in HTTPS_CA:
     AssertionError: expected undefined to deeply equal [ Array(1) ]

  3) AwsProvider #constructor() custom certificate authorities should use a certificate given in https_ca:
     AssertionError: expected undefined to deeply equal [ Array(1) ]

  4) AwsProvider #constructor() custom certificate authorities should support multiple certificates and escaped newlines:
     AssertionError: expected undefined to deeply equal [ Array(2) ]

  5) AwsProvider #constructor() custom certificate authorities should use a certificate file given in cafile:
     AssertionError: expected undefined to deeply equal [ Array(1) ]

  6) AwsProvider #constructor() custom certificate authorities should use a certificate file given in HTTPS_CAFILE:
     AssertionError: expected undefined to deeply equal [ Array(1) ]

  7) AwsProvider #constructor() custom certificate authorities should use a certificate file given in https_cafile:
     AssertionError: expected undefined to deeply equal [ Array(1) ]

  8) AwsProvider #constructor() custom certificate authorities should support multiple files and bundles:
     AssertionError: expected undefined to deeply equal [ Array(3) ]

  9) AwsProvider #constructor() custom certificate authorities should combine ca and cafile:
     AssertionError: expected undefined to deeply equal [ Array(2) ]

  10) AwsProvider #constructor() custom certificate authorities should also use the certificates for the connection to a proxy:
     AssertionError: expected undefined to deeply equal [ Array(1) ]

  11) AwsProvider #constructor() deploymentBucket configuration should save a given object and use the name from it:
     AssertionError: expected { Object (name, serverSideEncryption) } to equal 'my-cool-bucket'

  12) AwsProvider #constructor() deploymentBucket configuration should save a given object and unset the bucket if it has no name:
     AssertionError: expected { serverSideEncryption: 'AES256' } to equal null

  13) #validate #validate() should normalize a deploymentBucket object which came from a variable:
     AssertionError: expected { Object (name, serverSideEncryption) } to equal 'my-cool-bucket'

  14) uploadArtifacts server side encryption should apply {"serverSideEncryption":"AES256"} to all uploads:

      AssertionError: expected { Object (Bucket, Key, ...) } to deeply equal { Object (Bucket, Key, ...) }
      + expected - actual

         "Body": "{\"key\":\"value\"}"
         "Bucket": "deployment-bucket"
         "ContentType": "application/json"
         "Key": "somedir/compiled-cloudformation-template.json"
      +  "ServerSideEncryption": "AES256"
       }


  15) uploadArtifacts server side encryption should apply {"serverSideEncryption":"aws:kms","sseKMSKeyId":"key-id"} to all uploads:

      AssertionError: expected { Object (Bucket, Key, ...) } to deeply equal { Object (Bucket, Key, ...) }
      + expected - actual

         "Body": "{\"key\":\"value\"}"
         "Bucket": "deployment-bucket"
         "ContentType": "application/json"
         "Key": "somedir/compiled-cloudformation-template.json"
      +  "SSEKMSKeyId": "key-id"
      +  "ServerSideEncryption": "aws:kms"
       }


  16) uploadArtifacts server side encryption should apply {"sseCustomerAlgorithm":"AES256","sseCustomerKey":"key","sseCustomerKeyMD5":"md5"} to all uploads:

      AssertionError: expected { Object (Bucket, Key, ...) } to deeply equal { Object (Bucket, Key, ...) }
      + expected - actual

         "Body": "{\"key\":\"value\"}"
         "Bucket": "deployment-bucket"
         "ContentType": "application/json"
         "Key": "somedir/compiled-cloudformation-template.json"
      +  "SSECustomerAlgorithm": "AES256"
      +  "SSECustomerKey": "key"
      +  "SSECustomerKeyMD5": "md5"
       }





~~~

#### 14. bash

~~~
sed -n 1,130p node_modules/aws-sdk/lib/services/s3.js; grep -n "SSECustomer\|computeSse" -r node_modules/aws-sdk/lib/services/s3.js
~~~

**Result 14**

~~~
exit code 0, 0.1s
var AWS = require('../core');
var v4Credentials = require('../signers/v4_credentials');

// Pull in managed upload extension
require('../s3/managed_upload');

/**
 * @api private
 */
var operationsWith200StatusCodeError = {
  'completeMultipartUpload': true,
  'copyObject': true,
  'uploadPartCopy': true
};

/**
 * @api private
 */
 var regionRedirectErrorCodes = [
  'AuthorizationHeaderMalformed', // non-head operations on virtual-hosted global bucket endpoints
  'BadRequest', // head operations on virtual-hosted global bucket endpoints
  'PermanentRedirect', // non-head operations on path-style or regional endpoints
  301 // head operations on path-style or regional endpoints
 ];

AWS.util.update(AWS.S3.prototype, {
  /**
   * @api private
   */
  getSignerClass: function getSignerClass(request) {
    var defaultApiVersion = this.api.signatureVersion;
    var userDefinedVersion = this._originalConfig ? this._originalConfig.signatureVersion : null;
    var regionDefinedVersion = this.config.signatureVersion;
    var isPresigned = request ? request.isPresigned() : false;
    /*
      1) User defined version specified:
        a) always return user defined version
      2) No user defined version specified:
        a) default to lowest version the region supports
    */
    if (userDefinedVersion) {
      userDefinedVersion = userDefinedVersion === 'v2' ? 's3' : userDefinedVersion;
      return AWS.Signers.RequestSigner.getVersion(userDefinedVersion);
    }
    if (regionDefinedVersion) {
      defaultApiVersion = regionDefinedVersion;
    }

    return AWS.Signers.RequestSigner.getVersion(defaultApiVersion);
  },

  /**
   * @api private
   */
  validateService: function validateService() {
    var msg;
    var messages = [];

    // default to us-east-1 when no region is provided
    if (!this.config.region) this.config.region = 'us-east-1';

    if (!this.config.endpoint && this.config.s3BucketEndpoint) {
      messages.push('An endpoint must be provided when configuring ' +
                    '`s3BucketEndpoint` to true.');
    }
    if (messages.length === 1) {
      msg = messages[0];
    } else if (messages.length > 1) {
      msg = 'Multiple configuration errors:\n' + messages.join('\n');
    }
    if (msg) {
      throw AWS.util.error(new Error(),
        {name: 'InvalidEndpoint', message: msg});
    }
  },

  /**
   * @api private
   */
  shouldDisableBodySigning: function shouldDisableBodySigning(request) {
    var signerClass = this.getSignerClass();
    if (this.config.s3DisableBodySigning === true && signerClass === AWS.Signers.V4
        && request.httpRequest.endpoint.protocol === 'https:') {
      return true;
    }
    return false;
  },

  /**
   * @api private
   */
  setupRequestListeners: function setupRequestListeners(request) {
    request.addListener('validate', this.validateScheme);
    request.addListener('validate', this.validateBucketEndpoint);
    request.addListener('validate', this.correctBucketRegionFromCache);
    request.addListener('build', this.addContentType);
    request.addListener('build', this.populateURI);
    request.addListener('build', this.computeContentMd5);
    request.addListener('build', this.computeSseCustomerKeyMd5);
    request.addListener('afterBuild', this.addExpect100Continue);
    request.removeListener('validate',
      AWS.EventListeners.Core.VALIDATE_REGION);
    request.addListener('extractError', this.extractError);
    request.onAsync('extractError', this.requestBucketRegion);
    request.addListener('extractData', this.extractData);
    request.addListener('extractData', AWS.util.hoistPayloadMember);
    request.addListener('beforePresign', this.prepareSignedUrl);
    if (AWS.util.isBrowser()) {
      request.onAsync('retry', this.reqRegionForNetworkingError);
    }
    if (this.shouldDisableBodySigning(request))  {
      request.removeListener('afterBuild', AWS.EventListeners.Core.COMPUTE_SHA256);
      request.addListener('afterBuild', this.disableBodySigning);
    }
  },

  /**
   * @api private
   */
  validateScheme: function(req) {
    var params = req.params,
        scheme = req.httpRequest.endpoint.protocol,
        sensitive = params.SSECustomerKey || params.CopySourceSSECustomerKey;
    if (sensitive && scheme !== 'https:') {
      var msg = 'Cannot send SSE keys over HTTP. Set \'sslEnabled\'' +
        'to \'true\' in your configuration';
      throw AWS.util.error(new Error(),
        { code: 'ConfigError', message: msg });
    }
  },
99:    request.addListener('build', this.computeSseCustomerKeyMd5);
123:        sensitive = params.SSECustomerKey || params.CopySourceSSECustomerKey;
321:  computeSseCustomerKeyMd5: function computeSseCustomerKeyMd5(req) {
323:      SSECustomerKey: 'x-amz-server-side-encryption-customer-key-MD5',
324:      CopySourceSSECustomerKey: 'x-amz-copy-source-server-side-encryption-customer-key-MD5'
697:   *   URLs. Certain parameters, such as `SSECustomerKey`, `ACL`, `Expires`,

~~~

#### 15. create

~~~
{
 "path": "lib/plugins/aws/lib/normalizeDeploymentBucket.js",
 "content": "'use strict';\n\nconst _ = require('lodash');\n\n/**\n * The deploymentBucket can be configured with its name or with an object which holds the name and\n * the server-side encryption settings. Keep the object in deploymentBucketObject, so that\n * deploymentBucket is always just the name (or null if the default bucket should be used).\n * @param provider The provider configuration of the service\n */\nmodule.exports = (provider) => {\n  const deploymentBucket = _.get(provider, 'deploymentBucket');\n  if (_.isPlainObject(deploymentBucket)) {\n    _.assign(provider, {\n      deploymentBucketObject: deploymentBucket,\n      deploymentBucket: deploymentBucket.name || null,\n    });\n  }\n};\n"
}
~~~

**Result 15**

~~~
Created lib/plugins/aws/lib/normalizeDeploymentBucket.js.
~~~

#### 16. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.js",
 "old": "      || 'us-east-1';\n\n",
 "new": "      || 'us-east-1';\n\n    // variables are populated by now, so deploymentBucket might have become an object\n    normalizeDeploymentBucket(this.serverless.service.provider);\n\n"
}
~~~

**Result 16**

~~~
Edited lib/plugins/aws/lib/validate.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.js",
 "old": "const BbPromise = require('bluebird');\n",
 "new": "const BbPromise = require('bluebird');\nconst normalizeDeploymentBucket = require('./normalizeDeploymentBucket');\n"
}
~~~

**Result 17**

~~~
Edited lib/plugins/aws/lib/validate.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.js",
 "old": "    Object.assign(this.naming, naming);\n\n",
 "new": "    Object.assign(this.naming, naming);\n\n    normalizeDeploymentBucket(this.serverless.service.provider);\n\n    // Trust custom certificate authorities (Optional)\n    const caCertificates = impl.getCaCertificates();\n    if (caCertificates.length) {\n      AWS.config.httpOptions.ca = caCertificates;\n    }\n\n"
}
~~~

**Result 18**

~~~
Edited lib/plugins/aws/provider/awsProvider.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.js",
 "old": "      proxyOptions.secureEndpoint = true;\n",
 "new": "      proxyOptions.secureEndpoint = true;\n      if (caCertificates.length) {\n        proxyOptions.ca = caCertificates;\n      }\n"
}
~~~

**Result 19**

~~~
Edited lib/plugins/aws/provider/awsProvider.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.js",
 "old": "      impl.addProfileCredentials(results, profile);\n    }\n  },\n};",
 "new": "      impl.addProfileCredentials(results, profile);\n    }\n  },\n  /**\n   * Read the custom certificate authorities which are specified within the environment, either\n   * directly (ca) or as comma separated paths to PEM files (cafile)\n   * @return {string[]} One PEM encoded string per certificate\n   */\n  getCaCertificates: () => {\n    const env = process.env;\n    const ca = env.ca || env.HTTPS_CA || env.https_ca || '';\n    const caFile = env.cafile || env.HTTPS_CAFILE || env.https_cafile || '';\n\n    const caFilePaths = _.compact(caFile.split(',').map(_.trim));\n    const pem = [ca.replace(/\\\\n/g, '\\n')]\n      .concat(caFilePaths.map((filePath) => fs.readFileSync(filePath, 'utf8')))\n      .join('\\n');\n\n    // older Node.js versions only read the first certificate of a string, so split up bundles\n    return pem.match(/-----BEGIN ([A-Z0-9 ]*CERTIFICATE)-----[\\s\\S]+?-----END \\1-----/g) || [];\n  },\n};"
}
~~~

**Result 20**

~~~
Edited lib/plugins/aws/provider/awsProvider.js (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.js",
 "old": "const HttpsProxyAgent = require('https-proxy-agent');\nconst url = require('url');\nconst _ = require('lodash');\n\nconst naming = require('../lib/naming.js');\n",
 "new": "const fs = require('fs');\nconst HttpsProxyAgent = require('https-proxy-agent');\nconst url = require('url');\nconst _ = require('lodash');\n\nconst naming = require('../lib/naming.js');\nconst normalizeDeploymentBucket = require('../lib/normalizeDeploymentBucket');\n"
}
~~~

**Result 21**

~~~
Edited lib/plugins/aws/provider/awsProvider.js (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/uploadArtifacts.js",
 "old": "const path = require('path');\n\nmodule.exports = {",
 "new": "const path = require('path');\nconst _ = require('lodash');\n\n// deploymentBucket settings and the S3 parameters they are passed on as\nconst encryptionParams = {\n  serverSideEncryption: 'ServerSideEncryption',\n  sseKMSKeyId: 'SSEKMSKeyId',\n  sseCustomerAlgorithm: 'SSECustomerAlgorithm',\n  sseCustomerKey: 'SSECustomerKey',\n  sseCustomerKeyMD5: 'SSECustomerKeyMD5',\n};\n\nfunction getEncryptionParams(deploymentBucketObject) {\n  const settings = _.pickBy(_.pick(deploymentBucketObject, _.keys(encryptionParams)));\n  return _.mapKeys(settings, (value, key) => encryptionParams[key]);\n}\n\nmodule.exports = {"
}
~~~

**Result 22**

~~~
Edited lib/plugins/aws/deploy/lib/uploadArtifacts.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/uploadArtifacts.js",
 "old": "    const params = {\n      Bucket: this.bucketName,\n      Key: `${this.serverless.service.package.artifactDirectoryName}/${compiledTemplateFileName}`,\n      Body: body,\n      ContentType: 'application/json',\n    };",
 "new": "    const params = _.assign({\n      Bucket: this.bucketName,\n      Key: `${this.serverless.service.package.artifactDirectoryName}/${compiledTemplateFileName}`,\n      Body: body,\n      ContentType: 'application/json',\n    }, getEncryptionParams(this.serverless.service.provider.deploymentBucketObject));"
}
~~~

**Result 23**

~~~
Edited lib/plugins/aws/deploy/lib/uploadArtifacts.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "lib/plugins/aws/deploy/lib/uploadArtifacts.js",
 "old": "    const params = {\n      Bucket: this.bucketName,\n      Key: `${this.serverless.service.package.artifactDirectoryName}/${fileName}`,\n      Body: fs.createReadStream(artifactFilePath),\n      ContentType: 'application/zip',\n    };",
 "new": "    const params = _.assign({\n      Bucket: this.bucketName,\n      Key: `${this.serverless.service.package.artifactDirectoryName}/${fileName}`,\n      Body: fs.createReadStream(artifactFilePath),\n      ContentType: 'application/zip',\n    }, getEncryptionParams(this.serverless.service.provider.deploymentBucketObject));"
}
~~~

**Result 24**

~~~
Edited lib/plugins/aws/deploy/lib/uploadArtifacts.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "docs/providers/aws/guide/serverless.yml.md",
 "old": "  deploymentBucket: com.serverless.${self:provider.region}.deploys # Deployment bucket name. Default is generated by the framework\n",
 "new": "  deploymentBucket: # Name of an existing deployment bucket (deploymentBucket: my-bucket) or an object with the following properties\n    name: com.serverless.${self:provider.region}.deploys # Deployment bucket name. Default is generated by the framework\n    serverSideEncryption: aws:kms # Optional server-side encryption for the uploaded artifacts (AES256 or aws:kms)\n    sseKMSKeyId: arn:aws:kms:us-east-1:XXXXXX:key/some-hash # Optional KMS key which will be used with aws:kms\n"
}
~~~

**Result 25**

~~~
Edited docs/providers/aws/guide/serverless.yml.md (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "docs/providers/aws/guide/deploying.md",
 "old": "  serverless deploy --stage production --region eu-central-1\n  ```\n\nCheck out",
 "new": "  serverless deploy --stage production --region eu-central-1\n  ```\n\n* You can use an existing S3 bucket for your deployments with the `deploymentBucket` property. If the policy of this bucket requires server-side encryption, use an object to configure it:\n  ```yml\n  # serverless.yml\n\n  service: service-name\n  provider:\n    name: aws\n    deploymentBucket:\n      name: my-cool-bucket\n      serverSideEncryption: AES256 # or aws:kms, optionally together with sseKMSKeyId\n  ```\n  The settings `sseCustomerAlgorithm`, `sseCustomerKey` and `sseCustomerKeyMD5` are passed on to S3 as well. Note that AWS CloudFormation and AWS Lambda need to be able to read the uploaded files, and they can't be given a customer-provided key.\n\n* If you're behind a proxy which intercepts TLS connections, the deployment might fail with `self signed certificate in certificate chain`. See [Using custom certificate authorities](./credentials.md#using-custom-certificate-authorities) on how to trust its certificate.\n\nCheck out"
}
~~~

**Result 26**

~~~
Edited docs/providers/aws/guide/deploying.md (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "docs/providers/aws/guide/credentials.md",
 "old": "*Please, refer to the `invoke local` CLI command documentation for more details.*\n",
 "new": "*Please, refer to the `invoke local` CLI command documentation for more details.*\n\n#### Using custom certificate authorities\n\nIf your connection to AWS uses a certificate which is signed by your own certificate authority (e.g. because of a corporate proxy), requests fail with errors like `self signed certificate in certificate chain`. Use one of the following environment variables to trust this authority:\n\n- `cafile` (or `HTTPS_CAFILE`, `https_cafile`): Path to a PEM file with one or more certificates. Separate multiple paths with a comma.\n- `ca` (or `HTTPS_CA`, `https_ca`): The PEM encoded certificate(s). Newlines can be written as `\\n`.\n\n```bash\nexport HTTPS_CAFILE=/path/to/corporate-ca.pem\nserverless deploy\n```\n\nThe given certificates are used instead of the default ones.\n"
}
~~~

**Result 27**

~~~
Edited docs/providers/aws/guide/credentials.md (1 replacement(s)).
~~~

**Solver note**

~~~
Older regions like us-west-2 make this SDK sign S3 requests with SigV2, which S3 rejects for KMS uploads, so I'm adding v4 signing for `aws:kms` and then checking CA handling against real TLS servers.


~~~

#### 28. bash

~~~
grep -n "should set region for credentials\|describe('#getCredentials\|it('should get credentials" -A12 lib/plugins/aws/provider/awsProvider.test.js | head -60; grep -n '"us-\*\|signatureVersion\|us-west-2' node_modules/aws-sdk/lib/region_config_data.json
~~~

**Result 28**

~~~
exit code 0, 0.2s
309:  describe('#getCredentials()', () => {
310-    const awsStub = sinon.stub().returns();
311-    const AwsProviderProxyquired = proxyquire('./awsProvider.js', {
312-      'aws-sdk': awsStub,
313-    });
314-
315-    function replaceEnv(values) {
316-      const originals = {};
317-      for (const key of Object.keys(values)) {
318-        if (process.env[key]) {
319-          originals[key] = process.env[key];
320-        } else {
321-          originals[key] = 'undefined';
--
393:    it('should set region for credentials', () => {
394-      const credentials = newAwsProvider.getCredentials();
395-      expect(credentials.region).to.equal(newOptions.region);
396-    });
397-
398-    it('should not set credentials if credentials is an empty object', () => {
399-      serverless.service.provider.credentials = {};
400-      const credentials = newAwsProvider.getCredentials();
401-      expect(credentials).to.eql({ region: newOptions.region });
402-    });
403-
404-    it('should not set credentials if credentials has undefined values', () => {
405-      serverless.service.provider.credentials = {
--
424:    it('should get credentials from provider declared credentials', () => {
425-      serverless.service.provider.credentials = {
426-        accessKeyId: 'accessKeyId',
427-        secretAccessKey: 'secretAccessKey',
428-        sessionToken: 'sessionToken',
429-      };
430-      const credentials = newAwsProvider.getCredentials();
431-      expect(credentials.credentials).to.deep.eql(serverless.service.provider.credentials);
432-    });
433-
434-    it('should load profile credentials from AWS_SHARED_CREDENTIALS_FILE', () => {
435-      serverless.service.provider.profile = 'notDefault';
436-      const credentials = newAwsProvider.getCredentials();
--
473:    it('should get credentials from provider declared temporary profile', () => {
474-      serverless.service.provider.profile = 'notDefaultTemporary';
475-      const credentials = newAwsProvider.getCredentials();
476-      expect(credentials.credentials.profile).to.equal(serverless.service.provider.profile);
477-      expect(credentials.credentials.accessKeyId).to.equal(fakeCredentials.accessKeyId);
478-      expect(credentials.credentials.secretAccessKey).to.equal(fakeCredentials.secretAccessKey);
479-      expect(credentials.credentials.sessionToken).to.equal(fakeCredentials.sessionToken);
480-    });
481-
482:    it('should get credentials from environment declared for-all-stages credentials', () => {
483-      const testVal = {
484-        accessKeyId: 'accessKeyId',
485-        secretAccessKey: 'secretAccessKey',
486-        sessionToken: 'sessionToken',
487-      };
488-      process.env.AWS_ACCESS_KEY_ID = testVal.accessKeyId;
489-      process.env.AWS_SECRET_ACCESS_KEY = testVal.secretAccessKey;
490-      process.env.AWS_SESSION_TOKEN = testVal.sessionToken;
15:      "signatureVersion": "v2",
20:      "signatureVersion": "v3https",
30:    "us-west-2/s3": "s3dash",
38:      "signatureVersion": "s3"
42:      "signatureVersion": "v2"
46:      "signatureVersion": "v2"
60:      "signatureVersion": "s3"

~~~

#### 29. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.js",
 "old": "    result.region = this.getRegion();\n    return result;",
 "new": "    result.region = this.getRegion();\n\n    // S3 only accepts KMS encrypted objects if the request is signed with version 4\n    const encryption = _.get(this.serverless.service.provider,\n      'deploymentBucketObject.serverSideEncryption');\n    if (encryption === 'aws:kms') {\n      result.signatureVersion = 'v4';\n    }\n\n    return result;"
}
~~~

**Result 29**

~~~
Edited lib/plugins/aws/provider/awsProvider.js (1 replacement(s)).
~~~

#### 30. create

~~~
{
 "path": "/tmp/catest/run.js",
 "content": "'use strict';\nconst https = require('https'); const http = require('http'); const net = require('net');\nconst fs = require('fs');\nconst cp = require('child_process');\nconst d = '/tmp/catest/';\nif (process.argv[2] === 'client') {\n  const AwsProvider = require('/testbed/lib/plugins/aws/provider/awsProvider');\n  const Serverless = require('/testbed/lib/Serverless');\n  const s = new Serverless();\n  s.service.provider.deploymentBucket = { name: 'b', serverSideEncryption: 'aws:kms' };\n  const p = new AwsProvider(s, { region: 'us-west-2' });\n  p.sdk.config.update({ endpoint: `https://localhost:${process.argv[3]}`, s3ForcePathStyle: true, maxRetries: 0 });\n  p.request('S3', 'putObject', { Bucket: 'b', Key: 'k', Body: 'x', ServerSideEncryption: 'aws:kms' })\n    .then(() => console.log('OK'), (e) => console.log('ERR', e.message)).then(() => process.exit());\n} else {\n  const tls = { key: fs.readFileSync(`${d}srv.key`), cert: fs.readFileSync(`${d}chain.pem`) };\n  const srv = https.createServer(tls, (q, r) => {\n    console.log('  server saw', q.headers['x-amz-server-side-encryption'], (q.headers.authorization || '').slice(0, 16));\n    q.resume(); q.on('end', () => r.end());\n  });\n  const connect = (q, sock) => {\n    console.log('  via proxy');\n    const a = q.url.split(':');\n    const up = net.connect(a[1], a[0], () => { sock.write('HTTP/1.1 200 OK\\r\\n\\r\\n'); up.pipe(sock).pipe(up); });\n    up.on('error', () => {}); sock.on('error', () => {});\n  };\n  const proxy = https.createServer(tls).on('connect', connect);\n  srv.listen(0, () => proxy.listen(0, () => {\n    const run = (name, env) => new Promise((res) => {\n      cp.execFile('node', [__filename, 'client', srv.address().port], { env: Object.assign({}, process.env,\n        { AWS_ACCESS_KEY_ID: 'a', AWS_SECRET_ACCESS_KEY: 'b', NODE_NO_WARNINGS: '1' }, env) },\n        (e, out, err) => { console.log(name, '=>', out.trim(), err.trim().slice(0, 300)); res(); });\n    });\n    const px = `https://localhost:${proxy.address().port}`;\n    run('no ca', {})\n      .then(() => run('cafile', { cafile: `${d}ca.pem` }))\n      .then(() => run('ca', { HTTPS_CA: fs.readFileSync(`${d}ca.pem`, 'utf8').replace(/\\n/g, '\\\\n') }))\n      .then(() => run('proxy, no ca', { proxy: px }))\n      .then(() => run('proxy+cafile', { proxy: px, cafile: `${d}ca.pem` }))\n      .then(() => process.exit());\n  }));\n}\n"
}
~~~

**Result 30**

~~~
Created /tmp/catest/run.js.
~~~

#### 31. edit

~~~
{
 "path": "lib/plugins/aws/provider/awsProvider.test.js",
 "old": "  describe('#getServerlessDeploymentBucketName()', () => {",
 "new": "  describe('signature version', () => {\n    it('should sign with version 4 if the deployment bucket uses KMS encryption', () => {\n      serverless.service.provider.deploymentBucketObject = { serverSideEncryption: 'aws:kms' };\n      expect(awsProvider.getCredentials().signatureVersion).to.equal('v4');\n    });\n\n    it('should not set the signature version for other encryptions', () => {\n      serverless.service.provider.deploymentBucketObject = { serverSideEncryption: 'AES256' };\n      expect(awsProvider.getCredentials()).to.not.have.property('signatureVersion');\n    });\n  });\n\n  describe('#getServerlessDeploymentBucketName()', () => {"
}
~~~

**Result 31**

~~~
Edited lib/plugins/aws/provider/awsProvider.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. bash

~~~
{
 "command": "cd /tmp/catest && (openssl req -x509 -newkey rsa:2048 -nodes -keyout ca.key -out ca.pem -subj /CN=corpca -days 30\nopenssl req -newkey rsa:2048 -nodes -keyout srv.key -out srv.csr -subj /CN=localhost\necho \"subjectAltName=DNS:localhost\" > ext; openssl x509 -req -in srv.csr -CA ca.pem -CAkey ca.key -CAcreateserial -out srv.pem -days 30 -extfile ext) >/dev/null 2>&1\ncat srv.pem ca.pem > chain.pem\ncd /testbed && node /tmp/catest/run.js; rm -rf /tmp/catest\nnpx eslint lib/plugins/aws\nnode_modules/.bin/mocha '!(node_modules)/**/*.test.js' --require=sinon-bluebird -R dot --recursive 2>&1 | grep -A80 \" passing\" | grep -vE \"^\\s+at \" | head -80; git status --short",
 "timeout_s": 900
}
~~~

**Result 32**

~~~
exit code 0, 65.0s
no ca => ERR self signed certificate in certificate chain
  server saw aws:kms AWS4-HMAC-SHA256
cafile => OK
  server saw aws:kms AWS4-HMAC-SHA256
ca => OK
proxy, no ca => ERR self signed certificate in certificate chain
  via proxy
  server saw aws:kms AWS4-HMAC-SHA256
proxy+cafile => OK
(node:675) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:675) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:675) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  1064 passing (55s)
  32 failing

  1) PluginManager Plugin / CLI integration "before each" hook for "should expose a working integration between the CLI and the plugin system":
     Error: Command failed: /testbed/bin/serverless create --template aws-nodejs

  2) Utils "before each" hook:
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

  3) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  4) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  5) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  6) Create #create() should overwrite the name for the service if user passed name:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  7) Create #create() should set servicePath based on cwd:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  8) Create #create() should display ascii greeting:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  9) Create #create() should generate scaffolding for "aws-nodejs" template:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

  10) Create #create() should generate scaffolding for "aws-csharp" template:
     ServerlessError: Error unable to create a service in this directory. Please check that you have the required permissions to write to the directory

 M Dockerfile
 M docs/providers/aws/guide/credentials.md
 M docs/providers/aws/guide/deploying.md
 M docs/providers/aws/guide/serverless.yml.md
 M lib/plugins/aws/deploy/lib/uploadArtifacts.js
 M lib/plugins/aws/deploy/lib/uploadArtifacts.test.js
 M lib/plugins/aws/lib/validate.js
 M lib/plugins/aws/lib/validate.test.js
 M lib/plugins/aws/provider/awsProvider.js
 M lib/plugins/aws/provider/awsProvider.test.js
 M package-lock.json
?? lib/plugins/aws/lib/normalizeDeploymentBucket.js

~~~

**Assistant**

~~~
The issue's exact error now reproduces without a CA configured, and it goes away with one, both directly and through a proxy. Next I'll check whether the 32 failures existed before my change.
~~~

#### 33. bash

~~~
{
 "command": "rm -rf /tmp/base && mkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base && cp -r node_modules /tmp/base/node_modules\nrun() { node_modules/.bin/mocha '!(node_modules)/**/*.test.js' --require=sinon-bluebird -R dot --recursive 2>&1 | grep -A9999 \" passing\" | grep -E \"passing|failing|^  +[0-9]+\\) \" | sed -E 's/^ +[0-9]+\\) //' ; }\nrun > /tmp/new.txt; (cd /tmp/base && run > /tmp/old.txt); diff /tmp/old.txt /tmp/new.txt; head -3 /tmp/old.txt; rm -rf /tmp/base\ngit diff lib/plugins/aws/provider/awsProvider.js",
 "timeout_s": 900
}
~~~

**Result 33**

~~~
exit code 0, 140.7s
1c1
<   1042 passing (1m)
---
>   1064 passing (1m)
  1042 passing (1m)
  32 failing
PluginManager Plugin / CLI integration "before each" hook for "should expose a working integration between the CLI and the plugin system":
diff --git a/lib/plugins/aws/provider/awsProvider.js b/lib/plugins/aws/provider/awsProvider.js
index 3d0f48ce..7d4ac8ef 100644
--- a/lib/plugins/aws/provider/awsProvider.js
+++ b/lib/plugins/aws/provider/awsProvider.js
@@ -2,11 +2,13 @@

 const AWS = require('aws-sdk');
 const BbPromise = require('bluebird');
+const fs = require('fs');
 const HttpsProxyAgent = require('https-proxy-agent');
 const url = require('url');
 const _ = require('lodash');

 const naming = require('../lib/naming.js');
+const normalizeDeploymentBucket = require('../lib/normalizeDeploymentBucket');

 const constants = {
   providerName: 'aws',
@@ -85,6 +87,24 @@ const impl = {
       impl.addProfileCredentials(results, profile);
     }
   },
+  /**
+   * Read the custom certificate authorities which are specified within the environment, either
+   * directly (ca) or as comma separated paths to PEM files (cafile)
+   * @return {string[]} One PEM encoded string per certificate
+   */
+  getCaCertificates: () => {
+    const env = process.env;
+    const ca = env.ca || env.HTTPS_CA || env.https_ca || '';
+    const caFile = env.cafile || env.HTTPS_CAFILE || env.https_cafile || '';
+
+    const caFilePaths = _.compact(caFile.split(',').map(_.trim));
+    const pem = [ca.replace(/\\n/g, '\n')]
+      .concat(caFilePaths.map((filePath) => fs.readFileSync(filePath, 'utf8')))
+      .join('\n');
+
+    // older Node.js versions only read the first certificate of a string, so split up bundles
+    return pem.match(/-----BEGIN ([A-Z0-9 ]*CERTIFICATE)-----[\s\S]+?-----END \1-----/g) || [];
+  },
 };

 class AwsProvider {
@@ -102,6 +122,14 @@ class AwsProvider {

     Object.assign(this.naming, naming);

+    normalizeDeploymentBucket(this.serverless.service.provider);
+
+    // Trust custom certificate authorities (Optional)
+    const caCertificates = impl.getCaCertificates();
+    if (caCertificates.length) {
+      AWS.config.httpOptions.ca = caCertificates;
+    }
+
     // Use HTTPS Proxy (Optional)
     const proxy = process.env.proxy
       || process.env.HTTP_PROXY
@@ -112,6 +140,9 @@ class AwsProvider {
     if (proxy) {
       const proxyOptions = url.parse(proxy);
       proxyOptions.secureEndpoint = true;
+      if (caCertificates.length) {
+        proxyOptions.ca = caCertificates;
+      }
       AWS.config.httpOptions.agent = new HttpsProxyAgent(proxyOptions);
     }

@@ -194,6 +225,14 @@ class AwsProvider {
     impl.addEnvironmentProfile(result, `AWS_${stageUpper}`);

     result.region = this.getRegion();
+
+    // S3 only accepts KMS encrypted objects if the request is signed with version 4
+    const encryption = _.get(this.serverless.service.provider,
+      'deploymentBucketObject.serverSideEncryption');
+    if (encryption === 'aws:kms') {
+      result.signatureVersion = 'v4';
+    }
+
     return result;
   }


~~~

**Assistant**

~~~
Deploying to a pre-existing bucket now works in both situations the issue describes: a self-signed certificate in the chain, and a bucket that requires server-side encryption (SSE). I had no network, so I haven't run it against real AWS.

**Certificate error**
- There was no way to make Serverless trust a company's own certificate authority.
- You can now point `cafile` (or `HTTPS_CAFILE`) at one or more PEM files, or put the certificate itself in `ca` (or `HTTPS_CA`).
- I reproduced the exact error from the issue with a local TLS server. With the certificate configured, the upload succeeded both directly and through a proxy.
- These certificates replace the default ones rather than adding to them, which I noted in the docs.

**Encryption**
- `deploymentBucket` still accepts a plain name, and now also an object:
  ```yml
  deploymentBucket:
    name: my-cool-bucket
    serverSideEncryption: AES256   # or aws:kms, optionally with sseKMSKeyId
  ```
- The settings apply to both the CloudFormation template and the zip uploads.
- If you leave out `name`, the bucket Serverless creates is used, and uploads to it are still encrypted.
- With `aws:kms`, requests are now signed with Signature Version 4. S3 requires that for KMS, and this SDK doesn't use it by default in older regions such as `us-west-2`.

**Customer-provided keys:** `sseCustomerAlgorithm`, `sseCustomerKey` and `sseCustomerKeyMD5` are also passed to S3. A deploy using them will probably still fail, because CloudFormation and Lambda can't be given the key to read the files. The docs say so.

**Tests:** I added 22 passing tests, and lint is clean on the AWS plugin code. The full suite has 32 failures, and the same 32 fail without my change.

The main changes are in `awsProvider.js`, `uploadArtifacts.js`, `validate.js` and the new `normalizeDeploymentBucket.js`. I also updated the AWS guides for credentials, deploying and `serverless.yml`.
~~~

Session completed.
