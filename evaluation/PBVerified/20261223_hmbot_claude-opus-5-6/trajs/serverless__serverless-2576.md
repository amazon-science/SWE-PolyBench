# serverless__serverless-2576

Local evaluation result: unresolved.

Submitted patch SHA-256: `50e8efa72df7c3f5b2cc4930c9d489dd790a00129913726714ed2af18a817e4b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cat lib/plugins/aws/lib/monitorStack.js; git log --oneline -5 -- lib/plugins/aws/lib/monitorStack.js; grep -rn "monitorStack" lib tests --include=*.js -l; grep -n '"scripts"' -A12 package.json; grep -rn "endsWith\|stackStatus" lib --include=*.js | grep -v tests
~~~

**Result 1**

~~~
exit code 0, 0.3s
'use strict';

const BbPromise = require('bluebird');
const async = require('async');
const chalk = require('chalk');

module.exports = {
  monitorStack(action, cfData, frequency) {
    // Skip monitoring if a deployment should not be performed
    if (this.options.noDeploy) return BbPromise.bind(this).then(BbPromise.resolve());

    // Skip monitoring if stack was already created
    if (cfData === 'alreadyCreated') return BbPromise.bind(this).then(BbPromise.resolve());

    // Monitor stack creation/update/removal
    const validStatuses = [
      'CREATE_COMPLETE',
      'UPDATE_COMPLETE',
      'DELETE_COMPLETE',
    ];
    const loggedEvents = [];
    const monitoredSince = new Date();
    monitoredSince.setSeconds(monitoredSince.getSeconds() - 5);

    let stackStatus = null;
    let stackLatestError = null;

    this.serverless.cli.log(`Checking Stack ${action} progress…`);

    return new BbPromise((resolve, reject) => {
      async.whilst(
        () => (validStatuses.indexOf(stackStatus) === -1),
        (callback) => {
          setTimeout(() => {
            const params = {
              StackName: cfData.StackId,
            };
            return this.provider.request('CloudFormation',
              'describeStackEvents',
              params,
              this.options.stage,
              this.options.region)
              .then((data) => {
                // Loop through stack events
                data.StackEvents.reverse().forEach((event) => {
                  const eventInRange = (monitoredSince < event.Timestamp);
                  const eventNotLogged = (loggedEvents.indexOf(event.EventId) === -1);
                  let eventStatus = event.ResourceStatus;
                  if (eventInRange && eventNotLogged) {
                    // Keep track of stack status
                    if (event.ResourceType === 'AWS::CloudFormation::Stack') {
                      stackStatus = eventStatus;
                    }
                    // Keep track of first failed event
                    if (eventStatus.endsWith('FAILED') && stackLatestError === null) {
                      stackLatestError = event;
                    }
                    // Log stack events
                    if (this.options.verbose) {
                      if (eventStatus.endsWith('FAILED')) {
                        eventStatus = chalk.red(eventStatus);
                      } else if (eventStatus.endsWith('PROGRESS')) {
                        eventStatus = chalk.yellow(eventStatus);
                      } else if (eventStatus.endsWith('COMPLETE')) {
                        eventStatus = chalk.green(eventStatus);
                      }
                      let eventLog = `CloudFormation - ${eventStatus} - `;
                      eventLog += `${event.ResourceType} - `;
                      eventLog += `${event.LogicalResourceId}`;
                      this.serverless.cli.consoleLog(eventLog);
                    } else {
                      this.serverless.cli.printDot();
                    }
                    // Prepare for next monitoring action
                    loggedEvents.push(event.EventId);
                  }
                });
                // Handle stack create/update/delete failures
                if ((stackLatestError && !this.options.verbose)
                || (stackStatus.endsWith('ROLLBACK_COMPLETE') && this.options.verbose)) {
                  this.serverless.cli.log('Deployment failed!');
                  let errorMessage = 'An error occurred while provisioning your stack: ';
                  errorMessage += `${stackLatestError.LogicalResourceId} - `;
                  errorMessage += `${stackLatestError.ResourceStatusReason}.`;
                  return reject(new this.serverless.classes.Error(errorMessage));
                }
                // Trigger next monitoring action
                return callback();
              })
              .catch((e) => {
                if (action === 'removal' && e.message.endsWith('does not exist')) {
                  // empty console.log for a prettier output
                  if (!this.options.verbose) this.serverless.cli.consoleLog('');
                  this.serverless.cli.log(`Stack ${action} finished…`);
                  resolve('DELETE_COMPLETE');
                } else {
                  reject(new this.serverless.classes.Error(e.message));
                }
              });
          }, frequency || 5000);
        },
        () => {
          // empty console.log for a prettier output
          if (!this.options.verbose) this.serverless.cli.consoleLog('');
          this.serverless.cli.log(`Stack ${action} finished…`);
          resolve(stackStatus);
        });
    });
  },
};
360bfb81 Merge branch 'master' into ellipsis
c7b7472a Update provider properties in plugins
df7692ac Introduce AwsProvider plugin
96111504 replace ... with ellipsis character in lib
ddc6e437 Update monitoring for verbose monitoring
lib/plugins/aws/remove/tests/index.js
lib/plugins/aws/remove/index.js
lib/plugins/aws/tests/monitorStack.js
lib/plugins/aws/tests/updateStack.js
lib/plugins/aws/rollback/index.js
lib/plugins/aws/lib/monitorStack.js
lib/plugins/aws/lib/updateStack.js
lib/plugins/aws/deploy/tests/createStack.js
lib/plugins/aws/deploy/index.js
lib/plugins/aws/deploy/lib/createStack.js
tests/all.js
49:  "scripts": {
50-    "test": "istanbul cover -x '**/*.test.js' node_modules/mocha/bin/_mocha tests/all -- -R spec --recursive",
51-    "lint": "eslint .",
52-    "simple-integration-test": "mocha tests/integration/simple-integration-test",
53-    "complex-integration-test": "mocha tests/integration/all"
54-  },
55-  "devDependencies": {
56-    "chai": "^3.5.0",
57-    "coveralls": "^2.11.12",
58-    "eslint": "^3.3.1",
59-    "eslint-config-airbnb": "^10.0.1",
60-    "eslint-config-airbnb-base": "^5.0.2",
61-    "eslint-plugin-import": "^1.13.0",
lib/plugins/aws/lib/monitorStack.js:25:    let stackStatus = null;
lib/plugins/aws/lib/monitorStack.js:32:        () => (validStatuses.indexOf(stackStatus) === -1),
lib/plugins/aws/lib/monitorStack.js:52:                      stackStatus = eventStatus;
lib/plugins/aws/lib/monitorStack.js:55:                    if (eventStatus.endsWith('FAILED') && stackLatestError === null) {
lib/plugins/aws/lib/monitorStack.js:60:                      if (eventStatus.endsWith('FAILED')) {
lib/plugins/aws/lib/monitorStack.js:62:                      } else if (eventStatus.endsWith('PROGRESS')) {
lib/plugins/aws/lib/monitorStack.js:64:                      } else if (eventStatus.endsWith('COMPLETE')) {
lib/plugins/aws/lib/monitorStack.js:80:                || (stackStatus.endsWith('ROLLBACK_COMPLETE') && this.options.verbose)) {
lib/plugins/aws/lib/monitorStack.js:91:                if (action === 'removal' && e.message.endsWith('does not exist')) {
lib/plugins/aws/lib/monitorStack.js:106:          resolve(stackStatus);
lib/classes/Utils.js:78:    if (filePath.endsWith('.json')) {
lib/classes/Utils.js:80:    } else if (filePath.endsWith('.yml') || filePath.endsWith('.yaml')) {

~~~

#### 2. bash

~~~
find lib tests -name "monitorStack*" -not -path "*/node_modules/*"; cat lib/plugins/aws/tests/monitorStack.js lib/plugins/aws/lib/tests/monitorStack.js 2>/dev/null; git log --oneline -5
~~~

**Result 2**

~~~
exit code 0, 0.2s
lib/plugins/aws/tests/monitorStack.js
lib/plugins/aws/lib/monitorStack.js
'use strict';

const expect = require('chai').expect;
const sinon = require('sinon');
const BbPromise = require('bluebird');
const Serverless = require('../../../Serverless');
const AwsProvider = require('../provider/awsProvider');
const CLI = require('../../../classes/CLI');
const monitorStack = require('../lib/monitorStack');

describe('monitorStack', () => {
  const serverless = new Serverless();
  const awsPlugin = {};

  beforeEach(() => {
    awsPlugin.serverless = serverless;
    awsPlugin.provider = new AwsProvider(serverless);
    awsPlugin.serverless.cli = new CLI(serverless);
    awsPlugin.options = {
      stage: 'dev',
      region: 'us-east-1',
    };

    Object.assign(awsPlugin, monitorStack);
  });

  describe('#monitorStack()', () => {
    it('should skip monitoring if the --noDeploy option is specified', () => {
      awsPlugin.options.noDeploy = true;
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };

      return awsPlugin.monitorStack('update', cfDataMock, 10).then(() => {
        expect(describeStackEventsStub.callCount).to.be.equal(0);
        awsPlugin.provider.request.restore();
      });
    });

    it('should skip monitoring if the stack was already created', () => {
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');

      return awsPlugin.monitorStack('update', 'alreadyCreated', 10).then(() => {
        expect(describeStackEventsStub.callCount).to.be.equal(0);
        awsPlugin.provider.request.restore();
      });
    });

    it('should keep monitoring until CREATE_COMPLETE stack status', () => {
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };
      const updateStartEvent = {
        StackEvents: [
          {
            EventId: '1a2b3c4d',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'CREATE_IN_PROGRESS',
          },
        ],
      };
      const updateFinishedEvent = {
        StackEvents: [
          {
            EventId: '1e2f3g4h',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'CREATE_COMPLETE',
          },
        ],
      };

      describeStackEventsStub.onCall(0).returns(BbPromise.resolve(updateStartEvent));
      describeStackEventsStub.onCall(1).returns(BbPromise.resolve(updateFinishedEvent));

      return awsPlugin.monitorStack('create', cfDataMock, 10).then((stackStatus) => {
        expect(describeStackEventsStub.callCount).to.be.equal(2);
        expect(describeStackEventsStub.calledWithExactly(
          'CloudFormation',
          'describeStackEvents',
          {
            StackName: cfDataMock.StackId,
          },
          awsPlugin.options.stage,
          awsPlugin.options.region
        )).to.be.equal(true);
        expect(stackStatus).to.be.equal('CREATE_COMPLETE');
        awsPlugin.provider.request.restore();
      });
    });

    it('should keep monitoring until UPDATE_COMPLETE stack status', () => {
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };
      const updateStartEvent = {
        StackEvents: [
          {
            EventId: '1a2b3c4d',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'UPDATE_IN_PROGRESS',
          },
        ],
      };
      const updateFinishedEvent = {
        StackEvents: [
          {
            EventId: '1e2f3g4h',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'UPDATE_COMPLETE',
          },
        ],
      };

      describeStackEventsStub.onCall(0).returns(BbPromise.resolve(updateStartEvent));
      describeStackEventsStub.onCall(1).returns(BbPromise.resolve(updateFinishedEvent));

      return awsPlugin.monitorStack('update', cfDataMock, 10).then((stackStatus) => {
        expect(describeStackEventsStub.callCount).to.be.equal(2);
        expect(describeStackEventsStub.calledWithExactly(
          'CloudFormation',
          'describeStackEvents',
          {
            StackName: cfDataMock.StackId,
          },
          awsPlugin.options.stage,
          awsPlugin.options.region
        )).to.be.equal(true);
        expect(stackStatus).to.be.equal('UPDATE_COMPLETE');
        awsPlugin.provider.request.restore();
      });
    });

    it('should keep monitoring until DELETE_COMPLETE stack status', () => {
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };
      const updateStartEvent = {
        StackEvents: [
          {
            EventId: '1a2b3c4d',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'DELETE_IN_PROGRESS',
          },
        ],
      };
      const updateFinishedEvent = {
        StackEvents: [
          {
            EventId: '1e2f3g4h',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'DELETE_COMPLETE',
          },
        ],
      };

      describeStackEventsStub.onCall(0).returns(BbPromise.resolve(updateStartEvent));
      describeStackEventsStub.onCall(1).returns(BbPromise.resolve(updateFinishedEvent));

      return awsPlugin.monitorStack('removal', cfDataMock, 10).then((stackStatus) => {
        expect(describeStackEventsStub.callCount).to.be.equal(2);
        expect(describeStackEventsStub.calledWithExactly(
          'CloudFormation',
          'describeStackEvents',
          {
            StackName: cfDataMock.StackId,
          },
          awsPlugin.options.stage,
          awsPlugin.options.region
        )).to.be.equal(true);
        expect(stackStatus).to.be.equal('DELETE_COMPLETE');
        awsPlugin.provider.request.restore();
      });
    });

    it('should keep monitoring until DELETE_COMPLETE or stack not found catch', () => {
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };
      const updateStartEvent = {
        StackEvents: [
          {
            EventId: '1a2b3c4d',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'DELETE_IN_PROGRESS',
          },
        ],
      };
      const stackNotFoundError = {
        message: 'Stack new-service-dev does not exist',
      };

      describeStackEventsStub.onCall(0).returns(BbPromise.resolve(updateStartEvent));
      describeStackEventsStub.onCall(1).returns(BbPromise.reject(stackNotFoundError));

      return awsPlugin.monitorStack('removal', cfDataMock, 10).then((stackStatus) => {
        expect(describeStackEventsStub.callCount).to.be.equal(2);
        expect(describeStackEventsStub.calledWithExactly(
          'CloudFormation',
          'describeStackEvents',
          {
            StackName: cfDataMock.StackId,
          },
          awsPlugin.options.stage,
          awsPlugin.options.region
        )).to.be.equal(true);
        expect(stackStatus).to.be.equal('DELETE_COMPLETE');
        awsPlugin.provider.request.restore();
      });
    });

    it('should output all stack events information with the --verbose option', () => {
      awsPlugin.options.verbose = true;
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };
      const updateStartEvent = {
        StackEvents: [
          {
            EventId: '1a2b3c4d',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'UPDATE_IN_PROGRESS',
          },
        ],
      };
      const updateFailedEvent = {
        StackEvents: [
          {
            EventId: '1e2f3g4h',
            LogicalResourceId: 'mochaS3',
            ResourceType: 'S3::Bucket',
            Timestamp: new Date(),
            ResourceStatus: 'CREATE_FAILED',
            ResourceStatusReason: 'Bucket already exists',
          },
        ],
      };
      const updateRollbackEvent = {
        StackEvents: [
          {
            EventId: '1i2j3k4l',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'UPDATE_ROLLBACK_IN_PROGRESS',
          },
        ],
      };
      const updateRollbackComplete = {
        StackEvents: [
          {
            EventId: '1m2n3o4p',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'ROLLBACK_COMPLETE',
          },
        ],
      };
      describeStackEventsStub.onCall(0).returns(BbPromise.resolve(updateStartEvent));
      describeStackEventsStub.onCall(1).returns(BbPromise.resolve(updateFailedEvent));
      describeStackEventsStub.onCall(2).returns(BbPromise.resolve(updateRollbackEvent));
      describeStackEventsStub.onCall(3).returns(BbPromise.resolve(updateRollbackComplete));

      return awsPlugin.monitorStack('update', cfDataMock, 10).catch((e) => {
        let errorMessage = 'An error occurred while provisioning your stack: ';
        errorMessage += 'mochaS3 - Bucket already exists.';
        expect(e.name).to.be.equal('ServerlessError');
        expect(e.message).to.be.equal(errorMessage);
        expect(describeStackEventsStub.callCount).to.be.equal(4);
        expect(describeStackEventsStub.calledWithExactly(
          'CloudFormation',
          'describeStackEvents',
          {
            StackName: cfDataMock.StackId,
          },
          awsPlugin.options.stage,
          awsPlugin.options.region
        )).to.be.equal(true);
        awsPlugin.provider.request.restore();
      });
    });

    it('should catch describeStackEvents error if stack was not in deleting state', () => {
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };
      const failedDescribeStackEvents = {
        message: 'Something went wrong.',
      };

      describeStackEventsStub.onCall(0).returns(BbPromise.reject(failedDescribeStackEvents));

      return awsPlugin.monitorStack('update', cfDataMock, 10).catch((e) => {
        expect(e.message).to.be.equal('Something went wrong.');
        expect(describeStackEventsStub.callCount).to.be.equal(1);
        expect(describeStackEventsStub.calledWithExactly(
          'CloudFormation',
          'describeStackEvents',
          {
            StackName: cfDataMock.StackId,
          },
          awsPlugin.options.stage,
          awsPlugin.options.region
        )).to.be.equal(true);
        awsPlugin.provider.request.restore();
      });
    });

    it('should throw an error and exit immediataley if statck status is *_FAILED', () => {
      const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');
      const cfDataMock = {
        StackId: 'new-service-dev',
      };
      const updateStartEvent = {
        StackEvents: [
          {
            EventId: '1a2b3c4d',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'UPDATE_IN_PROGRESS',
          },
        ],
      };
      const updateFailedEvent = {
        StackEvents: [
          {
            EventId: '1e2f3g4h',
            LogicalResourceId: 'mochaS3',
            ResourceType: 'S3::Bucket',
            Timestamp: new Date(),
            ResourceStatus: 'CREATE_FAILED',
            ResourceStatusReason: 'Bucket already exists',
          },
        ],
      };
      const updateRollbackEvent = {
        StackEvents: [
          {
            EventId: '1i2j3k4l',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'UPDATE_ROLLBACK_IN_PROGRESS',
          },
        ],
      };
      const updateRollbackFailedEvent = {
        StackEvents: [
          {
            EventId: '1m2n3o4p',
            LogicalResourceId: 'mocha',
            ResourceType: 'AWS::CloudFormation::Stack',
            Timestamp: new Date(),
            ResourceStatus: 'UPDATE_ROLLBACK_FAILED',
          },
        ],
      };

      describeStackEventsStub.onCall(0).returns(BbPromise.resolve(updateStartEvent));
      describeStackEventsStub.onCall(1).returns(BbPromise.resolve(updateFailedEvent));
      describeStackEventsStub.onCall(2).returns(BbPromise.resolve(updateRollbackEvent));
      describeStackEventsStub.onCall(3).returns(BbPromise.resolve(updateRollbackFailedEvent));

      return awsPlugin.monitorStack('update', cfDataMock, 10).catch((e) => {
        let errorMessage = 'An error occurred while provisioning your stack: ';
        errorMessage += 'mochaS3 - Bucket already exists.';
        expect(e.name).to.be.equal('ServerlessError');
        expect(e.message).to.be.equal(errorMessage);
        // callCount is 2 because Serverless will immediately exits and shows the error
        expect(describeStackEventsStub.callCount).to.be.equal(2);
        expect(describeStackEventsStub.calledWithExactly(
          'CloudFormation',
          'describeStackEvents',
          {
            StackName: cfDataMock.StackId,
          },
          awsPlugin.options.stage,
          awsPlugin.options.region
        )).to.be.equal(true);
        awsPlugin.provider.request.restore();
      });
    });
  });
});
5d4003db Merge pull request #2575 from serverless/dry-out-set-provider-usage
7880543d Merge pull request #2573 from serverless/fix-migration-docs
300e21be DRY out setProvider() usage
da2a6954 Fix v0 to v1 doc
604ac502 Merge pull request #2571 from jahangirmohammed/ScalaPortCrud-README

~~~

**Assistant**

~~~
The crash happens when a poll returns no in-range event for the stack itself, so `stackStatus` is still `null`. I'll write the tests first.
~~~

#### 3. edit

~~~
{
 "path": "lib/plugins/aws/tests/monitorStack.js",
 "old": "    it('should catch describeStackEvents error if stack was not in deleting state', () => {",
 "new": "    describe('when the first events do not contain a status of the stack yet', () => {\n      const cfDataMock = {\n        StackId: 'new-service-dev',\n      };\n      const stackEvent = (EventId, ResourceStatus, Timestamp) => ({\n        EventId,\n        LogicalResourceId: 'mocha',\n        ResourceType: 'AWS::CloudFormation::Stack',\n        Timestamp: Timestamp || new Date(),\n        ResourceStatus,\n      });\n      const firstResponses = {\n        'there are no events': () => [],\n        'all events are from a previous deployment': () => [\n          stackEvent('0a0b0c0d', 'UPDATE_COMPLETE', new Date(Date.now() - 60000)),\n        ],\n        'the 1st ResourceType is not \"AWS::CloudFormation::Stack\"': () => [\n          {\n            EventId: '1a2b3c4d',\n            LogicalResourceId: 'mochaS3',\n            ResourceType: 'S3::Bucket',\n            Timestamp: new Date(),\n            ResourceStatus: 'UPDATE_IN_PROGRESS',\n          },\n        ],\n      };\n      const finalStatuses = {\n        create: 'CREATE_COMPLETE',\n        update: 'UPDATE_COMPLETE',\n        removal: 'DELETE_COMPLETE',\n      };\n\n      Object.keys(firstResponses).forEach((description) => {\n        Object.keys(finalStatuses).forEach((action) => {\n          [false, true].forEach((verbose) => {\n            const mode = verbose ? 'with' : 'without';\n            it(`should keep monitoring the ${action} ${mode} --verbose if ${description}`, () => {\n              awsPlugin.options.verbose = verbose;\n              const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');\n              describeStackEventsStub.onCall(0).returns(BbPromise.resolve({\n                StackEvents: firstResponses[description](),\n              }));\n              describeStackEventsStub.onCall(1).returns(BbPromise.resolve({\n                StackEvents: [stackEvent('1e2f3g4h', finalStatuses[action])],\n              }));\n\n              return awsPlugin.monitorStack(action, cfDataMock, 10).then((stackStatus) => {\n                expect(describeStackEventsStub.callCount).to.be.equal(2);\n                expect(stackStatus).to.be.equal(finalStatuses[action]);\n                awsPlugin.provider.request.restore();\n              });\n            });\n          });\n        });\n      });\n\n      it('should still report a resource failure', () => {\n        const describeStackEventsStub = sinon.stub(awsPlugin.provider, 'request');\n        describeStackEventsStub.onCall(0).returns(BbPromise.resolve({ StackEvents: [] }));\n        describeStackEventsStub.onCall(1).returns(BbPromise.resolve({\n          StackEvents: [\n            {\n              EventId: '1e2f3g4h',\n              LogicalResourceId: 'mochaS3',\n              ResourceType: 'S3::Bucket',\n              Timestamp: new Date(),\n              ResourceStatus: 'CREATE_FAILED',\n              ResourceStatusReason: 'Bucket already exists',\n            },\n          ],\n        }));\n\n        return awsPlugin.monitorStack('update', cfDataMock, 10).then(\n          () => { throw new Error('monitorStack should have been rejected'); },\n          (e) => {\n            expect(e.name).to.be.equal('ServerlessError');\n            expect(e.message).to.be.equal('An error occurred while provisioning your stack: '\n              + 'mochaS3 - Bucket already exists.');\n            expect(describeStackEventsStub.callCount).to.be.equal(2);\n            awsPlugin.provider.request.restore();\n          });\n      });\n    });\n\n    it('should catch describeStackEvents error if stack was not in deleting state', () => {"
}
~~~

**Result 3**

~~~
Edited lib/plugins/aws/tests/monitorStack.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. bash

~~~
node_modules/.bin/mocha lib/plugins/aws/tests/monitorStack.js -R dot 2>&1 | grep -E "passing|failing|Error:|^ +[0-9]+\)" | sort | uniq -c | head -50
~~~

**Result 4**

~~~
exit code 0, 1.5s
      1       AssertionError: expected 'Cannot read properties of null (reading \'endsWith\')' to equal 'An error occurred while provisioning your stack: mochaS3 - Bucket already exists.'
     18      ServerlessError: Cannot read properties of null (reading 'endsWith')
      1   1) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the create without --verbose if there are no events:
      1   10) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the update with --verbose if all events are from a previous deployment:
      1   11) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the removal without --verbose if all events are from a previous deployment:
      1   12) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the removal with --verbose if all events are from a previous deployment:
      1   13) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the create without --verbose if the 1st ResourceType is not "AWS::CloudFormation::Stack":
      1   14) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the create with --verbose if the 1st ResourceType is not "AWS::CloudFormation::Stack":
      1   15) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the update without --verbose if the 1st ResourceType is not "AWS::CloudFormation::Stack":
      1   16) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the update with --verbose if the 1st ResourceType is not "AWS::CloudFormation::Stack":
      1   17) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the removal without --verbose if the 1st ResourceType is not "AWS::CloudFormation::Stack":
      1   18) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the removal with --verbose if the 1st ResourceType is not "AWS::CloudFormation::Stack":
      1   19 failing
      1   19) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should still report a resource failure:
      1   2) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the create with --verbose if there are no events:
      1   3) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the update without --verbose if there are no events:
      1   4) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the update with --verbose if there are no events:
      1   5) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the removal without --verbose if there are no events:
      1   6) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the removal with --verbose if there are no events:
      1   7) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the create without --verbose if all events are from a previous deployment:
      1   8) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the create with --verbose if all events are from a previous deployment:
      1   9 passing (479ms)
      1   9) monitorStack #monitorStack() when the first events do not contain a status of the stack yet should keep monitoring the update without --verbose if all events are from a previous deployment:

~~~

**Assistant**

~~~
All 19 new cases fail with the issue's error. Now the fix.
~~~

#### 5. edit

~~~
{
 "path": "lib/plugins/aws/lib/monitorStack.js",
 "old": "                // Handle stack create/update/delete failures\n                if ((stackLatestError && !this.options.verbose)\n                || (stackStatus.endsWith('ROLLBACK_COMPLETE') && this.options.verbose)) {",
 "new": "                // Handle stack create/update/delete failures\n                // (stackStatus is null until the first event of the stack itself was received)\n                if ((stackLatestError && !this.options.verbose)\n                || (stackStatus\n                  && stackStatus.endsWith('ROLLBACK_COMPLETE')\n                  && this.options.verbose)) {"
}
~~~

**Result 5**

~~~
Edited lib/plugins/aws/lib/monitorStack.js (1 replacement(s)).
~~~

#### 6. bash

~~~
{
 "command": "node_modules/.bin/mocha lib/plugins/aws/tests/monitorStack.js -R dot 2>&1 | tail -30; node_modules/.bin/eslint lib/plugins/aws; node_modules/.bin/mocha tests/all -R dot 2>&1 | grep -A60 -E \"passing\"; git status --short",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 15.0s
․Serverless: Checking Stack removal progress…
CloudFormation - DELETE_COMPLETE - AWS::CloudFormation::Stack - mocha
Serverless: Stack removal finished…
․Serverless: Checking Stack create progress…
..
Serverless: Stack create finished…
․Serverless: Checking Stack create progress…
CloudFormation - UPDATE_IN_PROGRESS - S3::Bucket - mochaS3
CloudFormation - CREATE_COMPLETE - AWS::CloudFormation::Stack - mocha
Serverless: Stack create finished…
․Serverless: Checking Stack update progress…
..
Serverless: Stack update finished…
․Serverless: Checking Stack update progress…
CloudFormation - UPDATE_IN_PROGRESS - S3::Bucket - mochaS3
CloudFormation - UPDATE_COMPLETE - AWS::CloudFormation::Stack - mocha
Serverless: Stack update finished…
․Serverless: Checking Stack removal progress…
..
Serverless: Stack removal finished…
․Serverless: Checking Stack removal progress…
CloudFormation - UPDATE_IN_PROGRESS - S3::Bucket - mochaS3
CloudFormation - DELETE_COMPLETE - AWS::CloudFormation::Stack - mocha
Serverless: Stack removal finished…
․Serverless: Checking Stack update progress…
.Serverless: Deployment failed!
․

  28 passing (720ms)


/testbed/lib/plugins/aws/info/index.js
  158:46  error  Strings must use singlequote  quotes
  186:50  error  Strings must use singlequote  quotes
  199:50  error  Strings must use singlequote  quotes

✖ 3 problems (3 errors, 0 warnings)

(node:203) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:203) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:203) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  560 passing (9s)
  3 failing

  1) Serverless #run() should resolve if help is displayed or no commands are entered:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/lib/Serverless.test.js
- /testbed/tests/all.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/Serverless.js
  - /testbed/lib/Serverless.test.js
  - /testbed/tests/all.js
      at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
      at Function.Module._load (node:internal/modules/cjs/loader:873:27)
      at Function.Module._load (node_modules/mock-require/index.js:14:22)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at lib/classes/PluginManager.js:59:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:58:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:83:10)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:54:10)
      at lib/Serverless.js:64:28
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  2) Serverless #getProvider() should return the provider object:
     AssertionError: expected false to deeply equal undefined
      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/Serverless.test.js:225:40)
      at processImmediate (node:internal/timers:466:21)

  3) Utils "before each" hook:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/lib/Serverless.test.js
- /testbed/tests/all.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/Serverless.js
  - /testbed/lib/Serverless.test.js
  - /testbed/tests/all.js
      at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
      at Function.Module._load (node:internal/modules/cjs/loader:873:27)
      at Function.Module._load (node_modules/mock-require/index.js:14:22)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at lib/classes/PluginManager.js:59:22
 M lib/plugins/aws/lib/monitorStack.js
 M lib/plugins/aws/tests/monitorStack.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
Three failures in the full suite look unrelated, so I'll check them against an untouched copy of HEAD.
~~~

#### 7. bash

~~~
{
 "command": "mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && node_modules/.bin/mocha tests/all -R dot 2>&1 | grep -E \"passing|failing|^  [0-9]\\)\"; cd /testbed; rm -rf /tmp/base; ls -la --time-style=full-iso npm-shrinkwrap.json lib/plugins/aws/lib/monitorStack.js; git diff --stat; git diff lib/plugins/aws/lib",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 8.9s
  541 passing (8s)
  3 failing
  1) Serverless #run() should resolve if help is displayed or no commands are entered:
  2) Serverless #getProvider() should return the provider object:
  3) Utils "before each" hook:
-rw-rw-r-- 1 root root   4900 2026-12-22 16:22:41.394405044 +0000 lib/plugins/aws/lib/monitorStack.js
-rw-rw-r-- 1 root root 350375 2025-08-28 02:35:22.000000000 +0000 npm-shrinkwrap.json
 lib/plugins/aws/lib/monitorStack.js   |    5 +-
 lib/plugins/aws/tests/monitorStack.js |   84 +
 npm-shrinkwrap.json                   | 9063 ++++++++++++++++++++++++++++++++-
 3 files changed, 8910 insertions(+), 242 deletions(-)
diff --git a/lib/plugins/aws/lib/monitorStack.js b/lib/plugins/aws/lib/monitorStack.js
index 3c3e49e8..23528046 100644
--- a/lib/plugins/aws/lib/monitorStack.js
+++ b/lib/plugins/aws/lib/monitorStack.js
@@ -76,8 +76,11 @@ module.exports = {
                   }
                 });
                 // Handle stack create/update/delete failures
+                // (stackStatus is null until the first event of the stack itself was received)
                 if ((stackLatestError && !this.options.verbose)
-                || (stackStatus.endsWith('ROLLBACK_COMPLETE') && this.options.verbose)) {
+                || (stackStatus
+                  && stackStatus.endsWith('ROLLBACK_COMPLETE')
+                  && this.options.verbose)) {
                   this.serverless.cli.log('Deployment failed!');
                   let errorMessage = 'An error occurred while provisioning your stack: ';
                   errorMessage += `${stackLatestError.LogicalResourceId} - `;

~~~

**Assistant**

~~~
`serverless deploy` no longer crashes with "Cannot read property 'endsWith' of null". It now keeps polling until CloudFormation reports a status for the stack.

**Cause:** the progress check in `lib/plugins/aws/lib/monitorStack.js` only knows the stack's status once it has seen a recent event for the stack itself. If a poll came back with no events, only events from an earlier deployment, or only events for other resources, the status was still `null` and the rollback check failed on it. This affected create, update and remove, with or without `--verbose`.

**Fix:** the rollback check now runs only once a stack status is known. Failures and rollbacks are reported as before.

**Tests:** I added 19 cases to `lib/plugins/aws/tests/monitorStack.js`. They cover those three situations for create, update and remove, with and without `--verbose`, plus one checking that a resource failure is still reported. All 19 failed with the issue's error before the fix and pass now.

The full suite has 560 passing and 3 failing. The same 3 fail on the original code: two in `Serverless` and one in `Utils`, two of them because of a missing `testPlugin` module. `npm-shrinkwrap.json` also shows as modified, but that was there before I started.

**Not changed:** in `--verbose` mode, if a stack finishes rolling back without any `*_FAILED` event (for example, an update cancelled by the user), the error message code would hit a similar `null` error. It's outside this issue and I haven't reproduced it, but it may be worth a follow-up.
~~~

Session completed.
