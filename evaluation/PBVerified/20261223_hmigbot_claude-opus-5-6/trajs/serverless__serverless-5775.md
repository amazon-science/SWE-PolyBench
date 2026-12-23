# serverless__serverless-5775

Local evaluation result: resolved.

Submitted patch SHA-256: `bf0fe468b62c15c910369f2c597ec8f207807074d057ad5b99e8f3f99802ed4b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; cat lib/classes/Variables.js; grep -n '"scripts"' -A12 package.json; git log --oneline -- lib/classes/Variables.js | head
~~~

**Result 1**

~~~
exit code 0, 0.2s
8c53de83b Merge pull request #5758 from exoego/default-values
96e8ea6b0 Merge pull request #5636 from shanehandley/master
9cd8c41ce Merge pull request #5763 from serverless/credentials-preresolve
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
          path: 'serverles
...[20618 characters omitted]...
 your javascript is exporting a function that returns a value.',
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
      if (!_.isUndefined(varType)) {
        logWarning(`A valid ${varType} to satisfy the declaration '${
          variableString}' could not be found.`);
      }
    }
    return valueToPopulate;
  }
}

module.exports = Variables;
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
8c53de83b Merge pull request #5758 from exoego/default-values
0fb47a1e7 also preresolve keys within credentials
b3df0517f Require provider.credentials vars to be resolved before s3/ssm/cf vars
b67d9ca03 Support default value if ${s3} and ${cf} failed.
e1f9b83dc resolve vars in file profile config before ssm vars
cec6d5501 Suppress confusing warning since root cause is warned elsewhere.
f434009c4 Move stage name validation to Service#validate.
96906c1c7 Merge pull request #5686 from exoego/validation-after-var-resolution
fe6cb0130 Fix error message.
df780c36e Allow underscore too.

~~~

#### 2. bash

~~~
grep -n "describe(\|it('" lib/classes/Variables.test.js; grep -rn "cleanVariable\|variableSyntax\|\\\\s" lib --include=*.js | grep -iv "node_modules" | grep -i "varia" | head -60; grep -n -i "space\|quote\|fallback\|default" docs/providers/aws/guide/variables.md
~~~

**Result 2**

