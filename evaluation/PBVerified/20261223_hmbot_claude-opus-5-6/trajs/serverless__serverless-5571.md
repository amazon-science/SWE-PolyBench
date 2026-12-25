# serverless__serverless-5571

Local evaluation result: resolved.

Submitted patch SHA-256: `32d2bddecb06e4e7a0d802814bf4c2b1251a2706618199f96bdeaff79ceb98bd`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | grep -n -A25 '"scripts"'; cat lib/classes/Variables.js
~~~

**Result 1**

~~~
exit code 0, 0.3s
fa4ef1159 Merge pull request #5565 from serverless/sls-5563
642113550 Merge pull request #5566 from serverless/app-5402
a493ce092 Merge pull request #5559 from dholdren/ruby_invokeLocal
6d7447c92 use `require("./#{handler_path}")` instead of changing `$LOAD_PATH`
7a1f4ece8 fix tests for invoke lcal env vars fix
 M Dockerfile
 M package-lock.json
53:  "scripts": {
54-    "test-bare": "node bin/test",
55-    "test": "istanbul cover -x \"**/*.test.js\" bin/test",
56-    "lint": "eslint . --cache",
57-    "docs": "node scripts/generate-readme.js",
58-    "integration-test-cleanup": "node scripts/integration-test-cleanup.js",
59-    "simple-integration-test": "jest --maxWorkers=5 simple-suite",
60-    "complex-integration-test": "jest --maxWorkers=5 integration",
61-    "postinstall": "node ./scripts/postinstall.js"
62-  },
63-  "jest": {
64-    "testRegex": "(\\.|/)(tests)\\.js$",
65-    "testEnvironment": "node",
66-    "setupTestFrameworkScriptFile": "<rootDir>/tests/setupTests.js"
67-  },
68-  "devDependencies": {
69-    "chai": "^3.5.0",
70-    "chai-as-promised": "^6.0.0",
71-    "coveralls": "^3.0.1",
72-    "eslint": "^3.3.1",
73-    "eslint-config-airbnb": "^10.0.1",
74-    "eslint-config-airbnb-base": "^5.0.2",
75-    "eslint-plugin-import": "^1.13.0",
76-    "eslint-plugin-jsx-a11y": "^2.1.0",
77-    "eslint-plugin-react": "^6.1.1",
78-    "istanbul": "^0.4.4",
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
 *   users avoid the AWS-specific variable types when targetting other clouds.
 */
class Variables {
  constructor(serverless) {
    this.serverless = serverless;
    this.service = this.serverless.service;
    this.tracker = new PromiseTracker();

    this.deep = [];
    this.deepRefSyntax = RegExp(/(\${)?deep:\d+(\.[^}]+)*()}?/);
    this.overwriteSyntax = RegExp(/\s*(?:,\s*)+/g);
    this.fileRefSyntax = RegExp(/^file\((~?[a-zA-Z0-9._\-/]+?)\)/g);
    this.envRefSyntax = RegExp(/^env:/g);
    this.optRefSyntax = RegExp(/^opt:/g);
    this.selfRefSyntax = RegExp(/^self:/g);
    this.stringRefSyntax = RegExp(/(?:('|").*?\1)/g);
    this.cfRefSyntax = RegExp(/^(?:\${)?cf:/g);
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

...[19124 characters omitted]...
FileRelativePath) ?
      referencedFileRelativePath :
      path.join(this.serverless.config.servicePath, referencedFileRelativePath));

    // Get real path to handle potential symlinks (but don't fatal error)
    referencedFileFullPath = fse.existsSync(referencedFileFullPath) ?
      fse.realpathSync(referencedFileFullPath) :
      referencedFileFullPath;

    let fileExtension = referencedFileRelativePath.split('.');
    fileExtension = fileExtension[fileExtension.length - 1];
    // Validate file exists
    if (!this.serverless.utils.fileExistsSync(referencedFileFullPath)) {
      return BbPromise.resolve(undefined);
    }

    let valueToPopulate;

    // Process JS files
    if (fileExtension === 'js') {
      // eslint-disable-next-line global-require, import/no-dynamic-require
      const jsFile = require(referencedFileFullPath);
      const variableArray = variableString.split(':');
      let returnValueFunction;
      if (variableArray[1]) {
        let jsModule = variableArray[1];
        jsModule = jsModule.split('.')[0];
        returnValueFunction = jsFile[jsModule];
      } else {
        returnValueFunction = jsFile;
      }

      if (typeof returnValueFunction !== 'function') {
        const errorMessage = [
          'Invalid variable syntax when referencing',
          ` file "${referencedFileRelativePath}".`,
          ' Check if your javascript is exporting a function that returns a value.',
        ].join('');
        return BbPromise.reject(new this.serverless.classes.Error(errorMessage));
      }
      valueToPopulate = returnValueFunction.call(jsFile, this.serverless);

      return BbPromise.resolve(valueToPopulate).then((valueToPopulateResolved) => {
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
    const variableStringWithoutSource = variableString.split(':')[1].split('.');
    const stackName = variableStringWithoutSource[0];
    const outputLogicalId = variableStringWithoutSource[1];
    return this.serverless.getProvider('aws')
      .request('CloudFormation',
        'describeStacks',
        { StackName: stackName },
        { useCache: true })// Use request cache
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
      .then(response => BbPromise.resolve(response.Parameter.Value))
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
    const variableString = this.cleanVariable(variableContainer);
    return variableContainer
      .replace(/\s/g, '')
      .replace(variableString, `deep:${index}`);
  }
  appendDeepVariable(variable, subProperty) {
    return `${variable.slice(0, variable.length - 1)}.${subProperty}}`;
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
      logWarning(`A valid ${varType} to satisfy the declaration '${
        variableString}' could not be found.`);
    }
    return valueToPopulate;
  }
}

module.exports = Variables;

~~~

#### 2. bash

~~~
grep -n "describe(\|it(" lib/classes/Variables.test.js; git log --oneline -15 -- lib/classes/Variables.js; grep -rn "cleanVariable\|\\\\s" lib/classes/*.js | grep -v node_modules | head -40
~~~

**Result 2**

~~~
exit code 0, 0.3s
32:describe('Variables', () => {
37:  describe('#constructor()', () => {
38:    it('should attach serverless instance', () => {
42:    it('should not set variableSyntax in constructor', () => {
48:  describe('#loadVariableSyntax()', () => {
49:    it('should set variableSyntax', () => {
57:  describe('#populateService()', () => {
58:    it('should remove problematic attributes bofore calling populateObjectImpl with the service',
74:    it('should clear caches and remaining state *before* [pre]populating service',
98:    it('should clear caches and remaining *after* [pre]populating service',
127:  describe('#prepopulateService', () => {
151:    describe('basic population tests', () => {
153:        it(`should populate variables in ${property.name} values`, () => {
161:    describe('dependent service rejections', () => {
169:          it(`should reject ${config.name} variables in ${property.name} values`, () => {
174:          it(`should reject recursively dependent ${config.name} service dependencies`, () => {
185:    describe('dependent service non-interference', () => {
193:        it('must leave the dependent services in their original state', () => {
212:  describe('#getProperties', () => {
213:    it('extracts all terminal properties of an object', () => {
242:    it('ignores self references', () => {
251:  describe('#populateObject()', () => {
255:    it('should populate object and return it', () => {
271:    it('should persist keys with dot notation', () => {
287:    describe('significant variable usage corner cases', () => {
303:      it('should properly replace self-references', () => {
315:      it('should properly populate embedded variables', () => {
330:      it('should properly populate an overwrite with a default value that is a string', () => {
343:      it('should properly populate overwrites where the first value is valid', () => {
356:      it('should properly populate overwrites where the middle value is valid', () => {
369:      it('should properly populate overwrites where the last value is valid', () => {
382:      it('should properly populate overwrites with nested variables in the first value', () => {
397:      it('should properly populate overwrites with nested variables in the middle value', () => {
412:      it('should properly populate overwrites with nested variables in the last value', () => {
427:      it('should properly replace duplicate variable declarations', () => {
442:      it('should recursively populate, regardless of order and duplication', () => {
460:      it('should handle deep references into deep variables', () => {
487:      it('should handle deep variables that reference overrides', () => {
499:      it('should handle deep references into deep variables', () => {
519:      it('should handle deep variables that reference overrides', () => {
531:      it('should handle referenced deep variables that reference overrides', () => {
545:      it('should handle partial referenced deep variables that reference overrides', () => {
559:      it('should handle referenced contained deep variables that reference overrides', () => {
573:      it('should handle multiple referenced contained deep variables referencing overrides', () => {
589:      it('should handle overrides that are populated by unresolvable deep variables', () => {
603:      it('should handle embedded deep variable replacements in overrides', () => {
619:      it('should deal with overwites that reference embedded deep references', () => {
637:      it('should handle deep variables regardless of custom variableSyntax', () => {
654:      it('should handle deep variables regardless of recursion into custom variableSyntax', () => {
675:      it('should handle deep variables in complex recursions of custom variableSyntax', () => {
696:      describe('file reading cases', () => {
732:        it('should populate any given variable only once', () => {
747:        it('should populate any given variable only once regardless of ordering or reference count',
777:        it('should populate async objects with contained variables',
799:        it('should populate a "cyclic" reference across an unresolved dependency (issue #4687)',
820:        it('should reject population of an attribute not exported from a file',
834:  describe('#populateProperty()', () => {
839:    it('should call overwrite if overwrite syntax provided', () => {
848:    it('should allow a single-quoted string if overwrite syntax provided', () => {
856:    it('should allow a double-quoted string if overwrite syntax provided', () => {
864:    it('should call getValueFromSource if no overwrite syntax provided', () => {
872:    it('should warn if an SSM parameter does not exist', () => {
897:    it('should throw an Error if the SSM request fails', () => {
914:    it('should run recursively if nested variables provided', () => {
923:    it('should run recursively through many nested variables', () => {
943:  describe('#populateVariable()', () => {
944:    it('should populate string variables as sub string', () => {
953:    it('should populate number variables as sub string', () => {
962:    it('should populate non string variables', () => {
970:    it('should throw error if populating non string or non number variable as sub string', () => {
981:  describe('#splitByComma', () => {
982:    it('should return a given empty string', () => {
987:    it('should return a undelimited string', () => {
992:    it('should split basic comma delimited strings', () => {
997:    it('should remove leading and following white space', () => {
1002:    it('should remove white space surrounding commas', () => {
1007:    it('should ignore quoted commas', () => {
1019:    it('should deal with a combination of these cases', () => {
1026:  describe('#overwrite()', () => {
1032:    it('should overwrite undefined and null values', () => {
1046:    it('should overwrite empty object values', () => {
1058:    it('should not overwrite 0 values', () => {
1066:    it('should not overwrite false values', () => {
1074:    it('should skip getting values once a value has been found', () => {
1084:    it('should properly handle string values containing commas', () => {
1095:  describe('#getValueFromSource()', () => {
1096:    it('should call getValueFromEnv if referencing env var', () => {
1108:    it('should call getValueFromOptions if referencing an option', () => {
1121:    it('should call getValueFromSelf if referencing from self', () => {
1133:    it('should call getValueFromFile if referencing from another file', () => {
1145:    it('should call getValueFromCf if referencing CloudFormation Outputs', () => {
1157:    it('should call getValueFromS3 if referencing variable in S3', () => {
1170:    it('should call getValueFromSsm if referencing variable in SSM', () => {
1182:    it('should reject invalid sources', () =>
1185:    describe('caching', () => {
1196:        it(`should only call ${source.function} once, returning the cached value otherwise`, () => {
1214:  describe('#getValueFromEnv()', () => {
1215:    it('should get variable from environment variables', () => {
1222:    it('should allow top-level references to the environment variables hive', () => {
1231:  describe('#getValueFromOptions()', () => {
1232:    it('should get variable from options', () => {
1237:    it('should allow top-level references to the options hive', () => {
1244:  describe('#getValueFromSelf()', () => {
1250:    it('should get variable from self serverless.yml file', () => {
1257:    it('should redirect ${self:service.name} to ${self:service}', () => {
1265:    it('should redirect ${self:provider} to ${self:provider.name}', () => {
1272:    it('should redirect ${self:service.awsKmsKeyArn} to ${self:serviceObject.awsKmsKeyArn}', () => {
1284:    it('should handle self-references to the root of the serverless.yml file', () => {
1295:  describe('#getValueFromFile()', () => {
1296:    it('should work for absolute paths with ~ ', () => {
1323:    it('should populate an entire variable file', () => {
1340:    it('should get undefined if non existing file and the second argument is true', () => {
1357:    it('should populate non json/yml files', () => {
1366:    it('should populate symlinks', () => {
1382:    it('should trim trailing whitespace and new line character', () => {
1391:    it('should populate from another file when variable is of any type', () => {
1408:    it('should populate from a javascript file', () => {
1418:    it('should populate an entire variable exported by a javascript file', () => {
1428:    it('should throw if property exported by a javascript file is not a function', () => {
1438:    it('should populate deep object from a javascript file', () => {
1451:    it('should preserve the exported function context when executing', () => {
1464:    it('should file variable not using ":" syntax', () => {
1482:  describe('#getValueFromCf()', () => {
1483:    it('should get variable from CloudFormation', () => {
1514:    it('should reject CloudFormation variables that do not exist', () => {
1547:  describe('#getValueFromS3()', () => {
1558:    it('should get variable from S3', () => {
1579:    it('should throw error if error getting value from S3', () => {
1590:  describe('#getValueFromSsm()', () => {
1608:    it('should get variable from Ssm using regular-style param', () => {
1625:    it('should get variable from Ssm using path-style param', () => {
1642:    it('should get encrypted variable from Ssm using extended syntax', () => {
1659:    it('should get unencrypted variable from Ssm using extended syntax', () => {
1676:    it('should ignore bad values for extended syntax', () => {
1694:    it('should return undefined if SSM parameter does not exist', () => {
1702:    it('should reject if SSM request returns unexpected error', () => {
1712:  describe('#getDeeperValue()', () => {
1713:    it('should get deep values', () => {
1726:    it('should not throw error if referencing invalid properties', () => {
1737:    it('should return a simple deep variable when final deep value is variable', () => {
1754:    it('should return a deep continuation when middle deep value is variable', () => {
1769:  describe('#warnIfNotFound()', () => {
1783:    it('should do nothing if variable has valid value.', () => {
1787:    it('should log if variable has null value.', () => {
1791:    it('should log if variable has undefined value.', () => {
1795:    it('should log if variable has empty object value.', () => {
1799:    it('should detect the "environment variable" variable type', () => {
1804:    it('should detect the "option" variable type', () => {
1809:    it('should detect the "service attribute" variable type', () => {
1814:    it('should detect the "file" variable type', () => {
2ebc65fe9 Fix Embedded Deep Variable in Variable String, within Override bug
73ebe0f66 Fix #5205
659df3651 Merge pull request #5119 from gcphost/master
42d1749c3 When evaluating overwrite values, identify deep values and pause population.
0f1c8047d Use statusCode for comparison, update tests to provide correct statusCode.
58c8352ec Switch to lodash get.
20401e7c3 Remove extra space
2d6248f08 Remove additional space
849d3b206 Change error detection
880ba0b78 #5110 null error on undefined SSM variables
534dda628 Fix #4973
63045fd20 Fix #4946
a9e6a79d0 Merge pull request #4743 from svdgraaf/feature/pass-serverless-variable
71c6db968 Re-write `self:service.[...]` to `self:serviceObject.[...]`
5a4d00c9a Merge pull request #4800 from bsdkurt/master
lib/classes/Variables.js:48:    this.overwriteSyntax = RegExp(/\s*(?:,\s*)+/g);
lib/classes/Variables.js:263:   * Example: cleanVariable('${opt:foo}') => 'opt:foo'
lib/classes/Variables.js:267:  cleanVariable(match) {
lib/classes/Variables.js:271:    ).replace(/\s/g, '');
lib/classes/Variables.js:294:      variable: this.cleanVariable(match),
lib/classes/Variables.js:467:              this.cleanVariable(deepVariable));
lib/classes/Variables.js:749:    const variableString = this.cleanVariable(variableContainer);
lib/classes/Variables.js:751:      .replace(/\s/g, '')

~~~

#### 3. bash

~~~
sed -n 85,560p lib/classes/Variables.js
~~~

**Result 3**

~~~
exit code 0, 0.1s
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
      ];
      return this.disableDepedentServices(() => {
        const prepopulations = requiredConfigs.map(config =>
          this.populateValue(config.value, true) // populate
            .then(populated => _.assign(config, { populated })));
        return this.assignProperties(provider, prepopulations);
      });
    }
    return BbPromise.resolve();
  }
  /**
   * Populate all variables in the service, conviently remove and restore the service attributes
   * that confuse the population methods.
   * @param processedOptions An options hive to use for ${opt:...} variables.
   * @returns {Promise.<TResult>|*} A promise resolving to the populated service.
   */
  populateService(processedOptions) {
    // #######################################################################
    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/plugins/print/print.js ##
    // #######################################################################
    this.options = processedOptions || {};

    this.loadVariableSyntax();
    // store
    const variableSyntaxProperty = this.service.provider.variableSyntax;
    // remove
    this.service.provider.variableSyntax = undefined; // otherwise matches itself
    this.service.serverless = undefined;
    return this.initialCall(() =>
      this.prepopulateService()
        .then(() => this.populateObjectImpl(this.service)
          .finally(() => {
            // restore
            this.service.serverless = this.serverless;
            this.service.provider.variableSyntax = variableSyntaxProperty;
          }))
        .then(() => this.service));
  }
  // ############
  // ## OBJECT ##
  // ############
  /**
   * The declaration of a terminal property.  This declaration includes the path and value of the
   * property.
   * Example Input:
   * {
   *   foo: {
   *     bar: 'baz'
   *   }
   * }
   * Example Result:
   * [
   *   {
   *     path: ['foo', 'bar']
   *     value: 'baz
   *   }
   * ]
   * @typedef {Object} TerminalProperty
   * @property {String[]} path The path to the terminal property
   * @property {Date|RegEx|String} The value of the terminal property
   */
  /**
   * Generate an array of objects noting the terminal properties of the given root object and their
   * paths
   * @param root The object to generate a terminal property path/value set for
   * @param current The current part of the given root that terminal properties are being sought
   * within
   * @param [context] An array containing the path to the current object root (intended for internal
   * use)
   * @param [results] An array of current results (intended for internal use)
   * @returns {TerminalProperty[]} The terminal properties of the given root object, with the path
   * and value of each
   */
  getProperties(root, atRoot, current, cntxt, rslts) {
    let context = cntxt;
    if (!context) {
      context = [];
    }
    let results = rslts;
    if (!results) {
      results = [];
    }
    const addContext = (value, key) =>
      this.getProperties(root, false, value, context.concat(key), results);
    if (
      _.isArray(current)
    ) {
      _.map(current, addContext);
    } else if (
      _.isObject(current) &&
      !_.isDate(current) &&
      !_.isRegExp(current) &&
      !_.isFunction(current)
    ) {
      if (atRoot || current !== root) {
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
   * @returns {Promise.<TResult>|*} A promise re
...[3346 characters omitted]...
alueToPopulate;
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
    const variableValues = variableStrings.map(variableString =>
      this.getValueFromSource(variableString, propertyString));
    const validValue = value => (
      value !== null &&
      typeof value !== 'undefined' &&
      !(typeof value === 'object' && _.isEmpty(value))
    );
    return BbPromise.all(variableValues)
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

  getValueFromString(variableString) { // eslint-disable-line class-methods-use-this
    const valueToPopulate = variableString.replace(/^['"]|['"]$/g, '');
    return BbPromise.resolve(valueToPopulate);
  }

  getValueFromOptions(variableString) {
    const requestedOption = variableString.split(':')[1];
    let valueToPopulate;
    if (requestedOption !== '' || '' in this.options) {
      valueToPopulate = this.options[requestedOption];
    } else {
      valueToPopulate = this.options;
    }
    return BbPromise.resolve(valueToPopulate);
  }

  getValueFromSelf(variableString) {
    const selfServiceRex = /self:service\./;
    let variable = variableString;
    // ###################################################################
    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/classes/Service.js ##
    // ##   there, see `loadServiceFileParam`                           ##
    // ###################################################################
    // The loaded service is altered during load in ~/lib/classes/Service (see loadServiceFileParam)
    // Account for these so that user's reference to their file populate properly
    if (variable === 'self:service.name') {
      variable = 'self:service';
    } else if (variable.match(selfServiceRex)) {
      variable = variable.replace(selfServiceRex, 'self:serviceObject.');
    } else if (variable === 'self:provider') {
      variable = 'self:provider.name';
    }
    const valueToPopulate = this.service;
    const deepProperties = variable.split(':')[1].split('.').filter(property => property);

~~~

#### 4. bash

~~~
sed -n 1,56p lib/classes/Variables.test.js; echo -------; sed -n 285,460p lib/classes/Variables.test.js; echo ------; sed -n 600,1100p lib/classes/Variables.test.js; grep -rn "variableSyntax" --include=*.js --include=*.md . 2>/dev/null | grep -v node_modules | grep -v "lib/classes/Variables"
~~~

#### 5. bash

~~~
cat bin/test | head -40; npx mocha lib/classes/Variables.test.js 2>&1 | tail -40; git log -S"replace(/\\s/g, '')" --oneline -- lib/classes/Variables.js; git log -p -3 --stat --format='%h %s' -- lib/classes/Variables.js | grep '|'
~~~

**Result 4**

~~~
exit code 0, 2.3s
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
      expect(variablesInstance.serverless).to.equal(serverless);
    });
    it('should not set variableSyntax in constructor', () => {
      const variablesInstance = new Variables(serverless);
      expect(variablesInstance.variableSyntax).to.be.undefined;
    });
  });

  describe('#loadVariableSyntax()', () => {
    it('should set variableSyntax', () => {
      // eslint-disable-next-line no-template-curly-in-string
      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}';
      serverless.variables.loadVariableSyntax();
      expect(serverless.variables.variableSyntax).to.be.a('RegExp');
    });
  });

-------
        .then().finally(() => populateValueStub.restore());
    });
    describe('significant variable usage corner cases', () => {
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
        service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}'; // default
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
      it('should properly populate overwrites where the last value is valid', () => {
        service.custom = {
          val0: 'my value', // eslint-disable-next-line no-template-curly-in-string
          val1: '${self:custom.NOT_A_VAL1, self:custom.NOT_A_VAL2, self:custom.val0}',
        };
        const expected = {
          val0: 'my value',
          val1: 'my value',
        };
        return expect(serverless.variables.populateObject(service.custom).then((result) => {
          expect(result).to.eql(expected);
        })).to.be.fulfilled;
      });
      it('should properly populate overwrites with nested variables in the first value', () => {
        service.custom = {
          val0: 'my value',
          val1: 0, // eslint-disable-next-line no-template-curly-in-string
          val2: '${self:custom.val${self:custom.val1}, self:custom.N
...[17836 characters omitted]...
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
      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}';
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
    it('should call getValueFromEnv if referencing env var', () => {
      const getValueFromEnvStub = sinon.stub(serverless.variables, 'getValueFromEnv')
        .resolves('variableValue');
      return serverless.variables.getValueFromSource('env:TEST_VAR').should.be.fulfilled
        .then((valueToPopulate) => {
./docs/providers/aws/guide/variables.md:448:In some cases, the `${xxx}` variable syntax conflicts with some CloudFormation functionality. In that case you can provide a custom syntax to overwrite our default `${xxx}` syntax by setting the `provider.variableSyntax` property to the desired regex:
./docs/providers/aws/guide/variables.md:456:  variableSyntax: "\\${{([ ~:a-zA-Z0-9._\\'\",\\-\\/\\(\\)]+?)}}" # notice the double quotes for yaml to ignore the escape characters!
./docs/providers/aws/guide/variables.md:457:#  variableSyntax: "\\${((?!AWS)[ ~:a-zA-Z0-9._'\",\\-\\/\\(\\)]+?)}" # Use this for allowing CloudFormation Pseudo-Parameters in your serverless.yml -- e.g. ${AWS::Region}. All other Serverless variables work as usual.
./lib/plugins/print/print.js:57:      variableSyntax: '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}',
./lib/plugins/print/print.js:75:      if (this.cache.serviceProvider.variableSyntax) {
./lib/plugins/print/print.js:76:        service.provider.variableSyntax = this.cache.serviceProvider.variableSyntax;
./lib/plugins/print/print.js:101:        // Need to delete variableSyntax to avoid self-matching errors
./lib/plugins/print/print.js:103:        delete service.provider.variableSyntax; // cached by adorn, restored by strip
./lib/plugins/print/print.test.js:35:    serverless.service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}';
./lib/plugins/print/print.test.js:259:        variableSyntax: "\\${{([ ~:a-zA-Z0-9._\\'\",\\-\\/\\(\\)]+?)}}",
./lib/plugins/print/print.test.js:262:    serverless.service.provider.variableSyntax = "\\${{([ ~:a-zA-Z0-9._\\'\",\\-\\/\\(\\)]+?)}}";
./lib/plugins/print/print.test.js:275:        variableSyntax: "\\${{([ ~:a-zA-Z0-9._\\'\",\\-\\/\\(\\)]+?)}}",
./lib/classes/Service.js:22:      variableSyntax: '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}',
./lib/classes/Service.test.js:34:        variableSyntax: '\\${([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}',
./lib/classes/Service.test.js:134:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
./lib/classes/Service.test.js:165:        expect(serviceInstance.provider.variableSyntax).to.equal(
./lib/classes/Service.test.js:189:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
./lib/classes/Service.test.js:219:        expect(serviceInstance.provider.variableSyntax).to.equal(
./lib/classes/Service.test.js:243:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
./lib/classes/Service.test.js:274:        expect(serviceInstance.provider.variableSyntax).to.equal(
./lib/classes/Service.test.js:298:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
./lib/classes/Service.test.js:329:        expect(serviceInstance.provider.variableSyntax).to.equal(
./lib/classes/Service.test.js:353:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
./lib/classes/Service.test.js:384:        expect(serviceInstance.provider.variableSyntax).to.equal(
./lib/classes/Service.test.js:421:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
./lib/classes/Service.test.js:850:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
./lib/classes/Utils.test.js:734:          variableSyntax: '\\${foo}',
./lib/classes/Utils.js:257:      // check if the variableSyntax in the provider section is defined
./lib/classes/Utils.js:258:      if (provider && provider.variableSyntax
./lib/classes/Utils.js:259:        && provider.variableSyntax !== defaultVariableSyntax) {

~~~

**Result 5**

~~~
exit code 0, 2.9s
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
         caching
           should only call getValueFromSelf once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1199:14)
      at processImmediate (node:internal/timers:466:21)

  18) Variables
       #getValueFromSource()
         caching
           should only call getValueFromFile once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1199:14)
      at processImmediate (node:internal/timers:466:21)

  19) Variables
       #getValueFromSource()
         caching
           should only call getValueFromCf once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1199:14)
      at processImmediate (node:internal/timers:466:21)

  20) Variables
       #getValueFromSource()
         caching
           should only call getValueFromS3 once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1199:14)
      at processImmediate (node:internal/timers:466:21)

  21) Variables
       #getValueFromSource()
         caching
           should only call getValueFromSsm once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1199:14)
      at processImmediate (node:internal/timers:466:21)



63045fd20 Fix #4946
9ed7a2a76 overwrite functionality working
 lib/classes/Variables.js | 5 +++--
 lib/classes/Variables.js | 18 ++++++++++--------
    * @returns {Promise.<TResult>|*} A promise resolving to the first validly populating variable

~~~

#### 6. bash

~~~
sed -n 235,345p lib/classes/Variables.js; cat lib/classes/PromiseTracker.js | head -60; git show 63045fd20 --stat | cat; git show 63045fd20 -- lib | head -150
~~~

**Result 6**

~~~
exit code 0, 0.2s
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
    return match.replace(
      this.variableSyntax,
      (context, contents) => contents.trim()
    ).replace(/\s/g, '');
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
'use strict';

const logInfo = require('./Error').logInfo;

class PromiseTracker {
  constructor() {
    this.reset();
  }
  reset() {
    this.promiseList = [];
    this.promiseMap = {};
    this.startTime = Date.now();
  }
  start() {
    this.reset();
    this.interval = setInterval(this.report.bind(this), 2500);
  }
  report() {
    const delta = Date.now() - this.startTime;
    const pending = this.getPending();
    logInfo([
      '##########################################################################################',
      `# ${delta}: ${this.getSettled().length} of ${this.getAll().length} promises have settled`,
      `# ${delta}: ${pending.length} unsettled promises:`,
    ].concat(
      pending.map((promise) => `# ${delta}:   ${promise.waitList}`)
    ).concat([
      '# This can result from latent connections but may represent a cyclic variable dependency',
      '##########################################################################################',
    ]).join('\n  '));
  }
  stop() {
    clearInterval(this.interval);
    this.reset();
  }
  add(variable, prms, specifier) {
    const promise = prms;
    promise.waitList = `${variable} waited on by: ${specifier}`;
    promise.state = 'pending';
    promise.then( // creates a promise with the following effects but that we otherwise ignore
      () => { promise.state = 'resolved'; },
      () => { promise.state = 'rejected'; });
    this.promiseList.push(promise);
    this.promiseMap[variable] = promise;
    return promise;
  }
  contains(variable) {
    return variable in this.promiseMap;
  }
  get(variable, specifier) {
    const promise = this.promiseMap[variable];
    promise.waitList += ` ${specifier}`;
    return promise;
  }
  getPending() { return this.promiseList.filter(p => (p.state === 'pending')); }
  getSettled() { return this.promiseList.filter(p => (p.state !== 'pending')); }
  getAll() { return this.promiseList; }
}

module.exports = PromiseTracker;
commit 63045fd206863abb4f749b67068b96929cdc6bda
Author: [author removed]
Date:   Wed May 2 11:52:24 2018 -0700

    Fix #4946

    Use the variable syntax present in the given variable string, extracting it from the given string that may contain embedded custom variables (i.e. `${{self:var.${{self:var.foo}}.bar}}`).

 lib/classes/Variables.js      | 10 +++++++++-
 lib/classes/Variables.test.js | 38 ++++++++++++++++++++++++++++++++++++++
 2 files changed, 47 insertions(+), 1 deletion(-)
commit 63045fd206863abb4f749b67068b96929cdc6bda
Author: [author removed]
Date:   Wed May 2 11:52:24 2018 -0700

    Fix #4946

    Use the variable syntax present in the given variable string, extracting it from the given string that may contain embedded custom variables (i.e. `${{self:var.${{self:var.foo}}.bar}}`).

diff --git a/lib/classes/Variables.js b/lib/classes/Variables.js
index 77b48e4a5..28f62386a 100644
--- a/lib/classes/Variables.js
+++ b/lib/classes/Variables.js
@@ -729,7 +729,15 @@ class Variables {
     if (index < 0) {
       index = this.deep.push(variable) - 1;
     }
-    return `\${deep:${index}}`;
+    let variableContainer = variable;
+    let variableString = this.cleanVariable(variableContainer);
+    while (variableString.match(this.variableSyntax)) {
+      variableContainer = variableString;
+      variableString = this.cleanVariable(variableContainer);
+    }
+    return variableContainer
+      .replace(/\s/g, '')
+      .replace(variableString, `deep:${index}`);
   }
   appendDeepVariable(variable, subProperty) {
     return `${variable.slice(0, variable.length - 1)}.${subProperty}}`;
diff --git a/lib/classes/Variables.test.js b/lib/classes/Variables.test.js
index 55ae8f45e..c03bceeef 100644
--- a/lib/classes/Variables.test.js
+++ b/lib/classes/Variables.test.js
@@ -586,6 +586,44 @@ describe('Variables', () => {
         return serverless.variables.populateObject(service.custom)
           .should.become(expected);
       });
+      it('should handle deep variables regardless of custom variableSyntax', () => {
+        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
+        serverless.variables.loadVariableSyntax();
+        delete service.provider.variableSyntax;
+        service.custom = {
+          my0thStage: 'DEV',
+          my1stStage: '${{self:custom.my0thStage}}',
+          my2ndStage: '${{self:custom.my1stStage}}',
+        };
+        const expected = {
+          my0thStage: 'DEV',
+          my1stStage: 'DEV',
+          my2ndStage: 'DEV',
+        };
+        return serverless.variables.populateObject(service.custom)
+          .should.become(expected);
+      });
+      it('should handle deep variables regardless of recursion into custom variableSyntax', () => {
+        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
+        serverless.variables.loadVariableSyntax();
+        delete service.provider.variableSyntax;
+        service.custom = {
+          my0thIndex: '0th',
+          my1stIndex: '1st',
+          my0thStage: 'DEV',
+          my1stStage: '${{self:custom.my${{self:custom.my0thIndex}}Stage}}',
+          my2ndStage: '${{self:custom.my${{self:custom.my1stIndex}}Stage}}',
+        };
+        const expected = {
+          my0thIndex: '0th',
+          my1stIndex: '1st',
+          my0thStage: 'DEV',
+          my1stStage: 'DEV',
+          my2ndStage: 'DEV',
+        };
+        return serverless.variables.populateObject(service.custom)
+          .should.become(expected);
+      });
       describe('file reading cases', () => {
         let tmpDirPath;
         beforeEach(() => {

~~~

#### 7. bash

~~~
sed -n 585,695p lib/classes/Variables.test.js; echo -----; sed -n 834,940p lib/classes/Variables.test.js
~~~

**Result 7**

~~~
exit code 0, 0.2s
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should handle overrides that are populated by unresolvable deep variables', () => {
        service.custom = {
          val0: 'foo',
          val1: '${self:custom.val0}',
          val2: '${self:custom.val1.notAnAttribute, "fallback"}',
        };
        const expected = {
          val0: 'foo',
          val1: 'foo',
          val2: 'fallback',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should handle embedded deep variable replacements in overrides', () => {
        service.custom = {
          foo: 'bar',
          val0: 'foo',
          val1: '${self:custom.val0, "fallback 1"}',
          val2: '${self:custom.${self:custom.val0, self:custom.val1}, "fallback 2"}',
        };
        const expected = {
          foo: 'bar',
          val0: 'foo',
          val1: 'foo',
          val2: 'bar',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should deal with overwites that reference embedded deep references', () => {
        service.custom = {
          val0: 'val',
          val1: 'val0',
          val2: '${self:custom.val1}',
          val3: '${self:custom.${self:custom.val2}, "fallback"}',
          val4: '${self:custom.val3, self:custom.val3}',
        };
        const expected = {
          val0: 'val',
          val1: 'val0',
          val2: 'val0',
          val3: 'val',
          val4: 'val',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should handle deep variables regardless of custom variableSyntax', () => {
        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
        serverless.variables.loadVariableSyntax();
        delete service.provider.variableSyntax;
        service.custom = {
          my0thStage: 'DEV',
          my1stStage: '${{self:custom.my0thStage}}',
          my2ndStage: '${{self:custom.my1stStage}}',
        };
        const expected = {
          my0thStage: 'DEV',
          my1stStage: 'DEV',
          my2ndStage: 'DEV',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should handle deep variables regardless of recursion into custom variableSyntax', () => {
        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
        serverless.variables.loadVariableSyntax();
        delete service.provider.variableSyntax;
        service.custom = {
          my0thIndex: '0th',
          my1stIndex: '1st',
          my0thStage: 'DEV',
          my1stStage: '${{self:custom.my${{self:custom.my0thIndex}}Stage}}',
          my2ndStage: '${{self:custom.my${{self:custom.my1stIndex}}Stage}}',
        };
        const expected = {
          my0thIndex: '0th',
          my1stIndex: '1st',
          my0thStage: 'DEV',
          my1stStage: 'DEV',
          my2ndStage: 'DEV',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should handle deep variables in complex recursions of custom variableSyntax', () => {
        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._\\\'",\\-\\/\\(\\)]+?)}}';
        serverless.variables.loadVariableSyntax();
        delete service.provider.variableSyntax;
        service.custom = {
          i0: '0',
          s0: 'DEV',
          s1: '${{self:custom.s0}}! ${{self:custom.s0}}',
          s2: 'I am a ${{self:custom.s0}}! A ${{self:custom.s${{self:custom.i0}}}}!',
          s3: '${{self:custom.s0}}!, I am a ${{self:custom.s1}}!, ${{self:custom.s2}}',
        };
        const expected = {
          i0: '0',
          s0: 'DEV',
          s1: 'DEV! DEV',
          s2: 'I am a DEV! A DEV!',
          s3: 'DEV!, I am a DEV! DEV!, I am a DEV! A DEV!',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
-----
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
      const property = 'my stage is ${opt:stage}';
      serverless.variables.options = { stage: 'prod' };
      return serverless.variables.populateProperty(property)
        .should.eventually.eql('my stage is prod');
    });

    it('should warn if an SSM parameter does not exist', () => {
      const options = {
        stage: 'prod',
        region: 'us-east-1',
      };
      serverless.variables.options = options;
      const awsProvider = new AwsProvider(serverless, options);
      const param = '/some/path/to/invalidparam';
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

~~~

#### 8. bash

~~~
node bin/test lib/classes/Variables.test.js --require=sinon-bluebird -R dot 2>&1 | tail -30; grep -n -i "default\|quote\|space" docs/providers/aws/guide/variables.md | head -40; grep -n "variable" -i CHANGELOG.md | head
~~~

**Result 8**

~~~
exit code 0, 2.7s


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
 Serverless Warning --------------------------------------

  A valid undefined to satisfy the declaration 'deep:0.notAnAttribute' could not be found.

․․․․․․․․․
  ․․․․․․
 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/some/path/to/invalidparam' could not be found.

․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  143 passing (2s)

26:# this is an example of providing a default value as the second parameter
27:otherYamlKey: ${variableSource, defaultValue}
425:The Serverless framework gives you an intuitive way to reference multiple variables as a fallback strategy in case one of the variables is missing. This way you'll be able to use a default value from a certain source, if the variable from another source is missing.
443:What this says is to use the `stage` CLI option if it exists, if not, use the default stage (which lives in `provider.stage`). So during development you can safely deploy with `serverless deploy`, but during production you can do `serverless deploy --stage production` and the stage will be picked up for you without having to make any changes to `serverless.yml`.
448:In some cases, the `${xxx}` variable syntax conflicts with some CloudFormation functionality. In that case you can provide a custom syntax to overwrite our default `${xxx}` syntax by setting the `provider.variableSyntax` property to the desired regex:
456:  variableSyntax: "\\${{([ ~:a-zA-Z0-9._\\'\",\\-\\/\\(\\)]+?)}}" # notice the double quotes for yaml to ignore the escape characters!
462:In this example, we're overwriting the default regex for our variable syntax. So whenever you define variables, you now need to use `${{}}` instead of `${}` (double curly brackets).
76: - [fixed anchor links in aws/guide/variables.md file](https://github.com/serverless/serverless/pull/5370)
132:- [Fixed a bug when using deep variable references](https://github.com/serverless/serverless/pull/5224)
155:- [Ignore null errors to allow resolution instead of rejection on undefined SSM variables](https://github.com/serverless/serverless/pull/5119)
156:- [Fixed a bug when using deep variable references](https://github.com/serverless/serverless/pull/5156)
217:- [Pass serverless variable when calling function in referenced file](https://github.com/serverless/serverless/pull/4743)
251:- [Add cache to Variables class](https://github.com/serverless/serverless/pull/4499)
252:- [Added support for circular references in the variable system](https://github.com/serverless/serverless/pull/4144)
260:- [Added request cache and queue to AWS provider and use it from variable resolution](https://github.com/serverless/serverless/pull/4518)
261:- [Add significant variable usage corner cases](https://github.com/serverless/serverless/pull/4529)
269:- [Improve variables test](https://github.com/serverless/serverless/pull/4450)

~~~

**Assistant**

~~~
Cause: `cleanVariable` strips every whitespace character, including those inside quoted literals, and `makeDeepVariable` does the same. I'll write the tests first.
~~~

#### 9. edit

~~~
{
 "path": "lib/classes/Variables.test.js",
 "old": "      it('should properly populate overwrites where the first value is valid', () => {",
 "new": "      describe('whitespace in string literals', () => {\n        const populate = (custom) => {\n          service.custom = custom;\n          return serverless.variables.populateObject(service.custom);\n        };\n        it('should preserve it when falling back from a missing file', () => {\n          const tmpDirPath = testUtils.getTmpDirPath();\n          serverless.config.update({ servicePath: tmpDirPath });\n          service.provider.stage = 'custom';\n          return populate({\n            schedule: '${file(./serverless.${self:provider.stage}.config.json):AppleReciptsToUpdateSchedule, \"rate(3 hours)\"}',\n          }).should.become({ schedule: 'rate(3 hours)' });\n        });\n        it('should preserve it in a double-quoted fallback', () =>\n          populate({ val: '${self:custom.NOT_A_VAL, \"rate(3 hours)\"}' })\n            .should.become({ val: 'rate(3 hours)' }));\n        it('should preserve it in a single-quoted fallback', () =>\n          populate({ val: '${self:custom.NOT_A_VAL, \\'rate(3 hours)\\'}' })\n            .should.become({ val: 'rate(3 hours)' }));\n        it('should preserve it in a literal without overwrites', () =>\n          populate({ val: '${\"rate(3 hours)\"}' })\n            .should.become({ val: 'rate(3 hours)' }));\n        it('should preserve leading, trailing and repeated spaces', () =>\n          populate({ val: '${self:custom.NOT_A_VAL, \"  a   b \"}' })\n            .should.become({ val: '  a   b ' }));\n        it('should preserve it around commas and the other quote character', () =>\n          populate({\n            val0: '${self:custom.NOT_A_VAL, \"it\\'s a , b\"}',\n            val1: '${self:custom.NOT_A_VAL, \\'say \"a b\" , c\\'}',\n          }).should.become({ val0: 'it\\'s a , b', val1: 'say \"a b\" , c' }));\n        it('should preserve it when the literal embeds a variable', () =>\n          populate({ n: 3, val: '${self:custom.NOT_A_VAL, \"rate(${self:custom.n} hours)\"}' })\n            .should.become({ n: 3, val: 'rate(3 hours)' }));\n        it('should preserve it through deep variables', () =>\n          populate({\n            val0: '${self:custom.NOT_A_VAL, \"rate(3 hours)\"}',\n            val1: '${self:custom.val0}',\n            val2: '${self:custom.NOT_A_VAL, self:custom.val1, \"not this\"}',\n            val3: 'every ${self:custom.val2}',\n          }).should.become({\n            val0: 'rate(3 hours)',\n            val1: 'rate(3 hours)',\n            val2: 'rate(3 hours)',\n            val3: 'every rate(3 hours)',\n          }));\n        it('should preserve it with a custom variableSyntax', () => {\n          service.provider.variableSyntax = '\\\\${{([ ~:a-zA-Z0-9._\\\\\\'\",\\\\-\\\\/\\\\(\\\\)]+?)}}';\n          serverless.variables.loadVariableSyntax();\n          delete service.provider.variableSyntax;\n          return populate({\n            val0: '${{self:custom.NOT_A_VAL, \"rate(3 hours)\"}}',\n            val1: '${{self:custom.val0}}',\n          }).should.become({ val0: 'rate(3 hours)', val1: 'rate(3 hours)' });\n        });\n        it('should still ignore whitespace outside of string literals', () =>\n          populate({\n            val0: 'my value',\n            val1: '${ self: custom.val0 }',\n            val2: '${ self: custom.NOT_A_VAL , \"a b\" }',\n          }).should.become({ val0: 'my value', val1: 'my value', val2: 'a b' }));\n      });\n      it('should properly populate overwrites where the first value is valid', () => {"
}
~~~

**Result 9**

~~~
Edited lib/classes/Variables.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
node bin/test lib/classes/Variables.test.js --require=sinon-bluebird -R spec 2>&1 | grep -A200 "whitespace in string" | grep -v "^ *at " | head -120; npx eslint lib/classes/Variables.test.js
~~~

**Result 10**

~~~
exit code 1, 4.8s
        whitespace in string literals
          1) should preserve it when falling back from a missing file
          2) should preserve it in a double-quoted fallback
          3) should preserve it in a single-quoted fallback
          4) should preserve it in a literal without overwrites
          5) should preserve leading, trailing and repeated spaces
          6) should preserve it around commas and the other quote character
          7) should preserve it when the literal embeds a variable
          8) should preserve it through deep variables
          9) should preserve it with a custom variableSyntax
          10) should still ignore whitespace outside of string literals
        file reading cases
          ✓ should populate any given variable only once (207ms)
          ✓ should populate any given variable only once regardless of ordering or reference count (214ms)
          ✓ should populate async objects with contained variables (213ms)
          ✓ should populate a "cyclic" reference across an unresolved dependency (issue #4687)
          ✓ should reject population of an attribute not exported from a file
    #populateProperty()
      ✓ should call overwrite if overwrite syntax provided
      ✓ should allow a single-quoted string if overwrite syntax provided
      ✓ should allow a double-quoted string if overwrite syntax provided
      ✓ should call getValueFromSource if no overwrite syntax provided

 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/some/path/to/invalidparam' could not be found.

      ✓ should warn if an SSM parameter does not exist
      ✓ should throw an Error if the SSM request fails
      ✓ should run recursively if nested variables provided
      ✓ should run recursively through many nested variables
    #populateVariable()
      ✓ should populate string variables as sub string
      ✓ should populate number variables as sub string
      ✓ should populate non string variables
      ✓ should throw error if populating non string or non number variable as sub string
    #splitByComma
      ✓ should return a given empty string
      ✓ should return a undelimited string
      ✓ should split basic comma delimited strings
      ✓ should remove leading and following white space
      ✓ should remove white space surrounding commas
      ✓ should ignore quoted commas
      ✓ should deal with a combination of these cases
    #overwrite()
      ✓ should overwrite undefined and null values
      ✓ should overwrite empty object values
      ✓ should not overwrite 0 values
      ✓ should not overwrite false values
      ✓ should skip getting values once a value has been found
      ✓ should properly handle string values containing commas
    #getValueFromSource()
      ✓ should call getValueFromEnv if referencing env var
      ✓ should call getValueFromOptions if referencing an option
      ✓ should call getValueFromSelf if referencing from self
      ✓ should call getValueFromFile if referencing from another file
      ✓ should call getValueFromCf if referencing CloudFormation Outputs
      ✓ should call getValueFromS3 if referencing variable in S3
      ✓ should call getValueFromSsm if referencing variable in SSM
      ✓ should reject invalid sources
      caching
        ✓ should only call getValueFromEnv once, returning the cached value otherwise (100ms)
        ✓ should only call getValueFromOptions once, returning the cached value otherwise (107ms)
        ✓ should only call getValueFromSelf once, returning the cached value otherwise (110ms)
        ✓ should only call getValueFromFile once, returning the cached value otherwise (105ms)
        ✓ should only call getValueFromCf once, returning the cached value otherwise (105ms)
        ✓ should only call getValueFromS3 once, returning the cached value otherwise (105ms)
        ✓ should only call getValueFromSsm once, returning the cached value otherwise (104ms)
    #getValueFromEnv()
      ✓ should get variable from environment variables
      ✓ should allow top-level references to the environment variables hive
    #getValueFromOptions()
      ✓ should get variable from options
      ✓ should allow top-level references to the options hive
    #getValueFromSelf()
      ✓ should get variable from self serverless.yml file
      ✓ should redirect ${self:service.name} to ${self:service}
      ✓ should redirect ${self:provider} to ${self:provider.name}
      ✓ should redirect ${self:service.awsKmsKeyArn} to ${self:serviceObject.awsKmsKeyArn}
      ✓ should handle self-references to the root of the serverless.yml file
    #getValueFromFile()
      ✓ should work for absolute paths with ~
      ✓ should populate an entire variable file
      ✓ should get undefined if non existing file and the second argument is true
      ✓ should populate non json/yml files
      ✓ should populate symlinks
      ✓ should trim trailing whitespace and new line character
      ✓ should populate from another file when variable is of any type
      ✓ should populate from a javascript file
      ✓ should populate an entire variable exported by a javascript file
      ✓ should throw if property exported by a javascript file is not a function
      ✓ should populate deep object from a javascript file
      ✓ should preserve the exported function context when executing
      ✓ should file variable not using ":" syntax
    #getValueFromCf()
      ✓ should get variable from CloudFormation
      ✓ should reject CloudFormation variables that do not exist
    #getValueFromS3()
      ✓ should get variable from S3
      ✓ should throw error if error getting value from S3
    #getValueFromSsm()
      ✓ should get variable from Ssm using regular-style param
      ✓ should get variable from Ssm using path-style param
      ✓ should get encrypted variable from Ssm using extended syntax
      ✓ should get unencrypted variable from Ssm using extended syntax
      ✓ should ignore bad values for extended syntax
      ✓ should return undefined if SSM parameter does not exist
      ✓ should reject if SSM request returns unexpected error
    #getDeeperValue()
      ✓ should get deep values
      ✓ should not throw error if referencing invalid properties
      ✓ should return a simple deep variable when final deep value is variable
      ✓ should return a deep continuation when middle deep value is variable
    #warnIfNotFound()


  143 passing (2s)
  10 failing

  1) Variables

/testbed/lib/classes/Variables.test.js
  353:1  error  Line 353 exceeds the maximum line length of 100  max-len

✖ 1 problem (1 error, 0 warnings)

(node:289) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:289) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:289) Warning: Accessing non-existent property 'which' of module exports inside circular dependency

~~~

**Assistant**

~~~
All ten fail as expected (the last one because of its `"a b"` default). Next is the fix: a single rule used by both places that strip whitespace.
~~~

#### 11. edit

~~~
{
 "path": "lib/classes/Variables.js",
 "old": "  /**\n   * Standard logic for cleaning a variable\n   * Example: cleanVariable('${opt:foo}') => 'opt:foo'\n   * @param match The variable match instance variable part\n   * @returns {string} The cleaned variable match\n   */\n  cleanVariable(match) {\n    return match.replace(\n      this.variableSyntax,\n      (context, contents) => contents.trim()\n    ).replace(/\\s/g, '');\n  }",
 "new": "  /**\n   * Remove all whitespace, excluding that within single or double quoted strings\n   * Example: removeWhitespace('opt:foo, \"b a r\"') => 'opt:foo,\"b a r\"'\n   * @param string The string to remove whitespace from\n   * @returns {string} The string without any unquoted whitespace\n   */\n  removeWhitespace(string) { // eslint-disable-line class-methods-use-this\n    return string.replace(/(('|\").*?\\2)|\\s/g, (match, quoted) => quoted || '');\n  }\n  /**\n   * Standard logic for cleaning a variable\n   * Example: cleanVariable('${opt:foo}') => 'opt:foo'\n   * @param match The variable match instance variable part\n   * @returns {string} The cleaned variable match\n   */\n  cleanVariable(match) {\n    return this.removeWhitespace(match.replace(\n      this.variableSyntax,\n      (context, contents) => contents.trim()\n    ));\n  }"
}
~~~

**Result 11**

~~~
Edited lib/classes/Variables.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "lib/classes/Variables.js",
 "old": "    return variableContainer\n      .replace(/\\s/g, '')\n      .replace(",
 "new": "    return this.removeWhitespace(variableContainer)\n      .replace("
}
~~~

**Result 12**

~~~
Edited lib/classes/Variables.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "lib/classes/Variables.test.js",
 "old": "          return populate({\n            schedule: '${file(",
 "new": "          return populate({ // eslint-disable-next-line max-len\n            schedule: '${file("
}
~~~

**Result 13**

~~~
Edited lib/classes/Variables.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "node bin/test lib/classes/Variables.test.js --require=sinon-bluebird -R dot 2>&1 | tail -60; npx eslint lib/classes 2>/dev/null; npm run -s test-bare 2>&1 | grep -A60 \"passing\"",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 39.0s


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
 Serverless Warning --------------------------------------

  A valid undefined to satisfy the declaration 'deep:0.notAnAttribute' could not be found.

․․․․․․․․․
  ․․․․․․․․․․․․․․․․
 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/some/path/to/invalidparam' could not be found.

․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  153 passing (2s)

  1720 passing (32s)
  1 pending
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

~~~

**Assistant**

~~~
Eight failures are in invoke and invokeLocal: stdin timeouts and a missing `ruby`. I'll check them against the original source in a scratch copy.
~~~

#### 15. bash

~~~
{
 "command": "mkdir /tmp/base && git archive HEAD | tar -x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && node bin/test 'lib/plugins/aws/invoke*/*.test.js' --require=sinon-bluebird -R dot 2>&1 | grep -A200 passing | grep -v \"^ *at \"; rm -rf /tmp/base; cd /testbed; git status --short; git diff lib/classes/Variables.js",
 "timeout_s": 300
}
~~~

**Result 15**

~~~
exit code 0, 13.9s
  76 passing (12s)
  1 pending
  8 failing

  1) AwsInvoke
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/lib/plugins/aws/invoke/index.test.js)

  2) AwsInvokeLocal
       #extendedValidate()
         should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/lib/plugins/aws/invokeLocal/index.test.js)

  3) AwsInvokeLocal
       #extendedValidate()
         should parse context if it is a json string:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/lib/plugins/aws/invokeLocal/index.test.js)

  4) AwsInvokeLocal
       #extendedValidate()
         should skip parsing context if "raw" requested:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/lib/plugins/aws/invokeLocal/index.test.js)

  5) AwsInvokeLocal
       #extendedValidate()
         it should parse file if relative file path is provided:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/lib/plugins/aws/invokeLocal/index.test.js)

  6) AwsInvokeLocal
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/lib/plugins/aws/invokeLocal/index.test.js)

  7) AwsInvokeLocal
       #invokeLocalRuby
         context.remainingTimeInMillis
           should become lower over time:
     Uncaught Error: spawn ruby ENOENT

  8) AwsInvokeLocal
       #invokeLocalRuby
         calling a class method
           should execute:
     Uncaught Error: spawn ruby ENOENT



 M Dockerfile
 M lib/classes/Variables.js
 M lib/classes/Variables.test.js
 M package-lock.json
