# serverless__serverless-6447

Local evaluation result: resolved.

Submitted patch SHA-256: `d81e21fa7007fbdecae25c3239eaee116698184bbf4a03e199b54d56839fb8fc`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short; cat lib/plugins/aws/lib/validate.js lib/plugins/aws/lib/validate.test.js; git log --oneline -8 -- lib/plugins/aws/lib/validate.js; grep -rn "validate" lib/plugins/aws --include=*.js -l | grep -v test; grep -n '"test\|"lint\|mocha' package.json
~~~

#### 2. bash

~~~
git log -3 -p -- lib/plugins/aws/lib/validate.js; grep -rn "getCredentials\|getAccountId\|getAccountInfo\|provider.request(" lib --include=*.js | grep -v test.js
~~~

**Result 1**

~~~
exit code 0, 0.6s
866cc82cb PLAT-1390 - check for cached creds in interactive setupAws (#6440)
30b9395d3 PLAT-1390 - check for cached creds in interactive setupAws
b6bfe1979 Merge pull request #6435 from luanmuniz/patch-1
88dfe9326 Add note for supported version of existing bucket feature
15ff4cb04 Fix #6414 by checking for ec2 metadata (#6427)
 M Dockerfile
'use strict';

const BbPromise = require('bluebird');
const chalk = require('chalk');
const userStats = require('../../../utils/userStats');

module.exports = {
  validate() {
    if (!this.serverless.config.servicePath) {
      const error = new this.serverless.classes.Error(
        'This command can only be run inside a service directory'
      );
      return BbPromise.reject(error);
    }

    this.options.stage = this.provider.getStage();
    this.options.region = this.provider.getRegion();
    const creds = Object.assign({}, this.provider.getCredentials());
    delete creds.region;
    delete creds.signatureVersion;
    if (
      Object.keys(creds).length === 0 &&
      !process.env.ECS_CONTAINER_METADATA_FILE &&
      !process.env.AWS_CONTAINER_CREDENTIALS_RELATIVE_URI &&
      !process.env.AWS_CONTAINER_CREDENTIALS_FULL_URI
    ) {
      // first check if the EC2 Metadata Service has creds before throwing error
      const metadataService = new this.provider.sdk.MetadataService({
        httpOptions: { timeout: 100, connectTimeout: 100 }, // .1 second timeout
        maxRetries: 0, // retry 0 times
      });
      return new BbPromise((resolve, reject) =>
        metadataService.request('/', (err, data) => {
          return err ? reject(err) : resolve(data);
        })
      )
        .catch(() => null)
        .then(identity => {
          if (!identity) {
            const message = [
              'AWS provider credentials not found.',
              ' Learn how to set up AWS provider credentials',
              ` in our docs here: <${chalk.green('http://slss.io/aws-creds-setup')}>.`,
            ].join('');
            userStats.track('user_awsCredentialsNotFound');
            throw new this.serverless.classes.Error(message);
          }
        });
    }
    return BbPromise.resolve();
  },
};
'use strict';

const chai = require('chai');
const AwsProvider = require('../provider/awsProvider');
const validate = require('../lib/validate');
const Serverless = require('../../../Serverless');

chai.use(require('chai-as-promised'));

const expect = chai.expect;

class MetadataService {
  request(error) {
    error('error');
  }
}

describe('#validate', () => {
  const serverless = new Serverless();
  let provider;
  const awsPlugin = {};

  beforeEach(() => {
    awsPlugin.options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    provider = new AwsProvider(serverless, awsPlugin.options);
    provider.cachedCredentials = { accessKeyId: 'foo', secretAccessKey: 'bar' };
    awsPlugin.provider = provider;
    awsPlugin.provider.sdk = { MetadataService };
    awsPlugin.serverless = serverless;
    awsPlugin.serverless.setProvider('aws', provider);

    awsPlugin.serverless.config.servicePath = true;

    Object.assign(awsPlugin, validate);
  });

  describe('#validate()', () => {
    it('should succeed if inside service (servicePath defined)', () =>
      expect(awsPlugin.validate()).to.be.fulfilled);

    it('should throw error if not inside service (servicePath not defined)', () => {
      awsPlugin.serverless.config.servicePath = false;
      return expect(awsPlugin.validate()).to.be.rejected;
    });

    // NOTE: starting here, test order is important

    it('should default to "dev" if stage is not provided', () => {
      awsPlugin.options.stage = false;
      return expect(awsPlugin.validate()).to.be.fulfilled.then(() => {
        expect(awsPlugin.provider.getStage()).to.equal('dev');
      });
    });

    it('should use the service.provider stage if present', () => {
      awsPlugin.options.stage = false;
      awsPlugin.serverless.service.provider = {
        stage: 'some-stage',
      };

      return expect(awsPlugin.validate()).to.be.fulfilled.then(() => {
        expect(awsPlugin.provider.getStage()).to.equal('some-stage');
      });
    });

    it('should default to "us-east-1" region if region is not provided', () => {
      awsPlugin.options.region = false;
      return expect(awsPlugin.validate()).to.be.fulfilled.then(() => {
        expect(awsPlugin.options.region).to.equal('us-east-1');
      });
    });

    it('should use the service.provider region if present', () => {
      awsPlugin.options.region = false;
      awsPlugin.serverless.service.provider = {
        region: 'some-region',
      };

      return expect(awsPlugin.validate()).to.be.fulfilled.then(() => {
        expect(awsPlugin.options.region).to.equal('some-region');
      });
    });

    it('should check the metadata service and throw an error if no creds and no metadata response', () => {
      awsPlugin.options.region = false;
      awsPlugin.serverless.service.provider = {
        region: 'some-region',
      };
      provider.cachedCredentials = {};

      return expect(awsPlugin.validate()).to.be.rejected.then(() => {
        expect(awsPlugin.options.region).to.equal('some-region');
      });
    });
  });
});
9766aa543 use slss.io
1a49b142d oops, pushed over @pmuens change to bbpromise
efec8fc55 test covg
868016336 node 6 support
e2e9a77c4 alternative approach to creds fail fast taht includes metadata check
4944f471b Prettify
25ca3bb84 Setup Travis to work with Windows / Remove AppVeyor
bf8d57fa9 Improve Stage and Region Usage
lib/plugins/aws/metrics/awsMetrics.js
lib/plugins/aws/rollbackFunction/index.js
lib/plugins/aws/remove/index.js
lib/plugins/aws/deployFunction/index.js
lib/plugins/aws/deployList/index.js
lib/plugins/aws/package/index.js
lib/plugins/aws/package/lib/generateCoreTemplate.js
lib/plugins/aws/package/lib/mergeIamTemplates.js
lib/plugins/aws/package/compile/events/schedule/index.js
lib/plugins/aws/package/compile/events/alb/index.js
lib/plugins/aws/package/compile/events/alb/lib/validate.js
lib/plugins/aws/package/compile/events/alb/lib/permissions.js
lib/plugins/aws/package/compile/events/alb/lib/targetGroups.js
lib/plugins/aws/package/compile/events/alb/lib/listenerRules.js
lib/plugins/aws/package/compile/events/stream/index.js
lib/plugins/aws/package/compile/events/sqs/index.js
lib/plugins/aws/package/compile/events/apiGateway/index.js
lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
lib/plugins/aws/package/compile/events/apiGateway/lib/apiKeys.js
lib/plugins/aws/package/compile/events/apiGateway/lib/resources.js
lib/plugins/aws/package/compile/events/apiGateway/lib/usagePlanKeys.js
lib/plugins/aws/package/compile/events/apiGateway/lib/cors.js
lib/plugins/aws/package/compile/events/apiGateway/lib/authorizers.js
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js
lib/plugins/aws/package/compile/events/websockets/index.js
lib/plugins/aws/package/compile/events/websockets/lib/validate.js
lib/plugins/aws/package/compile/events/websockets/lib/integrations.js
lib/plugins/aws/package/compile/events/websockets/lib/deployment.js
lib/plugins/aws/package/compile/events/websockets/lib/permissions.js
lib/plugins/aws/package/compile/events/websockets/lib/routes.js
lib/plugins/aws/package/compile/events/websockets/lib/authorizers.js
lib/plugins/aws/rollback/index.js
lib/plugins/aws/provider/awsProvider.js
lib/plugins/aws/lib/validate.js
lib/plugins/aws/lib/validateS3BucketName.js
lib/plugins/aws/common/index.js
lib/plugins/aws/invokeLocal/index.js
lib/plugins/aws/deploy/index.js
lib/plugins/aws/deploy/lib/validateTemplate.js
lib/plugins/aws/invoke/index.js
lib/plugins/aws/logs/index.js
lib/plugins/aws/info/index.js
lib/plugins/aws/configCredentials/awsConfigCredentials.js
54:    "test": "mocha \"!(node_modules)/**/*.test.js\"",
55:    "test-ci": "npm run prettier-check-updated && npm run lint-updated && npm run test-isolated",
56:    "test-isolated": "node scripts/test-isolated.js",
58:    "lint": "eslint . --cache",
59:    "lint:fix": "npm run lint -- --fix",
60:    "lint-updated": "pipe-git-updated --ext=js -- eslint --cache",
78:  "mocha": {
79:    "reporter": "tests/mocha-reporter",
86:    "testEnvironment": "node",
87:    "testRegex": "(\\.|/)(tests)\\.js$",
88:    "testRunner": "jest-circus/runner",
103:    "mocha": "^6.2.0",
104:    "mocha-lcov-reporter": "^1.3.0",

~~~

**Result 2**

~~~
exit code 0, 0.3s
commit 9766aa543d170396dd65360102fec871781ee977
Author: [author removed]
Date:   Tue Jul 23 12:52:48 2019 -0400

    use slss.io

diff --git a/lib/plugins/aws/lib/validate.js b/lib/plugins/aws/lib/validate.js
index a21c57eec..a4be8a5f0 100644
--- a/lib/plugins/aws/lib/validate.js
+++ b/lib/plugins/aws/lib/validate.js
@@ -40,7 +40,7 @@ module.exports = {
             const message = [
               'AWS provider credentials not found.',
               ' Learn how to set up AWS provider credentials',
-              ` in our docs here: <${chalk.green('http://bit.ly/aws-creds-setup')}>.`,
+              ` in our docs here: <${chalk.green('http://slss.io/aws-creds-setup')}>.`,
             ].join('');
             userStats.track('user_awsCredentialsNotFound');
             throw new this.serverless.classes.Error(message);

commit 1a49b142d7df48e7aab2e6c65799f881b57f6500
Author: [author removed]
Date:   Tue Jul 23 12:50:03 2019 -0400

    oops, pushed over @pmuens change to bbpromise

diff --git a/lib/plugins/aws/lib/validate.js b/lib/plugins/aws/lib/validate.js
index 6604d3880..a21c57eec 100644
--- a/lib/plugins/aws/lib/validate.js
+++ b/lib/plugins/aws/lib/validate.js
@@ -10,7 +10,7 @@ module.exports = {
       const error = new this.serverless.classes.Error(
         'This command can only be run inside a service directory'
       );
-      return Promise.reject(error);
+      return BbPromise.reject(error);
     }

     this.options.stage = this.provider.getStage();
@@ -47,6 +47,6 @@ module.exports = {
           }
         });
     }