~~~
exit code 0, 0.3s
33:describe('Variables', () => {
38:  describe('#constructor()', () => {
39:    it('should attach serverless instance', () => {
43:    it('should not set variableSyntax in constructor', () => {
49:  describe('#loadVariableSyntax()', () => {
50:    it('should set variableSyntax', () => {
58:  describe('#populateService()', () => {
59:    it('should remove problematic attributes bofore calling populateObjectImpl with the service',
75:    it('should clear caches and remaining state *before* [pre]populating service',
99:    it('should clear caches and remaining *after* [pre]populating service',
129:  describe('fallback', () => {
130:    it('should fallback if ${self} syntax fail to populate but fallback is provided', () => {
141:    it('should fallback if ${opt} syntax fail to populate but fallback is provided', () => {
152:    it('should fallback if ${env} syntax fail to populate but fallback is provided', () => {
163:    describe('file syntax', () => {
164:      it('should fallback if file does not exist but fallback is provided', () => {
182:      it('should fallback if file exists but given key not found and fallback is provided', () => {
206:    describe('aws-specific syntax', () => {
217:      it('should fallback if ${s3} syntax fail to populate but fallback is provided', () => {
228:      it('should fallback if ${cf} syntax fail to populate but fallback is provided', () => {
239:      it('should fallback if ${ssm} syntax fail to populate but fallback is provided', () => {
250:      it('should throw an error if fallback fails too', () => {
259:  describe('#prepopulateService', () => {
300:    describe('basic population tests', () => {
313:    describe('dependent service rejections', () => {
337:    describe('dependent service non-interference', () => {
345:        it('must leave the dependent services in their original state', () => {
364:  describe('#getProperties', () => {
365:    it('extracts all terminal properties of an object', () => {
394:    it('ignores self references', () => {
403:  describe('#populateObject()', () => {
407:    it('should populate object and return it', () => {
423:    it('should persist keys with dot notation', () => {
439:    describe('significant variable usage corner cases', () => {
455:      it('should properly replace self-references', () => {
467:      it('should properly populate embedded variables', () => {
482:      it('should properly populate an overwrite with a default value that is a string', () => {
495:      it('should properly populate overwrites where the first value is valid', () => {
508:      it('should properly populate overwrites where the middle value is valid', () => {
521:      it('should properly populate overwrites where the last value is valid', () => {
534:      it('should properly populate overwrites with nested variables in the first value', () => {
549:      it('should properly populate overwrites with nested variables in the middle value', () => {
564:      it('should properly populate overwrites with nested variables in the last value', () => {
579:      it('should properly replace duplicate variable declarations', () => {
594:      it('should recursively populate, regardless of order and duplication', () => {
612:      it('should handle deep references into deep variables', () => {
639:      it('should handle deep variables that reference overrides', () => {
651:      it('should handle deep references into deep variables', () => {
671:      it('should handle deep variables that reference overrides', () => {
683:      it('should handle referenced deep variables that reference overrides', () => {
697:      it('should handle partial referenced deep variables that reference overrides', () => {
711:      it('should handle referenced contained deep variables that reference overrides', () => {
725:      it('should handle multiple referenced contained deep variables referencing overrides', () => {
741:      it('should handle overrides that are populated by unresolvable deep variables', () => {
755:      it('should handle embedded deep variable replacements in overrides', () => {
771:      it('should deal with overwites that reference embedded deep references', () => {
789:      it('should preserve whitespace in literal fallback', () => {
799:      it('should accept whitespace in variables', () => {
811:      it('should handle deep variables regardless of custom variableSyntax', () => {
828:      it('should handle deep variables regardless of recursion into custom variableSyntax', () => {
849:      it('should handle deep variables in complex recursions of custom variableSyntax', () => {
870:      describe('file reading cases', () => {
906:        it('should populate any given variable only once', () => {
921:        it('should populate any given variable only once regardless of ordering or reference count',
951:        it('should populate async objects with contained variables',
969:        it('should populate variables from filesnames including \'@\',  e.g scoped npm packages',
990:        it('should populate a "cyclic" reference across an unresolved dependency (issue #4687)',
1011:        it('should reject population of an attribute not exported from a file',
1025:  describe('#populateProperty()', () => {
1030:    it('should call overwrite if overwrite syntax provided', () => {
1039:    it('should allow a single-quoted string if overwrite syntax provided', () => {
1047:    it('should allow a double-quoted string if overwrite syntax provided', () => {
1055:    it('should call getValueFromSource if no overwrite syntax provided', () => {
1063:    it('should warn if an SSM parameter does not exist', () => {
1088:    it('should throw an Error if the SSM request fails', () => {
1105:    it('should run recursively if nested variables provided', () => {
1114:    it('should run recursively through many nested variables', () => {
1134:  describe('#populateVariable()', () => {
1135:    it('should populate string variables as sub string', ()
...[3412 characters omitted]...

1619:    it('should throw if property exported by a javascript file is not a function', () => {
1629:    it('should populate deep object from a javascript file', () => {
1642:    it('should preserve the exported function context when executing', () => {
1655:    it('should file variable not using ":" syntax', () => {
1673:  describe('#getValueFromCf()', () => {
1674:    it('should get variable from CloudFormation', () => {
1705:    it('should get variable from CloudFormation of different region', () => {
1736:    it('should reject CloudFormation variables that do not exist', () => {
1769:  describe('#getValueFromS3()', () => {
1780:    it('should get variable from S3', () => {
1801:    it('should throw error if error getting value from S3', () => {
1812:  describe('#getValueFromSsm()', () => {
1830:    it('should get variable from Ssm using regular-style param', () => {
1847:    it('should get variable from Ssm using path-style param', () => {
1864:    it('should get encrypted variable from Ssm using extended syntax', () => {
1881:    it('should get unencrypted variable from Ssm using extended syntax', () => {
1898:    it('should ignore bad values for extended syntax', () => {
1916:    it('should return undefined if SSM parameter does not exist', () => {
1924:    it('should reject if SSM request returns unexpected error', () => {
1934:  describe('#getDeeperValue()', () => {
1935:    it('should get deep values', () => {
1948:    it('should not throw error if referencing invalid properties', () => {
1959:    it('should return a simple deep variable when final deep value is variable', () => {
1976:    it('should return a deep continuation when middle deep value is variable', () => {
1991:  describe('#warnIfNotFound()', () => {
2005:    it('should do nothing if variable has valid value.', () => {
2009:    describe('when variable string does not match any of syntax', () => {
2011:      it('should do nothing if variable has null value.', () => {
2015:      it('should do nothing if variable has undefined value.', () => {
2019:      it('should do nothing if variable has empty object value.', () => {
2024:    it('should log if variable has null value.', () => {
2028:    it('should log if variable has undefined value.', () => {
2032:    it('should log if variable has empty object value.', () => {
2036:    it('should detect the "environment variable" variable type', () => {
2041:    it('should detect the "option" variable type', () => {
2046:    it('should detect the "service attribute" variable type', () => {
2051:    it('should detect the "file" variable type', () => {
lib/plugins/print/print.js:57:      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
lib/plugins/print/print.js:75:      if (this.cache.serviceProvider.variableSyntax) {
lib/plugins/print/print.js:76:        service.provider.variableSyntax = this.cache.serviceProvider.variableSyntax;
lib/plugins/print/print.js:101:        // Need to delete variableSyntax to avoid self-matching errors
lib/plugins/print/print.js:103:        delete service.provider.variableSyntax; // cached by adorn, restored by strip
lib/plugins/print/print.test.js:35:    serverless.service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}';
lib/plugins/print/print.test.js:259:        variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}",
lib/plugins/print/print.test.js:262:    serverless.service.provider.variableSyntax = "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}";
lib/plugins/print/print.test.js:275:        variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}",
lib/classes/Variables.test.js:43:    it('should not set variableSyntax in constructor', () => {
lib/classes/Variables.test.js:45:      expect(variablesInstance.variableSyntax).to.be.undefined;
lib/classes/Variables.test.js:50:    it('should set variableSyntax', () => {
lib/classes/Variables.test.js:52:      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:54:      expect(serverless.variables.variableSyntax).to.be.a('RegExp');
lib/classes/Variables.test.js:65:          expect(val.provider.variableSyntax).to.be.undefined;
lib/classes/Variables.test.js:450:        service.provider.variableSyntax = '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}'; // default
lib/classes/Variables.test.js:453:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:811:      it('should handle deep variables regardless of custom variableSyntax', () => {
lib/classes/Variables.test.js:812:        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:814:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:828:      it('should handle deep variables regardless of recursion into custom variableSyntax', () => {
lib/classes/Variables.test.js:829:        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:831:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:849:      it('should handle deep variables in complex recursions of custom variableSyntax', () => {
lib/classes/Variables.test.js:850:        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:852:        delete service.provider.variableSyntax;
lib/classes/Variables.test.js:1219:      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:1221:      delete serverless.service.provider.variableSyntax;
lib/classes/Variables.test.js:1437:      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
lib/classes/Variables.test.js:1439:      delete serverless.service.provider.variableSyntax;
lib/classes/Service.js:24:      variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
lib/classes/Variables.js:48:    this.overwriteSyntax = RegExp(/\s*(?:,\s*)+/g);
lib/classes/Variables.js:60:    this.variableSyntax = RegExp(this.service.provider.variableSyntax, 'g');
lib/classes/Variables.js:154:    const variableSyntaxProperty = this.service.provider.variableSyntax;
lib/classes/Variables.js:156:    this.service.provider.variableSyntax = undefined; // otherwise matches itself
lib/classes/Variables.js:164:            this.service.provider.variableSyntax = variableSyntaxProperty;
lib/classes/Variables.js:246:      property.value.match(this.variableSyntax));
lib/classes/Variables.js:288:   * Example: cleanVariable('${opt:foo}') => 'opt:foo'
lib/classes/Variables.js:292:  cleanVariable(match) {
lib/classes/Variables.js:294:      this.variableSyntax,
lib/classes/Variables.js:298:      cleaned = cleaned.replace(/\s/g, '');
lib/classes/Variables.js:317:    const matches = property.match(this.variableSyntax);
lib/classes/Variables.js:323:      variable: this.cleanVariable(match),
lib/classes/Variables.js:496:          if (_.isString(value) && value.match(this.variableSyntax)) {
lib/classes/Variables.js:501:              this.cleanVariable(deepVariable));
lib/classes/Variables.js:772:        if (_.isString(result) && result.match(this.variableSyntax)) {
lib/classes/Variables.js:787:    const variableContainer = variable.match(this.variableSyntax)[0];
lib/classes/Variables.js:788:    const variableString = this.cleanVariable(variableContainer);
lib/classes/Variables.js:790:      .replace(/\s/g, '')
lib/classes/Variables.js:822:        if (typeof reducedValue === 'string' && reducedValue.match(this.variableSyntax)) {
lib/classes/Service.test.js:34:        variableSyntax: '\\${([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}',
lib/classes/Service.test.js:134:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
lib/classes/Service.test.js:165:        expect(serviceInstance.provider.variableSyntax).to.equal(
lib/classes/Service.test.js:189:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
lib/classes/Service.test.js:219:        expect(serviceInstance.provider.variableSyntax).to.equal(
lib/classes/Service.test.js:243:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
lib/classes/Service.test.js:274:        expect(serviceInstance.provider.variableSyntax).to.equal(
lib/classes/Service.test.js:298:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}',
lib/classes/Service.test.js:329:        expect(serviceInstance.provider.variableSyntax).to.equal(
lib/classes/Service.test.js:353:          variableSyntax: '\\${{([ ~:a-zA-Z0-9._\'",\\-\\/\\(\\)]+?)}}',
26:# this is an example of providing a default value as the second parameter
27:otherYamlKey: ${variableSource, defaultValue}
464:The Serverless framework gives you an intuitive way to reference multiple variables as a fallback strategy in case one of the variables is missing. This way you'll be able to use a default value from a certain source, if the variable from another source is missing.
482:What this says is to use the `stage` CLI option if it exists, if not, use the default stage (which lives in `provider.stage`). So during development you can safely deploy with `serverless deploy`, but during production you can do `serverless deploy --stage production` and the stage will be picked up for you without having to make any changes to `serverless.yml`.
487:In some cases, the `${xxx}` variable syntax conflicts with some CloudFormation functionality. In that case you can provide a custom syntax to overwrite our default `${xxx}` syntax by setting the `provider.variableSyntax` property to the desired regex:
495:  variableSyntax: "\\${{([ ~:a-zA-Z0-9._@\\'\",\\-\\/\\(\\)]+?)}}" # notice the double quotes for yaml to ignore the escape characters!
501:In this example, we're overwriting the default regex for our variable syntax. So whenever you define variables, you now need to use `${{}}` instead of `${}` (double curly brackets).

~~~

#### 3. view

~~~
{
 "path": "lib/classes/Variables.js",
 "start": 225,
 "end": 640
}
~~~

**Result 3**

~~~
lib/classes/Variables.js, lines 225-640 of 857
225	        _.mapValues(current, addContext);
226	      }
227	    } else {
228	      results.push({ path: context, value: current });
229	    }
230	    return results;
231	  }
232
233	  /**
234	   * @typedef {TerminalProperty} TerminalPropertyPopulated
235	   * @property {Object} populated The populated value of the value at the path
236	   */
237	  /**
238	   * Populate the given terminal properties, returning promises to do so
239	   * @param properties The terminal properties to populate
240	   * @returns {Promise<TerminalPropertyPopulated[]>[]} The promises that will resolve to the
241	   * populated values of the given terminal properties
242	   */
243	  populateVariables(properties) {
244	    const variables = properties.filter(property =>
245	      _.isString(property.value) &&
246	      property.value.match(this.variableSyntax));
247	    return _.map(variables,
248	      variable => this.populateValue(variable.value, false)
249	        .then(populated => _.assign({}, variable, { populated })));
250	  }
251	  /**
252	   * Assign the populated values back to the target object
253	   * @param target The object to which the given populated terminal properties should be applied
254	   * @param populations The fully populated terminal properties
255	   * @returns {Promise<number>} resolving with the number of changes that were applied to the given
256	   * target
257	   */
258	  assignProperties(target, populations) { // eslint-disable-line class-methods-use-this
259	    return BbPromise.all(populations)
260	      .then((results) => results.forEach((result) => {
261	        if (result.value !== result.populated) {
262	          _.set(target, result.path, result.populated);
263	        }
264	      }));
265	  }
266	  /**
267	   * Populate the variables in the given object.
268	   * @param objectToPopulate The object to populate variables within.
269	   * @returns {Promise.<TResult>|*} A promise resolving to the in-place populated object.
270	   */
271	  populateObject(objectToPopulate) {
272	    return this.initialCall(() => this.populateObjectImpl(objectToPopulate));
273	  }
274	  populateObjectImpl(objectToPopulate) {
275	    const leaves = this.getProperties(objectToPopulate, true, objectToPopulate);
276	    const populations = this.populateVariables(leaves);
277	    if (populations.length === 0) {
278	      return BbPromise.resolve(objectToPopulate);
279	    }
280	    return this.assignProperties(objectToPopulate, populations)
281	      .then(() => this.populateObjectImpl(objectToPopulate));
282	  }
283	  // ##############
284	  // ## PROPERTY ##
285	  // ##############
286	  /**
287	   * Standard logic for cleaning a variable
288	   * Example: cleanVariable('${opt:foo}') => 'opt:foo'
289	   * @param match The variable match instance variable part
290	   * @returns {string} The cleaned variable match
291	   */
292	  cleanVariable(match) {
293	    let cleaned = match.replace(
294	      this.variableSyntax,
295	      (context, contents) => contents.trim()
296	    );
297	    if (!cleaned.match(/".*"/)) {
298	      cleaned = cleaned.replace(/\s/g, '');
299	    }
300	    return cleaned;
301	  }
302	  /**
303	   * @typedef {Object} MatchResult
304	   * @property {String} match The original property value that matched the variable syntax
305	   * @property {String} variable The cleaned variable string that specifies the origin for the
306	   * property value
307	   */
308	  /**
309	   * Get matches against the configured variable syntax
310	   * @param property The property value to attempt extracting matches from
311	   * @returns {Object|String|MatchResult[]} The given property or the identified matches
312	   */
313	  getMatches(property) {
314	    if (typeof property !== 'string') {
315	      return property;
316	    }
317	    const matches = property.match(this.variableSyntax);
318	    if (!matches || !matches.length) {
319	      return property;
320	    }
321	    return _.map(matches, match => ({
322	      match,
323	      variable: this.cleanVariable(match),
324	    }));
325	  }
326	  /**
327	   * Populate the given matches, returning an array of Promises which will resolve to the populated
328	   * values of the given matches
329	   * @param {MatchResult[]} matches The matches to populate
330	   * @returns {Promise[]} Promises for the eventual populated values of the given matches
331	   */
332	  populateMatches(matches, property) {
333	    return _.map(matches, (match) => this.splitAndGet(match, property));
334	  }
335	  /**
336	   * Render the given matches and their associated results to the given value
337	   * @param value The value into which to render the given results
338	   * @param matches The matches on the given value where the results are to be rendered
339	   * @param results The results that are to be rendered to the given value
340	   * @returns {*} The populated value with the given results rendered according to the given matches
341	   */
342	  renderMatches(value, matches, results) {
343	    let result = value;
344	    for (let i = 0; i < matches.length; i += 1) {
345	      this.warnIfNotFound(matches[i].variable, results[i]);
346	      result = this.populateVariable(result, matches[i].match, results[i]);
347	    }
348	    return result;
349	  }
350	  /**
351	   * Populate the given value, recursively if root is true
352	   * @param valueToPopulate The value to populate variables within
353	   * @param root Whether the caller is the root populator and thereby whether to recursively
354	   * populate
355	   * @returns {PromiseLike<T>} A promise that resolves to the populated value, recursively if root
356	   * is true
357	   */
358	  populateValue(valueToPopulate, root) {
359	    const property = valueToPopulate;
360	    const matches = this.getMatches(property);
361	    if (!_.isArray(matches)) {
362	      return BbPromise.resolve(property);
363	    }
364	    const populations = this.populateMatches(matches, valueToPopulate);
365	    return BbPromise.all(populations)
366	      .then(results => this.renderMatches(property, matches, results))
367	      .then((result) => {
368	        if (root && matches.length) {
369	          return this.populateValue(result, root);
370	        }
371	        return result;
372	      });
373	  }
374	  /**
375	   * Populate variables in the given property.
376	   * @param propertyToPopulate The property to populate (replace variables with their values).
377	   * @returns {Promise.<TResult>|*} A promise resolving to the populated result.
378	   */
379	  populateProperty(propertyToPopulate) {
380	    return this.initialCall(() => this.populateValue(propertyToPopulate, true));
381	  }
382
383	  /**
384	   * Split the cleaned variable string containing one or more comma delimited variables and get a
385	   * final value for the entirety of the string
386	   * @param match The regex match containing both the variable string to split and get a final
387	   * value for as well as the originally matched string
388	   * @param property The original property string the given variable was extracted from
389	   * @returns {Promise} A promise resolving to the final value of the given variable
390	   */
391	  splitAndGet(match, property) {
392	    const parts = this.splitByComma(match.variable);
393	    if (parts.length > 1) {
394	      return this.overwrite(parts, match.match, property);
395	    }
396	    return this.getValueFromSource(parts[0], property);
397	  }
398	  /**
399	   * Populate a given property, given the matched string to replace and the value to replace the
400	   * matched string with.
401	   * @param propertyParam The property to replace the matched string with the value.
402	   * @param matchedString The string in the given property that was matched and is to be replaced.
403	   * @param valueToPopulate The value to replace the given matched string in the property with.
404	   * @returns {Promise.<TResult>|*} A promise resolving to the property populated with the given
405	   *  value for all instances of the given matched string.
406	   */
407	  populateVariable(propertyParam, matchedString, valueToPopulate) {
408	    let property = propertyParam;
409	    if (property === matchedString) { // total replacement
410	      property = valueToPopulate;
411	    } else if (_.isString(valueToPopulate)) { // partial replacement, string
412	      property = replaceall(matchedString, valueToPopulate, property);
413	    } else if (_.isNumber(valueToPopulate)) { // partial replacement, number
414	      property = replaceall(matchedString, String(valueToPopulate), property);
415	    } else {
416	      const errorMessage = [
417	        'Trying to populate non string value into',
418	        ` a string for variable ${matchedString}.`,
419	        ' Please make sure the value of the property is a string.',
420	      ].join('');
421	      throw new this.serverless.classes.Error(errorMessage);
422	    }
423	    return property;
424	  }
425	  // ###############
426	  // ## VARIABLES ##
427	  // ###############
428	  /**
429	   * Split a given string by whitespace padded commas excluding those within single or double quoted
430	   * strings.
431	   * @param string The string to split by comma.
432	   */
433	  splitByComma(string) {
434	    const input = string.trim();
435	    const stringMatches = [];
436	    let match = this.stringRefSyntax.exec(input);
437	    while (match) {
438	      stringMatches.push({
439	        start: match.index,
440	        end: this.stringRefSyntax.lastIndex,
441	      });
442	      match = this.stringRefSyntax.exec(input);
443	    }
444	    const commaReplacements = [];
445	    const contained = commaMatch => // curry the current commaMatch
446	      stringMatch => // check whether stringMatch containing the commaMatch
447	        stringMatch.start < commaMatch.index &&
448	        this.overwriteSyntax.lastIndex < stringMatch.end;
449	    match = this.overwriteSyntax.exec(input);
450	    while (match) {
451	      const matchContained = contained(match);
452	      const containedBy = stringMatches.find(matchContained);
453	      if (!containedBy) { // if uncontained, this comma respresents a splitting location
454	        commaReplacements.push({
455	          start: match.index,
456	          end: this.overwriteSyntax.lastIndex,
457	        });
458	      }
459	      match = this.overwriteSyntax.exec(input);
460	    }
461	    let prior = 0;
462	    const results = [];
463	    commaReplacements.forEach((replacement) => {
464	      results.push(input.slice(prior, replacement.start));
465	      prior = replacement.end;
466	    });
467	    results.push(input.slice(prior));
468	    return results;
469	  }
470	  /**
471	   * Resolve the given variable string that expresses a series of fallback values in case the
472	   * initial values are not valid, resolving each variable and resolving to the first valid value.
473	   * @param variableStrings The overwrite variables to populate and choose from.
474	   * @param variableMatch The original string from which the variables were extracted.
475	   * @returns {Promise.<TResult>|*} A promise resolving to the first validly populating variable
476	   *  in the given variable strings string.
477	   */
478	  overwrite(variableStrings, variableMatch, propertyString) {
479	    // A sentinel to rid rejected Promises, so any of resolved value can be used as fallback.
480	    const FAIL_TOKEN = {};
481	    const variableValues = variableStrings.map(variableString =>
482	      this.getValueFromSource(variableString, propertyString)
483	        .catch(unused => FAIL_TOKEN)); // eslint-disable-line no-unused-vars
484
485	    const validValue = value => (
486	      value !== null &&
487	      typeof value !== 'undefined' &&
488	      !(typeof value === 'object' && _.isEmpty(value))
489	    );
490	    return BbPromise.all(variableValues)
491	      .then(values => values.filter(v => v !== FAIL_TOKEN))
492	      .then(values => {
493	        let deepPropertyString = variableMatch;
494	        let deepProperties = 0;
495	        values.forEach((value, index) => {
496	          if (_.isString(value) && value.match(this.variableSyntax)) {
497	            deepProperties += 1;
498	            const deepVariable = this.makeDeepVariable(value);
499	            deepPropertyString = deepPropertyString.replace(
500	              variableStrings[index],
501	              this.cleanVariable(deepVariable));
502	          }
503	        });
504	        return deepProperties > 0 ?
505	          BbPromise.resolve(deepPropertyString) : // return deep variable replacement of original
506	          BbPromise.resolve(values.find(validValue));// resolve first valid value, else undefined
507	      });
508	  }
509	  /**
510	   * Given any variable string, return the value it should be populated with.
511	   * @param variableString The variable string to retrieve a value for.
512	   * @returns {Promise.<TResult>|*} A promise resolving to the given variables value.
513	   */
514	  getValueFromSource(variableString, propertyString) {
515	    let ret;
516	    if (this.tracker.contains(variableString)) {
517	      ret = this.tracker.get(variableString, propertyString);
518	    } else {
519	      if (variableString.match(this.envRefSyntax)) {
520	        ret = this.getValueFromEnv(variableString);
521	      } else if (variableString.match(this.optRefSyntax)) {
522	        ret = this.getValueFromOptions(variableString);
523	      } else if (variableString.match(this.selfRefSyntax)) {
524	        ret = this.getValueFromSelf(variableString);
525	      } else if (variableString.match(this.fileRefSyntax)) {
526	        ret = this.getValueFromFile(variableString);
527	      } else if (variableString.match(this.cfRefSyntax)) {
528	        ret = this.getValueFromCf(variableString);
529	      } else if (variableString.match(this.s3RefSyntax)) {
530	        ret = this.getValueFromS3(variableString);
531	      } else if (variableString.match(this.stringRefSyntax)) {
532	        ret = this.getValueFromString(variableString);
533	      } else if (variableString.match(this.ssmRefSyntax)) {
534	        ret = this.getValueFromSsm(variableString);
535	      } else if (variableString.match(this.deepRefSyntax)) {
536	        ret = this.getValueFromDeep(variableString);
537	      } else {
538	        const errorMessage = [
539	          `Invalid variable reference syntax for variable ${variableString}.`,
540	          ' You can only reference env vars, options, & files.',
541	          ' You can check our docs for more info.',
542	        ].join('');
543	        ret = BbPromise.reject(new this.serverless.classes.Error(errorMessage));
544	      }
545	      ret = this.tracker.add(variableString, ret, propertyString);
546	    }
547	    return ret;
548	  }
549
550	  getValueFromEnv(variableString) { // eslint-disable-line class-methods-use-this
551	    const requestedEnvVar = variableString.split(':')[1];
552	    let valueToPopulate;
553	    if (requestedEnvVar !== '' || '' in process.env) {
554	      valueToPopulate = process.env[requestedEnvVar];
555	    } else {
556	      valueToPopulate = process.env;
557	    }
558	    return BbPromise.resolve(valueToPopulate);
559	  }
560
561	  getValueFromString(variableString) { // eslint-disable-line class-methods-use-this
562	    const valueToPopulate = variableString.replace(/^['"]|['"]$/g, '');
563	    return BbPromise.resolve(valueToPopulate);
564	  }
565
566	  getValueFromOptions(variableString) {
567	    const requestedOption = variableString.split(':')[1];
568	    let valueToPopulate;
569	    if (requestedOption !== '' || '' in this.options) {
570	      valueToPopulate = this.options[requestedOption];
571	    } else {
572	      valueToPopulate = this.options;
573	    }
574	    return BbPromise.resolve(valueToPopulate);
575	  }
576
577	  getValueFromSelf(variableString) {
578	    const selfServiceRex = /self:service\./;
579	    let variable = variableString;
580	    // ###################################################################
581	    // ## KEEP SYNCHRONIZED WITH EQUIVALENT IN ~/lib/classes/Service.js ##
582	    // ##   there, see `loadServiceFileParam`                           ##
583	    // ###################################################################
584	    // The loaded service is altered during load in ~/lib/classes/Service (see loadServiceFileParam)
585	    // Account for these so that user's reference to their file populate properly
586	    if (variable === 'self:service.name') {
587	      variable = 'self:service';
588	    } else if (variable.match(selfServiceRex)) {
589	      variable = variable.replace(selfServiceRex, 'self:serviceObject.');
590	    } else if (variable === 'self:provider') {
591	      variable = 'self:provider.name';
592	    }
593	    const valueToPopulate = this.service;
594	    const deepProperties = variable.split(':')[1].split('.').filter(property => property);
595	    return this.getDeeperValue(deepProperties, valueToPopulate);
596	  }
597
598	  getValueFromFile(variableString) {
599	    const matchedFileRefString = variableString.match(this.fileRefSyntax)[0];
600	    const referencedFileRelativePath = matchedFileRefString
601	      .replace(this.fileRefSyntax, (match, varName) => varName.trim())
602	      .replace('~', os.homedir());
603
604	    let referencedFileFullPath = (path.isAbsolute(referencedFileRelativePath) ?
605	      referencedFileRelativePath :
606	      path.join(this.serverless.config.servicePath, referencedFileRelativePath));
607
608	    // Get real path to handle potential symlinks (but don't fatal error)
609	    referencedFileFullPath = fse.existsSync(referencedFileFullPath) ?
610	      fse.realpathSync(referencedFileFullPath) :
611	      referencedFileFullPath;
612
613	    let fileExtension = referencedFileRelativePath.split('.');
614	    fileExtension = fileExtension[fileExtension.length - 1];
615	    // Validate file exists
616	    if (!this.serverless.utils.fileExistsSync(referencedFileFullPath)) {
617	      return BbPromise.resolve(undefined);
618	    }
619
620	    let valueToPopulate;
621
622	    // Process JS files
623	    if (fileExtension === 'js') {
624	      // eslint-disable-next-line global-require, import/no-dynamic-require
625	      const jsFile = require(referencedFileFullPath);
626	      const variableArray = variableString.split(':');
627	      let returnValueFunction;
628	      if (variableArray[1]) {
629	        let jsModule = variableArray[1];
630	        jsModule = jsModule.split('.')[0];
631	        returnValueFunction = jsFile[jsModule];
632	      } else {
633	        returnValueFunction = jsFile;
634	      }
635
636	      if (typeof returnValueFunction !== 'function') {
637	        const errorMessage = [
638	          'Invalid variable syntax when referencing',
639	          ` file "${referencedFileRelativePath}".`,
640	          ' Check if your javascript is exporting a function that returns a value.',
~~~

#### 4. bash

~~~
sed -n 439,500p lib/classes/Variables.test.js; echo -------; sed -n 750,870p lib/classes/Variables.test.js; echo ------; sed -n 1025,1330p lib/classes/Variables.test.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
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
-------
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
      it('should preserve whitespace in literal fallback', () => {
        service.custom = {
          val0: '${self:custom.val, "rate(3 hours)"}',
        };
        const expected = {
          val0: 'rate(3 hours)',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should accept whitespace in variables', () => {
        service.custom = {
          val0: '${self: custom.val}',
          val: 'foobar',
        };
        const expected = {
          val: 'foobar',
          val0: 'foobar',
        };
        return serverless.variables.populateObject(service.custom)
          .should.become(expected);
      });
      it('should handle deep variables regardless of custom variableSyntax', () => {
        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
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
        service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\\\'",\\-\\/\\(\\)]+?)}}';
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
        return serverless.variabl
...[5250 characters omitted]...
opt:lvl2}',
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
    it('should call getValueFromEnv if referencing env var', () => {
      const getValueFromEnvStub = sinon.stub(serverless.variables, 'getValueFromEnv')
        .resolves('variableValue');
      return serverless.variables.getValueFromSource('env:TEST_VAR').should.be.fulfilled
        .then((valueToPopulate) => {
          expect(valueToPopulate).to.equal('variableValue');
          expect(getValueFromEnvStub).to.have.been.called;
          expect(getValueFromEnvStub).to.have.been.calledWith('env:TEST_VAR');
        })
        .finally(() => getValueFromEnvStub.restore());
    });

    it('should call getValueFromOptions if referencing an option', () => {
      const getValueFromOptionsStub = sinon
        .stub(serverless.variables, 'getValueFromOptions')
        .resolves('variableValue');
      return serverless.variables.getValueFromSource('opt:stage').should.be.fulfilled
        .then((valueToPopulate) => {
          expect(valueToPopulate).to.equal('variableValue');
          expect(getValueFromOptionsStub).to.have.been.called;
          expect(getValueFromOptionsStub).to.have.been.calledWith('opt:stage');
        })
        .finally(() => getValueFromOptionsStub.restore());
    });

    it('should call getValueFromSelf if referencing from self', () => {
      const getValueFromSelfStub = sinon.stub(serverless.variables, 'getValueFromSelf')
        .resolves('variableValue');
      return serverless.variables.getValueFromSource('self:provider').should.be.fulfilled
        .then((valueToPopulate) => {
          expect(valueToPopulate).to.equal('variableValue');
          expect(getValueFromSelfStub).to.have.been.called;
          expect(getValueFromSelfStub).to.have.been.calledWith('self:provider');
        })
        .finally(() => getValueFromSelfStub.restore());
    });

    it('should call getValueFromFile if referencing from another file', () => {
      const getValueFromFileStub = sinon.stub(serverless.variables, 'getValueFromFile')
        .resolves('variableValue');
      return serverless.variables.getValueFromSource('file(./config.yml)').should.be.fulfilled
        .then((valueToPopulate) => {
          expect(valueToPopulate).to.equal('variableValue');
          expect(getValueFromFileStub).to.have.been.called;

~~~

#### 5. bash

~~~
sed -n 1,57p lib/classes/Variables.test.js; sed -n 129,258p lib/classes/Variables.test.js; git log --oneline -S"preserve whitespace in literal" -- lib/classes/Variables.test.js; git log -S"cleaned.replace(/\\s/g" --oneline -- lib/classes/Variables.js; cat bin/test | head -40; node bin/test lib/classes/Variables.test.js 2>&1 | tail -30
~~~

#### 6. bash

~~~
sed -n 1360,1475p lib/classes/Variables.test.js; echo; sed -n 1930,1992p lib/classes/Variables.test.js
~~~

**Result 5**

~~~
exit code 0, 2.7s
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
      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
      serverless.variables.loadVariableSyntax();
      expect(serverless.variables.variableSyntax).to.be.a('RegExp');
    });
  });

  describe('fallback', () => {
    it('should fallback if ${self} syntax fail to populate but fallback is provided', () => {
      serverless.variables.service.custom = {
        settings: '${self:nonExistent, "fallback"}',
      };
      return serverless.variables.populateService().should.be.fulfilled.then((result) => {
        expect(result.custom).to.be.deep.eql({
          settings: 'fallback',
        });
      });
    });

    it('should fallback if ${opt} syntax fail to populate but fallback is provided', () => {
      serverless.variables.service.custom = {
        settings: '${opt:nonExistent, "fallback"}',
      };
      return serverless.variables.populateService().should.be.fulfilled.then((result) => {
        expect(result.custom).to.be.deep.eql({
          settings: 'fallback',
        });
      });
    });

    it('should fallback if ${env} syntax fail to populate but fallback is provided', () => {
      serverless.variables.service.custom = {
        settings: '${env:nonExistent, "fallback"}',
      };
      return serverless.variables.populateService().should.be.fulfilled.then((result) => {
        expect(result.custom).to.be.deep.eql({
          settings: 'fallback',
        });
      });
    });

    describe('file syntax', () => {
      it('should fallback if file does not exist but fallback is provided', () => {
        serverless.variables.service.custom = {
          settings: '${file(~/config.yml):xyz, "fallback"}',
        };

        const fileExistsStub = sinon.stub(serverless.utils, 'fileExistsSync').returns(false);
        const realpathSync = sinon.stub(fse, 'realpathSync').returns(`${os.homedir()}/config.yml`);

        return serverless.variables.populateService().should.be.fulfilled.then((result) => {
          expect(result.custom).to.be.deep.eql({
            settings: 'fallback',
          });
        }).finally(() => {
          fileExistsStub.restore();
          realpathSync.restore();
        });
      });

      it('should fallback if file exists but given key not found and fallback is provided', () => {
        serverless.variables.service.custom = {
          settings: '${file(~/config.yml):xyz, "fallback"}',
        };

        const fileExistsStub = sinon.stub(serverless.utils, 'fileExistsSync').returns(true);
        const realpathSync = sinon.stub(fse, 'realpathSync').returns(`${os.homedir()}/config.yml`);
        const readFileSyncStub = sinon.stub(serverless.utils, 'readFileSync').returns({
          test: 1,
          test2: 'test2',
        });

        return serverless.variables.populateService().should.be.fulfilled.then((result) => {
          expect(result.custom).to.be.deep.eql({
            settings: 'fallback',
          });
        }).finally(() => {
          fileExistsStub.restore();
          realpathSync.restore();
          readFileSyncStub.restore();
        });
      });
    });

    describe('aws-specific syntax', () => {
      let awsProvider;
      let requestStub;
      beforeEach(() => {
        awsProvider = new AwsProvider(serverless, {});
        requestStub = sinon.stub(awsProvider, 'request', () =>
          BbPromise.reject(new serverless.classes.Error('Not found.', 400)));
      });
      afterEach(() => {
        requestStub.restore();
      });
      it('should fallback if ${s3} syntax fail to populate but fallback is provided', () => {
        serverless.variables.service.custom = {
          settings: '${s3:bucket/key, "fallback"}',
        };
        return serverless.variables.populateService().should.be.fulfilled.then((result) => {
          expect(result.custom).to.be.deep.eql({
            settings: 'fallback',
          });
        });
      });

      it('should fallback if ${cf} syntax fail to populate but fallback is provided', () => {
        serverless.variables.service.custom = {
          settings: '${cf:stack.value, "fallback"}',
        };
        return serverless.variables.populateService().should.be.fulfilled.then((result) => {
          expect(result.custom).to.be.deep.eql({
            settings: 'fallback',
          });
        });
      });

      it('should fallback if ${ssm} syntax fail to populate but fallback is provided', () => {
        serverless.variables.service.custom = {
          settings: '${ssm:/path/param, "fallback"}',
        };
        return serverless.variables.populateService().should.be.fulfilled.then((result) => {
          expect(result.custom).to.be.deep.eql({
            settings: 'fallback',
          });
        });
      });

      it('should throw an error if fallback fails too', () => {
        serverless.variables.service.custom = {
          settings: '${s3:bucket/key, ${ssm:/path/param}}',
        };
        return serverless.variables.populateService().should.be.rejected;
      });
    });
  });

1a9cdf356 Remove whitespace-celaning that seems unnecessary.
63fb1309d restore support for variable refs with spaces in them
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
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1390:14)
      at processImmediate (node:internal/timers:466:21)

  19) Variables
       #getValueFromSource()
         caching
           should only call getValueFromCf once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1390:14)
      at processImmediate (node:internal/timers:466:21)

  20) Variables
       #getValueFromSource()
         caching
           should only call getValueFromS3 once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1390:14)
      at processImmediate (node:internal/timers:466:21)

  21) Variables
       #getValueFromSource()
         caching
           should only call getValueFromSsm once, returning the cached value otherwise:
     TypeError: sinon.stub(...).resolves is not a function
      at Context.<anonymous> (lib/classes/Variables.test.js:1390:14)
      at processImmediate (node:internal/timers:466:21)




~~~

**Result 6**

~~~
exit code 0, 0.1s

    it('should call getValueFromSsm if referencing variable in SSM', () => {
      const getValueFromSsmStub = sinon.stub(serverless.variables, 'getValueFromSsm')
        .resolves('variableValue');
      return serverless.variables.getValueFromSource('ssm:/test/path/to/param')
        .should.be.fulfilled
        .then((valueToPopulate) => {
          expect(valueToPopulate).to.equal('variableValue');
          expect(getValueFromSsmStub).to.have.been.called;
          expect(getValueFromSsmStub).to.have.been.calledWith('ssm:/test/path/to/param');
        })
        .finally(() => getValueFromSsmStub.restore());
    });
    it('should reject invalid sources', () =>
      serverless.variables.getValueFromSource('weird:source')
        .should.be.rejectedWith(serverless.classes.Error));
    describe('caching', () => {
      const sources = [
        { function: 'getValueFromEnv', variableString: 'env:NODE_ENV' },
        { function: 'getValueFromOptions', variableString: 'opt:stage' },
        { function: 'getValueFromSelf', variableString: 'self:provider' },
        { function: 'getValueFromFile', variableString: 'file(./config.yml)' },
        { function: 'getValueFromCf', variableString: 'cf:test-stack.testOutput' },
        { function: 'getValueFromS3', variableString: 's3:test-bucket/path/to/ke' },
        { function: 'getValueFromSsm', variableString: 'ssm:/test/path/to/param' },
      ];
      sources.forEach((source) => {
        it(`should only call ${source.function} once, returning the cached value otherwise`, () => {
          const value = 'variableValue';
          const getValueFunctionStub = sinon.stub(serverless.variables, source.function)
            .resolves(value);
          return BbPromise.all([
            serverless.variables.getValueFromSource(source.variableString).should.become(value),
            BbPromise.delay(100).then(() =>
              serverless.variables.getValueFromSource(source.variableString).should.become(value)),
          ]).then(() => {
            expect(getValueFunctionStub).to.have.been.calledOnce;
            expect(getValueFunctionStub).to.have.been.calledWith(source.variableString);
          }).finally(() =>
            getValueFunctionStub.restore());
        });
      });
    });
  });

  describe('#getValueFromEnv()', () => {
    it('should get variable from environment variables', () => {
      process.env.TEST_VAR = 'someValue';
      return serverless.variables.getValueFromEnv('env:TEST_VAR')
        .finally(() => { delete process.env.TEST_VAR; })
        .should.become('someValue');
    });

    it('should allow top-level references to the environment variables hive', () => {
      process.env.TEST_VAR = 'someValue';
      return serverless.variables.getValueFromEnv('env:').then((valueToPopulate) => {
        expect(valueToPopulate.TEST_VAR).to.be.equal('someValue');
      })
        .finally(() => { delete process.env.TEST_VAR; });
    });
  });

  describe('#getValueFromOptions()', () => {
    it('should get variable from options', () => {
      serverless.variables.options = { stage: 'prod' };
      return serverless.variables.getValueFromOptions('opt:stage').should.become('prod');
    });

    it('should allow top-level references to the options hive', () => {
      serverless.variables.options = { stage: 'prod' };
      return serverless.variables.getValueFromOptions('opt:')
        .should.become(serverless.variables.options);
    });
  });

  describe('#getValueFromSelf()', () => {
    beforeEach(() => {
      serverless.service.provider.variableSyntax = '\\${{([ ~:a-zA-Z0-9._@\'",\\-\\/\\(\\)]+?)}}';
      serverless.variables.loadVariableSyntax();
      delete serverless.service.provider.variableSyntax;
    });
    it('should get variable from self serverless.yml file', () => {
      serverless.variables.service = {
        service: 'testService',
        provider: serverless.service.provider,
      };
      return serverless.variables.getValueFromSelf('self:service').should.become('testService');
    });
    it('should redirect ${self:service.name} to ${self:service}', () => {
      serverless.variables.service = {
        service: 'testService',
        provider: serverless.service.provider,
      };
      return serverless.variables.getValueFromSelf('self:service.name')
        .should.become('testService');
    });
    it('should redirect ${self:provider} to ${self:provider.name}', () => {
      serverless.variables.service = {
        service: 'testService',
        provider: { name: 'aws' },
      };
      return serverless.variables.getValueFromSelf('self:provider').should.become('aws');
    });
    it('should redirect ${self:service.awsKmsKeyArn} to ${self:serviceObject.awsKmsKeyArn}', () => {
      const keyArn = 'arn:aws:kms:us-east-1:xxxxxxxxxxxx:key/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx';
      serverless.variables.service = {
        service: 'testService',
        serviceObject: {
          name: 'testService',
          awsKmsKeyArn: keyArn,
        },
      };
      return serverless.variables.getValueFromSelf('self:service.awsKmsKeyArn')
        .should.become(keyArn);
    });
    it('should handle self-references to the root of the serverless.yml file', () => {

        .then().finally(() => requestStub.restore());
    });
  });

  describe('#getDeeperValue()', () => {
    it('should get deep values', () => {
      const valueToPopulateMock = {
        service: 'testService',
        custom: {
          subProperty: {
            deep: 'deepValue',
          },
        },
      };
      serverless.variables.loadVariableSyntax();
      return serverless.variables.getDeeperValue(['custom', 'subProperty', 'deep'],
        valueToPopulateMock).should.become('deepValue');
    });
    it('should not throw error if referencing invalid properties', () => {
      const valueToPopulateMock = {
        service: 'testService',
        custom: {
          subProperty: 'hello',
        },
      };
      serverless.variables.loadVariableSyntax();
      return serverless.variables.getDeeperValue(['custom', 'subProperty', 'deep', 'deeper'],
        valueToPopulateMock).should.eventually.deep.equal({});
    });
    it('should return a simple deep variable when final deep value is variable', () => {
      serverless.variables.service = {
        service: 'testService',
        custom: {
          subProperty: {
            // eslint-disable-next-line no-template-curly-in-string
            deep: '${self:custom.anotherVar.veryDeep}',
          },
        },
        provider: serverless.service.provider,
      };
      serverless.variables.loadVariableSyntax();
      return serverless.variables.getDeeperValue(
        ['custom', 'subProperty', 'deep'],
        serverless.variables.service
      ).should.become('${deep:0}');
    });
    it('should return a deep continuation when middle deep value is variable', () => {
      serverless.variables.service = {
        service: 'testService',
        custom: {
          anotherVar: '${self:custom.var}', // eslint-disable-line no-template-curly-in-string
        },
        provider: serverless.service.provider,
      };
      serverless.variables.loadVariableSyntax();
      return serverless.variables.getDeeperValue(
        ['custom', 'anotherVar', 'veryDeep'],
        serverless.variables.service)
        .should.become('${deep:0.veryDeep}');
    });
  });
  describe('#warnIfNotFound()', () => {
    let logWarningSpy;

~~~

**Solver note**

~~~
The bug is in `cleanVariable`, which only guards double-quoted literals, while `makeDeepVariable` strips all whitespace, so both quote styles look affected through a fallback. I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "lib/classes/Variables.test.js",
 "old": "      it('should accept whitespace in variables', () => {",
 "new": "      describe('whitespace in quoted literals', () => {\n        const cases = [\n          {\n            title: 'single-quoted fallback of an unset env variable',\n            custom: { val0: '${env:SLS_TEST_UNSET, \\'rate(2 hours)\\'}' },\n            expected: { val0: 'rate(2 hours)' },\n          },\n          {\n            title: 'double-quoted fallback of an unset env variable',\n            custom: { val0: '${env:SLS_TEST_UNSET, \"rate(2 hours)\"}' },\n            expected: { val0: 'rate(2 hours)' },\n          },\n          {\n            title: 'single-quoted fallback of a missing self reference',\n            custom: { val0: '${self:custom.val, \\'rate(3 hours)\\'}' },\n            expected: { val0: 'rate(3 hours)' },\n          },\n          {\n            title: 'single-quoted fallback with leading, trailing and repeated spaces',\n            custom: { val0: '${self:custom.val, \\' a  b, c \\'}' },\n            expected: { val0: ' a  b, c ' },\n          },\n          {\n            title: 'single-quoted fallback following several missing variables',\n            custom: { val0: '${self:custom.val, self:custom.val2 , \\'a b\\'}' },\n            expected: { val0: 'a b' },\n          },\n          {\n            title: 'single-quoted fallback embedded in a larger string',\n            custom: { val0: 'x ${self:custom.val, \\'a b\\'} y ${self:custom.val, \\'c d\\'}' },\n            expected: { val0: 'x a b y c d' },\n          },\n          {\n            title: 'single-quoted fallback containing a double quote',\n            custom: { val0: '${self:custom.val, \\'5\" pipe\\'}' },\n            expected: { val0: '5\" pipe' },\n          },\n          {\n            title: 'single-quoted literal without a variable',\n            custom: { val0: '${\\'a b\\'}' },\n            expected: { val0: 'a b' },\n          },\n          {\n            title: 'whitespace in the variable next to a single-quoted fallback',\n            custom: { val: 'foo bar', val0: '${self: custom.val, \\'a b\\'}' },\n            expected: { val: 'foo bar', val0: 'foo bar' },\n          },\n          {\n            title: 'empty single-quoted fallback',\n            custom: { val0: '${self:custom.val, \\'\\'}' },\n            expected: { val0: '' },\n          },\n          {\n            title: 'single-quoted fallback reached through another variable',\n            custom: { val0: '${self:custom.val1}', val1: '${self:custom.val, \\'a b\\'}' },\n            expected: { val0: 'a b', val1: 'a b' },\n          },\n          {\n            title: 'double-quoted fallback reached through another variable',\n            custom: { val0: '${self:custom.val1}', val1: '${self:custom.val, \"a b\"}' },\n            expected: { val0: 'a b', val1: 'a b' },\n          },\n          {\n            title: 'single-quoted fallback reached through an overwrite',\n            custom: {\n              val0: '${self:custom.val, self:custom.val1, \\'c d\\'}',\n              val1: '${self:custom.val, \\'a b\\'}',\n            },\n            expected: { val0: 'a b', val1: 'a b' },\n          },\n        ];\n        cases.forEach(({ title, custom, expected }) => {\n          it(`should handle a ${title}`, () => {\n            service.custom = _.cloneDeep(custom);\n            return serverless.variables.populateObject(service.custom)\n              .should.become(expected);\n          });\n        });\n      });\n      it('should accept whitespace in variables', () => {"
}
~~~

**Result 7**

~~~
Edited lib/classes/Variables.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
node bin/test lib/classes/Variables.test.js --require=sinon-bluebird 2>&1 | grep -v "✓" | tail -150 | cut -c1-200
~~~

**Result 8**

~~~
exit code 0, 2.9s
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:238:37)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:41:29)
      at Assertion.ctx.<computed> [as become] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/classes/Variables.test.js:874:23)
      at processImmediate (node:internal/timers:466:21)

  6) Variables
       #populateObject()
         significant variable usage corner cases
           whitespace in quoted literals
             should handle a single-quoted fallback containing a double quote:

      AssertionError: expected { val0: '5"pipe' } to deeply equal { val0: '5" pipe' }
      + expected - actual

       {
      -  "val0": "5\"pipe"
      +  "val0": "5\" pipe"
       }

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:305:22
  From previous event:
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:238:37)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:41:29)
      at Assertion.ctx.<computed> [as become] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/classes/Variables.test.js:874:23)
      at processImmediate (node:internal/timers:466:21)

  7) Variables
       #populateObject()
         significant variable usage corner cases
           whitespace in quoted literals
             should handle a single-quoted literal without a variable:

      AssertionError: expected { val0: 'ab' } to deeply equal { val0: 'a b' }
      + expected - actual

       {
      -  "val0": "ab"
      +  "val0": "a b"
       }

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:305:22
  From previous event:
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:238:37)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:41:29)
      at Assertion.ctx.<computed> [as become] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/classes/Variables.test.js:874:23)
      at processImmediate (node:internal/timers:466:21)

  8) Variables
       #populateObject()
         significant variable usage corner cases
           whitespace in quoted literals
             should handle a single-quoted fallback reached through another variable:

      AssertionError: expected { val0: 'ab', val1: 'ab' } to deeply equal { val0: 'a b', val1: 'a b' }
      + expected - actual

       {
      -  "val0": "ab"
      -  "val1": "ab"
      +  "val0": "a b"
      +  "val1": "a b"
       }

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:305:22
  From previous event:
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:238:37)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:41:29)
      at Assertion.ctx.<computed> [as become] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/classes/Variables.test.js:874:23)
      at processImmediate (node:internal/timers:466:21)

  9) Variables
       #populateObject()
         significant variable usage corner cases
           whitespace in quoted literals
             should handle a double-quoted fallback reached through another variable:

      AssertionError: expected { val0: 'ab', val1: 'a b' } to deeply equal { val0: 'a b', val1: 'a b' }
      + expected - actual

       {
      -  "val0": "ab"
      +  "val0": "a b"
         "val1": "a b"
       }

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:305:22
  From previous event:
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:238:37)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:41:29)
      at Assertion.ctx.<computed> [as become] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/classes/Variables.test.js:874:23)
      at processImmediate (node:internal/timers:466:21)

  10) Variables
       #populateObject()
         significant variable usage corner cases
           whitespace in quoted literals
             should handle a single-quoted fallback reached through an overwrite:

      AssertionError: expected { val0: 'ab', val1: 'ab' } to deeply equal { val0: 'a b', val1: 'a b' }
      + expected - actual

       {
      -  "val0": "ab"
      -  "val1": "ab"
      +  "val0": "a b"
      +  "val1": "a b"
       }

      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:305:22
  From previous event:
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:238:37)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:41:29)
      at Assertion.ctx.<computed> [as become] (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at Context.<anonymous> (lib/classes/Variables.test.js:874:23)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
These fail for the issue's reason, and the double-quoted fallback reached through another variable loses its spaces too. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "lib/classes/Variables.js",
 "old": "   * Standard logic for cleaning a variable\n   * Example: cleanVariable('${opt:foo}') => 'opt:foo'",
 "new": "   * Standard logic for cleaning a variable.  Whitespace within quoted literals is significant and\n   * therefore preserved.\n   * Example: cleanVariable('${opt:foo}') => 'opt:foo'\n   * Example: cleanVariable(\"${opt: foo, 'a b'}\") => \"opt:foo,'a b'\""
}
~~~

**Result 9**

~~~
Edited lib/classes/Variables.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "lib/classes/Variables.js",
 "old": "      cleaned = cleaned.replace(/\\s/g, '');\n    }",
 "new": "      // remove whitespace, except for that within single-quoted literals\n      cleaned = cleaned.replace(/('.*?')|\\s/g, (match_, literal) => literal || '');\n    }"
}
~~~

**Result 10**

~~~
Edited lib/classes/Variables.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "lib/classes/Variables.js",
 "old": "    const variableString = this.cleanVariable(variableContainer);\n    return variableContainer\n      .replace(/\\s/g, '')\n      .replace(variableString, `deep:${index}`);",
 "new": "    // replace the raw contents, they may differ from the cleaned variable in their whitespace\n    return variableContainer.replace(\n      this.variableSyntax,\n      (context, contents) => context.replace(contents, `deep:${index}`)\n    );"
}
~~~

**Result 11**

~~~
Edited lib/classes/Variables.js (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "sed -i 's/(match_, literal)/(context, literal)/' /dev/null; node bin/test lib/classes/Variables.test.js --require=sinon-bluebird 2>&1 | grep -v \"✓\" | tail -40 | cut -c1-200; npx eslint lib/classes/Variables.js lib/classes/Variables.test.js; node bin/test 2>&1 | grep -A60 \"passing\" | cut -c1-160; git status --short",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 43.7s
/usr/bin/sed: couldn't edit /dev/null: not a regular file
      aws-specific syntax

 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/path/param' could not be found.

    #prepopulateService
      basic population tests
      dependent service rejections
      dependent service non-interference
    #getProperties
    #populateObject()
      significant variable usage corner cases
        whitespace in quoted literals
        file reading cases
    #populateProperty()

 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/some/path/to/invalidparam' could not be found.

    #populateVariable()
    #splitByComma
    #overwrite()
    #getValueFromSource()
      caching
    #getValueFromEnv()
    #getValueFromOptions()
    #getValueFromSelf()
    #getValueFromFile()
    #getValueFromCf()
    #getValueFromS3()
    #getValueFromSsm()
    #getDeeperValue()
    #warnIfNotFound()
      when variable string does not match any of syntax


  207 passing (2s)

(node:291) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:291) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:291) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  1830 passing (34s)
  1 pending
  8 failing

  1) AwsInvoke
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) AwsInvokeLocal
       #extendedValidate()
         should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) AwsInvokeLocal
       #extendedValidate()
         should parse context if it is a json string:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) AwsInvokeLocal
       #extendedValidate()
         should skip parsing context if "raw" requested:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) AwsInvokeLocal
       #extendedValidate()
         it should parse file if relative file path is provided:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) AwsInvokeLocal
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/lib/plugins/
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
 M Dockerfile
 M lib/classes/Variables.js
 M lib/classes/Variables.test.js
 M package-lock.json

~~~

**Assistant**

~~~
The spec file passes. The 8 full-suite failures look like environment problems (stdin timeouts, no `ruby`). I'll check them against the original source in a scratch copy, and tidy one parameter name.
~~~

#### 13. edit

~~~
{
 "path": "lib/classes/Variables.js",
 "old": "(match_, literal) =>",
 "new": "(context, literal) =>"
}
~~~

**Result 13**

~~~
Edited lib/classes/Variables.js (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && (cd /tmp/base && node bin/test lib/plugins/aws/invoke/index.test.js lib/plugins/aws/invokeLocal/index.test.js --require=sinon-bluebird 2>&1 | grep -A3 \"passing\\|^  [0-9]*) \" | cut -c1-120); rm -rf /tmp/base",
 "timeout_s": 300
}
~~~

#### 15. bash

~~~
node bin/test lib/classes/Variables.test.js lib/plugins/print/print.test.js --require=sinon-bluebird 2>&1 | grep "passing\|failing"; npx eslint lib/classes/Variables.js lib/classes/Variables.test.js && git diff lib/classes/Variables.js
~~~

**Result 14**

~~~
exit code 0, 13.4s
  78 passing (12s)
  1 pending
  8 failing

  1) AwsInvoke
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, en
--
  2) AwsInvokeLocal
       #extendedValidate()
         should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, en
--
  3) AwsInvokeLocal
       #extendedValidate()
         should parse context if it is a json string:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, en
--
  4) AwsInvokeLocal
       #extendedValidate()
         should skip parsing context if "raw" requested:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, en
--
  5) AwsInvokeLocal
       #extendedValidate()
         it should parse file if relative file path is provided:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, en
--
  6) AwsInvokeLocal
       #extendedValidate()
         should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, en
--
  7) AwsInvokeLocal
       #invokeLocalRuby
         context.remainingTimeInMillis
           should become lower over time:
--
  8) AwsInvokeLocal
       #invokeLocalRuby
         calling a class method
           should execute:

~~~

**Result 15**

~~~
exit code 0, 7.8s
  222 passing (2s)
(node:1540) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:1540) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:1540) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
diff --git a/lib/classes/Variables.js b/lib/classes/Variables.js
index b5f6f406f..13d226ab4 100644
--- a/lib/classes/Variables.js
+++ b/lib/classes/Variables.js
@@ -284,8 +284,10 @@ class Variables {
   // ## PROPERTY ##
   // ##############
   /**
-   * Standard logic for cleaning a variable
+   * Standard logic for cleaning a variable.  Whitespace within quoted literals is significant and
+   * therefore preserved.
    * Example: cleanVariable('${opt:foo}') => 'opt:foo'
+   * Example: cleanVariable("${opt: foo, 'a b'}") => "opt:foo,'a b'"
    * @param match The variable match instance variable part
    * @returns {string} The cleaned variable match
    */
@@ -295,7 +297,8 @@ class Variables {
       (context, contents) => contents.trim()
     );
     if (!cleaned.match(/".*"/)) {
-      cleaned = cleaned.replace(/\s/g, '');
+      // remove whitespace, except for that within single-quoted literals
+      cleaned = cleaned.replace(/('.*?')|\s/g, (context, literal) => literal || '');
     }
     return cleaned;
   }
@@ -785,10 +788,11 @@ class Variables {
       index = this.deep.push(variable) - 1;
     }
     const variableContainer = variable.match(this.variableSyntax)[0];
-    const variableString = this.cleanVariable(variableContainer);
-    return variableContainer
-      .replace(/\s/g, '')
-      .replace(variableString, `deep:${index}`);
+    // replace the raw contents, they may differ from the cleaned variable in their whitespace
+    return variableContainer.replace(
+      this.variableSyntax,
+      (context, contents) => context.replace(contents, `deep:${index}`)
+    );
   }
   appendDeepVariable(variable, subProperty) {
     return `${variable.slice(0, variable.length - 1)}.${subProperty}}`;

~~~

**Assistant**

~~~
Quoted fallback values now keep their spaces, so `${env:SCHEDULE, 'rate(2 hours)'}` gives `rate(2 hours)` when `SCHEDULE` isn't set. The spaces were being removed in two places, both in `lib/classes/Variables.js`:

- **Single quotes (the reported bug):** `cleanVariable` removed all spaces unless the variable contained a double-quoted string. It now keeps the spaces inside single-quoted text and still removes the rest, so `${self: custom.val, 'a b'}` works as before.
- **Fallbacks reached through another variable:** if `${self:custom.a}` points to a value that has its own fallback, `makeDeepVariable` removed the spaces, even with double quotes. For example, `"a b"` came out as `ab`. That is fixed for both quote styles.

**Tests:** I added 13 cases to `lib/classes/Variables.test.js`, including the issue's exact example, and the variable and print tests all pass. The full suite has 8 failures in the AWS invoke tests (six timeouts, and two that need `ruby`, which isn't installed here). The same 8 fail without my change.

**Not changed:** a variable that contains a double-quoted string still keeps every space, including those outside the quotes. So `${self: custom.val, "x"}`, with a space after the colon, still won't find `custom.val`. Changing that could break setups that rely on it, such as file paths with spaces next to a double-quoted fallback.
~~~

Session completed.