diff --git a/lib/classes/Variables.js b/lib/classes/Variables.js
index 6411f043f..17b3e95af 100644
--- a/lib/classes/Variables.js
+++ b/lib/classes/Variables.js
@@ -258,6 +258,15 @@ class Variables {
   // ##############
   // ## PROPERTY ##
   // ##############
+  /**
+   * Remove all whitespace, excluding that within single or double quoted strings
+   * Example: removeWhitespace('opt:foo, "b a r"') => 'opt:foo,"b a r"'
+   * @param string The string to remove whitespace from
+   * @returns {string} The string without any unquoted whitespace
+   */
+  removeWhitespace(string) { // eslint-disable-line class-methods-use-this
+    return string.replace(/(('|").*?\2)|\s/g, (match, quoted) => quoted || '');
+  }
   /**
    * Standard logic for cleaning a variable
    * Example: cleanVariable('${opt:foo}') => 'opt:foo'
@@ -265,10 +274,10 @@ class Variables {
    * @returns {string} The cleaned variable match
    */
   cleanVariable(match) {
-    return match.replace(
+    return this.removeWhitespace(match.replace(
       this.variableSyntax,
       (context, contents) => contents.trim()
-    ).replace(/\s/g, '');
+    ));
   }
   /**
    * @typedef {Object} MatchResult
@@ -747,8 +756,7 @@ class Variables {
     }
     const variableContainer = variable.match(this.variableSyntax)[0];
     const variableString = this.cleanVariable(variableContainer);
-    return variableContainer
-      .replace(/\s/g, '')
+    return this.removeWhitespace(variableContainer)
       .replace(variableString, `deep:${index}`);
   }
   appendDeepVariable(variable, subProperty) {

~~~

**Assistant**

~~~
Default values in quotes now keep their spaces, so the issue's example resolves to `rate(3 hours)` when the stage's config file doesn't exist.

**Cause:** when reading a `${...}` variable, the framework removed all whitespace from it, including inside quoted defaults. A value read from the config file never went through that step, which is why stages with a file worked.

**Fix (`lib/classes/Variables.js`):** a new `removeWhitespace` helper removes whitespace only outside single- or double-quoted strings. It replaces the old stripping in both `cleanVariable` and `makeDeepVariable` (used when one variable refers to another). Spacing outside quotes is still ignored, so `${ self: custom.foo }` works as before.

**Tests:** I added ten cases to `lib/classes/Variables.test.js`, and all of them failed before the fix. They cover:
- the issue's exact example
- both quote styles
- leading, trailing and repeated spaces
- commas and the other quote character inside a string
- variables embedded in a default
- chained variables
- custom `variableSyntax`
- whitespace outside quotes

All 153 tests in that file pass. The full suite has 8 failures, all in the `invoke` and `invokeLocal` tests: six timeouts and two because `ruby` isn't installed here. The same 8 fail on the original code.
~~~

Session completed.
