# serverless__serverless-5640

Local evaluation result: resolved.

Submitted patch SHA-256: `2243cdd863af29adc32f25f9476ae2a619c75dc0754751cc199c8c0c398ee0ca`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; grep -rn "variableSyntax\|A-Za-z0-9" lib docs --include=*.js --include=*.md | grep -v node_modules | head -50; grep -n '"test\|"lint\|mocha\|jest' package.json
~~~

#### 2. bash

~~~
cat lib/classes/Variables.js; git log --oneline -G"variableSyntax" -- lib/classes | head -20
~~~

**Result 1**

~~~
exit code 0, 0.4s
660804d4a Merge pull request #5335 from johnlim/master
9c4dce4dd Merge pull request #5949 from Psykyck/master
4eab0ca5a Merge branch 'master' into eg-api-key-error
 M Dockerfile
 M package-lock.json
lib/plugins/print/print.js:59:      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
lib/plugins/print/print.js:77:      if (this.cache.serviceProvider.variableSyntax) {
lib/plugins/print/print.js:78:        service.provider.variableSyntax = this.cache.serviceProvider.variableSyntax;
lib/plugins/print/print.js:103:        // Need to delete variableSyntax to avoid self-matching errors
lib/plugins/print/print.js:105:        delete service.provider.variableSyntax; // cached by adorn, restored by strip
lib/plugins/print/print.test.js:37:    serverless.service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}';
lib/plugins/print/print.test.js:261:        variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}",
lib/plugins/print/print.test.js:264:    serverless.service.provider.variableSyntax = "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}";
lib/plugins/print/print.test.js:277:        variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}",
lib/classes/Variables.test.js:43:    it('should not set variableSyntax in constructor', () => {
lib/classes/Variables.test.js:45:      expect(variablesInstance.variableSyntax).to.be.undefined;
lib/classes/Variables.test.js:50:    it('should set variableSyntax', () => {
lib/classes/Variables.test.js:52:      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:54:      expect(serverless.variables.variableSyntax).to.be.a('RegExp');
lib/classes/Variables.test.js:65:          expect(val.provider.variableSyntax).to.be.undefined;
lib/classes/Variables.test.js:450:        service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}'; // default
lib/classes/Variables.test.js:453:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:821:      it('should handle deep variables regardless of custom variableSyntax', () => {
lib/classes/Variables.test.js:822:        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:824:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:838:      it('should handle deep variable continuations regardless of custom variableSyntax', () => {
lib/classes/Variables.test.js:839:        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:841:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:855:      it('should handle deep variables regardless of recursion into custom variableSyntax', () => {
lib/classes/Variables.test.js:856:        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:858:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:876:      it('should handle deep variables in complex recursions of custom variableSyntax', () => {
lib/classes/Variables.test.js:877:        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:879:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:1263:      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:1265:      delete serverless.service.provider.variableSyntax;
lib/classes/Variables.test.js:1481:      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:1483:      delete serverless.service.provider.variableSyntax;
lib/classes/Service.js:24:      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
lib/classes/Variables.js:60:    this.variableSyntax = RegExp(this.service.provider.variableSyntax, 'g');
lib/classes/Variables.js:154:    const variableSyntaxProperty = this.service.provider.variableSyntax;
lib/classes/Variables.js:156:    this.service.provider.variableSyntax = undefined; // otherwise matches itself
lib/classes/Variables.js:164:            this.service.provider.variableSyntax = variableSyntaxProperty;
lib/classes/Variables.js:246:      property.value.match(this.variableSyntax));
lib/classes/Variables.js:294:      this.variableSyntax,
lib/classes/Variables.js:317:    const matches = property.match(this.variableSyntax);
lib/classes/Variables.js:496:          if (_.isString(value) && value.match(this.variableSyntax)) {
lib/classes/Variables.js:784:        if (_.isString(result) && result.match(this.variableSyntax)) {
lib/classes/Variables.js:799:    const variableContainer = variable.match(this.variableSyntax)[0];
lib/classes/Variables.js:835:        if (typeof reducedValue === 'string' && reducedValue.match(this.variableSyntax)) {
lib/classes/Service.test.js:34:        variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
lib/classes/Service.test.js:134:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
lib/classes/Service.test.js:165:        expect(serviceInstance.provider.variableSyntax).to.equal(
lib/classes/Service.test.js:189:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
lib/classes/Service.test.js:219:        expect(serviceInstance.provider.variableSyntax).to.equal(
54:    "test-bare": "node bin/test",
55:    "test": "istanbul cover -x \"**/*.test.js\" bin/test",
56:    "lint": "eslint . --cache",
59:    "simple-integration-test": "jest --maxWorkers=5 simple-suite",
60:    "complex-integration-test": "jest --maxWorkers=5 integration",
63:  "jest": {
64:    "testRegex": "(\\.|/)(tests)\\.js$",
65:    "testEnvironment": "node",
79:    "jest-cli": "^23.1.0",
83:    "mocha": "^5.2.0",
84:    "mocha-lcov-reporter": "^1.2.0",

~~~

**Result 2**

~~~
exit code 0, 0.3s
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const os = require('os');
const path = require('path');
const replaceall = require('replaceall');

const fse = require('../utils/fs/fse');
const logWarning = require('./Error').logWarning;
const PromiseTracker = require('./PromiseTracker');

/**
 * Maintainer's notes:
 *
 * This is a tricky class to modify and maintain.  A few rules on how it works...
 *
 * 0. The population of a service consists of pre-population, followed by population.  Pre-
 *   population consists of populating only those settings which are required for variable
 *   resolution.  Current examples include region and stage as they must be resolved to a
 *   concrete value before they can be used in the provider's `request` method (used by
 *   `getValueFromCf`, `getValueFromS3`, and `getValueFromSsm`) to resolve the associated values.
 *   Original issue: #4725
 * 1. All variable populations occur in generations.  Each of these generations resolves each
 *   present variable in the given object or property (i.e. terminal string properties and/or
 *   property parts) once.  This is to say that recursive resolutions should not be made.  This is
 *   because cyclic references are allowed [i.e. ${self:} and the like]) and doing so leads to
 *   dependency and dead-locking issues.  This leads to a problem with deep value population (i.e.
 *   populating ${self:foo.bar} when ${self:foo} has a value of {opt:bar}).  To pause that, one must
 *   pause population, noting the continued depth to traverse.  This motivated "deep" variables.
 *   Original issue #4687
 * 2. The resolution of variables can get very confusing if the same object is used multiple times.
 *   An example of this is the print command which *implicitly/invisibly* populates the
 *   serverless.yml and then *explicitly/visibily* renders the same file again, without the
 *   adornments that the framework's components make to the originally loaded service.  As a result,
 *   it is important to reset this object for each use.
 * 3. Note that despite some AWS code herein that this class is used in all plugins.  Obviously
 *   users avoid the AWS-specific variable types when targeting other clouds.
 */
class Variables {
  constructor(serverless) {
    this.serverless = serverless;
    this.service = this.serverless.service;
    this.tracker = new PromiseTracker();

    this.deep = [];
    this.deepRefSyntax = RegExp(/(\${)?deep:\d+(\.[^}]+)*()}?/);
    this.overwriteSyntax = RegExp(/\s*(?:,\s*)+/g);
    this.fileRefSyntax = RegExp(/^file\(([^?%*:|"<>]+?)\)/g);
    this.envRefSyntax = RegExp(/^env:/g);
    this.optRefSyntax = RegExp(/^opt:/g);
    this.selfRefSyntax = RegExp(/^self:/g);
    this.stringRefSyntax = RegExp(/(?:('|").*?\1)/g);
    this.cfRefSyntax = RegExp(/^(?:\${)?cf(\.[a-zA-Z0-9-]+)?:/g);
    this.s3RefSyntax = RegExp(/^(?:\${)?s3:(.+?)\/(.+)$/);
    this.ssmRefSyntax = RegExp(/^(?:\${)?ssm:([a-zA-Z0-9_.\-/]+)[~]?(true|false)?/);
  }

  loadVariableSyntax() {
    this.variableSyntax = RegExp(this.service.provider.variableSyntax, 'g');
  }

  initialCall(func) {
    this.deep = [];
    this.tracker.start();
    return func().finally(() => {
      this.tracker.stop();
      this.deep = [];
    });
  }

  // #############
  // ## SERVICE ##
  // #############
  disableDepedentServices(func) {
    const dependentServices = [
      { name: 'CloudFormation', method: 'getValueFromCf', original: this.getValueFromCf },
      { name: 'S3', method: 'getValueFromS3', original: this.getValueFromS3 },
      { name: 'SSM', method: 'getValueFromSsm', original: this.getValueFromSsm },
    ];
    const dependencyMessage = (configValue, serviceName) =>
      `Variable dependency failure: variable '${configValue}' references service ${
        serviceName} but using that service requires a concrete value to be called.`;
    // replace and then restore the methods for obtaining values from dependent services.  the
    // replacement naturally rejects dependencies on these services that occur during prepopulation.
    // prepopulation is, of course, the process of obtaining the required configuration for using
    // these services.
    dependentServices.forEach((dependentService) => { // knock out
      this[dependentService.method] = (variableString) => BbPromise.reject(
        dependencyMessage(variableString, dependentService.name));
    });
    return func()
      .finally(() => {
        dependentServices.forEach((dependentService) => { // restore
          this[dependentService.method] = dependentService.original;
        });
      });
  }
  prepopulateService() {
    const provider = this.serverless.getProvider('aws');
    if (provider) {
      const requiredConfigs = [
        _.assign({ name: 'region' }, provider.getRegionSourceValue()),
        _.assign({ name: 'stage' }, provider.getStageSourceValue()),
        {
          name: 'profile',
          value: this.service.provider.profile,
          path: 'serverless.service.provider.profile',
        },
        {
          name: 'credentials',
          value: this.service.provider.credentials,
          path: 'serverless.service.provider.credentials',
        },
        {
          name: 'credentials.accessKeyId',
          value: _.get(this, 'service.provider.credentials.accessKeyId'),
          path: 'serverless.service.provider.credentials.accessKeyId',
        },
        {
          name: 'credentials.secretAccessKey',
          value: _.get(this, 'service.provider.credentials.secretAccessKey'),
          path: 'serverless.service.provider.credentials.secretAccessKey',
        },
        {
          name: 'credentials.sessionToken',
          value: _.get(this, 'service.provider.credentials.sessionToken'),
          path: 'serverless.service.provider.credentials.sessionToken',
        },
      ];
      return this.disableDepedentServices(() => {
        const prepopulations = requiredConfigs.map(config =>
          this.popu
...[20763 characters omitted]...
       let deepProperties = variableString.replace(matchedFileRefString, '');
        deepProperties = deepProperties.slice(1).split('.');
        deepProperties.splice(0, 1);
        return this.getDeeperValue(deepProperties, valueToPopulateResolved)
          .then((deepValueToPopulateResolved) => {
            if (typeof deepValueToPopulateResolved === 'undefined') {
              const errorMessage = [
                'Invalid variable syntax when referencing',
                ` file "${referencedFileRelativePath}".`,
                ' Check if your javascript is returning the correct data.',
              ].join('');
              return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
            }
            return BbPromise.resolve(deepValueToPopulateResolved);
          });
      });
    }

    // Process everything except JS
    if (fileExtension !== 'js') {
      valueToPopulate = this.serverless.utils.readFileSync(referencedFileFullPath);
      if (matchedFileRefString !== variableString) {
        let deepProperties = variableString
          .replace(matchedFileRefString, '');
        if (deepProperties.substring(0, 1) !== ':') {
          const errorMessage = [
            'Invalid variable syntax when referencing',
            ` file "${referencedFileRelativePath}" sub properties`,
            ' Please use ":" to reference sub properties.',
          ].join('');
          return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
        }
        deepProperties = deepProperties.slice(1).split('.');
        return this.getDeeperValue(deepProperties, valueToPopulate);
      }
    }
    return BbPromise.resolve(valueToPopulate);
  }

  getValueFromCf(variableString) {
    const regionSuffix = variableString.split(':')[0].split('.')[1];
    const variableStringWithoutSource = variableString.split(':')[1].split('.');
    const stackName = variableStringWithoutSource[0];
    const outputLogicalId = variableStringWithoutSource[1];
    const options = { useCache: true };
    if (!_.isUndefined(regionSuffix)) {
      options.region = regionSuffix;
    }
    return this.serverless.getProvider('aws')
      .request('CloudFormation',
        'describeStacks',
        { StackName: stackName },
        options)
      .then((result) => {
        const outputs = result.Stacks[0].Outputs;
        const output = outputs.find(x => x.OutputKey === outputLogicalId);

        if (output === undefined) {
          const errorMessage = [
            'Trying to request a non exported variable from CloudFormation.',
            ` Stack name: "${stackName}"`,
            ` Requested variable: "${outputLogicalId}".`,
          ].join('');
          return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
        }
        return BbPromise.resolve(output.OutputValue);
      });
  }

  getValueFromS3(variableString) {
    const groups = variableString.match(this.s3RefSyntax);
    const bucket = groups[1];
    const key = groups[2];
    return this.serverless.getProvider('aws').request(
      'S3',
      'getObject',
      {
        Bucket: bucket,
        Key: key,
      },
      { useCache: true }) // Use request cache
      .then(response => BbPromise.resolve(response.Body.toString()))
      .catch((err) => {
        const errorMessage = `Error getting value for ${variableString}. ${err.message}`;
        return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
      });
  }

  getValueFromSsm(variableString) {
    const groups = variableString.match(this.ssmRefSyntax);
    const param = groups[1];
    const decrypt = (groups[2] === 'true');
    return this.serverless.getProvider('aws').request(
      'SSM',
      'getParameter',
      {
        Name: param,
        WithDecryption: decrypt,
      },
      { useCache: true }) // Use request cache
      .then(response => {
        const plainText = response.Parameter.Value;
        // Only if Secrets Manager. Parameter Store does not support JSON.
        if (param.startsWith('/aws/reference/secretsmanager')) {
          try {
            const json = JSON.parse(plainText);
            return BbPromise.resolve(json);
          } catch (err) {
            // return as plain text if value is not JSON
          }
        }
        return BbPromise.resolve(plainText);
      })
      .catch((err) => {
        if (err.statusCode !== 400) {
          return BbPromise.reject(new this.serverless.classes.Error(err.message));
        }

        return BbPromise.resolve(undefined);
      });
  }

  getDeepIndex(variableString) {
    const deepIndexReplace = RegExp(/^deep:|(\.[^}]+)*$/g);
    return variableString.replace(deepIndexReplace, '');
  }
  getVariableFromDeep(variableString) {
    const index = this.getDeepIndex(variableString);
    return this.deep[index];
  }
  getValueFromDeep(variableString) {
    const deepPrefixReplace = RegExp(/(?:^deep:)\d+\.?/g);
    const variable = this.getVariableFromDeep(variableString);
    const deepRef = variableString.replace(deepPrefixReplace, '');
    let ret = this.populateValue(variable);
    if (deepRef.length) { // if there is a deep reference remaining
      ret = ret.then((result) => {
        if (_.isString(result) && result.match(this.variableSyntax)) {
          const deepVariable = this.makeDeepVariable(result);
          return BbPromise.resolve(this.appendDeepVariable(deepVariable, deepRef));
        }
        return this.getDeeperValue(deepRef.split('.'), result);
      });
    }
    return ret;
  }

  makeDeepVariable(variable) {
    let index = this.deep.findIndex((item) => variable === item);
    if (index < 0) {
      index = this.deep.push(variable) - 1;
    }
    const variableContainer = variable.match(this.variableSyntax)[0];
    const variableString = this.cleanVariable(variableContainer).replace(/\s/g, '');
    return variableContainer
      .replace(/\s/g, '')
      .replace(variableString, `deep:${index}`);
  }
  appendDeepVariable(variable, subProperty) {
    const variableString = this.cleanVariable(variable);
    return variable.replace(variableString, `${variableString}.${subProperty}`);
  }

  /**
   * Get a value that is within the given valueToPopulate.  The deepProperties specify what value
   * to retrieve from the given valueToPopulate.  The trouble is that anywhere along this chain a
   * variable can be discovered.  If this occurs, to avoid cyclic dependencies, the resolution of
   * the deep value from the given valueToPopulate must be halted.  The discovered variable is thus
   * set aside into a "deep variable" (see makeDeepVariable).  The indexing into the given
   * valueToPopulate is then resolved with a replacement ${deep:${index}.${remaining.properties}}
   * variable (e.g. ${deep:1.foo}).  This pauses the population for continuation during the next
   * generation of evaluation (see getValueFromDeep)
   * @param deepProperties The "path" of properties to follow in obtaining the deeper value
   * @param valueToPopulate The value from which to obtain the deeper value
   * @returns {Promise} A promise resolving to the deeper value or to a `deep` variable that
   * will later resolve to the deeper value
   */
  getDeeperValue(deepProperties, valueToPopulate) {
    return BbPromise.reduce(deepProperties, (reducedValueParam, subProperty) => {
      let reducedValue = reducedValueParam;
      if (_.isString(reducedValue) && reducedValue.match(this.deepRefSyntax)) { // build mode
        reducedValue = this.appendDeepVariable(reducedValue, subProperty);
      } else { // get mode
        if (typeof reducedValue === 'undefined') {
          reducedValue = {};
        } else if (subProperty !== '' || '' in reducedValue) {
          reducedValue = reducedValue[subProperty];
        }
        if (typeof reducedValue === 'string' && reducedValue.match(this.variableSyntax)) {
          reducedValue = this.makeDeepVariable(reducedValue);
        }
      }
      return BbPromise.resolve(reducedValue);
    }, valueToPopulate);
  }

  warnIfNotFound(variableString, valueToPopulate) {
    if (
      valueToPopulate === null ||
      typeof valueToPopulate === 'undefined' ||
      (typeof valueToPopulate === 'object' && _.isEmpty(valueToPopulate))
    ) {
      let varType;
      if (variableString.match(this.envRefSyntax)) {
        varType = 'environment variable';
      } else if (variableString.match(this.optRefSyntax)) {
        varType = 'option';
      } else if (variableString.match(this.selfRefSyntax)) {
        varType = 'service attribute';
      } else if (variableString.match(this.fileRefSyntax)) {
        varType = 'file';
      } else if (variableString.match(this.ssmRefSyntax)) {
        varType = 'SSM parameter';
      }
      if (!_.isUndefined(varType)) {
        logWarning(`A valid ${varType} to satisfy the declaration '${
          variableString}' could not be found.`);
      }
    }
    return valueToPopulate;
  }
}

module.exports = Variables;
f95a99096 Append in Custom Syntax
8f8c27ae7 Handle scoped packages in ${file()} variables
2ebc65fe9 Fix Embedded Deep Variable in Variable String, within Override bug
534dda628 Fix #4973
63045fd20 Fix #4946
33759c273 Support returning promises from serverless.js
bf5a8c9fd Fix 4744 and associated
dc3a4aa6a Fix `print`, clean pre-population, fix cyclic bug
8c7db120a Add cases for all dependent services, and a variety of deep variable (DV) cases
4400ffc9e fix #4311 & #4734, separate PromiseTracker, minutiae
c18eb70a2 Eliminate Deadlocks, Report Hung Promises (#4687)
bca4da55b add support for serverless.js
8c1fe6dfc Refactor, simplify, correct, add tests
dea94bc31 Add significant variable usage corner cases
3e826ef59 Reworked remaining variable tests to use sinon chai notation
6ee4cd4df Fix Service class tests
5dce256f0 Ensure errorneous calls are properly exposed
f8787d428 Minor fixes
44aa158da Fix breaking test for custom variableSyntax usage
701187bc5 Update all variableSyntax usages

~~~

#### 3. bash

~~~
sed -n 225,560p lib/classes/Variables.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
        _.mapValues(current, addContext);
      }
    } else {
      results.push({ path: context, value: current });
    }
    return results;
  }

  /**
   * @typedef {TerminalProperty} TerminalPropertyPopulated
   * @property {Object} populated The populated value of the value at the path
   */
  /**
   * Populate the given terminal properties, returning promises to do so
   * @param properties The terminal properties to populate
   * @returns {Promise<TerminalPropertyPopulated[]>[]} The promises that will resolve to the
   * populated values of the given terminal properties
   */
  populateVariables(properties) {
    const variables = properties.filter(property =>
      _.isString(property.value) &&
      property.value.match(this.variableSyntax));
    return _.map(variables,
      variable => this.populateValue(variable.value, false)
        .then(populated => _.assign({}, variable, { populated })));
  }
  /**
   * Assign the populated values back to the target object
   * @param target The object to which the given populated terminal properties should be applied
   * @param populations The fully populated terminal properties
   * @returns {Promise<number>} resolving with the number of changes that were applied to the given
   * target
   */
  assignProperties(target, populations) { // eslint-disable-line class-methods-use-this
    return BbPromise.all(populations)
      .then((results) => results.forEach((result) => {
        if (result.value !== result.populated) {
          _.set(target, result.path, result.populated);
        }
      }));
  }
  /**
   * Populate the variables in the given object.
   * @param objectToPopulate The object to populate variables within.
   * @returns {Promise.<TResult>|*} A promise resolving to the in-place populated object.
   */
  populateObject(objectToPopulate) {
    return this.initialCall(() => this.populateObjectImpl(objectToPopulate));
  }
  populateObjectImpl(objectToPopulate) {
    const leaves = this.getProperties(objectToPopulate, true, objectToPopulate);
    const populations = this.populateVariables(leaves);
    if (populations.length === 0) {
      return BbPromise.resolve(objectToPopulate);
    }
    return this.assignProperties(objectToPopulate, populations)
      .then(() => this.populateObjectImpl(objectToPopulate));
  }
  // ##############
  // ## PROPERTY ##
  // ##############
  /**
   * Standard logic for cleaning a variable
   * Example: cleanVariable('${opt:foo}') => 'opt:foo'
   * @param match The variable match instance variable part
   * @returns {string} The cleaned variable match
   */
  cleanVariable(match) {
    let cleaned = match.replace(
      this.variableSyntax,
      (context, contents) => contents.trim()
    );
    if (!cleaned.match(/".*"|'.*'/)) {
      cleaned = cleaned.replace(/\s/g, '');
    }
    return cleaned;
  }
  /**
   * @typedef {Object} MatchResult
   * @property {String} match The original property value that matched the variable syntax
   * @property {String} variable The cleaned variable string that specifies the origin for the
   * property value
   */
  /**
   * Get matches against the configured variable syntax
   * @param property The property value to attempt extracting matches from
   * @returns {Object|String|MatchResult[]} The given property or the identified matches
   */
  getMatches(property) {
    if (typeof property !== 'string') {
      return property;
    }
    const matches = property.match(this.variableSyntax);
    if (!matches || !matches.length) {
      return property;
    }
    return _.map(matches, match => ({
      match,
      variable: this.cleanVariable(match),
    }));
  }
  /**
   * Populate the given matches, returning an array of Promises which will resolve to the populated
   * values of the given matches
   * @param {MatchResult[]} matches The matches to populate
   * @returns {Promise[]} Promises for the eventual populated values of the given matches
   */
  populateMatches(matches, property) {
    return _.map(matches, (match) => this.splitAndGet(match, property));
  }
  /**
   * Render the given matches and their associated results to the given value
   * @param value The value into which to render the given results
   * @param matches The matches on the given value where the results are to be rendered
   * @param results The results that are to be rendered to the given value
   * @returns {*} The populated value with the given results rendered according to the given matches
   */
  renderMatches(value, matches, results) {
    let result = value;
    for (let i = 0; i < matches.length; i += 1) {
      this.warnIfNotFound(matches[i].variable, results[i]);
      result = this.populateVariable(result, matches[i].match, results[i]);
    }
    return result;
  }
  /**
   * Populate the given value, recursively if root is true
   * @param valueToPopulate The value to populate variables within
   * @param root Whether the caller is the root populator and thereby whether to recursively
   * populate
   * @returns {PromiseLike<T>} A promise that resolves to the populated value, recursively if root
   * is true
   */
  populateValue(valueToPopulate, root) {
    const property = valueToPopulate;
    const matches = this.getMatches(property);
    if (!_.isArray(matches)) {
      return BbPromise.resolve(property);
    }
    const populations = this.populateMatches(matches, valueToPopulate);
    return BbPromise.all(populations)
      .then(results => this.renderMatches(property, matches, results))
      .then((result) => {
        if (root && matches.length) {
          return this.populateValue(result, root);
        }
        return result;
      });
  }
  /**
   * Populate variables in the given property.
   * @param propertyToPopulate The property to populate (replace variables with their values).
   * @returns {Promise.<TResult>|*} A promise resolving to the populated result.
   */
  populateProperty(propertyToPopulate) {
    return this.initialCall(() => this.populateValue(propertyToPopulate, true));
  }

  /**
   * Split the cleaned variable string containing one or more comma delimited variables and get a
   * final value for the entirety of the string
   * @param match The regex match containing both the variable string to split and get a final
   * value for as well as the originally matched string
   * @param property The original property string the given variable was extracted from
   * @returns {Promise} A promise resolving to the final value of the given variable
   */
  splitAndGet(match, property) {
    const parts = this.splitByComma(match.variable);
    if (parts.length > 1) {
      return this.overwrite(parts, match.match, property);
    }
    return this.getValueFromSource(parts[0], property);
  }
  /**
   * Populate a given property, given the matched string to replace and the value to replace the
   * matched string with.
   * @param propertyParam The property to replace the matched string with the value.
   * @param matchedString The string in the given property that was matched and is to be replaced.
   * @param valueToPopulate The value to replace the given matched string in the property with.
   * @returns {Promise.<TResult>|*} A promise resolving to the property populated with the given
   *  value for all instances of the given matched string.
   */
  populateVariable(propertyParam, matchedString, valueToPopulate) {
    let property = propertyParam;
    if (property === matchedString) { // total replacement
      property = valueToPopulate;
    } else if (_.isString(valueToPopulate)) { // partial replacement, string
      property = replaceall(matchedString, valueToPopulate, property);
    } else if (_.isNumber(valueToPopulate)) { // partial replacement, number
      property = replaceall(matchedString, String(valueToPopulate), property);
    } else {
      const errorMessage = [
        'Trying to populate non string value into',
        ` a string for variable ${matchedString}.`,
        ' Please make sure the value of the property is a string.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }
    return property;
  }
  // ###############
  // ## VARIABLES ##
  // ###############
  /**
   * Split a given string by whitespace padded commas excluding those within single or double quoted
   * strings.
   * @param string The string to split by comma.
   */
  splitByComma(string) {
    const input = string.trim();
    const stringMatches = [];
    let match = this.stringRefSyntax.exec(input);
    while (match) {
      stringMatches.push({
        start: match.index,
        end: this.stringRefSyntax.lastIndex,
      });
      match = this.stringRefSyntax.exec(input);
    }
    const commaReplacements = [];
    const contained = commaMatch => // curry the current commaMatch
      stringMatch => // check whether stringMatch containing the commaMatch
        stringMatch.start < commaMatch.index &&
        this.overwriteSyntax.lastIndex < stringMatch.end;
    match = this.overwriteSyntax.exec(input);
    while (match) {
      const matchContained = contained(match);
      const containedBy = stringMatches.find(matchContained);
      if (!containedBy) { // if uncontained, this comma respresents a splitting location
        commaReplacements.push({
          start: match.index,
          end: this.overwriteSyntax.lastIndex,
        });
      }
      match = this.overwriteSyntax.exec(input);
    }
    let prior = 0;
    const results = [];
    commaReplacements.forEach((replacement) => {
      results.push(input.slice(prior, replacement.start));
      prior = replacement.end;
    });
    results.push(input.slice(prior));
    return results;
  }
  /**
   * Resolve the given variable string that expresses a series of fallback values in case the
   * initial values are not valid, resolving each variable and resolving to the first valid value.
   * @param variableStrings The overwrite variables to populate and choose from.
   * @param variableMatch The original string from which the variables were extracted.
   * @returns {Promise.<TResult>|*} A promise resolving to the first validly populating variable
   *  in the given variable strings string.
   */
  overwrite(variableStrings, variableMatch, propertyString) {
    // A sentinel to rid rejected Promises, so any of resolved value can be used as fallback.
    const FAIL_TOKEN = {};
    const variableValues = variableStrings.map(variableString =>
      this.getValueFromSource(variableString, propertyString)
        .catch(unused => FAIL_TOKEN)); // eslint-disable-line no-unused-vars

    const validValue = value => (
      value !== null &&
      typeof value !== 'undefined' &&
      !(typeof value === 'object' && _.isEmpty(value))
    );
    return BbPromise.all(variableValues)
      .then(values => values.filter(v => v !== FAIL_TOKEN))
      .then(values => {
        let deepPropertyString = variableMatch;
        let deepProperties = 0;
        values.forEach((value, index) => {
          if (_.isString(value) && value.match(this.variableSyntax)) {
            deepProperties += 1;
            const deepVariable = this.makeDeepVariable(value);
            deepPropertyString = deepPropertyString.replace(
              variableStrings[index],
              this.cleanVariable(deepVariable));
          }
        });
        return deepProperties > 0 ?
          BbPromise.resolve(deepPropertyString) : // return deep variable replacement of original
          BbPromise.resolve(values.find(validValue));// resolve first valid value, else undefined
      });
  }
  /**
   * Given any variable string, return the value it should be populated with.
   * @param variableString The variable string to retrieve a value for.
   * @returns {Promise.<TResult>|*} A promise resolving to the given variables value.
   */
  getValueFromSource(variableString, propertyString) {
    let ret;
    if (this.tracker.contains(variableString)) {
      ret = this.tracker.get(variableString, propertyString);
    } else {
      if (variableString.match(this.envRefSyntax)) {
        ret = this.getValueFromEnv(variableString);
      } else if (variableString.match(this.optRefSyntax)) {
        ret = this.getValueFromOptions(variableString);
      } else if (variableString.match(this.selfRefSyntax)) {
        ret = this.getValueFromSelf(variableString);
      } else if (variableString.match(this.fileRefSyntax)) {
        ret = this.getValueFromFile(variableString);
      } else if (variableString.match(this.cfRefSyntax)) {
        ret = this.getValueFromCf(variableString);
      } else if (variableString.match(this.s3RefSyntax)) {
        ret = this.getValueFromS3(variableString);
      } else if (variableString.match(this.stringRefSyntax)) {
        ret = this.getValueFromString(variableString);
      } else if (variableString.match(this.ssmRefSyntax)) {
        ret = this.getValueFromSsm(variableString);
      } else if (variableString.match(this.deepRefSyntax)) {
        ret = this.getValueFromDeep(variableString);
      } else {
        const errorMessage = [
          `Invalid variable reference syntax for variable ${variableString}.`,
          ' You can only reference env vars, options, & files.',
          ' You can check our docs for more info.',
        ].join('');
        ret = BbPromise.reject(new this.serverless.classes.Error(errorMessage));
      }
      ret = this.tracker.add(variableString, ret, propertyString);
    }
    return ret;
  }

  getValueFromEnv(variableString) { // eslint-disable-line class-methods-use-this
    const requestedEnvVar = variableString.split(':')[1];
    let valueToPopulate;
    if (requestedEnvVar !== '' || '' in process.env) {
      valueToPopulate = process.env[requestedEnvVar];
    } else {
      valueToPopulate = process.env;
    }
    return BbPromise.resolve(valueToPopulate);
  }


~~~

#### 4. bash

~~~
sed -n 15,60p lib/classes/Service.test.js; echo -----; sed -n 440,520p lib/classes/Variables.test.js; echo ----; sed -n 45,125p lib/plugins/print/print.js; echo ----; sed -n 25,75p lib/plugins/print/print.test.js; sed -n 245,300p lib/plugins/print/print.test.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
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
        variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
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
-----
      let service;
      const makeDefault = () => ({
        service: 'my-service',
        provider: {
          name: 'aws',
        },
      });
      beforeEach(() => {
        service = makeDefault();
        // eslint-disable-next-line no-template-curly-in-string
        service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}'; // default
        serverless.variables.service = service;
        serverless.variables.loadVariableSyntax();
        delete service.provider.variableSyntax;
      });
      it('should properly replace self-references', () => {
        service.custom = {
          me: '${self:}', // eslint-disable-line no-template-curly-in-string
        };
        const expected = makeDefault();
        expected.custom = {
          me: expected,
        };
        return expect(serverless.variables.populateObject(service).then((result) => {
          expect(jc.stringify(result)).to.eql(jc.stringify(expected));
        })).to.be.fulfilled;
      });
      it('should properly populate embedded variables', () => {
        service.custom = {
          val0: 'my value 0',
          val1: '0', // eslint-disable-next-line no-template-curly-in-string
          val2: '${self:custom.val${self:custom.val1}}',
        };
        const expected = {
          val0: 'my value 0',
          val1: '0',
          val2: 'my value 0',
        };
        return expect(serverless.variables.populateObject(service.custom).then((result) => {
          expect(result).to.eql(expected);
        })).to.be.fulfilled;
      });
      it('should properly populate an overwrite with a default value that is a string', () => {
        service.custom = {
          val0: 'my value', // eslint-disable-next-line no-template-curly-in-string
          val1: '${self:custom.NOT_A_VAL1, self:custom.NOT_A_VAL2, "string"}',
        };
        const expected = {
          val0: 'my value',
          val1: 'string',
        };
        return expect(serverless.variables.populateObject(service.custom).then((result) => {
          expect(result).to.eql(expected);
        })).to.be.fulfilled;
      });
      it('should properly populate overwrites where the first value is valid', () => {
        service.custom = {
          val0: 'my value', // eslint-disable-next-line no-template-curly-in-string
          val1: '${self:custom.val0, self:custom.NOT_A_VAL1, self:custom.NOT_A_VAL2}',
        };
        const expected = {
          val0: 'my value',
          val1: 'my value',
        };
        return expect(serverless.variables.populateObject(service.custom).then((result) => {
          expect(result).to.eql(expected);
        })).to.be.fulfilled;
      });
      it('should properly populate overwrites where the middle value is valid', () => {
        service.custom = {
          val0: 'my value', // eslint-disable-next-line no-template-curly-in-string
          val1: '${self:custom.NOT_A_VAL1, self:custom.val0, self:custom.NOT_A_VAL2}',
        };
        const expected = {
          val0: 'my value',
          val1: 'my value',
        };
        return expect(serverless.variables.populateObject(service.custom).then((result) => {
          expect(result).to.eql(expected);
        })).to.be.fulfilled;
      });
----
    // service object treatment
    this.cache.serviceService = service.service;
    if (_.isObject(this.cache.serviceService)) {
      service.service = service.service.name;
      service.serviceObject = this.cache.serviceService;
    }
    // provider treatment and defaults
    this.cache.serviceProvider = service.provider;
    if (_.isString(this.cache.serviceProvider)) {
      service.provider = { name: this.cache.serviceProvider };
    }
    service.provider = _.merge({
      stage: 'dev',
      region: 'us-east-1',
      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
    }, service.provider);
  }
  strip(svc) {
    const service = svc;
    if (_.isObject(this.cache.serviceService)) {
      service.service = this.cache.serviceService;
      delete service.serviceObject;
    }
    if (_.isString(this.cache.serviceProvider)) {
      service.provider = this.cache.serviceProvider;
    } else { // is object
      if (!this.cache.serviceProvider.stage) {
        delete service.provider.stage;
      }
      if (!this.cache.serviceProvider.region) {
        delete service.provider.region;
      }
      if (this.cache.serviceProvider.variableSyntax) {
        service.provider.variableSyntax = this.cache.serviceProvider.variableSyntax;
      }
    }
  }
  print() {
    // #####################################################################
    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/classes/Variables.js ##
    // ##   there, see `populateService`                                  ##
    // ##   here, see below                                               ##
    // #####################################################################
    // ###################################################################
    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/classes/Service.js ##
    // ##   there, see `constructor` and `loadServiceFileParam`         ##
    // ##   here, see `strip` and `adorn`                               ##
    // ###################################################################
    // The *already loaded* Service (i.e. serverless.yml) is adorned with extras for use by the
    // framework and throughout its codebase.  We could try using the populated service but that
    // would require playing whack-a-mole on issues as changes are made to the service anywhere in
    // the codebase.  Avoiding that, this method must read the serverless.yml file itself, adorn it
    // as the Service class would and then populate it, reversing the adornments thereafter in
    // preparation for printing the service for the user.
    return getServerlessConfigFile(this.serverless.config.servicePath)
      .then((svc) => {
        const service = svc;
        this.adorn(service);
        // Need to delete variableSyntax to avoid self-matching errors
        this.serverless.variables.loadVariableSyntax();
        delete service.provider.variableSyntax; // cached by adorn, restored by strip
        this.serverless.variables.service = service;
        return this.serverless.variables.populateObject(service)
          .then((populated) => {
            let conf = populated;
            this.strip(conf);

            // dig into the object
            if (this.options.path) {
              const steps = this.options.path.split('.');
              for (const step of steps) {
                conf = conf[step];

                if (conf === undefined) {
                  return BbPromise.reject(
                    new this.serverless.classes.Error(`Path "${this.options.path}" not found`)
                  );
                }
              }
            }

----
    serverless.variables.options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    serverless.cli = new CLI(serverless);
    print = new PrintPlugin(serverless);
    print.serverless.cli = {
      consoleLog: sinon.spy(),
    };
  });

  afterEach(() => {
    serverless.service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}';
  });

  it('should print standard config', () => {
    const conf = {
      service: 'my-service',
      provider: {
        name: 'aws',
      },
    };
    getServerlessConfigFileStub.resolves(conf);

    return print.print().then(() => {
      const message = print.serverless.cli.consoleLog.args.join();

      expect(getServerlessConfigFileStub.calledOnce).to.equal(true);
      expect(print.serverless.cli.consoleLog.called).to.be.equal(true);
      expect(YAML.load(message)).to.eql(conf);
    });
  });

  it('should print standard config in JSON', () => {
    const conf = {
      service: 'my-service',
      provider: {
        name: 'aws',
      },
    };
    getServerlessConfigFileStub.resolves(conf);

    print.options = { format: 'json' };
    return print.print().then(() => {
      const message = print.serverless.cli.consoleLog.args.join();

      expect(getServerlessConfigFileStub.calledOnce).to.equal(true);
      expect(print.serverless.cli.consoleLog.called).to.be.equal(true);
      expect(JSON.parse(message)).to.eql(conf);
    });
  });

    return print.print().then(() => {
      const message = print.serverless.cli.consoleLog.args.join();

      expect(getServerlessConfigFileStub.calledOnce).to.equal(true);
      expect(print.serverless.cli.consoleLog.called).to.be.equal(true);
      expect(YAML.load(message)).to.eql(expected);
    });
  });

  it('should resolve using custom variable syntax', () => {
    const conf = {
      service: 'my-service',
      provider: {
        name: 'aws',
        stage: '${{opt:stage}}',
        variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}",
      },
    };
    serverless.service.provider.variableSyntax = "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}";
    getServerlessConfigFileStub.resolves(conf);

    serverless.processedInput = {
      commands: ['print'],
      options: { stage: 'dev', region: undefined },
    };

    const expected = {
      service: 'my-service',
      provider: {
        name: 'aws',
        stage: 'dev',
        variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}",
      },
    };

    return print.print().then(() => {
      const message = print.serverless.cli.consoleLog.args.join();

      expect(getServerlessConfigFileStub.calledOnce).to.equal(true);
      expect(print.serverless.cli.consoleLog.called).to.be.equal(true);
      expect(YAML.load(message)).to.eql(expected);
    });
  });

  it('should resolve custom variables', () => {
    const conf = {
      service: 'my-service',
      custom: { region: 'us-east-1' },
      provider: {
        name: 'aws',
        stage: '${opt:stage}',
        region: '${self:custom.region}',
      },
    };
    getServerlessConfigFileStub.resolves(conf);

~~~

#### 5. bash

~~~
git log --format='%h %s' -G"a-zA-Z0-9\._@|~:a-zA-Z|_@" -- lib/classes/Service.js lib/plugins/print/print.js lib/classes/Service.test.js; for c in $(git log --format=%h -G"variableSyntax: '" -- lib/classes/Service.js | head -8); do git show $c --stat --format='%h %s' | head -20; git show $c -- lib/classes/Service.js lib/classes/Service.test.js | grep variableSyntax; done; grep -rln "a-zA-Z0-9._@\|variableSyntax" . --include=* --exclude-dir=node_modules --exclude-dir=.git; grep -n -i -B3 -A12 "variableSyntax\|default value\|overwrit" docs/providers/aws/guide/variables.md; tail -n 60 bin/test; cat .mocharc* 2>/dev/null
~~~

#### 6. bash

~~~
sed -n 955,1330p lib/classes/Variables.test.js
~~~

**Result 5**

~~~
exit code 1, 1.4s
8f8c27ae7 Handle scoped packages in ${file()} variables
33759c273 Support returning promises from serverless.js
dc3a4aa6a Fix `print`, clean pre-population, fix cyclic bug
bca4da55b add support for serverless.js
6ee4cd4df Fix Service class tests
5dce256f0 Ensure errorneous calls are properly exposed
f8787d428 Minor fixes
701187bc5 Update all variableSyntax usages
33431cb45 Allow double-quoted and single-quoted variables
2b3181c36 Handle both single and double quoted strings
a1c8a37b9 Allow use of string as default values in variables
aab492f07 handle absolute paths with ~ in file()
8f8c27ae7 Handle scoped packages in ${file()} variables

 lib/classes/Service.js        |  2 +-
 lib/classes/Service.test.js   | 22 +++++++++++-----------
 lib/classes/Utils.js          |  2 +-
 lib/classes/Variables.js      |  4 ++--
 lib/classes/Variables.test.js | 33 +++++++++++++++++++++++++--------
 lib/plugins/print/print.js    |  2 +-
 6 files changed, 41 insertions(+), 24 deletions(-)
-      variableSyntax: '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
-        variableSyntax: '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}',
+        variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
-          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
+          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
         expect(serviceInstance.provider.variableSyntax).to.equal(
-          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
+          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
         expect(serviceInstance.provider.variableSyntax).to.equal(
-          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
+          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
         expect(serviceInstance.provider.variableSyntax).to.equal(
-          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
+          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
         expect(serviceInstance.provider.variableSyntax).to.equal(
-          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
+          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
-          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
+          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
33431cb45 Allow double-quoted and single-quoted variables

 lib/classes/Service.js        |  2 +-
 lib/classes/Service.test.js   |  2 +-
 lib/classes/Variables.js      |  2 +-
 lib/classes/Variables.test.js | 26 ++++++++++++++++++++++++--
 4 files changed, 27 insertions(+), 5 deletions(-)
-      variableSyntax: '\\${([ ~:a-zA-Z0-9._\'\",\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}',
-        variableSyntax: '\\${([ ~:a-zA-Z0-9._\'\",\\-\\/\\(\\)]+?)}',
+        variableSyntax: '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}',
2b3181c36 Handle both single and double quoted strings

 lib/classes/Service.js      | 2 +-
 lib/classes/Service.test.js | 2 +-
 lib/classes/Variables.js    | 2 +-
 3 files changed, 3 insertions(+), 3 deletions(-)
-      variableSyntax: '\\${([ ~:a-zA-Z0-9._\',\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ ~:a-zA-Z0-9._\'\",\\-\\/\\(\\)]+?)}',
-        variableSyntax: '\\${([ ~:a-zA-Z0-9._\',\\-\\/\\(\\)]+?)}',
+        variableSyntax: '\\${([ ~:a-zA-Z0-9._\'\",\\-\\/\\(\\)]+?)}',
a1c8a37b9 Allow use of string as default values in variables

 lib/classes/Service.js        |  2 +-
 lib/classes/Service.test.js   |  2 +-
 lib/classes/Variables.js      |  8 ++++++++
 lib/classes/Variables.test.js | 24 +++++++++++++++++++++++-
 4 files changed, 33 insertions(+), 3 deletions(-)
-      variableSyntax: '\\${([ ~:a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ ~:a-zA-Z0-9._\',\\-\\/\\(\\)]+?)}',
-        variableSyntax: '\\${([ ~:a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
+        variableSyntax: '\\${([ ~:a-zA-Z0-9._\',\\-\\/\\(\\)]+?)}',
aab492f07 handle absolute paths with ~ in file()

 lib/classes/Service.js        |  2 +-
 lib/classes/Service.test.js   |  2 +-
 lib/classes/Variables.js      |  9 +++++----
 lib/classes/Variables.test.js | 28 ++++++++++++++++++++++++++++
 4 files changed, 35 insertions(+), 6 deletions(-)
-      variableSyntax: '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ ~:a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
-        variableSyntax: '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
+        variableSyntax: '\\${([ ~:a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
714020e65 added unit tests for variables class

 lib/classes/Service.js                      |   4 +-
 lib/classes/Variables.js                    |  75 ++----
 lib/plugins/aws/deploy/tests/createStack.js |  12 -
 tests/all.js                                |   1 +
 tests/classes/Variables.js                  | 341 ++++++++++++++++++++++++++++
 5 files changed, 363 insertions(+), 70 deletions(-)
-      variableSyntax: '\\${([ a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ :a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
9ed7a2a76 overwrite functionality working

 lib/Serverless.js        |   5 +-
 lib/classes/Service.js   | 219 +----------------------------------
 lib/classes/Variables.js | 292 +++++++++++++++++++++++++++++++++++++++++++++++
 3 files changed, 301 insertions(+), 215 deletions(-)
-      variableSyntax: '\\${([a-zA-Z0-9._\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ a-zA-Z0-9._,\\-\\/\\(\\)]+?)}',
           this.defaults.variableSyntax = serverlessFile.provider.variableSyntax;
+        this.provider.variableSyntax = this.defaults.variableSyntax;
-    const variableSyntaxProperty = this.defaults.variableSyntax;
-    const variableSyntax = RegExp(variableSyntaxProperty, 'g');
-    this.defaults.variableSyntax = true;
-    this.serverless.service.defaults.variableSyntax = true;
-          if (typeof updatedProperty === 'string' && updatedProperty.match(variableSyntax)) {
-            updatedProperty.match(variableSyntax).forEach((matchedString) => {
-                .replace(variableSyntax, (match, varName) => varName.trim());
-    this.defaults.variableSyntax = variableSyntaxProperty;
-    this.serverless.service.defaults.variableSyntax = variableSyntaxProperty;
5dafeee38 basic new variable system

 lib/Serverless.js                                  |    5 +-
 lib/classes/Service.js                             |  485 ++++----
 lib/plugins/aws/index.js                           |    3 +-
 lib/plugins/aws/lib/validate.js                    |    6 +-
 lib/plugins/aws/tests/index.js                     |   34 +-
 lib/plugins/aws/tests/validate.js                  |   60 -
 .../templates/aws-java-gradle/serverless.env.yml   |   15 -
 .../templates/aws-java-maven/serverless.env.yml    |   15 -
 .../create/templates/aws-java-maven/serverless.yml |   14 +-
 .../create/templates/aws-nodejs/serverless.env.yml |   15 -
 .../create/templates/aws-nodejs/serverless.yml     |   16 +-
 .../create/templates/aws-python/serverless.env.yml |   15 -
 .../create/templates/aws-python/serverless.yml     |   14 +-
 lib/plugins/create/tests/create.js                 |    8 -
 tests/classes/PluginManager.js                     |    2 -
 tests/classes/Service.js                           | 1182 ++------------------
 16 files changed, 367 insertions(+), 1522 deletions(-)
-      variableSyntax: null,
+      variableSyntax: '\\${([a-zA-Z0-9._\\-\\/\\(\\)]+?)}',
-        if (serverlessYml.defaults && serverlessYml.defaults.variableSyntax) {
-          this.defaults.variableSyntax = serverlessYml.defaults.variableSyntax;
+        if (serverlessFile.defaults && serverlessFile.defaults.variableSyntax) {
+          this.defaults.variableSyntax = serverlessFile.defaults.variableSyntax;
+            ' is deprecated. The "stage", "region" & "variableSyntax" properties',
+          if (serverlessFile.defaults.variableSyntax) {
+            this.defaults.variableSyntax = serverlessFile.defaults.variableSyntax;
-        if (this.defaults && this.defaults.variableSyntax) {
-          varTemplateSyntax = RegExp(this.defaults.variableSyntax, 'g');
-          this.defaults.variableSyntax = true;
+        if (serverlessFile.provider.variableSyntax) {
+          this.defaults.variableSyntax = serverlessFile.provider.variableSyntax;
-            val.match(varTemplateSyntax).forEach((variableSyntax) => {
-              const variableString = variableSyntax
+    const variableSyntaxProperty = this.defaults.variableSyntax;
+    const variableSyntax = RegExp(variableSyntaxProperty, 'g');
+    this.defaults.variableSyntax = true;
+    this.serverless.service.defaults.variableSyntax = true;
+          if (typeof updatedProperty === 'string' && updatedProperty.match(variableSyntax)) {
+            updatedProperty.match(variableSyntax).forEach((matchedString) => {
+                .replace(variableSyntax, (match, varName) => varName.trim());
-                val = replaceall(variableSyntax, value, val);
-                    val = replaceall(variableSyntax, value, val);
-                    if (val !== variableSyntax) {
-                  if (val !== variableSyntax) {
-        if (this.defaults && this.defaults.variableSyntax) {
-          this.defaults.variableSyntax = varTemplateSyntax;
+    this.defaults.variableSyntax = variableSyntaxProperty;
+    this.serverless.service.defaults.variableSyntax = variableSyntaxProperty;
./docs/providers/aws/guide/variables.md
./lib/plugins/print/print.js
./lib/plugins/print/print.test.js
./lib/classes/Variables.test.js
./lib/classes/Service.js
./lib/classes/Variables.js
./lib/classes/Service.test.js
./lib/classes/Utils.test.js
./lib/classes/Utils.js
23-```yml
24-# serverless.yml file
25-yamlKeyXYZ: ${variableSource} # see list of current variable sources below
26:# this is an example of providing a default value as the second parameter
27-otherYamlKey: ${variableSource, defaultValue}
28-```
29-
30-You can define your own variable syntax (regex) if it conflicts with CloudFormation's syntax.
31-
32-**Note:** You can only use variables in `serverless.yml` property **values**, not property keys. So you can't use variables to generate dynamic logical IDs in the custom resources section for example.
33-
34-## Current variable sources:
35-
36-- [Environment variables](#referencing-environment-variables)
37-- [CLI options](#referencing-cli-options)
38-- [Other properties defined in `serverless.yml`](#reference-properties-in-serverlessyml)
--
509-
510-In the above example, if you pass `dev` as a stage option, the framework will look for the `dev_arn` environment variable. If you pass `production`, the framework will look for `production_arn`, and so on. This allows you to creatively use multiple variables by using a certain naming pattern without having to update the values of these variables constantly. You can go as deep as you want in your nesting, and can reference variables at any level of nesting from any source (env, opt, self or file).
511-
512:## Overwriting Variables
513:The Serverless framework gives you an intuitive way to reference multiple variables as a fallback strategy in case one of the variables is missing. This way you'll be able to use a default value from a certain source, if the variable from another source is missing.
514-
515-For example, if you want to reference the stage you're deploying to, but you don't want to keep on providing the `stage` option in the CLI. What you can do in `serverless.yml` is:
516-
517-```yml
518-service: new-service
519-provider:
520-  name: aws
521-  stage: dev
522-custom:
523-  myStage: ${opt:stage, self:provider.stage}
524-  myRegion: ${opt:region, 'us-west-1'}
525-
--
533-You can have as many variable references as you want, from any source you want, and each of them can be of different type and different name.
534-
535-## Using Custom Variable Syntax
536:In some cases, the `${xxx}` variable syntax conflicts with some CloudFormation functionality. In that case you can provide a custom syntax to overwrite our default `${xxx}` syntax by setting the `provider.variableSyntax` property to the desired regex:
537-
538-```yml
539-service: new-service
540-
541-provider:
542-  name: aws
543-  runtime: nodejs6.10
544:  variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}" # notice the double quotes for yaml to ignore the escape characters!
545:#  variableSyntax: "\\${((?!AWS)[ ~:a-zA-Z0-9._@'\",\\-\\/\\(\\)]+?)}" # Use this for allowing CloudFormation Pseudo-Parameters in your serverless.yml -- e.g. ${AWS::Region}. All other Serverless variables work as usual.
546-
547-custom:
548-  myStage: ${{opt:stage}}
549-```
550:In this example, we're overwriting the default regex for our variable syntax. So whenever you define variables, you now need to use `${{}}` instead of `${}` (double curly brackets).
551-
552-## Migrating serverless.env.yml
553-Previously we used the `serverless.env.yml` file to track Serverless Variables. It was a completely different system with different concepts. To migrate your variables from `serverless.env.yml`, you'll need to decide where you want to store your variables.
554-
555-**Using a config file:** You can still use `serverless.env.yml`, but the difference now is that you can structure the file however you want, and you'll need to reference each variable/property correctly in `serverless.yml`. For more info, you can check the file reference section above.
556-
557-**Using the same `serverless.yml` file:** You can store your variables in `serverless.yml` if they don't contain sensitive data, and then reference them elsewhere in the file using `self:someProperty`. For more info, you can check the self reference section above.
558-
559-**Using environment variables:** You can instead store your variables in environment variables and reference them with `env.someEnvVar`. For more info, you can check the environment variable reference section above.
560-
561-**Making your variables stage/region specific:** `serverless.env.yml` allowed you to have different values for the same variable based on the stage/region you're deploying to. You can achieve the same result by using the nesting functionality of the new variable system. For example, if you have two different ARNs, one for `dev` stage and the other for `prod` stage, you can do the following: `${env:${opt:stage}_arn}`. This will make sure the correct env var is referenced based on the stage provided as an option. Of course you'll need to export both `dev_arn` and `prod_arn` env vars on your local system.
562-
#!/usr/bin/env node

'use strict';

process.on('unhandledRejection', err => {
  throw err;
});

if (!process.env.FORCE_COLOR) process.env.FORCE_COLOR = '0';

if (process.argv.length <= 2) {
  process.argv.push(
    '!(node_modules)/**/*.test.js',
    '--require=sinon-bluebird',
    '-R',
    'spec',
    '--recursive',
    '--no-exit'
  );
}

require('mocha/bin/_mocha');

~~~

**Result 6**

~~~
exit code 0, 0.2s
          };
          const expected = {
            val1: 'my-async-value-1',
            val2: 'my-async-value-1',
            val3: 'my-async-value-1',
            val0: 'my-async-value-1',
          };
          return serverless.variables.populateObject(service.custom)
            .should.become(expected);
        });
        it('should populate any given variable only once regardless of ordering or reference count',
          () => {
            makeTempFile(asyncFileName, asyncContent);
            service.custom = {
              val9: '${self:custom.val7}', // eslint-disable-line no-template-curly-in-string
              val7: '${self:custom.val5}', // eslint-disable-line no-template-curly-in-string
              val5: '${self:custom.val3}', // eslint-disable-line no-template-curly-in-string
              val3: '${self:custom.val1}', // eslint-disable-line no-template-curly-in-string
              val1: '${self:custom.val0}', // eslint-disable-line no-template-curly-in-string
              val2: '${self:custom.val1}', // eslint-disable-line no-template-curly-in-string
              val4: '${self:custom.val3}', // eslint-disable-line no-template-curly-in-string
              val6: '${self:custom.val5}', // eslint-disable-line no-template-curly-in-string
              val8: '${self:custom.val7}', // eslint-disable-line no-template-curly-in-string
              val0: `\${file(${asyncFileName}):str}`,
            };
            const expected = {
              val9: 'my-async-value-1',
              val7: 'my-async-value-1',
              val5: 'my-async-value-1',
              val3: 'my-async-value-1',
              val1: 'my-async-value-1',
              val2: 'my-async-value-1',
              val4: 'my-async-value-1',
              val6: 'my-async-value-1',
              val8: 'my-async-value-1',
              val0: 'my-async-value-1',
            };
            return serverless.variables.populateObject(service.custom)
              .should.become(expected);
          });
        it('should populate async objects with contained variables',
          () => {
            makeTempFile(asyncFileName, asyncContent);
            serverless.variables.options = {
              stage: 'dev',
            };
            service.custom = {
              obj: `\${file(${asyncFileName}):obj}`,
            };
            const expected = {
              obj: {
                val0: 'my-async-value-1',
                val1: 'dev',
              },
            };
            return serverless.variables.populateObject(service.custom)
              .should.become(expected);
          });
        it('should populate variables from filesnames including \'@\',  e.g scoped npm packages',
          () => {
            const fileName = `./node_modules/@scoped-org/${asyncFileName}`;
            makeTempFile(
              fileName,
              asyncContent
            );
            service.custom = {
              val0: `\${file(${fileName}):str}`,
            };
            const expected = {
              val0: 'my-async-value-1',
            };
            return serverless.variables
              .populateObject(service.custom)
              .should.become(expected);
          });
        const selfFileName = 'self.yml';
        const selfContent = `foo: baz
bar: \${self:custom.self.foo}
`;
        it('should populate a "cyclic" reference across an unresolved dependency (issue #4687)',
          () => {
            makeTempFile(selfFileName, selfContent);
            service.custom = {
              self: `\${file(${selfFileName})}`,
            };
            const expected = {
              self: {
                foo: 'baz',
                bar: 'baz',
              },
            };
            return serverless.variables.populateObject(service.custom)
              .should.become(expected);
          });
        const emptyFileName = 'empty.js';
        const emptyContent = `'use strict';
module.exports = {
  func: () => ({ value: 'a value' }),
}
`;
        it('should reject population of an attribute not exported from a file',
          () => {
            makeTempFile(emptyFileName, emptyContent);
            service.custom = {
              val: `\${file(${emptyFileName}):func.notAValue}`,
            };
            return serverless.variables.populateObject(service.custom)
              .should.be.rejectedWith(serverless.classes.Error,
                'Invalid variable syntax when referencing file');
          });
      });
    });
  });

  describe('#populateProperty()', () => {
    beforeEach(() => {
      serverless.variables.loadVariableSyntax();
    });

    it('should call overwrite if overwrite syntax provided', () => {
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'my stage is ${opt:stage, self:provider.stage}';
      serverless.variables.options = { stage: 'dev' };
      serverless.service.provider.stage = 'prod';
      return serverless.variables.populateProperty(property)
        .should.eventually.eql('my stage is dev');
    });

    it('should allow a single-quoted string if overwrite syntax provided', () => {
      // eslint-disable-next-line no-template-curly-in-string
      const property = "my stage is ${opt:stage, 'prod'}";
      serverless.variables.options = {};
      return serverless.variables.populateProperty(property)
        .should.eventually.eql('my stage is prod');
    });

    it('should allow a double-quoted string if overwrite syntax provided', () => {
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'my stage is ${opt:stage, "prod"}';
      serverless.variables.options = {};
      return serverless.variables.populateProperty(property)
        .should.eventually.eql('my stage is prod');
    });

    it('should call getValueFromSource if no overwrite syntax provided', () => {
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'my stage is ${opt:stage}
...[462 characters omitted]...
/some/path/to/invalidparam';
      const property = `\${ssm:${param}}`;
      const error = new serverless.classes.Error(`Parameter ${param} not found.`, 400);
      const requestStub = sinon.stub(awsProvider, 'request', () => BbPromise.reject(error));
      const warnIfNotFoundSpy = sinon.spy(serverless.variables, 'warnIfNotFound');

      return serverless.variables.populateProperty(property)
        .should.become(undefined)
        .then(() => {
          expect(requestStub.callCount).to.equal(1);
          expect(warnIfNotFoundSpy.callCount).to.equal(1);
        })
        .finally(() => {
          requestStub.restore();
          warnIfNotFoundSpy.restore();
        });
    });

    it('should throw an Error if the SSM request fails', () => {
      const options = {
        stage: 'prod',
        region: 'us-east-1',
      };
      serverless.variables.options = options;
      const awsProvider = new AwsProvider(serverless, options);
      const param = '/some/path/to/invalidparam';
      const property = `\${ssm:${param}}`;
      const error = new serverless.classes.Error('Some random failure.', 123);
      const requestStub = sinon.stub(awsProvider, 'request', () => BbPromise.reject(error));
      return serverless.variables.populateProperty(property)
        .should.be.rejectedWith(serverless.classes.Error)
        .then(() => expect(requestStub.callCount).to.equal(1))
        .finally(() => requestStub.restore());
    });

    it('should run recursively if nested variables provided', () => {
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'my stage is ${env:${opt:name}}';
      process.env.TEST_VAR = 'dev';
      serverless.variables.options = { name: 'TEST_VAR' };
      return serverless.variables.populateProperty(property)
        .should.eventually.eql('my stage is dev')
        .then().finally(() => { delete process.env.TEST_VAR; });
    });
    it('should run recursively through many nested variables', () => {
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'my stage is ${env:${opt:name}}';
      process.env.TEST_VAR = 'dev';
      serverless.variables.options = {
        name: 'T${opt:lvl0}',
        lvl0: 'E${opt:lvl1}',
        lvl1: 'S${opt:lvl2}',
        lvl2: 'T${opt:lvl3}',
        lvl3: '_${opt:lvl4}',
        lvl4: 'V${opt:lvl5}',
        lvl5: 'A${opt:lvl6}',
        lvl6: 'R',
      };
      return serverless.variables.populateProperty(property)
        .should.eventually.eql('my stage is dev')
        .then().finally(() => { delete process.env.TEST_VAR; });
    });
  });

  describe('#populateVariable()', () => {
    it('should populate string variables as sub string', () => {
      const valueToPopulate = 'dev';
      const matchedString = '${opt:stage}'; // eslint-disable-line no-template-curly-in-string
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'my stage is ${opt:stage}';
      serverless.variables.populateVariable(property, matchedString, valueToPopulate)
        .should.eql('my stage is dev');
    });

    it('should populate number variables as sub string', () => {
      const valueToPopulate = 5;
      const matchedString = '${opt:number}'; // eslint-disable-line no-template-curly-in-string
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'your account number is ${opt:number}';
      serverless.variables.populateVariable(property, matchedString, valueToPopulate)
        .should.eql('your account number is 5');
    });

    it('should populate non string variables', () => {
      const valueToPopulate = 5;
      const matchedString = '${opt:number}'; // eslint-disable-line no-template-curly-in-string
      const property = '${opt:number}'; // eslint-disable-line no-template-curly-in-string
      return serverless.variables.populateVariable(property, matchedString, valueToPopulate)
        .should.equal(5);
    });

    it('should throw error if populating non string or non number variable as sub string', () => {
      const valueToPopulate = {};
      const matchedString = '${opt:object}'; // eslint-disable-line no-template-curly-in-string
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'your account number is ${opt:object}';
      return expect(() =>
        serverless.variables.populateVariable(property, matchedString, valueToPopulate))
        .to.throw(serverless.classes.Error);
    });
  });

  describe('#splitByComma', () => {
    it('should return a given empty string', () => {
      const input = '';
      const expected = [input];
      expect(serverless.variables.splitByComma(input)).to.eql(expected);
    });
    it('should return a undelimited string', () => {
      const input = 'foo:bar';
      const expected = [input];
      expect(serverless.variables.splitByComma(input)).to.eql(expected);
    });
    it('should split basic comma delimited strings', () => {
      const input = 'my,values,to,split';
      const expected = ['my', 'values', 'to', 'split'];
      expect(serverless.variables.splitByComma(input)).to.eql(expected);
    });
    it('should remove leading and following white space', () => {
      const input = ' \t\nfoobar\n\t ';
      const expected = ['foobar'];
      expect(serverless.variables.splitByComma(input)).to.eql(expected);
    });
    it('should remove white space surrounding commas', () => {
      const input = 'a,b ,c , d, e  ,  f\t,g\n,h,\ti,\nj,\t\n , \n\tk';
      const expected = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k'];
      expect(serverless.variables.splitByComma(input)).to.eql(expected);
    });
    it('should ignore quoted commas', () => {
      const input = '",", \',\', ",\', \',\'", "\',\', \',\'", \',", ","\', \'",", ","\'';
      const expected = [
        '","',
        '\',\'',
        '",\', \',\'"',
        '"\',\', \',\'"',
        '\',", ","\'',
        '\'",", ","\'',
      ];
      expect(serverless.variables.splitByComma(input)).to.eql(expected);
    });
    it('should deal with a combination of these cases', () => {
      const input = ' \t\n\'a\'\t\n , \n\t"foo,bar", opt:foo, ",", \',\', "\',\', \',\'", foo\n\t ';
      const expected = ['\'a\'', '"foo,bar"', 'opt:foo', '","', '\',\'', '"\',\', \',\'"', 'foo'];
      expect(serverless.variables.splitByComma(input)).to.eql(expected);
    });
  });

  describe('#overwrite()', () => {
    beforeEach(() => {
      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
      serverless.variables.loadVariableSyntax();
      delete serverless.service.provider.variableSyntax;
    });
    it('should overwrite undefined and null values', () => {
      const getValueFromSourceStub = sinon.stub(serverless.variables, 'getValueFromSource');
      getValueFromSourceStub.onCall(0).resolves(undefined);
      getValueFromSourceStub.onCall(1).resolves(null);
      getValueFromSourceStub.onCall(2).resolves('variableValue');
      return serverless.variables.overwrite(['opt:stage', 'env:stage', 'self:provider.stage'])
        .should.be.fulfilled
        .then((valueToPopulate) => {
          expect(valueToPopulate).to.equal('variableValue');
          expect(getValueFromSourceStub).to.have.been.calledThrice;
        })
        .finally(() => getValueFromSourceStub.restore());
    });

    it('should overwrite empty object values', () => {
      const getValueFromSourceStub = sinon.stub(serverless.variables, 'getValueFromSource');
      getValueFromSourceStub.onCall(0).resolves({});
      getValueFromSourceStub.onCall(1).resolves('variableValue');
      return serverless.variables.overwrite(['opt:stage', 'env:stage']).should.be.fulfilled
        .then((valueToPopulate) => {
          expect(valueToPopulate).to.equal('variableValue');
          expect(getValueFromSourceStub).to.have.been.calledTwice;
        })
        .finally(() => getValueFromSourceStub.restore());
    });

    it('should not overwrite 0 values', () => {
      const getValueFromSourceStub = sinon.stub(serverless.variables, 'getValueFromSource');
      getValueFromSourceStub.onCall(0).resolves(0);
      getValueFromSourceStub.onCall(1).resolves('variableValue');
      return serverless.variables.overwrite(['opt:stage', 'env:stage']).should.become(0)
        .then().finally(() => getValueFromSourceStub.restore());
    });

    it('should not overwrite false values', () => {
      const getValueFromSourceStub = sinon.stub(serverless.variables, 'getValueFromSource');
      getValueFromSourceStub.onCall(0).resolves(false);
      getValueFromSourceStub.onCall(1).resolves('variableValue');
      return serverless.variables.overwrite(['opt:stage', 'env:stage']).should.become(false)
        .then().finally(() => getValueFromSourceStub.restore());
    });

    it('should skip getting values once a value has been found', () => {
      const getValueFromSourceStub = sinon.stub(serverless.variables, 'getValueFromSource');
      getValueFromSourceStub.onCall(0).resolves(undefined);
      getValueFromSourceStub.onCall(1).resolves('variableValue');
      getValueFromSourceStub.onCall(2).resolves('variableValue2');
      return serverless.variables.overwrite(['opt:stage', 'env:stage', 'self:provider.stage'])
        .should.be.fulfilled
        .then(valueToPopulate => expect(valueToPopulate).to.equal('variableValue'))
        .finally(() => getValueFromSourceStub.restore());
    });
    it('should properly handle string values containing commas', () => {
      const str = '"foo,bar"';
      const getValueFromSourceStub = sinon.stub(serverless.variables, 'getValueFromSource')
        .resolves(undefined);
      return serverless.variables.overwrite(['opt:stage', str])
        .should.be.fulfilled
        .then(() => expect(getValueFromSourceStub.getCall(1).args[0]).to.eql(str))
        .finally(() => getValueFromSourceStub.restore());
    });
  });

  describe('#getValueFromSource()', () => {

~~~

#### 7. bash

~~~
grep -n -B12 -A12 "a-zA-Z0-9._@\|variableSyntax" lib/classes/Utils.js; grep -n "variableSyntax" lib/classes/Utils.test.js; grep -n -A45 "isEventUsed\|logStat" lib/classes/Utils.test.js | grep -n "variable\|Syntax" ; git show 8f8c27ae7 -- lib/classes/Utils.js lib/classes/Variables.js lib/classes/Variables.test.js; grep -rnE "\\$\{[^}]*\*[^}]*\}" docs lib/plugins --include=*.md --include=*.yml | head; grep -n "^    # \|^# " CHANGELOG.md | head -3
~~~

**Result 7**

~~~
exit code 0, 0.4s
243-
244-      let hasCustomResourcesDefined = false;
245-      // check if configuration in resources.Resources is defined
246-      if ((resources && resources.Resources && Object.keys(resources.Resources).length)) {
247-        hasCustomResourcesDefined = true;
248-      }
249-      // check if configuration in resources.Outputs is defined
250-      if ((resources && resources.Outputs && Object.keys(resources.Outputs).length)) {
251-        hasCustomResourcesDefined = true;
252-      }
253-
254-      let hasCustomVariableSyntaxDefined = false;
255:      const defaultVariableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}';
256-
257:      // check if the variableSyntax in the provider section is defined
258:      if (provider && provider.variableSyntax
259:        && provider.variableSyntax !== defaultVariableSyntax) {
260-        hasCustomVariableSyntaxDefined = true;
261-      }
262-
263-      const data = {
264-        userId,
265-        event: 'framework_stat',
266-        properties: {
267-          version: 2,
268-          command: {
269-            name: commands.join(' '),
270-            filteredOptions,
271-            isRunInService: (!!serverless.config.servicePath),
734:          variableSyntax: '\\${foo}',
420:734-          variableSyntax: '\\${foo}',
462:793-        expect(data.properties.service.hasCustomVariableSyntaxDefined).to.equal(true);
commit 8f8c27ae7ec507c0a2ca25f0ad7beecb60c6d44c
Author: [author removed]
Date:   Wed Sep 19 17:08:26 2018 +0100

    Handle scoped packages in ${file()} variables

    Currently @ is not a valid variable character, so it doesn't get parsed
    as one.
    When it does get parsed, @ is not considered valid as part of a file path
    - we add a blacklist as per https://github.com/serverless/serverless/pull/4528 to
    handle this case.

diff --git a/lib/classes/Utils.js b/lib/classes/Utils.js
index 7bdc8e62c..0377bc864 100644
--- a/lib/classes/Utils.js
+++ b/lib/classes/Utils.js
@@ -252,7 +252,7 @@ class Utils {
       }

       let hasCustomVariableSyntaxDefined = false;
-      const defaultVariableSyntax = '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}';
+      const defaultVariableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}';

       // check if the variableSyntax in the provider section is defined
       if (provider && provider.variableSyntax
diff --git a/lib/classes/Variables.js b/lib/classes/Variables.js
index 6411f043f..2b60f047c 100644
--- a/lib/classes/Variables.js
+++ b/lib/classes/Variables.js
@@ -35,7 +35,7 @@ const PromiseTracker = require('./PromiseTracker');
  *   adornments that the framework's components make to the originally loaded service.  As a result,
  *   it is important to reset this object for each use.
  * 3. Note that despite some AWS code herein that this class is used in all plugins.  Obviously
- *   users avoid the AWS-specific variable types when targetting other clouds.
+ *   users avoid the AWS-specific variable types when targeting other clouds.
  */
 class Variables {
   constructor(serverless) {
@@ -46,7 +46,7 @@ class Variables {
     this.deep = [];
     this.deepRefSyntax = RegExp(/(\${)?deep:\d+(\.[^}]+)*()}?/);
     this.overwriteSyntax = RegExp(/\s*(?:,\s*)+/g);
-    this.fileRefSyntax = RegExp(/^file\((~?[a-zA-Z0-9._\-/]+?)\)/g);
+    this.fileRefSyntax = RegExp(/^file\(([^?%*:|"<>]+?)\)/g);
     this.envRefSyntax = RegExp(/^env:/g);
     this.optRefSyntax = RegExp(/^opt:/g);
     this.selfRefSyntax = RegExp(/^self:/g);
diff --git a/lib/classes/Variables.test.js b/lib/classes/Variables.test.js
index 19c68a8e3..924222556 100644
--- a/lib/classes/Variables.test.js
+++ b/lib/classes/Variables.test.js
@@ -48,7 +48,7 @@ describe('Variables', () => {
   describe('#loadVariableSyntax()', () => {
     it('should set variableSyntax', () => {
       // eslint-disable-next-line no-template-curly-in-string
-      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}';
+      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
       serverless.variables.loadVariableSyntax();
       expect(serverless.variables.variableSyntax).to.be.a('RegExp');
     });
@@ -295,7 +295,7 @@ describe('Variables', () => {
       beforeEach(() => {
         service = makeDefault();
         // eslint-disable-next-line no-template-curly-in-string
-        service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}'; // default
+        service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}'; // default
         serverless.variables.service = service;
         serverless.variables.loadVariableSyntax();
         delete service.provider.variableSyntax;
@@ -635,7 +635,7 @@ describe('Variables', () => {
           .should.become(expected);
       });
       it('should handle deep variables regardless of custom variableSyntax', () => {
-        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
+        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
         serverless.variables.loadVariableSyntax();
         delete service.provider.variableSyntax;
         service.custom = {
@@ -652,7 +652,7 @@ describe('Variables', () => {
           .should.become(expected);
       });
       it('should handle deep variables regardless of recursion into custom variableSyntax', () => {
-        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
+        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
         serverless.variables.loadVariableSyntax();
         delete service.provider.variableSyntax;
         service.custom = {
@@ -673,7 +673,7 @@ describe('Variables', () => {
           .should.become(expected);
       });
       it('should handle deep variables in complex recursions of custom variableSyntax', () => {
-        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
+        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
         serverless.variables.loadVariableSyntax();
         delete service.provider.variableSyntax;
         service.custom = {
@@ -704,7 +704,7 @@ describe('Variables', () => {
           fse.removeSync(tmpDirPath);
         });
         const makeTempFile = (fileName, fileContent) => {
-          fse.writeFileSync(path.join(tmpDirPath, fileName), fileContent);
+          fse.outputFileSync(path.join(tmpDirPath, fileName), fileContent);
         };
         const asyncFileName = 'async.load.js';
         const asyncContent = `'use strict';
@@ -792,6 +792,23 @@ module.exports = {
             return serverless.variables.populateObject(service.custom)
               .should.become(expected);
           });
+        it('should populate variables from filesnames including \'@\',  e.g scoped npm packages',
+          () => {
+            const fileName = `./node_modules/@scoped-org/${asyncFileName}`;
+            makeTempFile(
+                fileName,
+                asyncContent
+            );
+            service.custom = {
+              val0: `\${file(${fileName}):str}`,
+            };
+            const expected = {
+              val0: 'my-async-value-1',
+            };
+            return serverless.variables
+                .populateObject(service.custom)
+                .should.become(expected);
+          });
         const selfFileName = 'self.yml';
         const selfContent = `foo: baz
 bar: \${self:custom.self.foo}
@@ -1025,7 +1042,7 @@ module.exports = {

   describe('#overwrite()', () => {
     beforeEach(() => {
-      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}';
+      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
       serverless.variables.loadVariableSyntax();
       delete serverless.service.provider.variableSyntax;
     });
@@ -1243,7 +1260,7 @@ module.exports = {

   describe('#getValueFromSelf()', () => {
     beforeEach(() => {
-      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}';
+      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
       serverless.variables.loadVariableSyntax();
       delete serverless.service.provider.variableSyntax;
     });
1:# 1.39.1 (2019-03-18)
9:# 1.39.0 (2019-03-15)
31:# 1.38.0 (2019-02-20)

~~~

#### 8. bash

~~~
for f in Variables Service Utils; do node bin/test lib/classes/$f.test.js --require=sinon-bluebird -R dot --exit 2>&1 | tail -15; done; node bin/test lib/plugins/print/print.test.js --require=sinon-bluebird -R dot --exit 2>&1 | tail -15; sed -n 1,40p lib/classes/Variables.test.js; sed -n 1140,1152p lib/classes/Variables.test.js
~~~

**Result 8**

~~~
exit code 0, 8.7s

  A valid SSM parameter to satisfy the declaration 'ssm:/path/param' could not be found.

․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/some/path/to/invalidparam' could not be found.


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  200 passing (2s)



  ․․․․․․․․․․․․․․․․․․․․․․․․(node:244) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
․․․․․․․․․․․․․․․․․․․․․․․․

  48 passing (863ms)



  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  44 passing (289ms)

      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:694:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:138:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:131:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:147:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)

  2) Print
       "before each" hook:
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)



'use strict';

/* eslint-disable no-unused-expressions */

const BbPromise = require('bluebird');
const chai = require('chai');
const jc = require('json-cycle');
const os = require('os');
const path = require('path');
const proxyquire = require('proxyquire');
const sinon = require('sinon');
const YAML = require('js-yaml');
const _ = require('lodash');

const AwsProvider = require('../plugins/aws/provider/awsProvider');
const fse = require('../utils/fs/fse');
const Serverless = require('../../lib/Serverless');
const slsError = require('./Error');
const testUtils = require('../../tests/utils');
const Utils = require('../../lib/classes/Utils');
const Variables = require('../../lib/classes/Variables');

BbPromise.longStackTraces(true);

chai.use(require('chai-as-promised'));
chai.use(require('sinon-chai'));

chai.should();

const expect = chai.expect;


describe('Variables', () => {
  let serverless;
  beforeEach(() => {
    serverless = new Serverless();
  });
  describe('#constructor()', () => {
    it('should attach serverless instance', () => {
      const variablesInstance = new Variables(serverless);
      const property = `\${ssm:${param}}`;
      const error = new serverless.classes.Error('Some random failure.', 123);
      const requestStub = sinon.stub(awsProvider, 'request', () => BbPromise.reject(error));
      return serverless.variables.populateProperty(property)
        .should.be.rejectedWith(serverless.classes.Error)
        .then(() => expect(requestStub.callCount).to.equal(1))
        .finally(() => requestStub.restore());
    });

    it('should run recursively if nested variables provided', () => {
      // eslint-disable-next-line no-template-curly-in-string
      const property = 'my stage is ${env:${opt:name}}';
      process.env.TEST_VAR = 'dev';

~~~

#### 9. edit

~~~
{
 "path": "lib/classes/Variables.test.js",
 "old": "    it('should call getValueFromSource if no overwrite syntax provided', () => {",
 "new": "    [\n      // eslint-disable-next-line no-template-curly-in-string\n      [\"${opt:allowedOrigin, 'beta.blabla.net'}\", 'beta.blabla.net'],\n      // eslint-disable-next-line no-template-curly-in-string\n      [\"${opt:allowedOrigin, '*.blabla.net'}\", '*.blabla.net'],\n      // eslint-disable-next-line no-template-curly-in-string\n      ['${opt:allowedOrigin, \"*.blabla.net\"}', '*.blabla.net'],\n      // eslint-disable-next-line no-template-curly-in-string\n      [\"${opt:allowedOrigin, '*'}\", '*'],\n      // eslint-disable-next-line no-template-curly-in-string\n      [\"${opt:allowedOrigin, env:NOT_AN_ENV_VAR, 'a.*.b/*'}\", 'a.*.b/*'],\n      // eslint-disable-next-line no-template-curly-in-string\n      [\"https://${opt:allowedOrigin, '*.blabla.net'}/*\", 'https://*.blabla.net/*'],\n    ].forEach(([property, expected]) => {\n      it(`should populate the default string value of ${property}`, () => {\n        serverless.variables.options = {};\n        return serverless.variables.populateProperty(property)\n          .should.eventually.eql(expected);\n      });\n    });\n\n    it('should prefer a provided value over a default string containing an asterisk', () => {\n      // eslint-disable-next-line no-template-curly-in-string\n      const property = \"${opt:allowedOrigin, '*.blabla.net'}\";\n      serverless.variables.options = { allowedOrigin: 'foo.net' };\n      return serverless.variables.populateProperty(property)\n        .should.eventually.eql('foo.net');\n    });\n\n    it('should populate a default string containing an asterisk after a deep variable', () => {\n      serverless.variables.options = {};\n      serverless.service.custom = {\n        origin: '${opt:allowedOrigin}', // eslint-disable-line no-template-curly-in-string\n      };\n      // eslint-disable-next-line no-template-curly-in-string\n      const property = \"${self:custom.origin, '*.blabla.net'}\";\n      return serverless.variables.populateProperty(property)\n        .should.eventually.eql('*.blabla.net');\n    });\n\n    it('should call getValueFromSource if no overwrite syntax provided', () => {"
}
~~~

**Result 9**

~~~
Edited lib/classes/Variables.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "lib/classes/Service.test.js",
 "old": "        variableSyntax: '\\\\${([ ~:a-zA-Z0-9._@\\'\",\\\\-\\\\/\\\\(\\\\)]+?)}',",
 "new": "        variableSyntax: '\\\\${([ ~:a-zA-Z0-9._@\\'\",\\\\-\\\\/\\\\(\\\\)*]+?)}',"
}
~~~

**Result 10**

~~~
Edited lib/classes/Service.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
sed -n 700,830p lib/classes/Utils.test.js; node bin/test lib/plugins/print/print.test.js --require=sinon-bluebird -R dot --exit 2>&1 | head -40; sed -n 1,25p lib/plugins/print/print.test.js; node bin/test lib/classes/Variables.test.js lib/classes/Service.test.js --require=sinon-bluebird -R dot --exit 2>&1 | grep -A60 passing
~~~

**Result 11**

~~~
exit code 0, 4.0s
      });

      serverless.service = {
        service: {
          name: 'my-service-name',
        },
        provider: {
          name: 'aws',
        },
      };

      return expect(utils.logStat(serverless)).to.be.fulfilled.then(() => {
        expect(getConfigStub.calledOnce).to.equal(true);
        expect(trackStub.calledOnce).to.equal(true);

        const data = trackStub.args[0][0];
        expect(data.properties.service.name).to.equal('my-service-name');
      });
    });

    it('should send the gathered information', () => {
      getConfigStub.returns({
        trackingDisabled: false,
        frameworkId: '1234wasd',
      });

      serverless.invocationId = uuid.v4();
      serverless.service = {
        service: 'new-service',
        provider: {
          name: 'aws',
          runtime: 'nodejs6.10',
          stage: 'dev',
          region: 'us-east-1',
          variableSyntax: '\\${foo}',
        },
        plugins: [],
        functions: {
          functionOne: {
            events: [
              {
                http: {
                  path: 'foo',
                  method: 'GET',
                  authorizer: {
                    type: 'AWS_IAM',
                  },
                },
              },
              {
                s3: 'my.bucket',
              },
            ],
          },
          functionTwo: {
            memorySize: 16,
            timeout: 200,
            events: [
              {
                http: 'GET bar',
              },
              {
                sns: 'my-topic-name',
              },
            ],
          },
        },
        resources: {
          Resources: {
            foo: 'bar',
          },
        },
        package: {},
      };

      return expect(utils.logStat(serverless)).to.be.fulfilled.then(() => {
        expect(trackStub.calledOnce).to.equal(true);
        expect(getConfigStub.calledOnce).to.equal(true);

        const data = trackStub.args[0][0];

        expect(data.userId).to.equal('1234wasd');
        // command property
        expect(data.properties.command.name)
          .to.equal('');
        expect(data.properties.command
          .isRunInService).to.equal(false); // false because CWD is not a service
        expect(data.properties.command.filteredOptions)
          .to.deep.equal({});
        // service property
        expect(data.properties.service.numberOfCustomPlugins).to.equal(0);
        expect(data.properties.service.hasCustomResourcesDefined).to.equal(true);
        expect(data.properties.service.hasVariablesInCustomSectionDefined).to.equal(false);
        expect(data.properties.service.hasCustomVariableSyntaxDefined).to.equal(true);
        expect(data.properties.service.name).to.equal('new-service');
        // functions property
        expect(data.properties.functions.numberOfFunctions).to.equal(2);
        expect(data.properties.functions.memorySizeAndTimeoutPerFunction[0]
          .memorySize).to.equal(1024);
        expect(data.properties.functions.memorySizeAndTimeoutPerFunction[0]
          .timeout).to.equal(6);
        expect(data.properties.functions.memorySizeAndTimeoutPerFunction[1]
          .memorySize).to.equal(16);
        expect(data.properties.functions.memorySizeAndTimeoutPerFunction[1]
          .timeout).to.equal(200);
        // events property
        expect(data.properties.events.numberOfEvents).to.equal(3);
        expect(data.properties.events.numberOfEventsPerType[0].name).to.equal('http');
        expect(data.properties.events.numberOfEventsPerType[0].count).to.equal(2);
        expect(data.properties.events.numberOfEventsPerType[1].name).to.equal('s3');
        expect(data.properties.events.numberOfEventsPerType[1].count).to.equal(1);
        expect(data.properties.events.numberOfEventsPerType[2].name).to.equal('sns');
        expect(data.properties.events.numberOfEventsPerType[2].count).to.equal(1);
        expect(data.properties.events.eventNamesPerFunction[0][0]).to.equal('http');
        expect(data.properties.events.eventNamesPerFunction[0][1]).to.equal('s3');
        expect(data.properties.events.eventNamesPerFunction[1][0]).to.equal('http');
        expect(data.properties.events.eventNamesPerFunction[1][1]).to.equal('sns');
        // aws property
        expect(data.properties.aws.hasIAMAuthorizer).to.equal(true);
        expect(data.properties.aws.hasCustomAuthorizer).to.equal(false);
        expect(data.properties.aws.hasCognitoAuthorizer).to.equal(false);
        // general property
        expect(data.properties.general.userId.length).to.be.at.least(1);
        expect(data.properties.general.invocationId).to.match(/.+-{1}.+-{1}.+-{1}.+-{1}.+/);
        expect(data.properties.general.timestamp).to.match(/[0-9]+/);
        expect(data.properties.general.timezone.length).to.be.at.least(1);
        expect(data.properties.general.operatingSystem.length).to.be.at.least(1);
        expect(data.properties.general.serverlessVersion).to.equal(serverlessVersion);
        expect(data.properties.general.nodeJsVersion.length).to.be.at.least(1);
      });
    });


  ․․․․․․․․!

  8 passing (85ms)
  1 failing

  1) Print
       should not allow an object as "text":
     Uncaught ServerlessError: Path "provider.foobar" not found
      at /testbed/lib/plugins/print/print.js:120:21
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:694:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:138:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:131:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:147:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)



'use strict';

const os = require('os');
const expect = require('chai').expect;
const sinon = require('sinon');
const proxyquire = require('proxyquire');
const Serverless = require('../../Serverless');
const CLI = require('../../classes/CLI');
const YAML = require('js-yaml');


describe('Print', () => {
  let print;
  let serverless;
  let getServerlessConfigFileStub;

  beforeEach(() => {
    getServerlessConfigFileStub = sinon.stub();
    const PrintPlugin = proxyquire('./print.js', {
      '../../utils/getServerlessConfigFile': {
        getServerlessConfigFile: getServerlessConfigFileStub,
      },
    });
    serverless = new Serverless();
    serverless.variables.options = {
  248 passing (3s)
  8 failing

  1) Variables
       #populateProperty()
         should populate the default string value of ${opt:allowedOrigin, '*.blabla.net'}:

      AssertionError: expected '${opt:allowedOrigin, \'*.blabla.net\'}' to deeply equal '*.blabla.net'
      + expected - actual

      -${opt:allowedOrigin, '*.blabla.net'}
      +*.blabla.net

      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as eql] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Context.<anonymous> (lib/classes/Variables.test.js:1116:30)
      at processImmediate (node:internal/timers:466:21)

  2) Variables
       #populateProperty()
         should populate the default string value of ${opt:allowedOrigin, "*.blabla.net"}:

      AssertionError: expected '${opt:allowedOrigin, "*.blabla.net"}' to deeply equal '*.blabla.net'
      + expected - actual

      -${opt:allowedOrigin, "*.blabla.net"}
      +*.blabla.net

      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as eql] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Context.<anonymous> (lib/classes/Variables.test.js:1116:30)
      at processImmediate (node:internal/timers:466:21)

  3) Variables
       #populateProperty()
         should populate the default string value of ${opt:allowedOrigin, '*'}:

      AssertionError: expected '${opt:allowedOrigin, \'*\'}' to deeply equal '*'
      + expected - actual

      -${opt:allowedOrigin, '*'}
      +*

      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as eql] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Context.<anonymous> (lib/classes/Variables.test.js:1116:30)
      at processImmediate (node:internal/timers:466:21)

  4) Variables
       #populateProperty()
         should populate the default string value of ${opt:allowedOrigin, env:NOT_AN_ENV_VAR, 'a.*.b/*'}:

      AssertionError: expected '${opt:allowedOrigin, env:NOT_AN_ENV_VAR, \'a.*.b/*\'}' to deeply equal 'a.*.b/*'
      + expected - actual

      -${opt:allowedOrigin, env:NOT_AN_ENV_VAR, 'a.*.b/*'}
      +a.*.b/*


~~~

#### 12. edit

~~~
{
 "path": "lib/plugins/print/print.test.js",
 "old": "  it('should resolve using custom variable syntax', () => {",
 "new": "  it('should resolve a default string containing an asterisk', () => {\n    getServerlessConfigFileStub.resolves({\n      service: 'my-service',\n      custom: { allowedOrigin: \"${opt:allowedOrigin, '*.blabla.net'}\" },\n      provider: { name: 'aws' },\n    });\n\n    return print.print().then(() => {\n      const message = print.serverless.cli.consoleLog.args.join();\n\n      expect(YAML.load(message)).to.eql({\n        service: 'my-service',\n        custom: { allowedOrigin: '*.blabla.net' },\n        provider: { name: 'aws' },\n      });\n    });\n  });\n\n  it('should resolve using custom variable syntax', () => {"
}
~~~

**Result 12**

~~~
Edited lib/plugins/print/print.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "lib/classes/Utils.test.js",
 "old": "    it('should send the gathered information', () => {",
 "new": "    it('should not report the default variable syntax as a custom one', () => {\n      getConfigStub.returns({\n        trackingDisabled: false,\n        frameworkId: '1234wasd',\n      });\n\n      // serverless.service is the Service instance, constructed with its defaults\n      serverless.service.provider.name = 'aws';\n\n      return expect(utils.logStat(serverless)).to.be.fulfilled.then(() => {\n        const data = trackStub.args[0][0];\n        expect(data.properties.service.hasCustomVariableSyntaxDefined).to.equal(false);\n      });\n    });\n\n    it('should send the gathered information', () => {"
}
~~~

**Result 13**

~~~
Edited lib/classes/Utils.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "lib/classes/Service.js",
 "old": "\\\\(\\\\)]+?)}'",
 "new": "\\\\(\\\\)*]+?)}'"
}
~~~

**Result 14**

~~~
Edited lib/classes/Service.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "lib/plugins/print/print.js",
 "old": "\\\\(\\\\)]+?)}'",
 "new": "\\\\(\\\\)*]+?)}'"
}
~~~

**Result 15**

~~~
Edited lib/plugins/print/print.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "lib/classes/Utils.js",
 "old": "\\\\(\\\\)]+?)}'",
 "new": "\\\\(\\\\)*]+?)}'"
}
~~~

**Result 16**

~~~
Edited lib/classes/Utils.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "docs/providers/aws/guide/variables.md",
 "old": "\\\\(\\\\)]+?)}",
 "new": "\\\\(\\\\)*]+?)}",
 "replace_all": true
}
~~~

**Result 17**

~~~
Edited docs/providers/aws/guide/variables.md (2 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "for f in lib/classes/Variables lib/classes/Service lib/classes/Utils; do node bin/test $f.test.js --require=sinon-bluebird -R dot --exit 2>&1 | grep -A40 passing; done; NODE_OPTIONS=--unhandled-rejections=none node bin/test lib/plugins/print/print.test.js --require=sinon-bluebird -R spec --exit 2>&1 | head -40; npx eslint lib/classes lib/plugins/print | tail; git diff lib/classes/Service.js lib/classes/Utils.js lib/plugins/print/print.js docs\nnode bin/test 2>&1 | grep -A80 \" passing\" | head -90",
 "timeout_s": 600
}
~~~

**Result 18**

~~~
exit code 0, 51.8s
  208 passing (2s)

  48 passing (350ms)

  45 passing (114ms)



  Print
    ✓ should print standard config
    ✓ should print standard config in JSON
    ✓ should apply paths to standard config in JSON
    ✓ should apply paths to standard config in text
    ✓ should print arrays in text
    ✓ should apply a keys-transform to standard config in JSON
    ✓ should not allow a non-existing path
    ✓ should not allow an object as "text"
    1) should not allow an object as "text"

  8 passing (84ms)
  1 failing

  1) Print
       should not allow an object as "text":
     Uncaught ServerlessError: Path "provider.foobar" not found
      at /testbed/lib/plugins/print/print.js:120:21
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:512:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:569:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:614:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:694:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:138:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:131:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:147:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:17:14)
      at processImmediate (node:internal/timers:466:21)



(node:624) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:624) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:624) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
diff --git a/docs/providers/aws/guide/variables.md b/docs/providers/aws/guide/variables.md
index 71a846240..a659b6aa4 100644
--- a/docs/providers/aws/guide/variables.md
+++ b/docs/providers/aws/guide/variables.md
@@ -541,8 +541,8 @@ service: new-service
 provider:
   name: aws
   runtime: nodejs6.10
-  variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}" # notice the double quotes for yaml to ignore the escape characters!
-#  variableSyntax: "\\${((?!AWS)[ ~:a-zA-Z0-9._@'\",\\-\\/\\(\\)]+?)}" # Use this for allowing CloudFormation Pseudo-Parameters in your serverless.yml -- e.g. ${AWS::Region}. All other Serverless variables work as usual.
+  variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)*]+?)}}" # notice the double quotes for yaml to ignore the escape characters!
+#  variableSyntax: "\\${((?!AWS)[ ~:a-zA-Z0-9._@'\",\\-\\/\\(\\)*]+?)}" # Use this for allowing CloudFormation Pseudo-Parameters in your serverless.yml -- e.g. ${AWS::Region}. All other Serverless variables work as usual.

 custom:
   myStage: ${{opt:stage}}
diff --git a/lib/classes/Service.js b/lib/classes/Service.js
index f508aa038..7bd1a2ed9 100644
--- a/lib/classes/Service.js
+++ b/lib/classes/Service.js
@@ -21,7 +21,7 @@ class Service {
     this.provider = {
       stage: 'dev',
       region: 'us-east-1',
-      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)*]+?)}',
     };
     this.custom = {};
     this.plugins = [];
diff --git a/lib/classes/Utils.js b/lib/classes/Utils.js
index 029eecf1b..b527ac684 100644
--- a/lib/classes/Utils.js
+++ b/lib/classes/Utils.js
@@ -252,7 +252,7 @@ class Utils {
       }

       let hasCustomVariableSyntaxDefined = false;
-      const defaultVariableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}';
+      const defaultVariableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)*]+?)}';

       // check if the variableSyntax in the provider section is defined
       if (provider && provider.variableSyntax
diff --git a/lib/plugins/print/print.js b/lib/plugins/print/print.js
index 65b137927..aea70be26 100644
--- a/lib/plugins/print/print.js
+++ b/lib/plugins/print/print.js
@@ -56,7 +56,7 @@ class Print {
     service.provider = _.merge({
       stage: 'dev',
       region: 'us-east-1',
-      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
+      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)*]+?)}',
     }, service.provider);
   }
   strip(svc) {
  1913 passing (40s)
  3 pending
  8 failing

  1) AwsInvoke
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/invoke/index.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) AwsInvokeLocal
       #extendedValidate()
         should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/invokeLocal/index.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) AwsInvokeLocal
       #extendedValidate()
         should parse context if it is a json string:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/invokeLocal/index.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) AwsInvokeLocal
       #extendedValidate()
         should skip parsing context if "raw" requested:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/invokeLocal/index.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) AwsInvokeLocal
       #extendedValidate()
         it should parse file if relative file path is provided:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/invokeLocal/index.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) AwsInvokeLocal
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/aws/invokeLocal/index.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  7) AwsInvokeLocal
       #invokeLocalRuby
         context.remainingTimeInMillis
           should become lower over time:
     Uncaught Error: spawn ruby ENOENT
      at Process.ChildProcess._handle.onexit (node:internal/child_process:285:19)
      at onErrorNT (node:internal/child_process:485:16)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  8) AwsInvokeLocal
       #invokeLocalRuby
         calling a class method
           should execute:
     Uncaught Error: spawn ruby ENOENT
      at Process.ChildProcess._handle.onexit (node:internal/child_process:285:19)
      at onErrorNT (node:internal/child_process:485:16)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)




~~~

#### 19. bash

~~~
node bin/test lib/plugins/print/print.test.js --require=sinon-bluebird -R spec --exit -g "should resolve|should print|should apply" 2>&1 | tail -30; git status --short
~~~

**Result 19**

~~~
exit code 0, 2.2s


  Print
    ✓ should print standard config
    ✓ should print standard config in JSON
    ✓ should apply paths to standard config in JSON
    ✓ should apply paths to standard config in text
    ✓ should print arrays in text
    ✓ should apply a keys-transform to standard config in JSON
    ✓ should print special service object and provider string configs
    ✓ should resolve command line variables
    ✓ should resolve a default string containing an asterisk
    ✓ should resolve using custom variable syntax
    ✓ should resolve custom variables
    ✓ should resolve self references


  12 passing (214ms)

 M Dockerfile
 M docs/providers/aws/guide/variables.md
 M lib/classes/Service.js
 M lib/classes/Service.test.js
 M lib/classes/Utils.js
 M lib/classes/Utils.test.js
 M lib/classes/Variables.test.js
 M lib/plugins/print/print.js
 M lib/plugins/print/print.test.js
 M package-lock.json

~~~

**Assistant**

~~~
`${opt:allowedOrigin, '*.blabla.net'}` now resolves to `*.blabla.net` instead of staying as a literal string.

**Cause:** the default `variableSyntax` regex lists the characters allowed inside `${...}`, and `*` wasn't one of them. The whole expression was therefore never recognised as a variable.

**Fix:** I added `*` to that list everywhere the default is written:
- `lib/classes/Service.js`: the default itself.
- `lib/plugins/print/print.js`: the copy used by `serverless print`.
- `lib/classes/Utils.js`: the copy used for usage stats. Without this, every service would be reported as using a custom syntax.
- `docs/providers/aws/guide/variables.md`: both sample custom regexes. Anyone who copied the old samples into their own `variableSyntax` needs to add `*` themselves.

**An existing test needs updating:** `Service.test.js` ("should construct with defaults") checks the exact default regex, so its old version fails with this fix. I updated it here, but test changes aren't part of the patch, so you'll need to make that one-line change. Earlier additions to this regex, such as `@`, updated the same test.

**Tests:** I added cases for:
- both examples from the issue
- double quotes, a bare `'*'`, several fallbacks, and a default inside a longer string
- a provided option still winning over the default
- a fallback after a nested variable
- `print` output and the usage stats check

They all pass, and lint is clean on the files I touched.

The full run has 1913 passing and 8 failing, all in the AWS invoke and invoke-local tests. Two fail because Ruby isn't installed here, and six are timeouts in `extendedValidate`, which this change doesn't touch. I didn't run the full suite before the change to compare. Running `print.test.js` on its own also stops at "should not allow an object as "text"", as it did before the fix, so I ran the `print` resolve and output tests separately with a filter.

Other characters missing from the list, such as `?` or `!`, still aren't recognised in defaults. I kept this change to the asterisk the issue reports.
~~~

Session completed.