-    return Promise.resolve();
+    return BbPromise.resolve();
   },
 };

commit efec8fc550406ec25de6a504704cc1f4311f5557
Author: [author removed]
Date:   Tue Jul 23 12:46:54 2019 -0400

    test covg

diff --git a/lib/plugins/aws/lib/validate.js b/lib/plugins/aws/lib/validate.js
index 94fd23374..6604d3880 100644
--- a/lib/plugins/aws/lib/validate.js
+++ b/lib/plugins/aws/lib/validate.js
@@ -1,6 +1,5 @@
 'use strict';

-const AWS = require('aws-sdk');
 const BbPromise = require('bluebird');
 const chalk = require('chalk');
 const userStats = require('../../../utils/userStats');
@@ -26,7 +25,7 @@ module.exports = {
       !process.env.AWS_CONTAINER_CREDENTIALS_FULL_URI
     ) {
       // first check if the EC2 Metadata Service has creds before throwing error
-      const metadataService = new AWS.MetadataService({
+      const metadataService = new this.provider.sdk.MetadataService({
         httpOptions: { timeout: 100, connectTimeout: 100 }, // .1 second timeout
         maxRetries: 0, // retry 0 times
       });
lib/plugins/aws/metrics/awsMetrics.js:90:        this.provider.request('CloudWatch', 'getMetricStatistics', params);
lib/plugins/aws/rollbackFunction/index.js:107:    return this.provider.request('Lambda', 'updateFunctionCode', params).then(() => {
lib/plugins/aws/remove/lib/stack.js:21:    return this.provider.request('CloudFormation', 'deleteStack', params).then(() => cfData);
lib/plugins/aws/remove/lib/bucket.js:38:      return this.provider.request('S3', 'deleteObjects', {
lib/plugins/aws/deployFunction/index.js:88:          .getAccountInfo()
lib/plugins/aws/deployFunction/index.js:105:    return this.provider.request('Lambda', 'updateFunctionConfiguration', params).then(() => {
lib/plugins/aws/deployFunction/index.js:255:    return this.provider.request('Lambda', 'updateFunctionCode', params).then(() => {
lib/plugins/aws/deployList/index.js:80:      return this.provider.request('Lambda', 'getFunction', params);
lib/plugins/aws/deployList/index.js:85:    return this.provider.request('Lambda', 'listVersionsByFunction', params).then(response => {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/disassociateUsagePlan.js:14:        this.provider.request('CloudFormation', 'describeStackResource', {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/disassociateUsagePlan.js:18:        this.provider.request('APIGateway', 'getUsagePlans', {}),
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/disassociateUsagePlan.js:33:                  this.provider.request('APIGateway', 'updateUsagePlan', {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:81:  return this.provider.getAccountId().then(id => (this.accountId = id));
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:94:      this.provider.request('APIGateway', 'getRestApis', { position, limit: 500 }).then(result => {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:152:    return this.provider.request('APIGateway', 'createStage', {
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:243:    this.provider.request('APIGateway', 'tagResource', tagResourceParam)
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:250:    this.provider.request('APIGateway', 'untagResource', untagResourceParam)
lib/plugins/aws/package/compile/events/apiGateway/lib/hack/updateStage.js:260:    return this.provider.request('APIGateway', 'updateStage', {
lib/plugins/aws/provider/awsProvider.js:226:    const credentials = Object.assign({}, that.getCredentials());
lib/plugins/aws/provider/awsProvider.js:266:      this.serverless.cli.log('WARNING: Inappropriate call of provider.request()');
lib/plugins/aws/provider/awsProvider.js:342:  getCredentials() {
lib/plugins/aws/provider/awsProvider.js:489:  getAccountId() {
lib/plugins/aws/provider/awsProvider.js:490:    return this.getAccountInfo().then(result => result.accountId);
lib/plugins/aws/provider/awsProvider.js:493:  getAccountInfo() {
lib/plugins/aws/lib/validate.js:18:    const creds = Object.assign({}, this.provider.getCredentials());
lib/plugins/aws/deploy/lib/uploadArtifacts.js:48:    return this.provider.request('S3', 'upload', params);
lib/plugins/aws/deploy/lib/uploadArtifacts.js:76:    return this.provider.request('S3', 'upload', params);
lib/plugins/aws/deploy/lib/validateTemplate.js:15:    return this.provider.request('CloudFormation', 'validateTemplate', params).catch(error => {
lib/plugins/aws/deploy/lib/checkForChanges.js:84:        this.provider.request('S3', 'headObject', {
lib/plugins/aws/deploy/lib/checkForChanges.js:154:    return this.provider.getAccountId().then(accountId =>
lib/plugins/aws/deploy/lib/cleanupS3Bucket.js:38:      return this.provider.request('S3', 'deleteObjects', {
lib/plugins/aws/deploy/lib/existsDeploymentBucket.js:9:        this.provider.request('S3', 'getBucketLocation', {
lib/plugins/aws/invoke/index.js:80:    return this.provider.request('Lambda', 'invoke', params);
lib/plugins/aws/logs/index.js:46:    return this.provider.request('CloudWatchLogs', 'describeLogStreams', params).then(reply => {
lib/plugins/aws/logs/index.js:100:    return this.provider.request('CloudWatchLogs', 'filterLogEvents', params).then(results => {
lib/plugins/aws/info/getApiKeyValues.js:39:              this.provider.request('APIGateway', 'getApiKey', {

~~~

#### 3. bash

~~~
grep -rnE "(this|plugin)\.validate\b|\.bind\(this\)\.then\(this\.validate|aws:common:validate" lib --include=*.js; cat lib/plugins/aws/package/index.js lib/plugins/aws/common/index.js lib/plugins/aws/deploy/index.js lib/plugins/aws/invokeLocal/index.js | head -420; cat lib/Serverless.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
lib/plugins/aws/metrics/awsMetrics.js:27:    this.validate();
lib/plugins/aws/rollbackFunction/index.js:49:          .then(this.validate)
lib/plugins/aws/remove/index.js:20:          .then(this.validate)
lib/plugins/aws/deployFunction/index.js:29:          .then(this.validate)
lib/plugins/aws/deployList/index.js:18:      'before:deploy:list:log': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/deployList/index.js:19:      'before:deploy:list:functions:log': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/package/index.js:55:          .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
lib/plugins/aws/package/index.test.js:112:      const spawnAwsCommonValidateStub = spawnStub.withArgs('aws:common:validate').resolves();
lib/plugins/aws/package/compile/events/alb/index.js:21:          this.validated = this.validate();
lib/plugins/aws/package/compile/events/apiGateway/index.js:53:        this.validated = this.validate();
lib/plugins/aws/package/compile/events/websockets/index.js:34:        this.validated = this.validate();
lib/plugins/aws/rollback/index.js:20:      'before:rollback:initialize': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/common/index.js:49:      'aws:common:validate:validate': () => BbPromise.bind(this).then(this.validate),
lib/plugins/aws/common/index.test.js:33:    describe('aws:common:validate:validate', () => {
lib/plugins/aws/common/index.test.js:37:        return awsCommon.hooks['aws:common:validate:validate']().then(() => {
lib/plugins/aws/common/index.test.js:81:    describe('aws:common:validate', () => {
lib/plugins/aws/invokeLocal/index.js:61:    return this.validate().then(() => {
lib/plugins/aws/deploy/index.js:69:          .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
lib/plugins/aws/deploy/index.js:119:          return BbPromise.bind(this).then(this.validateTemplate);
lib/plugins/aws/deploy/index.test.js:114:        spawnAwsCommonValidateStub = spawnStub.withArgs('aws:common:validate').resolves();
lib/plugins/aws/invoke/index.js:28:    return this.validate().then(() => {
lib/plugins/aws/logs/index.js:27:    this.validate();
lib/plugins/aws/info/index.js:48:      'aws:info:validate': () => BbPromise.bind(this).then(this.validate),
lib/plugins/config/config.js:39:      'before:config:credentials:config': () => BbPromise.bind(this).then(this.validate),
lib/plugins/plugin/uninstall/uninstall.js:50:      .then(this.validate)
lib/plugins/plugin/install/install.js:57:      .then(this.validate)
'use strict';

const BbPromise = require('bluebird');
const path = require('path');
const mergeCustomProviderResources = require('./lib/mergeCustomProviderResources');
const generateArtifactDirectoryName = require('./lib/generateArtifactDirectoryName');
const generateCoreTemplate = require('./lib/generateCoreTemplate');
const saveServiceState = require('./lib/saveServiceState');
const saveCompiledTemplate = require('./lib/saveCompiledTemplate');
const mergeIamTemplates = require('./lib/mergeIamTemplates');

class AwsPackage {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.servicePath = this.serverless.config.servicePath || '';
    this.packagePath =
      this.options.package ||
      this.serverless.service.package.path ||
      path.join(this.servicePath || '.', '.serverless');
    this.provider = this.serverless.getProvider('aws');

    Object.assign(
      this,
      generateCoreTemplate,
      mergeIamTemplates,
      generateArtifactDirectoryName,
      mergeCustomProviderResources,
      saveServiceState,
      saveCompiledTemplate
    );

    // Define inner lifecycles
    this.commands = {
      aws: {
        type: 'entrypoint',
        commands: {
          package: {
            commands: {
              finalize: {
                lifecycleEvents: ['mergeCustomProviderResources', 'saveServiceState'],
              },
            },
          },
        },
      },
    };

    this.hooks = {
      /**
       * Outer lifecycle hooks
       */
      'package:cleanup': () =>
        BbPromise.bind(this)
          .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
          .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')),

      'package:initialize': () => BbPromise.bind(this).then(this.generateCoreTemplate),

      'package:setupProviderConfiguration': () => BbPromise.bind(this).then(this.mergeIamTemplates),

      'before:package:compileFunctions': () =>
        BbPromise.bind(this).then(this.generateArtifactDirectoryName),

      'before:package:compileLayers': () =>
        BbPromise.bind(this).then(this.generateArtifactDirectoryName),

      'package:finalize': () =>
        BbPromise.bind(this).then(() =>
          this.serverless.pluginManager.spawn('aws:package:finalize')
        ),

      /**
       * Inner lifecycle hooks
       */

      // Package finalize inner lifecycle
      'aws:package:finalize:mergeCustomProviderResources': () =>
        BbPromise.bind(this).then(this.mergeCustomProviderResources),

      'aws:package:finalize:saveServiceState': () =>
        BbPromise.bind(this)
          .then(this.saveCompiledTemplate)
          .then(this.saveServiceState)
          .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToPackage')),
    };
  }
}

module.exports = AwsPackage;
'use strict';

/*
 * Provide common lifecycle events for the AWS provider that can be invoked
 * and spawned from other AWS plugins. This makes it easy to hook lifecycle
 * events in
 */

const BbPromise = require('bluebird');
const validate = require('../lib/validate');
const cleanupTempDir = require('./lib/cleanupTempDir');
const artifacts = require('./lib/artifacts');

class AwsCommon {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options;
    this.provider = this.serverless.getProvider('aws');

    Objec
...[4434 characters omitted]...
),

      'aws:deploy:deploy:checkForChanges': () =>
        BbPromise.bind(this)
          .then(this.setBucketName)
          .then(this.checkForChanges),

      'aws:deploy:deploy:uploadArtifacts': () =>
        BbPromise.bind(this).then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.uploadArtifacts);
        }),

      'aws:deploy:deploy:validateTemplate': () =>
        BbPromise.bind(this).then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.validateTemplate);
        }),

      'aws:deploy:deploy:updateStack': () =>
        BbPromise.bind(this).then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.updateStack);
        }),

      // Deploy finalize inner lifecycle
      'aws:deploy:finalize:cleanup': () =>
        BbPromise.bind(this)
          .then(() => {
            if (this.options.noDeploy || this.serverless.service.provider.shouldNotDeploy) {
              return BbPromise.resolve();
            }
            return this.cleanupS3Bucket();
          })
          .then(() => {
            if (this.options.package || this.serverless.service.package.path) {
              return BbPromise.bind(this).then(() =>
                this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')
              );
            }
            return BbPromise.resolve();
          }),
    };
  }
}

module.exports = AwsDeploy;
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');
const os = require('os');
const fs = BbPromise.promisifyAll(require('fs'));
const fse = require('fs-extra');
const path = require('path');
const validate = require('../lib/validate');
const chalk = require('chalk');
const stdin = require('get-stdin');
const spawn = require('child_process').spawn;
const inspect = require('util').inspect;
const download = require('download');
const mkdirp = require('mkdirp');
const cachedir = require('cachedir');
const jszip = require('jszip');

const cachePath = path.join(cachedir('serverless'), 'invokeLocal');

class AwsInvokeLocal {
  constructor(serverless, options) {
    this.serverless = serverless;
    this.options = options || {};
    this.provider = this.serverless.getProvider('aws');

    Object.assign(this, validate);

    this.hooks = {
      'before:invoke:local:loadEnvVars': () =>
        BbPromise.bind(this)
          .then(this.extendedValidate)
          .then(this.loadEnvVars),
      'invoke:local:invoke': () => BbPromise.bind(this).then(this.invokeLocal),
    };
  }

  getRuntime() {
    return (
      this.options.functionObj.runtime || this.serverless.service.provider.runtime || 'nodejs10.x'
    );
  }

  validateFile(filePath, key) {
    const absolutePath = path.isAbsolute(filePath)
      ? filePath
      : path.join(this.serverless.config.servicePath, filePath);
    if (!this.serverless.utils.fileExistsSync(absolutePath)) {
      throw new this.serverless.classes.Error('The file you provided does not exist.');
    }

    if (absolutePath.endsWith('.js')) {
      // to support js - export as an input data
      this.options[key] = require(absolutePath); // eslint-disable-line global-require
    } else {
      this.options[key] = this.serverless.utils.readFileSync(absolutePath);
    }
  }

  extendedValidate() {
    return this.validate().then(() => {
      // validate function exists in service
      this.options.functionObj = this.serverless.service.getFunction(this.options.function);
      this.options.data = this.options.data || '';

      return new BbPromise(resolve => {
        if (this.options.contextPath) {
          this.validateFile(this.options.contextPath, 'context');
        }

        if (this.options.data) {
          return resolve();
        } else if (this.options.path) {
          this.validateFile(this.options.path, 'data');
          return resolve();
        }

        return stdin()
          .then(input => {
            this.options.data = input;
            return resolve();
          })
          .catch(() => resolve());
      }).then(() => {
        try {
          // unless asked to preserve raw input, attempt to parse any provided objects
          if (!this.options.raw) {
            if (this.options.data) {
              this.options.data = JSON.parse(this.options.data);
            }
            if (this.options.context) {
              this.options.context = JSON.parse(this.options.context);
            }
          }
        } catch (exception) {
          // do nothing if it's a simple string or object already
        }
      });
    });
  }

  getConfiguredEnvVars() {
    const providerEnvVars = this.serverless.service.provider.environment || {};
    const functionEnvVars = this.options.functionObj.environment || {};
    return _.merge(providerEnvVars, functionEnvVars);
  }

  loadEnvVars() {
    const lambdaName = this.options.functionObj.name;
    const memorySize =
      Number(this.options.functionObj.memorySize) ||
      Number(this.serverless.service.provider.memorySize) ||
      1024;

    const lambdaDefaultEnvVars = {
      LANG: 'en_US.UTF-8',
      LD_LIBRARY_PATH:
'use strict';

const path = require('path');
const BbPromise = require('bluebird');
const os = require('os');
const updateNotifier = require('update-notifier');
const minimist = require('minimist');
const pkg = require('../package.json');
const CLI = require('./classes/CLI');
const Config = require('./classes/Config');
const YamlParser = require('./classes/YamlParser');
const PluginManager = require('./classes/PluginManager');
const Utils = require('./classes/Utils');
const Service = require('./classes/Service');
const Variables = require('./classes/Variables');
const ServerlessError = require('./classes/Error').ServerlessError;
const Version = require('./../package.json').version;

class Serverless {
  constructor(config) {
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
    configObject.servicePath =
      configObject.servicePath ||
      this.utils.findServicePath(minimist(process.argv.slice(2)).config);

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
    // create an instanceId (can be e.g. used when a predictable random value is needed)
    this.instanceId = new Date().getTime().toString();

    // create a new CLI instance
    this.cli = new this.classes.CLI(this);

    // get an array of commands and options that should be processed
    this.processedInput = this.cli.processInput();

    // load config file
    return this.pluginManager
      .loadConfigFile()
      .then(() => {
        // set the options and commands which were processed by the CLI
        this.pluginManager.setCliOptions(this.processedInput.options);
        this.pluginManager.setCliCommands(this.processedInput.commands);

        // Check if update is available
        updateNotifier({ pkg }).notify();

        return this.service.load(this.processedInput.options);
      })
      .then(() => {
        // load all plugins
        this.pluginManager.loadAllPlugins(this.service.plugins);
        return this.pluginManager.asyncPluginInit();
      })
      .then(() => {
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
    this.cli.suppressLogIfPrintCommand(this.processedInput);

    // make sure the command exists before doing anything else
    this.pluginManager.validateCommand(this.processedInput.commands);

    // populate variables after --help, otherwise help may fail to print
    // (https://github.com/serverless/serverless/issues/2041)
    return this.variables.populateService(this.pluginManager.cliOptions).then(() => {
      // merge arrays after variables have been populated
      // (https://github.com/serverless/serverless/issues/3511)
      this.service.mergeArrays();

      // populate function names after variables are loaded in case functions were externalized
      // (https://github.com/serverless/serverless/issues/2997)
      this.service.setFunctionNames(this.processedInput.options);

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

~~~

#### 4. bash

~~~
sed -n 200,480p lib/plugins/aws/provider/awsProvider.js; grep -rn "processedInput" lib --include=*.js; grep -rn "slss.io/aws-creds\|credentials not found" --include=*.md --include=*.js . --exclude-dir=node_modules; ls tests tests/*; cat docs/providers/aws/cli-reference/package.md; grep -n "spawn\|execSync" -r lib tests --include=*.js | head -30; head -20 CHANGELOG.md; cat lib/classes/CLI.js | head -90
~~~

**Result 4**

~~~
exit code 0, 0.6s
    const provider = this.serverless.service.provider;
    if (provider && provider.deploymentBucket) {
      if (_.isObject(provider.deploymentBucket)) {
        // store the object in a new variable so that it can be reused later on
        provider.deploymentBucketObject = provider.deploymentBucket;
        if (provider.deploymentBucket.name) {
          // (re)set the value of the deploymentBucket property to the name (which is a string)
          provider.deploymentBucket = provider.deploymentBucket.name;
        } else {
          provider.deploymentBucket = null;
        }
      }
    }
  }

  /**
   * Execute an AWS request by calling the AWS SDK
   * @param {string} service - Service name
   * @param {string} method - Method name
   * @param {Object} params - Parameters
   * @param {Object} [options] - Options to modify the request behavior
   * @prop [options.useCache] - Utilize cache to retrieve results
   * @prop [options.region] - Specify when to request to different region
   */
  request(service, method, params, options) {
    const that = this;
    const credentials = Object.assign({}, that.getCredentials());
    // Make sure options is an object (honors wrong calls of request)
    const requestOptions = _.isObject(options) ? options : {};
    const shouldCache = _.get(requestOptions, 'useCache', false);
    const paramsWithRegion = _.merge({}, params, {
      region: _.get(options, 'region'),
    });
    const paramsHash = objectHash.sha1(paramsWithRegion);
    const MAX_TRIES = 4;
    const persistentRequest = f =>
      new BbPromise((resolve, reject) => {
        const doCall = numTry => {
          f()
            // We're resembling if/else logic, therefore single `then` instead of `then`/`catch` pair
            .then(resolve, e => {
              if (
                numTry < MAX_TRIES &&
                ((e.providerError && e.providerError.retryable) || e.statusCode === 429)
              ) {
                that.serverless.cli.log(
                  _.join(
                    [
                      `Recoverable error occurred (${e.message}), sleeping for 5 seconds.`,
                      `Try ${numTry + 1} of ${MAX_TRIES}`,
                    ],
                    ' '
                  )
                );
                setTimeout(doCall, 5000, numTry + 1);
              } else {
                reject(e);
              }
            });
        };
        return doCall(0);
      });

    // Emit a warning for misuses of the old signature including stage and region
    // TODO: Determine calling module and log that
    if (process.env.SLS_DEBUG && !_.isNil(options) && !_.isObject(options)) {
      this.serverless.cli.log('WARNING: Inappropriate call of provider.request()');
    }

    // Support S3 Transfer Acceleration
    if (this.canUseS3TransferAcceleration(service, method)) {
      this.enableS3TransferAcceleration(credentials);
    }

    if (shouldCache) {
      const cachedRequest = _.get(this.requestCache, `${service}.${method}.${paramsHash}`);
      if (cachedRequest) {
        return BbPromise.resolve(cachedRequest);
      }
    }

    const request = this.requestQueue.add(() =>
      persistentRequest(() => {
        if (options && !_.isUndefined(options.region)) {
          credentials.region = options.region;
        }
        const awsService = new that.sdk[service](credentials);
        const req = awsService[method](params);

        // TODO: Add listeners, put Debug statments here...
        // req.on('send', function (r) {console.log(r)});

        const promise = req.promise
          ? req.promise()
          : BbPromise.fromCallback(cb => {
              req.send(cb);
            });
        return promise.catch(err => {
          let message = err.message !== null ? err.message : err.code;
          if (err.message === 'Missing credentials in config') {
            const errorMessage = [
              'AWS provider credentials not found.',
              ' Learn how to set up AWS provider credentials',
              ` in our docs here: <${chalk.green('http://slss.io/aws-creds-setup')}>.`,
            ].join('');
            message = errorMessage;
            userStats.track('user_awsCredentialsNotFound');
            // We do not want to trigger the retry mechanism for credential errors
            return BbPromise.reject(
              Object.assign(new this.serverless.classes.Error(message, err.statusCode), {
                providerError: _.assign({}, err, { retryable: false }),
              })
            );
          }

          return BbPromise.reject(
            Object.assign(new this.serverless.classes.Error(message, err.statusCode), {
              providerError: err,
            })
          );
        });
      }).then(data => {
        const result = BbPromise.resolve(data);
        if (shouldCache) {
          _.set(this.requestCache, `${service}.${method}.${paramsHash}`, result);
        }
        return result;
      })
    );

    if (shouldCache) {
      _.set(this.requestCache, `${service}.${method}.${paramsHash}`, request);
    }

    return request;
  }

  /**
   * Fetch credentials directly or using a profile from serverless yml configuration or from the
   * well known environment variables
   * @returns {{region: *}}
   */
  getCredentials() {
    if (this.cachedCredentials) {
      // We have already created the credentials object once, so return it.
      return this.cachedCredentials;
    }
    const result = {};
    const stageUpper = this.getStage() ? this.getStage().toUpperCase() : null;

    // add specified credentials, overriding with more specific declarations
    try {
      impl.addProfileCredentials(result, 'default');
    } catch (err) {
      if (err.message !== 'Profile default does not exist') {
        throw err;
      }
    }
    impl.addCredentials(result, this.serverless.service.provider.credentials); // config creds
    if (this.serverless.service.provider.profile && !this.options['aws
...[12852 characters omitted]...
b/classes/Utils.test.js:341:      serverless.processedInput = {
lib/classes/Utils.test.js:379:      serverless.processedInput.options = options;
lib/classes/Utils.js:147:    const options = serverless.processedInput.options;
lib/classes/Utils.js:148:    const commands = serverless.processedInput.commands;
./lib/plugins/aws/provider/awsProvider.js:301:              'AWS provider credentials not found.',
./lib/plugins/aws/provider/awsProvider.js:303:              ` in our docs here: <${chalk.green('http://slss.io/aws-creds-setup')}>.`,
./lib/plugins/aws/lib/validate.js:41:              'AWS provider credentials not found.',
./lib/plugins/aws/lib/validate.js:43:              ` in our docs here: <${chalk.green('http://slss.io/aws-creds-setup')}>.`,
./lib/plugins/interactiveCli/setupAws.js:63:http://slss.io/aws-creds-setup`);
./lib/plugins/interactiveCli/setupAws.js:68:          'http://slss.io/aws-creds-setup'
tests/mocha-reporter.js
tests/setup-tests.js

tests:
integration-all
integration-basic
integration-package
mocha-reporter.js
setup-tests.js
templates
utils

tests/integration-all:
api-gateway
cognito-user-pool
s3
shared

tests/integration-basic:
tests.js

tests/integration-package:
cloudformation.tests.js
fixtures
lambda-files.tests.js

tests/templates:
integration-test-template
test-all-templates

tests/utils:
api-gateway
aws-cleanup.js
child-process.js
cloudformation
cloudwatch
cognito
fs
iot
misc
plugins
s3
sns
<!--
title: Serverless Framework Commands - AWS Lambda - Package
menuText: package
menuOrder: 4
description: Package your service according to a specified provider
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->

### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/cli-reference/package)

<!-- DOCS-SITE-LINK:END -->

# AWS - package

The `sls package` command packages your entire infrastructure into the `.serverless` directory by default and make it ready for deployment. You can specify another packaging directory by passing the `--package` option.

```bash
serverless package
```

## Options

- `--stage` or `-s` The stage in your service that you want to deploy to.
- `--region` or `-r` The region in that stage that you want to deploy to.
- `--package` or `-p` path to the custom packaging directory you want.

## Examples

### Packaging without stage and region options

```bash
serverless package
```

This example packages your service while using the default stage (`dev`) and default region (`us-east-1`). The generated package would be the default `.serverless` directory inside your service.

### Packaging with stage and region options

```bash
serverless package --stage production --region eu-central-1
```

This example packages your service while using the `production` stage in the region
`eu-central-1`. The generated package would be the default `.serverless` directory inside your service.

### Packaging to a custom path

```bash
serverless package --package /path/to/package/directory
```

This example packages your service using the default stage and region and output the generated package into the custom path you provided at `/path/to/package/directory`.
lib/plugins/aws/deployFunction/index.js:33:        this.serverless.pluginManager.spawn('package:function'),
lib/plugins/aws/deployFunction/index.js:45:          .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')),
lib/plugins/aws/package/index.js:55:          .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
lib/plugins/aws/package/index.js:56:          .then(() => this.serverless.pluginManager.spawn('aws:common:cleanupTempDir')),
lib/plugins/aws/package/index.js:70:          this.serverless.pluginManager.spawn('aws:package:finalize')
lib/plugins/aws/package/index.js:85:          .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToPackage')),
lib/plugins/aws/package/index.test.js:79:    let spawnStub;
lib/plugins/aws/package/index.test.js:88:      spawnStub = sinon.stub(serverless.pluginManager, 'spawn');
lib/plugins/aws/package/index.test.js:102:      serverless.pluginManager.spawn.restore();
lib/plugins/aws/package/index.test.js:112:      const spawnAwsCommonValidateStub = spawnStub.withArgs('aws:common:validate').resolves();
lib/plugins/aws/package/index.test.js:113:      const spawnAwsCommonCleanupTempDirStub = spawnStub
lib/plugins/aws/package/index.test.js:118:        expect(spawnAwsCommonValidateStub.calledOnce).to.equal(true);
lib/plugins/aws/package/index.test.js:119:        expect(spawnAwsCommonCleanupTempDirStub.calledAfter(spawnAwsCommonValidateStub)).to.equal(
lib/plugins/aws/package/index.test.js:141:      const spawnAwsPackageFinalzeStub = spawnStub.withArgs('aws:package:finalize').resolves();
lib/plugins/aws/package/index.test.js:144:        expect(spawnAwsPackageFinalzeStub.calledOnce).to.equal(true);
lib/plugins/aws/package/index.test.js:154:      const spawnAwsCommonMoveArtifactsToPackageStub = spawnStub
lib/plugins/aws/package/index.test.js:161:        expect(spawnAwsCommonMoveArtifactsToPackageStub.calledAfter(saveServiceStateStub)).to.equal(
lib/plugins/aws/rollback/index.js:23:          const command = this.serverless.pluginManager.spawn('deploy:list');
lib/plugins/aws/rollback/index.test.js:13:  let spawnStub;
lib/plugins/aws/rollback/index.test.js:23:    spawnStub = sinon.stub(serverless.pluginManager, 'spawn');
lib/plugins/aws/rollback/index.test.js:42:    serverless.pluginManager.spawn.restore();
lib/plugins/aws/rollback/index.test.js:74:      const spawnDeployListStub = spawnStub.withArgs('deploy:list').resolves();
lib/plugins/aws/rollback/index.test.js:78:        expect(spawnDeployListStub.calledOnce).to.be.equal(true);
lib/plugins/aws/common/index.js:5: * and spawned from other AWS plugins. This makes it easy to hook lifecycle
lib/plugins/aws/invokeLocal/index.js:12:const spawn = require('child_process').spawn;
lib/plugins/aws/invokeLocal/index.js:207:      const docker = spawn('docker', ['version']);
lib/plugins/aws/invokeLocal/index.js:221:      const docker = spawn('docker', ['images', '-q', `lambci/lambda:${runtime}`]);
lib/plugins/aws/invokeLocal/index.js:238:      const docker = spawn('docker', ['pull', `lambci/lambda:${runtime}`]);
lib/plugins/aws/invokeLocal/index.js:298:      const docker = spawn('docker', [
lib/plugins/aws/invokeLocal/index.js:363:    return this.serverless.pluginManager.spawn('package').then(() =>
# 1.48.3 (2019-07-23)

- [Issue 6364 request path](https://github.com/serverless/serverless/pull/6422)
- [Remove spaces from Cognito Pool Name](https://github.com/serverless/serverless/pull/6419)
- [Use slss.io for links](https://github.com/serverless/serverless/pull/6428)
- [Fix regression in EC2 & CodeBuild caused by missing creds check](https://github.com/serverless/serverless/pull/6427<Paste>)

## Meta

- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.48.2...v1.48.3)

# 1.48.2 (2019-07-19)

- [Fix issues in post install and pre uninstall scripts](https://github.com/serverless/serverless/pull/6415)
-

## Meta

- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.48.1...v1.48.2)

'use strict';

const version = require('../../package.json').version;
const enterpriseVersion = require('@serverless/enterprise-plugin/package.json').version;
const { sdkVersion } = require('@serverless/enterprise-plugin');
const minimist = require('minimist');
const _ = require('lodash');
const os = require('os');
const chalk = require('chalk');
const getCommandSuggestion = require('../utils/getCommandSuggestion');

class CLI {
  constructor(serverless, inputArray) {
    this.serverless = serverless;
    this.inputArray = inputArray || null;
    this.loadedPlugins = [];
    this.loadedCommands = {};
  }

  setLoadedPlugins(plugins) {
    this.loadedPlugins = plugins;
  }

  setLoadedCommands(commands) {
    this.loadedCommands = commands;
  }

  processInput() {
    let inputArray;

    // check if commands are passed externally (e.g. used by tests)
    // otherwise use process.argv to receive the commands
    if (this.inputArray !== null) {
      inputArray = this.inputArray;
    } else {
      inputArray = process.argv.slice(2);
    }

    const base64Encode = valueStr => new Buffer(valueStr).toString('base64');

    const toBase64Helper = value => {
      const valueStr = value.toString();
      if (valueStr.startsWith('-')) {
        if (valueStr.indexOf('=') !== -1) {
          // do not encode argument names, since those are parsed by
          // minimist, and thus need to be there unconverted:
          const splitted = valueStr.split('=', 2);
          // splitted[1] values, however, need to be encoded, since we
          // decode them later back to utf8
          const encodedValue = base64Encode(splitted[1]);
          return `${splitted[0]}=${encodedValue}`;
        }
        // do not encode plain flags, for the same reason as above
        return valueStr;
      }
      return base64Encode(valueStr);
    };

    const decodedArgsHelper = arg => {
      if (_.isString(arg)) {
        return new Buffer(arg, 'base64').toString();
      } else if (_.isArray(arg)) {
        return _.map(arg, decodedArgsHelper);
      }
      return arg;
    };

    // encode all the options values to base64
    const valuesToParse = _.map(inputArray, toBase64Helper);

    // parse the options with minimist
    const argvToParse = minimist(valuesToParse);

    // decode all values back to utf8 strings
    const argv = _.mapValues(argvToParse, decodedArgsHelper);

    const commands = [].concat(argv._);
    const options = _.omit(argv, ['_']);

    return { commands, options };
  }

  suppressLogIfPrintCommand(processedInput) {
    const commands = processedInput.commands;
    const options = processedInput.options;

    // if "-help" or "-h" was entered
    if (options.help || options.h) {
      return;
    }

~~~

#### 5. bash

~~~
sed -n 55,125p lib/plugins/aws/deploy/index.js; grep -rn "noDeploy\|shouldNotDeploy" lib docs | grep -v "test.js"; sed -n 95,200p lib/plugins/aws/deploy/index.test.js; grep -n "creds\|redential" lib/plugins/aws/invokeLocal/index.js docs/providers/aws/cli-reference/{print,invoke-local,package,deploy}.md; cat tests/setup-tests.js; grep -rn "alias" lib/classes/PluginManager.js | head; head -60 tests/integration-package/cloudformation.tests.js
~~~

**Result 5**

~~~
exit code 0, 0.5s
                ],
              },
              finalize: {
                lifecycleEvents: ['cleanup'],
              },
            },
          },
        },
      },
    };

    this.hooks = {
      'before:deploy:deploy': () =>
        BbPromise.bind(this)
          .then(() => this.serverless.pluginManager.spawn('aws:common:validate'))
          .then(() => {
            const bucketName = this.serverless.service.provider.deploymentBucket;
            if (bucketName) {
              return this.existsDeploymentBucket(bucketName);
            }

            return BbPromise.resolve();
          })
          .then(() => {
            if (!this.options.package && !this.serverless.service.package.path) {
              return this.extendedValidate();
            }
            return BbPromise.bind(this)
              .then(() => this.serverless.pluginManager.spawn('aws:common:moveArtifactsToTemp'))
              .then(this.extendedValidate);
          }),

      // Deploy outer lifecycle
      'deploy:deploy': () =>
        BbPromise.bind(this).then(() => {
          if (this.options.noDeploy) {
            return BbPromise.resolve();
          }
          return this.serverless.pluginManager.spawn('aws:deploy:deploy');
        }),

      'deploy:finalize': () => this.serverless.pluginManager.spawn('aws:deploy:finalize'),

      // Deploy deploy inner lifecycle
      'aws:deploy:deploy:createStack': () => BbPromise.bind(this).then(this.createStack),

      'aws:deploy:deploy:checkForChanges': () =>
        BbPromise.bind(this)
          .then(this.setBucketName)
          .then(this.checkForChanges),

      'aws:deploy:deploy:uploadArtifacts': () =>
        BbPromise.bind(this).then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.uploadArtifacts);
        }),

      'aws:deploy:deploy:validateTemplate': () =>
        BbPromise.bind(this).then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
          }
          return BbPromise.bind(this).then(this.validateTemplate);
        }),

      'aws:deploy:deploy:updateStack': () =>
        BbPromise.bind(this).then(() => {
          if (this.serverless.service.provider.shouldNotDeploy) {
            return BbPromise.resolve();
lib/plugins/aws/deploy/index.js:90:          if (this.options.noDeploy) {
lib/plugins/aws/deploy/index.js:108:          if (this.serverless.service.provider.shouldNotDeploy) {
lib/plugins/aws/deploy/index.js:116:          if (this.serverless.service.provider.shouldNotDeploy) {
lib/plugins/aws/deploy/index.js:124:          if (this.serverless.service.provider.shouldNotDeploy) {
lib/plugins/aws/deploy/index.js:134:            if (this.options.noDeploy || this.serverless.service.provider.shouldNotDeploy) {
lib/plugins/aws/deploy/lib/checkForChanges.js:13:    this.serverless.service.provider.shouldNotDeploy = false;
lib/plugins/aws/deploy/lib/checkForChanges.js:24:        if (this.serverless.service.provider.shouldNotDeploy) {
lib/plugins/aws/deploy/lib/checkForChanges.js:129:          this.serverless.service.provider.shouldNotDeploy = true;
lib/plugins/aws/info/index.js:42:          if (this.options.noDeploy) {
docs/providers/azure/cli-reference/deploy.md:30:- `--noDeploy` or `-n` Skips the deployment steps and leaves artifacts in the `.serverless` directory
docs/providers/openwhisk/cli-reference/deploy.md:26:- `--noDeploy` or `-n` Skips the deployment steps and leaves artifacts in the `.serverless` directory
docs/providers/kubeless/cli-reference/deploy.md:30:- `--noDeploy` or `-n` Skips the deployment steps and leaves artifacts in the `.serverless` directory.

    afterEach(() => {
      serverless.pluginManager.spawn.restore();
      awsDeploy.createStack.restore();
      awsDeploy.setBucketName.restore();
      awsDeploy.checkForChanges.restore();
    });

    describe('"before:deploy:deploy" hook', () => {
      let existsDeploymentBucketStub;
      let extendedValidateStub;
      let spawnPackageStub;
      let spawnAwsCommonValidateStub;
      let spawnAwsCommonMoveArtifactsToTemp;

      beforeEach(() => {
        extendedValidateStub = sinon.stub(awsDeploy, 'extendedValidate').resolves();
        existsDeploymentBucketStub = sinon.stub(awsDeploy, 'existsDeploymentBucket').resolves();
        spawnPackageStub = spawnStub.withArgs('package').resolves();
        spawnAwsCommonValidateStub = spawnStub.withArgs('aws:common:validate').resolves();
        spawnAwsCommonMoveArtifactsToTemp = spawnStub
          .withArgs('aws:common:moveArtifactsToTemp')
          .resolves();
      });

      afterEach(() => {
        awsDeploy.extendedValidate.restore();
      });

      it('should use the default packaging mechanism if no packaging config is provided', () => {
        awsDeploy.options.package = false;
        awsDeploy.serverless.service.package.path = false;

        return awsDeploy.hooks['before:deploy:deploy']().then(() => {
          expect(spawnAwsCommonValidateStub.calledOnce).to.equal(true);
          expect(extendedValidateStub.calledAfter(spawnAwsCommonValidateStub)).to.equal(true);
          expect(spawnAwsCommonMoveArtifactsToTemp.calledOnce).to.equal(false);
        });
      });

      it('should move the artifacts to the tmp dir if options based config is provided', () => {
        awsDeploy.options.package = true;
        awsDeploy.serverless.service.package.path = false;

        return awsDeploy.hooks['before:deploy:deploy']().then(() => {
          expect(spawnAwsCommonValidateStub.calledOnce).to.equal(true);
          expect(
            spawnAwsCommonMoveArtifactsToTemp.calledAfter(spawnAwsCommonValidateStub)
          ).to.equal(true);
          expect(extendedValidateStub.calledAfter(spawnAwsCommonMoveArtifactsToTemp)).to.equal(
            true
          );
          expect(spawnPackageStub.calledOnce).to.equal(false);
        });
      });

      it('should move the artifacts to the tmp dir if service based config is provided', () => {
        awsDeploy.options.package = false;
        awsDeploy.serverless.service.package.path = true;

        return awsDeploy.hooks['before:deploy:deploy']().then(() => {
          expect(spawnAwsCommonValidateStub.calledOnce).to.equal(true);
          expect(
            spawnAwsCommonMoveArtifactsToTemp.calledAfter(spawnAwsCommonValidateStub)
          ).to.equal(true);
          expect(extendedValidateStub.calledAfter(spawnAwsCommonMoveArtifactsToTemp)).to.equal(
            true
          );
          expect(spawnPackageStub.calledOnce).to.equal(false);
        });
      });

      it('should be called existsDeploymentBucket method if deploymentBucket is provided', () => {
        const bucketName = 'com.serverless.deploys';
        awsDeploy.serverless.service.provider.deploymentBucket = bucketName;
        awsDeploy.options.package = true;
        awsDeploy.serverless.service.package.path = false;

        return awsDeploy.hooks['before:deploy:deploy']().then(() => {
          expect(spawnAwsCommonValidateStub.calledOnce).to.equal(true);
          expect(existsDeploymentBucketStub.calledAfter(spawnAwsCommonValidateStub)).to.equal(true);
          expect(
            spawnAwsCommonMoveArtifactsToTemp.calledAfter(existsDeploymentBucketStub)
          ).to.equal(true);
          expect(extendedValidateStub.calledAfter(spawnAwsCommonMoveArtifactsToTemp)).to.equal(
            true
          );
          expect(spawnPackageStub.calledOnce).to.equal(false);
        });
      });
    });

    it('should run "deploy:deploy" hook', () => {
      const spawnAwsDeployDeployStub = spawnStub.withArgs('aws:deploy:deploy').resolves();

      return awsDeploy.hooks['deploy:deploy']().then(() => {
        expect(spawnAwsDeployDeployStub.calledOnce).to.equal(true);
      });
    });

    it('should run "deploy:finalize" hook', () => {
      const spawnAwsDeployFinalizeStub = spawnStub.withArgs('aws:deploy:finalize').resolves();

      return awsDeploy.hooks['deploy:finalize']().then(() => {
        expect(spawnAwsDeployFinalizeStub.calledOnce).to.equal(true);
      });
docs/providers/aws/cli-reference/invoke-local.md:131:When you use `serverless invoke local`, the situation is quite different: the role isn't available (the function is executed on your local machine), so unless you set a different user directly in the code (or via a key pair of environment variables), the AWS SDK will use the default profile specified inside your AWS credential configuration file.
docs/providers/aws/cli-reference/invoke-local.md:135:- [http://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/loading-node-credentials-shared.html](http://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/loading-node-credentials-shared.html)
docs/providers/aws/cli-reference/invoke-local.md:136:- [http://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/loading-node-credentials-lambda.html](http://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/loading-node-credentials-lambda.html)
'use strict';

jest.setTimeout(500000);
41:    this.aliases = {};
204:  createCommandAlias(alias, command) {
206:    if (_.startsWith(command, alias)) {
207:      throw new this.serverless.classes.Error(`Command "${alias}" cannot be overriden by an alias`);
210:    const splitAlias = _.split(alias, ':');
211:    const aliasTarget = _.reduce(
213:      (__, aliasPath) => {
215:        if (!currentAlias[aliasPath]) {
216:          currentAlias[aliasPath] = {};
218:        return currentAlias[aliasPath];
'use strict';

const fs = require('fs');
const path = require('path');
const fse = require('fs-extra');
const { execSync } = require('../utils/child-process');
const { serverlessExec } = require('../utils/misc');
const { getTmpDirPath } = require('../utils/fs');

const fixturePaths = {
  regular: path.join(__dirname, 'fixtures/regular'),
  individually: path.join(__dirname, 'fixtures/individually'),
  artifact: path.join(__dirname, 'fixtures/artifact'),
};

describe('Integration test - Packaging', () => {
  let cwd;
  beforeEach(() => {
    cwd = getTmpDirPath();
  });

  it('package artifact directive works', () => {
    fse.copySync(fixturePaths.artifact, cwd);
    execSync(`${serverlessExec} package`, { cwd });
    const cfnTemplate = JSON.parse(
      fs.readFileSync(path.join(cwd, '.serverless/cloudformation-template-update-stack.json'))
    );
    expect(cfnTemplate.Resources.HelloLambdaFunction.Properties.Code.S3Key).toMatch(
      /serverless\/aws-nodejs\/dev\/[^]*\/artifact.zip/
    );
    delete cfnTemplate.Resources.HelloLambdaFunction.Properties.Code.S3Key;
    expect(cfnTemplate.Resources.HelloLambdaFunction).toEqual({
      Type: 'AWS::Lambda::Function',
      Properties: {
        Code: {
          S3Bucket: {
            Ref: 'ServerlessDeploymentBucket',
          },
        },
        FunctionName: 'aws-nodejs-dev-hello',
        Handler: 'handler.hello',
        MemorySize: 1024,
        Role: {
          'Fn::GetAtt': ['IamRoleLambdaExecution', 'Arn'],
        },
        Runtime: 'nodejs10.x',
        Timeout: 6,
      },
      DependsOn: ['HelloLogGroup', 'IamRoleLambdaExecution'],
    });
  });

  it('creates the correct default function resource in cfn template', () => {
    fse.copySync(fixturePaths.regular, cwd);
    execSync(`${serverlessExec} package`, { cwd });
    const cfnTemplate = JSON.parse(
      fs.readFileSync(path.join(cwd, '.serverless/cloudformation-template-update-stack.json'))
    );
    expect(cfnTemplate.Resources.HelloLambdaFunction.Properties.Code.S3Key).toMatch(
      /serverless\/aws-nodejs\/dev\/[^]*\/aws-nodejs.zip/

~~~

#### 6. bash

~~~
{
 "command": "mkdir -p /tmp/svc /tmp/home && cd /tmp/svc && printf 'service: test\\n\\nprovider:\\n  name: aws\\n  runtime: nodejs10.x\\nfunctions:\\n  hello:\\n    handler: handler.hello\\n' > serverless.yml && echo 'module.exports.hello = async () => ({ ok: true });' > handler.js\nenv | grep -i aws; node -v\nexport HOME=/tmp/home SLS_NOTIFY_DISABLED=1\nfor c in \"package\" \"invoke local -f hello\" \"deploy --noDeploy\" \"print\" \"deploy\" \"info\" \"invoke -f hello\" \"logs -f hello\" \"metrics\" \"remove\" \"rollback\" \"deploy list\" \"deploy function -f hello\" \"rollback function -f hello --function-version 1\"; do echo \"=== $c\"; timeout 40 node /testbed/bin/serverless $c </dev/null 2>&1 | grep -v \"^ *$\" | head -12; done",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 37.5s
v16.20.2
=== package
(node:189) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== invoke local -f hello
(node:203) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== deploy --noDeploy
(node:218) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== print
(node:232) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
service: test
provider:
  name: aws
  runtime: nodejs10.x
functions:
  hello:
    handler: handler.hello
=== deploy
(node:247) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== info
(node:261) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== invoke -f hello
(node:276) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== logs -f hello
(node:290) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== metrics
(node:305) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== remove
(node:319) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== rollback
(node:334) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== deploy list
(node:348) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== deploy function -f hello
(node:363) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
=== rollback function -f hello --function-version 1
(node:377) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.
Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
  Serverless Error ---------------------------------------
  This command requires the --version option / -v shortcut. Usage: Version of the function
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------

~~~

**Solver note**

~~~
The fail-fast check in the shared validate() also blocks invoke local and any plugin command that spawns packaging, so I'm writing tests first.


~~~

#### 7. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.test.js",
 "old": "        expect(awsPlugin.options.region).to.equal('some-region');\n      });\n    });\n  });\n});",
 "new": "        expect(awsPlugin.options.region).to.equal('some-region');\n      });\n    });\n\n    describe('when there are no credentials', () => {\n      let metadataRequestStub;\n\n      beforeEach(() => {\n        provider.cachedCredentials = {};\n        metadataRequestStub = sinon.stub(MetadataService.prototype, 'request').yields('error');\n      });\n\n      afterEach(() => {\n        metadataRequestStub.restore();\n        delete serverless.processedInput;\n      });\n\n      [\n        ['package'],\n        ['print'],\n        ['invoke', 'local'],\n        // commands of third party plugins, which may package the service\n        ['offline'],\n        ['offline', 'start'],\n      ].forEach(commands => {\n        it(`should not require credentials for \"${commands.join(' ')}\"`, () => {\n          serverless.processedInput = { commands, options: {} };\n          awsPlugin.options.stage = false;\n          awsPlugin.options.region = false;\n          serverless.service.provider = { stage: 'some-stage', region: 'some-region' };\n\n          return expect(awsPlugin.validate()).to.be.fulfilled.then(() => {\n            expect(metadataRequestStub.called).to.equal(false);\n            expect(awsPlugin.options.stage).to.equal('some-stage');\n            expect(awsPlugin.options.region).to.equal('some-region');\n          });\n        });\n      });\n\n      [\n        ['deploy'],\n        ['deploy', 'function'],\n        ['deploy', 'list'],\n        ['deploy', 'list', 'functions'],\n        ['info'],\n        ['invoke'],\n        ['logs'],\n        ['metrics'],\n        ['remove'],\n        ['rollback'],\n        ['rollback', 'function'],\n      ].forEach(commands => {\n        it(`should require credentials for \"${commands.join(' ')}\"`, () => {\n          serverless.processedInput = { commands, options: {} };\n\n          return expect(awsPlugin.validate())\n            .to.be.rejectedWith('AWS provider credentials not found')\n            .then(() => {\n              expect(metadataRequestStub.calledOnce).to.equal(true);\n            });\n        });\n      });\n\n      it('should accept credentials of the metadata service', () => {\n        serverless.processedInput = { commands: ['deploy'], options: {} };\n        metadataRequestStub.yields(null, 'data');\n\n        return expect(awsPlugin.validate()).to.be.fulfilled;\n      });\n\n      it('should still reject \"package\" outside of a service', () => {\n        serverless.processedInput = { commands: ['package'], options: {} };\n        serverless.config.servicePath = false;\n\n        return expect(awsPlugin.validate()).to.be.rejectedWith('inside a service directory');\n      });\n    });\n  });\n});"
}
~~~

**Result 7**

~~~
Edited lib/plugins/aws/lib/validate.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.test.js",
 "old": "const chai = require('chai');\n",
 "new": "const chai = require('chai');\nconst sinon = require('sinon');\n"
}
~~~

#### 9. bash

~~~
npx mocha lib/plugins/aws/lib/validate.test.js 2>&1 | head -60
~~~

**Result 8**

~~~
Edited lib/plugins/aws/lib/validate.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
exit code 0, 4.0s


  #validate
    #validate()
(node:444) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
      ✓ should succeed if inside service (servicePath defined)
      ✓ should throw error if not inside service (servicePath not defined)
      ✓ should default to "dev" if stage is not provided
      ✓ should use the service.provider stage if present
      ✓ should default to "us-east-1" region if region is not provided
      ✓ should use the service.provider region if present
      ✓ should check the metadata service and throw an error if no creds and no metadata response
      when there are no credentials
        1) should not require credentials for "package"
        2) should not require credentials for "print"
        3) should not require credentials for "invoke local"
        4) should not require credentials for "offline"
        5) should not require credentials for "offline start"
        ✓ should require credentials for "deploy"
        ✓ should require credentials for "deploy function"
        ✓ should require credentials for "deploy list"
        ✓ should require credentials for "deploy list functions"
        ✓ should require credentials for "info"
        ✓ should require credentials for "invoke"
        ✓ should require credentials for "logs"
        ✓ should require credentials for "metrics"
        ✓ should require credentials for "remove"
        ✓ should require credentials for "rollback"
        ✓ should require credentials for "rollback function"
        ✓ should accept credentials of the metadata service
        ✓ should still reject "package" outside of a service


  20 passing (235ms)
  5 failing

  1) #validate
       #validate()
         when there are no credentials
           should not require credentials for "package":
     AssertionError: expected promise to be fulfilled but it was rejected with 'ServerlessError: AWS provider credent…'


  2) #validate
       #validate()
         when there are no credentials
           should not require credentials for "print":
     AssertionError: expected promise to be fulfilled but it was rejected with 'ServerlessError: AWS provider credent…'


  3) #validate
       #validate()
         when there are no credentials
           should not require credentials for "invoke local":
     AssertionError: expected promise to be fulfilled but it was rejected with 'ServerlessError: AWS provider credent…'

~~~

**Assistant**

~~~
The skip has to come before `getCredentials()`, which throws by itself when the configured `profile` doesn't exist on the CI machine.
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.js",
 "old": "    this.options.region = this.provider.getRegion();\n    const creds",
 "new": "    this.options.region = this.provider.getRegion();\n\n    if (!needsCredentials(this.serverless.processedInput)) return BbPromise.resolve();\n\n    const creds"
}
~~~

**Result 10**

~~~
Edited lib/plugins/aws/lib/validate.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.js",
 "old": "module.exports = {\n  validate() {",
 "new": "// Commands which always talk to AWS. Any other command (e.g. `package` or a command of a third party\n// plugin) may work offline. If it does issue an AWS request, `provider.request()` reports the\n// missing credentials.\nconst commandsNeedingCredentials = new Set([\n  'deploy',\n  'info',\n  'invoke',\n  'logs',\n  'metrics',\n  'remove',\n  'rollback',\n]);\n\nfunction needsCredentials(processedInput) {\n  const commands = (processedInput && processedInput.commands) || [];\n  // The command is unknown (e.g. programmatic usage), be on the safe side\n  if (!commands.length) return true;\n  // Functions are invoked locally without accessing AWS\n  if (commands[0] === 'invoke' && commands[1] === 'local') return false;\n  return commandsNeedingCredentials.has(commands[0]);\n}\n\nmodule.exports = {\n  validate() {"
}
~~~

**Result 11**

~~~
Edited lib/plugins/aws/lib/validate.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "lib/plugins/aws/lib/validate.test.js",
 "old": "      it('should still reject \"package\" outside",
 "new": "      it('should not resolve the configured profile for \"package\"', () => {\n        serverless.processedInput = { commands: ['package'], options: {} };\n        serverless.service.provider = { profile: 'not-existing' };\n        provider.cachedCredentials = null;\n\n        return expect(awsPlugin.validate()).to.be.fulfilled;\n      });\n\n      it('should still reject \"package\" outside"
}
~~~

**Result 12**

~~~
Edited lib/plugins/aws/lib/validate.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "npx mocha lib/plugins/aws/lib/validate.test.js 2>&1 | tail -30; npx eslint lib/plugins/aws/lib; npx prettier -l lib/plugins/aws/lib/validate*.js\n(npm test 2>&1 | tail -60)\ncd /tmp/svc; export HOME=/tmp/home SLS_NOTIFY_DISABLED=1\nfor c in \"package\" \"invoke local -f hello\" \"deploy\" \"info\" \"invoke -f hello\"; do echo \"=== $c\"; timeout 40 node /testbed/bin/serverless $c </dev/null 2>&1 | grep -v \"^ *$\" | sed 1,5d | head -8; done; ls .serverless; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 56.1s
      ✓ should throw error if not inside service (servicePath not defined)
      ✓ should default to "dev" if stage is not provided
      ✓ should use the service.provider stage if present
      ✓ should default to "us-east-1" region if region is not provided
      ✓ should use the service.provider region if present
      ✓ should check the metadata service and throw an error if no creds and no metadata response
      when there are no credentials
        ✓ should not require credentials for "package"
        ✓ should not require credentials for "print"
        ✓ should not require credentials for "invoke local"
        ✓ should not require credentials for "offline"
        ✓ should not require credentials for "offline start"
        ✓ should require credentials for "deploy"
        ✓ should require credentials for "deploy function"
        ✓ should require credentials for "deploy list"
        ✓ should require credentials for "deploy list functions"
        ✓ should require credentials for "info"
        ✓ should require credentials for "invoke"
        ✓ should require credentials for "logs"
        ✓ should require credentials for "metrics"
        ✓ should require credentials for "remove"
        ✓ should require credentials for "rollback"
        ✓ should require credentials for "rollback function"
        ✓ should accept credentials of the metadata service
        ✓ should not resolve the configured profile for "package"
        ✓ should still reject "package" outside of a service


  26 passing (281ms)

    ✓ should return the file content if a serverless.json file is found
    ✓ should return the file content if a serverless.js file found
    ✓ should return the resolved value if a promise-using serverless.js file found
    ✓ should throw an error, if serverless.js export not a plain object
    ✓ should look in the current working directory if servicePath is undefined

  renameService
    ✓ should set new service in serverless.yml and name in package.json
    ✓ should set new service in commented serverless.yml and name in package.json
    ✓ should set new service in commented serverless.yml without existing package.json
    ✓ should set new name of service in serverless.yml and name in package.json
    ✓ should set new name of service in commented serverless.yml and name in package.json
    ✓ should fail to set new service name in serverless.yml

  tracking
    ✓ Should ignore missing cacheDirPath (1010ms)
    ✓ Should cache failed requests and rerun then with sendPending (1008ms)
    ✓ Should ignore body procesing error (503ms)

  #yamlAstParser
    #addNewArrayItem()
      ✓ should add a top level object and item into the yaml file
      ✓ should add an item under the existing object which you specify
      ✓ should add a multiple level object and item into the yaml file
      ✓ should add an item under the existing multiple level object which you specify
      ✓ should add an item under partially existing multiple level object
      ✓ should add an item in the middle branch
      ✓ should add an item with multiple top level entries
      ✓ should do nothing when adding the existing item
Serverless: Serverless: Your serverless.yml has an invalid value with key: "service"
      ✓ should survive with invalid yaml
    #removeExistingArrayItem()
      ✓ should remove the existing top level object and item from the yaml file
      ✓ should remove the existing item under the object which you specify
      ✓ should remove the multiple level object and item from the yaml file
      ✓ should remove the existing item under the multiple level object which you specify
      ✓ should remove multilevel object from the middle branch
      ✓ should remove item from multilevel object from the middle branch
      ✓ should do nothing when you can not find the object which you specify
      ✓ should remove when with inline declaration of the array


  2064 passing (26s)
  10 pending

 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: calling a class method: should execute (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed


=== package
Serverless: Packaging service...
Serverless: Excluding development dependencies...
=== invoke local -f hello
{
    "ok": true
}
=== deploy
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
     Operating System:          linux
=== info
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
     Operating System:          linux
=== invoke -f hello
  Serverless Error ---------------------------------------
  AWS provider credentials not found. Learn how to set up AWS provider credentials in our docs here: <http://slss.io/aws-creds-setup>.
  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com
  Your Environment Information ---------------------------
     Operating System:          linux
cloudformation-template-create-stack.json
cloudformation-template-update-stack.json
serverless-state.json
test.zip
 M Dockerfile
 M lib/plugins/aws/lib/validate.js
 M lib/plugins/aws/lib/validate.test.js

~~~

**Assistant**

~~~
`sls package` works again without AWS credentials or a default profile. I ran the issue's exact `serverless.yml` with no credentials: it failed with the reported error before the fix, and now it writes the templates and zip to `.serverless`. The full mocha suite passes.

**Cause:** the AWS plugins share one `validate()` step. A recent change made it fail straight away when no credentials are found, whichever command is running, and packaging goes through that step too.

**Fix (`lib/plugins/aws/lib/validate.js`):** the early check now only runs for commands that always talk to AWS: `deploy`, `info`, `invoke`, `logs`, `metrics`, `remove` and `rollback`, including their subcommands. If the command isn't known, as when Serverless is used from code, the check still runs.

**What else changes:**
- **`invoke local`:** it had the same problem and now runs without credentials.
- **Plugin commands:** commands added by third-party plugins are no longer blocked by the early check. If one does make an AWS request, it still gets the same "credentials not found" message at that point.
- **Missing profile:** `package` no longer fails in this check when `serverless.yml` names a profile that doesn't exist on the machine, which is common in CI.

I added tests to `validate.test.js` for the commands that need credentials, those that don't, and the missing profile case.

**Not changed:** `sls deploy --noDeploy` still asks for credentials. The code still accepts that flag, but the AWS docs don't list it, and `sls package` does the same job.
~~~

Session completed.
