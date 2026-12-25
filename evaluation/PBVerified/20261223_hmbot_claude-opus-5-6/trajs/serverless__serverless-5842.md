# serverless__serverless-5842

Local evaluation result: resolved.

Submitted patch SHA-256: `7b557d19e8bf729600c8ea17c13bcaa5dcc787e37972d8b644fe3f29b36ef8f8`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rniE "secretsmanager|secrets manager" --include=* . --exclude-dir=node_modules --exclude-dir=.git -l | head -20; grep -n "ssm\|Ssm" -i lib/classes/Variables.js; grep -n '"scripts"' -A15 package.json
~~~

**Result 1**

~~~
exit code 0, 0.3s
838ab11c1 Merge pull request #5690 from joebernard/patch-1
247bd576f Fix path of link
c5a20c431 Merge pull request #5836 from pheuberger/patch-1
 M Dockerfile
 M package-lock.json
./docs/providers/aws/guide/variables.md
22: *   `getValueFromCf`, `getValueFromS3`, and `getValueFromSsm`) to resolve the associated values.
56:    this.ssmRefSyntax = RegExp(/^(?:\${)?ssm:([a-zA-Z0-9_.\-/]+)[~]?(true|false)?/);
79:      { name: 'SSM', method: 'getValueFromSsm', original: this.getValueFromSsm },
533:      } else if (variableString.match(this.ssmRefSyntax)) {
534:        ret = this.getValueFromSsm(variableString);
735:  getValueFromSsm(variableString) {
736:    const groups = variableString.match(this.ssmRefSyntax);
740:      'SSM',
846:      } else if (variableString.match(this.ssmRefSyntax)) {
847:        varType = 'SSM parameter';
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

~~~

#### 2. bash

~~~
grep -n "ssm" -i lib/classes/Variables.test.js; grep -n -i "ssm\|secrets" docs/providers/aws/guide/variables.md; git log --oneline -i --grep="secret" | head; git log --oneline -8 -- lib/classes/Variables.js
~~~

**Result 2**

~~~
exit code 0, 0.3s
239:      it('should fallback if ${ssm} syntax fail to populate but fallback is provided', () => {
241:          settings: '${ssm:/path/param, "fallback"}',
252:          settings: '${s3:bucket/key, ${ssm:/path/param}}',
317:        { value: '${ssm:/path/param}', name: 'SSM' },
349:            { name: 'getValueFromSsm', original: serverless.variables.getValueFromSsm },
1107:    it('should warn if an SSM parameter does not exist', () => {
1115:      const property = `\${ssm:${param}}`;
1132:    it('should throw an Error if the SSM request fails', () => {
1140:      const property = `\${ssm:${param}}`;
1405:    it('should call getValueFromSsm if referencing variable in SSM', () => {
1406:      const getValueFromSsmStub = sinon.stub(serverless.variables, 'getValueFromSsm')
1408:      return serverless.variables.getValueFromSource('ssm:/test/path/to/param')
1412:          expect(getValueFromSsmStub).to.have.been.called;
1413:          expect(getValueFromSsmStub).to.have.been.calledWith('ssm:/test/path/to/param');
1415:        .finally(() => getValueFromSsmStub.restore());
1428:        { function: 'getValueFromSsm', variableString: 'ssm:/test/path/to/param' },
1856:  describe('#getValueFromSsm()', () => {
1874:    it('should get variable from Ssm using regular-style param', () => {
1875:      const ssmStub = sinon.stub(awsProvider, 'request', () => BbPromise.resolve(awsResponseMock));
1876:      return serverless.variables.getValueFromSsm(`ssm:${param}`)
1879:          expect(ssmStub).to.have.been.calledOnce;
1880:          expect(ssmStub).to.have.been.calledWithExactly(
1881:            'SSM',
1889:        .finally(() => ssmStub.restore());
1891:    it('should get variable from Ssm using path-style param', () => {
1892:      const ssmStub = sinon.stub(awsProvider, 'request', () => BbPromise.resolve(awsResponseMock));
1893:      return serverless.variables.getValueFromSsm(`ssm:${param}`)
1896:          expect(ssmStub).to.have.been.calledOnce;
1897:          expect(ssmStub).to.have.been.calledWithExactly(
1898:            'SSM',
1906:        .finally(() => ssmStub.restore());
1908:    it('should get encrypted variable from Ssm using extended syntax', () => {
1909:      const ssmStub = sinon.stub(awsProvider, 'request', () => BbPromise.resolve(awsResponseMock));
1910:      return serverless.variables.getValueFromSsm(`ssm:${param}~true`)
1913:          expect(ssmStub).to.have.been.calledOnce;
1914:          expect(ssmStub).to.have.been.calledWithExactly(
1915:            'SSM',
1923:        .finally(() => ssmStub.restore());
1925:    it('should get unencrypted variable from Ssm using extended syntax', () => {
1926:      const ssmStub = sinon.stub(awsProvider, 'request', () => BbPromise.resolve(awsResponseMock));
1927:      return serverless.variables.getValueFromSsm(`ssm:${param}~false`)
1930:          expect(ssmStub).to.have.been.calledOnce;
1931:          expect(ssmStub).to.have.been.calledWithExactly(
1932:            'SSM',
1940:        .finally(() => ssmStub.restore());
1943:      const ssmStub = sinon.stub(awsProvider, 'request', () => BbPromise.resolve(awsResponseMock));
1944:      return serverless.variables.getValueFromSsm(`ssm:${param}~badvalue`)
1947:          expect(ssmStub).to.have.been.calledOnce;
1948:          expect(ssmStub).to.have.been.calledWithExactly(
1949:            'SSM',
1957:        .finally(() => ssmStub.restore());
1960:    it('should return undefined if SSM parameter does not exist', () => {
1963:      return serverless.variables.getValueFromSsm(`ssm:${param}`)
1968:    it('should reject if SSM request returns unexpected error', () => {
1970:        'User: <arn> is not authorized to perform: ssm:GetParameter on resource: <arn>');
1972:      return serverless.variables.getValueFromSsm(`ssm:${param}`)
17:They are especially useful when providing secrets for your service to use and when you are working with multiple stages.
41:- [Variables from AWS SSM Parameter Store](#reference-variables-using-the-ssm-parameter-store)
42:- [Variables from AWS Secrets Manager](#reference-variables-using-aws-secrets-manager)
230:## Reference Variables using the SSM Parameter Store
231:You can reference SSM Parameters as the source of your variables with the `ssm:/path/to/param` syntax. For example:
234:service: ${ssm:/path/to/service/id}-service
239:    name: ${ssm:/path/to/service/myParam}-hello
243:In the above example, the value for the SSM Parameters will be looked up and used to populate the variables.
245:You can also reference encrypted SSM Parameters, of type SecureString, using the extended syntax, `ssm:/path/to/secureparam~true`.
255:  supersecret: ${ssm:/path/to/secureparam~true}
260:## Reference Variables using AWS Secrets Manager
261:Variables in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) can be referenced [using SSM](https://docs.aws.amazon.com/systems-manager/latest/userguide/integration-ps-secretsmanager.html). Use the `ssm:/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager~true` syntax(note `~true` as secrets are always encrypted). For example:
272:  supersecret: ${ssm:/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager~true}
04a2a6572 Merge pull request #5788 from serverless/secrets-via-ssm
cefe6f0d4 Add aws secrets mgr to TOC of aws vars
ff8219794 Document how to use Secrets Manager
f2038ae9a Merge pull request #5130 from alexander-alvarez/documenting-secrets
60d77c929 docs: kubeless secrets
8c7db120a Add cases for all dependent services, and a variety of deep variable (DV) cases
93c7afb3f Resolve PR Comments
2cfd61132 Rebuild Credential Handling
89b8a9564 Add Secret Env Variables for AWS
e11ec38b2 Only set the accessKeyId/secretAccessKey/sessionToken when there is data to properly set them with.
041f717e0 fix makeDeepVariable replacement
f95a99096 Append in Custom Syntax
5ed78b802 Do not remove spaces in single-quote literal.
8c53de83b Merge pull request #5758 from exoego/default-values
0fb47a1e7 also preresolve keys within credentials
b3df0517f Require provider.credentials vars to be resolved before s3/ssm/cf vars
b67d9ca03 Support default value if ${s3} and ${cf} failed.
e1f9b83dc resolve vars in file profile config before ssm vars

~~~

#### 3. bash

~~~
sed -n 40,130p lib/classes/Variables.js; echo -------; sed -n 380,870p lib/classes/Variables.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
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
-------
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
   * Split a given string by whitespace padded commas excluding those within single or double quot
...[7835 characters omitted]...
lpathSync(referencedFileFullPath) :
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

~~~

#### 4. bash

~~~
sed -n 1100,1165p lib/classes/Variables.test.js; echo -----; sed -n 1400,1500p lib/classes/Variables.test.js; echo; echo ----; sed -n 1850,2130p lib/classes/Variables.test.js; sed -n 225,300p docs/providers/aws/guide/variables.md
~~~

**Result 4**

~~~
exit code 0, 0.2s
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
-----
          expect(getValueFromS3Stub).to.have.been.calledWith('s3:test-bucket/path/to/key');
        })
        .finally(() => getValueFromS3Stub.restore());
    });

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

  describe('#getV
...[4028 characters omitted]...
)
        .finally(() => ssmStub.restore());
    });
    it('should get unencrypted variable from Ssm using extended syntax', () => {
      const ssmStub = sinon.stub(awsProvider, 'request', () => BbPromise.resolve(awsResponseMock));
      return serverless.variables.getValueFromSsm(`ssm:${param}~false`)
        .should.become(value)
        .then(() => {
          expect(ssmStub).to.have.been.calledOnce;
          expect(ssmStub).to.have.been.calledWithExactly(
            'SSM',
            'getParameter',
            {
              Name: param,
              WithDecryption: false,
            },
            { useCache: true });
        })
        .finally(() => ssmStub.restore());
    });
    it('should ignore bad values for extended syntax', () => {
      const ssmStub = sinon.stub(awsProvider, 'request', () => BbPromise.resolve(awsResponseMock));
      return serverless.variables.getValueFromSsm(`ssm:${param}~badvalue`)
        .should.become(value)
        .then(() => {
          expect(ssmStub).to.have.been.calledOnce;
          expect(ssmStub).to.have.been.calledWithExactly(
            'SSM',
            'getParameter',
            {
              Name: param,
              WithDecryption: false,
            },
            { useCache: true });
        })
        .finally(() => ssmStub.restore());
    });

    it('should return undefined if SSM parameter does not exist', () => {
      const error = new serverless.classes.Error(`Parameter ${param} not found.`, 400);
      const requestStub = sinon.stub(awsProvider, 'request', () => BbPromise.reject(error));
      return serverless.variables.getValueFromSsm(`ssm:${param}`)
        .should.become(undefined)
        .then().finally(() => requestStub.restore());
    });

    it('should reject if SSM request returns unexpected error', () => {
      const error = new Error(
        'User: <arn> is not authorized to perform: ssm:GetParameter on resource: <arn>');
      const requestStub = sinon.stub(awsProvider, 'request', () => BbPromise.reject(error));
      return serverless.variables.getValueFromSsm(`ssm:${param}`)
        .should.be.rejected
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
    let consoleLogStub;
    let varProxy;
    beforeEach(() => {
      logWarningSpy = sinon.spy(slsError, 'logWarning');
      consoleLogStub = sinon.stub(console, 'log').returns();
      const ProxyQuiredVariables = proxyquire('./Variables.js', { './Error': logWarningSpy });
      varProxy = new ProxyQuiredVariables(serverless);
    });
    afterEach(() => {
      logWarningSpy.restore();
      consoleLogStub.restore();
    });
    it('should do nothing if variable has valid value.', () => {
      varProxy.warnIfNotFound('self:service', 'a-valid-value');
      expect(logWarningSpy).to.not.have.been.calledOnce;
    });
    describe('when variable string does not match any of syntax', () => {
      // These situation happen when deep variable population fails
      it('should do nothing if variable has null value.', () => {
        varProxy.warnIfNotFound('', null);
        expect(logWarningSpy).to.not.have.been.calledOnce;
      });
      it('should do nothing if variable has undefined value.', () => {
        varProxy.warnIfNotFound('', undefined);
        expect(logWarningSpy).to.not.have.been.calledOnce;
      });
      it('should do nothing if variable has empty object value.', () => {
        varProxy.warnIfNotFound('', {});
        expect(logWarningSpy).to.not.have.been.calledOnce;
      });
    });
    it('should log if variable has null value.', () => {
      varProxy.warnIfNotFound('self:service', null);
      expect(logWarningSpy).to.have.been.calledOnce;
    });
    it('should log if variable has undefined value.', () => {
      varProxy.warnIfNotFound('self:service', undefined);
      expect(logWarningSpy).to.have.been.calledOnce;
    });
    it('should log if variable has empty object value.', () => {
      varProxy.warnIfNotFound('self:service', {});
      expect(logWarningSpy).to.have.been.calledOnce;
    });
    it('should detect the "environment variable" variable type', () => {
      varProxy.warnIfNotFound('env:service', null);
      expect(logWarningSpy).to.have.been.calledOnce;
      expect(logWarningSpy.args[0][0]).to.contain('environment variable');
    });
    it('should detect the "option" variable type', () => {
      varProxy.warnIfNotFound('opt:service', null);
      expect(logWarningSpy).to.have.been.calledOnce;
      expect(logWarningSpy.args[0][0]).to.contain('option');
    });
    it('should detect the "service attribute" variable type', () => {
      varProxy.warnIfNotFound('self:service', null);
      expect(logWarningSpy).to.have.been.calledOnce;
      expect(logWarningSpy.args[0][0]).to.contain('service attribute');
    });
    it('should detect the "file" variable type', () => {
      varProxy.warnIfNotFound('file(service)', null);
      expect(logWarningSpy).to.have.been.calledOnce;
      expect(logWarningSpy.args[0][0]).to.contain('file');
    });
  });
});
      name: ${s3:myBucket/myKey}-hello
      handler: handler.hello
```
In the above example, the value for `myKey` in the `myBucket` S3 bucket will be looked up and used to populate the variable.

## Reference Variables using the SSM Parameter Store
You can reference SSM Parameters as the source of your variables with the `ssm:/path/to/param` syntax. For example:

```yml
service: ${ssm:/path/to/service/id}-service
provider:
  name: aws
functions:
  hello:
    name: ${ssm:/path/to/service/myParam}-hello
    handler: handler.hello
```

In the above example, the value for the SSM Parameters will be looked up and used to populate the variables.

You can also reference encrypted SSM Parameters, of type SecureString, using the extended syntax, `ssm:/path/to/secureparam~true`.

```yml
service: new-service
provider: aws
functions:
  hello:
    name: hello
    handler: handler.hello
custom:
  supersecret: ${ssm:/path/to/secureparam~true}
```

In this example, the serverless variable will contain the decrypted value of the SecureString.

## Reference Variables using AWS Secrets Manager
Variables in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) can be referenced [using SSM](https://docs.aws.amazon.com/systems-manager/latest/userguide/integration-ps-secretsmanager.html). Use the `ssm:/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager~true` syntax(note `~true` as secrets are always encrypted). For example:


```yml
service: new-service
provider: aws
functions:
  hello:
    name: hello
    handler: handler.hello
custom:
  supersecret: ${ssm:/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager~true}
```

In this example, the serverless variable will contain the decrypted value of the secret.

## Reference Variables in Other Files
You can reference variables in other YAML or JSON files.  To reference variables in other YAML files use the `${file(./myFile.yml):someProperty}` syntax in your `serverless.yml` configuration file. To reference variables in other JSON files use the `${file(./myFile.json):someProperty}` syntax. It is important that the file you are referencing has the correct suffix, or file extension, for its file type (`.yml` for YAML or `.json` for JSON) in order for it to be interpreted correctly. Here's an example:

```yml
# myCustomFile.yml
globalSchedule: rate(10 minutes)
```

```yml
# serverless.yml
service: new-service
provider: aws
custom: ${file(./myCustomFile.yml)} # You can reference the entire file
functions:
  hello:
      handler: handler.hello
      events:
        - schedule: ${file(./myCustomFile.yml):globalSchedule} # Or you can reference a specific property
  world:
      handler: handler.world
      events:
        - schedule: ${self:custom.globalSchedule} # This would also work in this case
```


~~~

**Assistant**

~~~
The SSM lookup always returns the raw string, so `${self:custom.secret.key}` has nothing to descend into. I'll write the tests first.
~~~

#### 5. bash

~~~
sed -n 1856,1874p lib/classes/Variables.test.js; grep -n "describe('#populateService\|describe('#populateObject\|describe('#prepop\|describe('#populateProperty\|describe('#getValueFromDeep" lib/classes/Variables.test.js; sed -n 460,520p lib/classes/Variables.js; cat bin/test; sed -n 1,75p lib/classes/Variables.test.js; sed -n 1960,1980p lib/classes/Variables.test.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
  describe('#getValueFromSsm()', () => {
    const param = 'Param-01_valid.chars';
    const value = 'MockValue';
    const awsResponseMock = {
      Parameter: {
        Value: value,
      },
    };
    let awsProvider;
    beforeEach(() => {
      const options = {
        stage: 'prod',
        region: 'us-west-2',
      };
      awsProvider = new AwsProvider(serverless, options);
      serverless.setProvider('aws', awsProvider);
      serverless.variables.options = options;
    });
    it('should get variable from Ssm using regular-style param', () => {
58:  describe('#populateService()', () => {
259:  describe('#prepopulateService', () => {
403:  describe('#populateObject()', () => {
1069:  describe('#populateProperty()', () => {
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

  describe('#populateService()', () => {
    it('should remove problematic attributes bofore calling populateObjectImpl with the service',
      () => {
        const prepopulateServiceStub = sinon.stub(serverless.variables, 'prepopulateService')
          .returns(BbPromise.resolve());
        const populateObjectStub = sinon.stub(serverless.variables, 'populateObjectImpl', (val) => {
          expect(val).to.equal(serverless.service);
          expect(val.provider.variableSyntax).to.be.undefined;
          expect(val.serverless).to.be.undefined;
          return BbPromise.resolve();
        });
        return serverless.variables.populateService().should.be.fulfilled
          .then().finally(() => {
            prepopulateServiceStub.restore();
            populateObjectStub.restore();
          });
      });
    it('should clear caches and remaining state *before* [pre]populating service',
    it('should return undefined if SSM parameter does not exist', () => {
      const error = new serverless.classes.Error(`Parameter ${param} not found.`, 400);
      const requestStub = sinon.stub(awsProvider, 'request', () => BbPromise.reject(error));
      return serverless.variables.getValueFromSsm(`ssm:${param}`)
        .should.become(undefined)
        .then().finally(() => requestStub.restore());
    });

    it('should reject if SSM request returns unexpected error', () => {
      const error = new Error(
        'User: <arn> is not authorized to perform: ssm:GetParameter on resource: <arn>');
      const requestStub = sinon.stub(awsProvider, 'request', () => BbPromise.reject(error));
      return serverless.variables.getValueFromSsm(`ssm:${param}`)
        .should.be.rejected
        .then().finally(() => requestStub.restore());
    });
  });

  describe('#getDeeperValue()', () => {
    it('should get deep values', () => {
      const valueToPopulateMock = {

~~~

#### 6. bash

~~~
sed -n 230,382p lib/classes/Variables.js; grep -n "makeDeepVariable\|\.isObject\|deepRefSyntax" lib/classes/Variables.js; sed -n 385,470p lib/classes/Variables.test.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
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

47:    this.deepRefSyntax = RegExp(/(\${)?deep:\d+(\.[^}]+)*()}?/);
219:      _.isObject(current) &&
498:            const deepVariable = this.makeDeepVariable(value);
535:      } else if (variableString.match(this.deepRefSyntax)) {
773:          const deepVariable = this.makeDeepVariable(result);
782:  makeDeepVariable(variable) {
803:   * set aside into a "deep variable" (see makeDeepVariable).  The indexing into the given
815:      if (_.isString(reducedValue) && reducedValue.match(this.deepRefSyntax)) { // build mode
824:          reducedValue = this.makeDeepVariable(reducedValue);
        { path: ['b', 0, 'c'], value: 'd' },
        { path: ['b', 1, 'e'], value: 'f' },
        { path: ['g'], value: date },
        { path: ['h'], value: regex },
        { path: ['i'], value: func },
      ];
      const result = serverless.variables.getProperties(obj, true, obj);
      expect(result).to.eql(expected);
    });
    it('ignores self references', () => {
      const obj = {};
      obj.self = obj;
      const expected = [];
      const result = serverless.variables.getProperties(obj, true, obj);
      expect(result).to.eql(expected);
    });
  });

  describe('#populateObject()', () => {
    beforeEach(() => {
      serverless.variables.loadVariableSyntax();
    });
    it('should populate object and return it', () => {
      const object = {
        stage: '${opt:stage}', // eslint-disable-line no-template-curly-in-string
      };
      const expectedPopulatedObject = {
        stage: 'prod',
      };

      sinon.stub(serverless.variables, 'populateValue').resolves('prod');

      return serverless.variables.populateObject(object).then((populatedObject) => {
        expect(populatedObject).to.deep.equal(expectedPopulatedObject);
      })
        .finally(() => serverless.variables.populateValue.restore());
    });

    it('should persist keys with dot notation', () => {
      const object = {
        stage: '${opt:stage}', // eslint-disable-line no-template-curly-in-string
      };
      object['some.nested.key'] = 'hello';
      const expectedPopulatedObject = {
        stage: 'prod',
      };
      expectedPopulatedObject['some.nested.key'] = 'hello';
      const populateValueStub = sinon.stub(serverless.variables, 'populateValue',
        // eslint-disable-next-line no-template-curly-in-string
        val => (val === '${opt:stage}' ? BbPromise.resolve('prod') : BbPromise.resolve(val)));
      return serverless.variables.populateObject(object)
        .should.become(expectedPopulatedObject)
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

~~~

#### 7. edit

~~~
{
 "path": "lib/classes/Variables.test.js",
 "old": "        .should.be.rejected\n        .then().finally(() => requestStub.restore());\n    });\n  });\n\n  describe('#getDeeperValue()', () => {",
 "new": "        .should.be.rejected\n        .then().finally(() => requestStub.restore());\n    });\n\n    describe('Referencing to AWS SecretsManager', () => {\n      const secretParam = '/aws/reference/secretsmanager/path/to/secret';\n      const secret = { num: 1, str: 'secret', arr: [true, false], obj: { deep: 'value' } };\n      const respondWith = text => sinon.stub(awsProvider, 'request',\n        () => BbPromise.resolve({ Parameter: { Value: text } }));\n\n      it('should parse a JSON object secret', () => {\n        const ssmStub = respondWith(JSON.stringify(secret));\n        return serverless.variables.getValueFromSsm(`ssm:${secretParam}~true`)\n          .should.eventually.deep.equal(secret)\n          .then(() => {\n            expect(ssmStub).to.have.been.calledOnce;\n            expect(ssmStub).to.have.been.calledWithExactly(\n              'SSM',\n              'getParameter',\n              {\n                Name: secretParam,\n                WithDecryption: true,\n              },\n              { useCache: true });\n          })\n          .finally(() => ssmStub.restore());\n      });\n      it('should parse a JSON array secret', () => {\n        const ssmStub = respondWith('[\"a\", {\"b\": 1}]');\n        return serverless.variables.getValueFromSsm(`ssm:${secretParam}~true`)\n          .should.eventually.deep.equal(['a', { b: 1 }])\n          .then().finally(() => ssmStub.restore());\n      });\n      [\n        'This is plain text',\n        '{\"broken\": ',\n        '',\n        '12345678901234567890',\n        '0123',\n        'true',\n        'null',\n        '\"quoted\"',\n      ].forEach((text) => {\n        it(`should return the plain text secret '${text}' unchanged`, () => {\n          const ssmStub = respondWith(text);\n          return serverless.variables.getValueFromSsm(`ssm:${secretParam}~true`)\n            .should.become(text)\n            .then().finally(() => ssmStub.restore());\n        });\n      });\n      [\n        '/path/to/param',\n        '/my/aws/reference/secretsmanager/param',\n        '/aws/reference/secretsmanagerish/param',\n      ].forEach((name) => {\n        it(`should not parse JSON of the non Secrets Manager parameter ${name}`, () => {\n          const text = JSON.stringify(secret);\n          const ssmStub = respondWith(text);\n          return serverless.variables.getValueFromSsm(`ssm:${name}~true`)\n            .should.become(text)\n            .then().finally(() => ssmStub.restore());\n        });\n      });\n      it('should allow properties of a JSON secret to be referenced', () => {\n        const ssmStub = respondWith(JSON.stringify(secret));\n        serverless.variables.service = serverless.service;\n        serverless.variables.loadVariableSyntax();\n        /* eslint-disable no-template-curly-in-string */\n        serverless.service.custom = {\n          supersecret: `\\${ssm:${secretParam}~true}`,\n          num: '${self:custom.supersecret.num}',\n          str: 'my-${self:custom.supersecret.str}',\n          second: '${self:custom.supersecret.arr.1}',\n          deep: '${self:custom.supersecret.obj.deep}',\n          fallback: \"${self:custom.supersecret.missing, 'default'}\",\n        };\n        /* eslint-enable no-template-curly-in-string */\n        return serverless.variables.populateObject(serverless.service.custom)\n          .should.eventually.deep.equal({\n            supersecret: secret,\n            num: 1,\n            str: 'my-secret',\n            second: false,\n            deep: 'value',\n            fallback: 'default',\n          })\n          .then().finally(() => ssmStub.restore());\n      });\n    });\n  });\n\n  describe('#getDeeperValue()', () => {"
}
~~~

**Result 7**

~~~
Edited lib/classes/Variables.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
node bin/test lib/classes/Variables.test.js --require=sinon-bluebird -R dot 2>&1 | tail -80
~~~

**Result 8**

~~~
exit code 0, 3.3s


  ․․․․․․․․․․․․․․
 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/path/param' could not be found.

․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/some/path/to/invalidparam' could not be found.


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․!!․․․․․․․․․․․!․․․․․․․․․․․․․․․

  208 passing (2s)
  3 failing

  1) Variables
       #getValueFromSsm()
         Referencing to AWS SecretsManager
           should parse a JSON object secret:
     AssertionError: expected '{"num":1,"str":"secret","arr":[true,false],"obj":{"deep":"value"}}' to deeply equal { Object (num, str, ...) }
      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:305:22
  From previous event:
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Context.<anonymous> (lib/classes/Variables.test.js:1986:35)
      at processImmediate (node:internal/timers:466:21)

  2) Variables
       #getValueFromSsm()
         Referencing to AWS SecretsManager
           should parse a JSON array secret:
     AssertionError: expected '["a", {"b": 1}]' to deeply equal [ 'a', { b: 1 } ]
      at Assertion.assertEqual (node_modules/chai/lib/chai/core/assertions.js:485:19)
      at Assertion.ctx.<computed> (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at /testbed/node_modules/chai-as-promised/lib/chai-as-promised.js:305:22
  From previous event:
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:304:12)
      at Assertion.<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:252:17)
      at Assertion.ctx.<computed> [as equal] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Context.<anonymous> (lib/classes/Variables.test.js:2003:35)
      at processImmediate (node:internal/timers:466:21)

  3) Variables
       #getValueFromSsm()
         Referencing to AWS SecretsManager
           should allow properties of a JSON secret to be referenced:
     ServerlessError: Trying to populate non string value into a string for variable ${deep:0.str}. Please make sure the value of the property is a string.
      at Variables.populateVariable (lib/classes/Variables.js:421:13)
      at Variables.renderMatches (lib/classes/Variables.js:346:21)
      at /testbed/lib/classes/Variables.js:366:29
  From previous event:
      at Variables.populateValue (lib/classes/Variables.js:366:8)
      at /testbed/lib/classes/Variables.js:248:24
      at arrayMap (node_modules/lodash/lodash.js:639:23)
      at Function.map (node_modules/lodash/lodash.js:9556:14)
      at Variables.populateVariables (lib/classes/Variables.js:247:14)
      at Variables.populateObjectImpl (lib/classes/Variables.js:276:30)
      at /testbed/lib/classes/Variables.js:281:24
  From previous event:
      at Variables.populateObjectImpl (lib/classes/Variables.js:281:8)
      at /testbed/lib/classes/Variables.js:272:40
      at Variables.initialCall (lib/classes/Variables.js:66:12)
      at Variables.populateObject (lib/classes/Variables.js:272:17)
      at Context.<anonymous> (lib/classes/Variables.test.js:2050:37)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Only the three expected tests fail, all because the JSON isn't parsed. Now the fix and docs.
~~~

#### 9. edit

~~~
{
 "path": "lib/classes/Variables.js",
 "old": "      .then(response => BbPromise.resolve(response.Parameter.Value))\n      .catch((err) => {\n        if (err.statusCode",
 "new": "      .then((response) => {\n        const plainText = response.Parameter.Value;\n        // Secrets Manager stores key/value secrets as JSON, SSM parameters are always plain text\n        if (param.startsWith('/aws/reference/secretsmanager/')) {\n          try {\n            const json = JSON.parse(plainText);\n            // keep scalars (e.g. a numeric password) exactly as they were stored\n            if (_.isObject(json)) {\n              return BbPromise.resolve(json);\n            }\n          } catch (err) {\n            // not JSON, thus a plain text secret\n          }\n        }\n        return BbPromise.resolve(plainText);\n      })\n      .catch((err) => {\n        if (err.statusCode"
}
~~~

**Result 9**

~~~
Edited lib/classes/Variables.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/providers/aws/guide/variables.md",
 "old": "In this example, the serverless variable will contain the decrypted value of the secret.\n",
 "new": "In this example, the serverless variable will contain the decrypted value of the secret.\n\nAWS Secrets Manager can store secrets not only as plain text but also as JSON. If the secret is a JSON object or array, the variable is resolved to that object or array, so a single secret can hold many values. For example, if the secret above is:\n\n```json\n{\n  \"num\": 1,\n  \"str\": \"secret\",\n  \"arr\": [true, false]\n}\n```\n\nits properties can be referenced through `self`:\n\n```yml\nservice: new-service\nprovider: aws\nfunctions:\n  hello:\n    name: hello\n    handler: handler.hello\n    environment:\n      SECRET_STR: ${self:custom.supersecret.str}\n      SECRET_NUM: ${self:custom.supersecret.num}\ncustom:\n  supersecret: ${ssm:/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager~true}\n```\n\nAny other secret, including a plain number such as `12345`, is kept as plain text.\n"
}
~~~

**Result 10**

~~~
Edited docs/providers/aws/guide/variables.md (1 replacement(s)).
~~~

#### 11. bash

~~~
node bin/test lib/classes/Variables.test.js --require=sinon-bluebird -R dot 2>&1 | tail -12; npx eslint lib/classes/Variables.js lib/classes/Variables.test.js; git status --short
~~~

**Result 11**

~~~
exit code 0, 5.6s
․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
 Serverless Warning --------------------------------------

  A valid SSM parameter to satisfy the declaration 'ssm:/some/path/to/invalidparam' could not be found.


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  211 passing (2s)

(node:271) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:271) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:271) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
 M Dockerfile
 M docs/providers/aws/guide/variables.md
 M lib/classes/Variables.js
 M lib/classes/Variables.test.js
 M package-lock.json

~~~

**Assistant**

~~~
You can now store many values in one AWS Secrets Manager secret as JSON and reference each one separately. All 211 tests in `Variables.test.js` pass and lint is clean; I didn't run the rest of the test suite or try it against real AWS.

```yml
custom:
  supersecret: ${ssm:/aws/reference/secretsmanager/my-secret~true}
# elsewhere: ${self:custom.supersecret.str}
```

- **The fix (`lib/classes/Variables.js`):** when the parameter path starts with `/aws/reference/secretsmanager/` and the secret is a JSON object or array, the variable now resolves to that object or array.
- **What stays the same:** ordinary SSM parameters are never parsed, even if they contain JSON. Plain text secrets also come back exactly as stored, including ones like `0123`, `true` or a long number, so numeric passwords aren't altered.
- **Docs:** the Secrets Manager section of `docs/providers/aws/guide/variables.md` now has a JSON example.
- **Tests:** I added cases for objects, arrays, plain text secrets, ordinary SSM parameters, and referencing properties through `self`, including a fallback default.

**Behaviour change:** anyone already passing a whole JSON secret through as a string, for example into a single environment variable, will now get an object instead. Putting one inside a longer string will now fail with the existing "non string value" error. This may be worth a line in the release notes.
~~~

Session completed.
