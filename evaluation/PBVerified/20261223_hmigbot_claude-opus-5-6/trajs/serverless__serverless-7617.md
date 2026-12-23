# serverless__serverless-7617

Local evaluation result: unresolved.

Submitted patch SHA-256: `4073898beb643f493618e7c0277f289e4de156a71bd936a0735748cb8cda33e4`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; grep -rniE "operationName|operationId" lib docs test --include=*.js --include=*.md --include=*.yml -l | grep -v node_modules | head -20; ls lib/plugins/aws/package/compile/events/apiGateway/lib lib/plugins/aws/package/compile/events/apiGateway/lib/method; cat lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js; grep -n '"scripts"' -A25 package.json; find test -path '*piGateway*' | grep -v node_modules | head -60
~~~

**Result 1**

~~~
exit code 0, 0.3s
2e56dea56 fix(AWS S3): Fix error message generation (#7564)
10c016f35 fix(AWS Stream): Fix configuration of boolean `Enabled` setting (#7552)
b665d17c0 chore: Configure "AWS Stream" commit message scope
b3b51c1a5 chore: Release v1.68.0
c7d91a3e8 chore: Update dependencies
 M Dockerfile
/usr/bin/grep: test: No such file or directory
lib/plugins/aws/package/compile/events/apiGateway/lib:
apiKeys.js
apiKeys.test.js
authorizers.js
authorizers.test.js
cors.js
cors.test.js
deployment.js
deployment.test.js
hack
method
permissions.js
permissions.test.js
resources.js
resources.test.js
restApi.js
restApi.test.js
stage
usagePlan.js
usagePlan.test.js
usagePlanKeys.js
usagePlanKeys.test.js
validate.js
validate.test.js

lib/plugins/aws/package/compile/events/apiGateway/lib/method:
authorization.js
index.js
index.test.js
integration.js
responses.js
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');

module.exports = {
  compileMethods() {
    this.permissionMapping = [];

    this.validated.events.forEach(event => {
      const resourceId = this.getResourceId(event.http.path);
      const resourceName = this.getResourceName(event.http.path);
      const requestParameters = (event.http.request && event.http.request.parameters) || {};

      const template = {
        Type: 'AWS::ApiGateway::Method',
        Properties: {
          HttpMethod: event.http.method.toUpperCase(),
          RequestParameters: requestParameters,
          ResourceId: resourceId,
          RestApiId: this.provider.getApiGatewayRestApiId(),
        },
      };

      if (event.http.private) {
        template.Properties.ApiKeyRequired = true;
      } else {
        template.Properties.ApiKeyRequired = false;
      }

      const methodLogicalId = this.provider.naming.getMethodLogicalId(
        resourceName,
        event.http.method
      );
      const validatorLogicalId = this.provider.naming.getValidatorLogicalId(
        resourceName,
        event.http.method
      );
      const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(event.functionName);
      const functionObject = this.serverless.service.functions[event.functionName];
      const lambdaAliasName = functionObject.targetAlias && functionObject.targetAlias.name;
      const lambdaAliasLogicalId =
        functionObject.targetAlias && functionObject.targetAlias.logicalId;

      const singlePermissionMapping = {
        resourceName,
        lambdaLogicalId,
        lambdaAliasName,
        lambdaAliasLogicalId,
        event,
      };
      this.permissionMapping.push(singlePermissionMapping);

      _.merge(
        template,
        this.getMethodAuthorization(event.http),
        this.getMethodIntegration(event.http, {
          lambdaLogicalId,
          lambdaAliasName,
        }),
        this.getMethodResponses(event.http)
      );

      let extraCognitoPoolClaims;
      if (event.http.authorizer) {
        const claims = event.http.authorizer.claims || [];
        extraCognitoPoolClaims = _.map(claims, claim => {
          if (typeof claim === 'string') {
            const colonIndex = claim.indexOf(':');
            if (colonIndex !== -1) {
              const subClaim = claim.substring(colonIndex + 1);
              return `"${subClaim}": "$context.authorizer.claims['${claim}']"`;
            }
          }
          return `"${claim}": "$context.authorizer.claims.${claim}"`;
        });
      }
      const requestTemplates = template.Properties.Integration.RequestTemplates;
      _.forEach(requestTemplates, (value, key) => {
        let claimsString = '';
        if (extraCognitoPoolClaims && extraCognitoPoolClaims.length > 0) {
          claimsString = extraCognitoPoolClaims.join(',').concat(',');
        }
        requestTemplates[key] = value.replace('extraCognitoPoolClaims', claimsString);
      });

      this.apiGatewayMethodLogicalIds.push(methodLogicalId);

      if (event.http.request && event.http.request.schema) {
        for (const requestSchema of _.entries(event.http.request.schema)) {
          const contentType = requestSchema[0];
          const schema = requestSchema[1];

          const modelLogicalId = this.provider.naming.getModelLogicalId(
            resourceName,
            event.http.method,
            contentType
          );

          template.Properties.RequestValidatorId = { Ref: validatorLogicalId };
          template.Properties.RequestModels = template.Properties.RequestModels || {};
          template.Properties.RequestModels[contentType] = { Ref: modelLogicalId };

          _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
            [modelLogicalId]: {
              Type: 'AWS::ApiGateway::Model',
              Properties: {
                RestApiId: this.provider.getApiGatewayRestApiId(),
                ContentType: contentType,
                Schema: schema,
              },
            },
            [validatorLogicalId]: {
              Type: 'AWS::ApiGateway::RequestValidator',
              Properties: {
                RestApiId: this.provider.getApiGatewayRestApiId(),
                ValidateRequestBody: true,
                ValidateRequestParameters: true,
              },
            },
          });
        }
      }

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [methodLogicalId]: template,
      });
    });

    return BbPromise.resolve();
  },
};
53:  "scripts": {
54-    "commitlint": "commitlint -f HEAD@{15}",
55-    "commitlint:pull-request": "commitlint -f HEAD~1",
56-    "coverage": "nyc npm test",
57-    "integration-test-cleanup": "node tests/utils/aws-cleanup.js",
58-    "integration-test-run-all": "mocha-isolated --pass-through-aws-creds --skip-fs-cleanup-check --max-workers=20 tests/integration-all/**/tests.js",
59-    "integration-test-run-basic": "mocha tests/integration-basic/tests.js",
60-    "integration-test-run-package": "mocha-isolated --skip-fs-cleanup-check tests/integration-package/**/*.tests.js",
61-    "lint": "eslint . --cache",
62-    "lint:fix": "npm run lint -- --fix",
63-    "lint:updated": "pipe-git-updated --ext=js -- eslint --cache",
64-    "pkg:build": "node ./scripts/pkg/build.js",
65-    "pkg:generate-choco-package": "node ./scripts/pkg/generate-choco-package.js",
66-    "pkg:upload": "node ./scripts/pkg/upload.js",
67-    "postinstall": "node ./scripts/postinstall.js",
68-    "prepare-release": "standard-version && prettier --write CHANGELOG.md",
69-    "prettier-check": "prettier -c --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
70-    "prettier-check:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier -c",
71-    "prettify": "prettier --write --ignore-path .gitignore \"**/*.{css,html,js,json,md,yaml,yml}\"",
72-    "prettify:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier --write",
73-    "test": "mocha \"!(node_modules)/**/*.test.js\"",
74-    "test:ci": "npm run prettier-check:updated && npm run lint:updated && npm run test:isolated",
75-    "test:isolated": "mocha-isolated"
76-  },
77-  "eslintConfig": {
78-    "extends": "@serverless/eslint-config/node",
/usr/bin/find: 'test': No such file or directory

~~~

#### 2. bash

~~~
cat lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js; grep -n "http" -A110 lib/plugins/aws/package/compile/events/apiGateway/index.js | head -260; grep -rn "requestParameters\|apiKeyRequired\|private: true" docs/providers/aws lib --include=*.md --include=*.js | grep -v test | head -40
~~~

**Result 2**

~~~
exit code 0, 0.2s
'use strict';

const _ = require('lodash');
const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');

const NOT_FOUND = -1;
const DEFAULT_STATUS_CODES = {
  200: {
    pattern: '',
  },
  400: {
    pattern: '[\\s\\S]*\\[400\\][\\s\\S]*',
  },
  401: {
    pattern: '[\\s\\S]*\\[401\\][\\s\\S]*',
  },
  403: {
    pattern: '[\\s\\S]*\\[403\\][\\s\\S]*',
  },
  404: {
    pattern: '[\\s\\S]*\\[404\\][\\s\\S]*',
  },
  422: {
    pattern: '[\\s\\S]*\\[422\\][\\s\\S]*',
  },
  500: {
    pattern: '[\\s\\S]*(Process\\s?exited\\s?before\\s?completing\\s?request|\\[500\\])[\\s\\S]*',
  },
  502: {
    pattern: '[\\s\\S]*\\[502\\][\\s\\S]*',
  },
  504: {
    pattern: '([\\s\\S]*\\[504\\][\\s\\S]*)|(.*Task timed out after \\d+\\.\\d+ seconds$)',
  },
};

module.exports = {
  validate() {
    const events = [];
    const corsPreflight = {};

    _.forEach(this.serverless.service.functions, (functionObject, functionName) => {
      _.forEach(functionObject.events, event => {
        if (_.has(event, 'http')) {
          const http = this.getHttp(event, functionName);

          http.path = this.getHttpPath(http, functionName);
          http.method = this.getHttpMethod(http, functionName);

          if (http.authorizer) {
            http.authorizer = this.getAuthorizer(http, functionName);
          }

          if (http.cors) {
            http.cors = this.getCors(http);

            const cors = corsPreflight[http.path] || {};

            cors.headers = _.union(http.cors.headers, cors.headers);
            cors.methods = _.union(http.cors.methods, cors.methods);
            cors.origins = _.union(http.cors.origins, cors.origins);
            cors.origin = http.cors.origin || '*';
            cors.allowCredentials = cors.allowCredentials || http.cors.allowCredentials;

            // when merging, last one defined wins
            if (_.has(http.cors, 'maxAge')) {
              cors.maxAge = http.cors.maxAge;
            }

            if (_.has(http.cors, 'cacheControl')) {
              cors.cacheControl = http.cors.cacheControl;
            }

            corsPreflight[http.path] = cors;
          }

          http.integration = this.getIntegration(http, functionName);

          if (http.integration === 'HTTP' || http.integration === 'HTTP_PROXY') {
            if (!http.request || !http.request.uri) {
              const errorMessage = [
                `You need to set the request uri when using the ${http.integration} integration.`,
              ];
              throw new this.serverless.classes.Error(errorMessage);
            }

            http.connectionType = this.getConnectionType(http, functionName);

            if (http.connectionType && http.connectionType === 'VPC_LINK' && !http.connectionId) {
              const errorMessage = [
                `You need to set connectionId when using ${http.connectionType} connectionType.`,
              ];
              throw new this.serverless.classes.Error(errorMessage);
            }
          }

          if (http.integration === 'AWS' || http.integration === 'HTTP') {
            http.request = this.getRequest(http);
            http.request.passThrough = this.getRequestPassThrough(http);
            http.response = this.getResponse(http);
            if (http.integration === 'AWS' && _.isEmpty(http.response)) {
              http.response = {
                statusCodes: DEFAULT_STATUS_CODES,
              };
            }
          } else if (http.integration === 'AWS_PROXY' || http.integration === 'HTTP_PROXY') {
            // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
            if (http.request) {
              const keys = Object.keys(http.request);
              const allowedKeys =
                http.integration === 'AWS_PROXY'
                  ? ['parameters', 'schema']
                  : ['parameters', 'uri', 'schema'];

              if (!_.isEmpty(_.difference(keys, allowedKeys))) {
                const requestWarningMessage = [
                  `Warning! You're using the ${http.integration} in combination with a request`,
                  ` configuration in your function "${functionName}". Only the `,
                  _.map(allowedKeys, value => `request.${value}`).join(', '),
                  ` configs are available in conjunction with ${http.integration}.`,
                  ' Serverless will remove this configuration automatically',
                  ' before deployment.',
                ].join('');
                this.serverless.cli.log(requestWarningMessage);
                for (const key of keys) {
                  if (!_.includes(allowedKeys, key)) {
                    delete http.request[key];
                  }
                }
              }
              if (Object.keys(http.request).length === 0) {
                // No keys left, delete the request object
                delete http.request;
              } else {
                http.request = this.getRequest(http);
              }
            }
            if (http.response) {
              const warningMessage = [
                `Warning! You're using the ${http.integration} in combination with response`,
                ` configuration in your function "${functionName}".`,
                ' Serverless will remove this configuration automatically before deployment.',
              ].join('');
              this.serverless.cli.log(warningMessage);

              delete http.response;
            }
          }

          events.push({
            functionName,
            http,
          });
        }
      });
    });

    return {
      events,
      corsPreflight,
    };
  },

  getHttp(event, functionName) {
    if (typeof event.http === 'object') {
      return event.http;
    } else if (typeof event.http === 'string') {
      return {
        method: event.http.split(' ')[0],
        path: event.http.split(' ')[1],
      };
    }
    const errorMessage = [
      `Invalid
...[3635 characters omitted]...
claims = authorizer.claims || [];
      scopes = authorizer.scopes;

      identitySource = authorizer.identitySource;
      identityValidationExpression = authorizer.identityValidationExpression;

      if (typeof authorizer.managedExternally === 'undefined') {
        managedExternally = false;
      } else if (typeof authorizer.managedExternally === 'boolean') {
        managedExternally = authorizer.managedExternally;
      } else {
        const errorMessage = [
          `managedExternally property in authorizer for function ${functionName} is not boolean.`,
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
    } else {
      const errorMessage = [
        `authorizer property in function ${functionName} is not an object nor a string.`,
        ' The correct format is: authorizer: functionName',
        ' OR an object containing a name property.',
        ' Please check the docs for more info.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }

    if (typeof managedExternally === 'undefined') {
      managedExternally = false;
    }

    if (typeof identitySource === 'undefined') {
      identitySource = 'method.request.header.Authorization';
    }

    const integration = this.getIntegration(http);
    if (
      integration === 'AWS_PROXY' &&
      typeof arn === 'string' &&
      awsArnRegExs.cognitoIdpArnExpr.test(arn) &&
      claims &&
      claims.length > 0
    ) {
      const errorMessage = [
        'Cognito claims can only be filtered when using the lambda integration type',
      ];
      throw new this.serverless.classes.Error(errorMessage);
    }

    return {
      type,
      name,
      arn,
      managedExternally,
      authorizerId,
      resultTtlInSeconds,
      identitySource,
      identityValidationExpression,
      claims,
      scopes,
    };
  },

  getCors(http) {
    const headers = [
      'Content-Type',
      'X-Amz-Date',
      'Authorization',
      'X-Api-Key',
      'X-Amz-Security-Token',
      'X-Amz-User-Agent',
    ];

    let cors = {
      origins: ['*'],
      origin: '*',
      methods: ['OPTIONS'],
      headers,
      allowCredentials: false,
    };

    if (typeof http.cors === 'object') {
      cors = http.cors;
      cors.methods = cors.methods || [];
      cors.allowCredentials = Boolean(cors.allowCredentials);

      if (cors.origins && cors.origin) {
        const errorMessage = [
          'You can only use "origin" or "origins",',
          ' but not both at the same time to configure CORS.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      if (cors.headers) {
        if (!Array.isArray(cors.headers)) {
          const errorMessage = [
            'CORS header values must be provided as an array.',
            ' Please check the docs for more info.',
          ].join('');
          throw new this.serverless.classes.Error(errorMessage);
        }
      } else {
        cors.headers = headers;
      }

      if (cors.methods.indexOf('OPTIONS') === NOT_FOUND) {
        cors.methods.push('OPTIONS');
      }

      if (cors.methods.indexOf(http.method.toUpperCase()) === NOT_FOUND) {
        cors.methods.push(http.method.toUpperCase());
      }
      if (_.has(cors, 'maxAge')) {
        if (!_.isInteger(cors.maxAge) || cors.maxAge < 1) {
          const errorMessage = 'maxAge should be an integer over 0';
          throw new this.serverless.classes.Error(errorMessage);
        }
      }
    } else {
      cors.methods.push(http.method.toUpperCase());
    }
    return cors;
  },

  getIntegration(http, functionName) {
    if (http.integration) {
      // normalize the integration for further processing
      const normalizedIntegration = http.integration.toUpperCase().replace('-', '_');
      const allowedIntegrations = [
        'LAMBDA_PROXY',
        'LAMBDA',
        'AWS',
        'AWS_PROXY',
        'HTTP',
        'HTTP_PROXY',
        'MOCK',
      ];
      // check if the user has entered a non-valid integration
      if (allowedIntegrations.indexOf(normalizedIntegration) === NOT_FOUND) {
        const errorMessage = [
          `Invalid APIG integration "${http.integration}"`,
          ` in function "${functionName}".`,
          ' Supported integrations are:',
          ' lambda, lambda-proxy, aws, aws-proxy, http, http-proxy, mock.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      if (normalizedIntegration === 'LAMBDA') {
        return 'AWS';
      } else if (normalizedIntegration === 'LAMBDA_PROXY') {
        return 'AWS_PROXY';
      }
      return normalizedIntegration;
    }

    if (http.async) {
      return 'AWS';
    }

    return 'AWS_PROXY';
  },

  getConnectionType(http, functionName) {
    if (http.connectionType) {
      // normalize the connection type for further processing
      const normalizedConnectionType = http.connectionType.toUpperCase().replace('-', '_');
      const allowedConnectionTypes = ['VPC_LINK'];
      // check if the user has entered a non-valid connection type
      if (allowedConnectionTypes.indexOf(normalizedConnectionType) === NOT_FOUND) {
        const errorMessage = [
          `Invalid APIG connectionType "${http.connectionType}"`,
          ` in function "${functionName}".`,
          ' Supported connectionTyps are:',
          ' vpc-link.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      return normalizedConnectionType;
    }

    return null;
  },

  getRequest(http) {
    if (http.request) {
      const request = http.request;

      if (typeof http.request !== 'object') {
        const errorMessage = [
          'Request config must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      if (http.request.template && typeof http.request.template !== 'object') {
        const errorMessage = [
          'Template config must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      if (request.parameters) {
        request.parameters = this.getRequestParameters(request);
      }

      return request;
    }

    return {};
  },

  getRequestParameters(httpRequest) {
    const parameters = {};
    // only these locations are currently supported
    const locations = ['querystrings', 'paths', 'headers'];
    _.each(locations, location => {
      // strip the plural s
      const singular = location.substring(0, location.length - 1);
      _.each(httpRequest.parameters[location], (value, key) => {
        parameters[`method.request.${singular}.${key}`] = value;
      });
    });
    return parameters;
  },

  getRequestPassThrough(http) {
    const requestPassThroughBehaviors = ['NEVER', 'WHEN_NO_MATCH', 'WHEN_NO_TEMPLATES'];

    if (http.request.passThrough) {
      if (requestPassThroughBehaviors.indexOf(http.request.passThrough) === -1) {
        const errorMessage = [
          'Request passThrough "',
          http.request.passThrough,
          '" is not one of ',
          requestPassThroughBehaviors.join(', '),
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      return http.request.passThrough;
    }

    // Validate() sets the passThrough default to NEVER. This is inappropriate
    // for HTTP and MOCK integrations, where there is no default request template defined.
    const type = http.integration || 'AWS_PROXY';
    if (type === 'AWS') {
      return requestPassThroughBehaviors[0];
    } else if (type === 'HTTP' || type === 'MOCK') {
      return undefined;
    }

    return 'WHEN_NO_MATCH';
  },

  getResponse(http) {
    if (http.response) {
      const response = http.response;

      if (typeof response !== 'object') {
        const errorMessage = [
          'Response config must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      if (response.headers && typeof response.headers !== 'object') {
        const errorMessage = [
          'Response headers must be provided as an object.',
          ' Please check the docs for more info.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }

      if (response.statusCodes) {
        response.statusCodes = _.assign({}, response.statusCodes);

        if (!_.some(response.statusCodes, code => code.pattern === '')) {
          response.statusCodes['200'] = DEFAULT_STATUS_CODES['200'];
        }
      } else {
        response.statusCodes = DEFAULT_STATUS_CODES;
      }

      return response;
    }

    return {};
  },

  getLambdaArn(name) {
    this.serverless.service.getFunction(name);
    const lambdaLogicalId = this.provider.naming.getLambdaLogicalId(name);
    return { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] };
  },

  getLambdaName(arn) {
    const splitArn = arn.split(':');
    const splitLambdaName = splitArn[splitArn.length - 1].split('-');
    return splitLambdaName[splitLambdaName.length - 1];
  },
};
docs/providers/aws/guide/serverless.yml.md:264:          private: true # Requires clients to add API keys values in the `x-api-key` header of their request
docs/providers/aws/events/apigateway.md:591:          private: true
docs/providers/aws/events/apigateway.md:634:          private: true
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:13:      const requestParameters = (event.http.request && event.http.request.parameters) || {};
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:19:          RequestParameters: requestParameters,

~~~

#### 3. bash

~~~
cd lib/plugins/aws/package/compile/events/apiGateway/lib/method; sed -n 1,130p index.test.js; grep -n "it(\|describe(" index.test.js; grep -n "ApiKeyRequired" -B28 -A5 index.test.js | sed -n 1,110p; git log --oneline -8 -- .; git log -5 --stat --format='%h %s' -- index.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
'use strict';

const expect = require('chai').expect;
const AwsCompileApigEvents = require('../../index');
const Serverless = require('../../../../../../../../Serverless');
const AwsProvider = require('../../../../../../provider/awsProvider');

describe('#compileMethods()', () => {
  let serverless;
  let awsCompileApigEvents;

  beforeEach(() => {
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless, options));
    serverless.service.service = 'first-service';
    serverless.service.provider.compiledCloudFormationTemplate = { Resources: {} };
    serverless.service.environment = {
      stages: {
        dev: {
          regions: {
            'us-east-1': {
              vars: {
                IamRoleLambdaExecution:
                  'arn:aws:iam::12345678:role/service-dev-IamRoleLambdaExecution-FOO12345678',
              },
            },
          },
        },
      },
    };
    serverless.service.functions.First = {};
    serverless.service.functions.Second = {};
    serverless.service.functions.Third = {};
    awsCompileApigEvents = new AwsCompileApigEvents(serverless, options);
    awsCompileApigEvents.validated = {};
    awsCompileApigEvents.apiGatewayMethodLogicalIds = [];
    awsCompileApigEvents.apiGatewayRestApiLogicalId = 'ApiGatewayRestApi';
    awsCompileApigEvents.apiGatewayResources = {
      'users/create': {
        name: 'UsersCreate',
        resourceLogicalId: 'ApiGatewayResourceUsersCreate',
      },

      'users/list': {
        name: 'UsersList',
        resourceLogicalId: 'ApiGatewayResourceUsersList',
      },
      'users/update': {
        name: 'UsersUpdate',
        resourceLogicalId: 'ApiGatewayResourceUsersUpdate',
      },
      'users/delete': {
        name: 'UsersDelete',
        resourceLogicalId: 'ApiGatewayResourceUsersDelete',
      },
    };
  });

  it('should have request validators/models defined when they are set', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'AWS',
          request: { schema: { 'application/json': { foo: 'bar' } } },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePostValidator
      ).to.deep.equal({
        Type: 'AWS::ApiGateway::RequestValidator',
        Properties: {
          RestApiId: { Ref: 'ApiGatewayRestApi' },
          ValidateRequestBody: true,
          ValidateRequestParameters: true,
        },
      });
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePostApplicationJsonModel
      ).to.deep.equal({
        Type: 'AWS::ApiGateway::Model',
        Properties: {
          RestApiId: { Ref: 'ApiGatewayRestApi' },
          ContentType: 'application/json',
          Schema: { foo: 'bar' },
        },
      });
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.RequestModels
      ).to.deep.equal({
        'application/json': { Ref: 'ApiGatewayMethodUsersCreatePostApplicationJsonModel' },
      });
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.RequestValidatorId
      ).to.deep.equal({ Ref: 'ApiGatewayMethodUsersCreatePostValidator' });
    });
  });

  it('should support multiple request schemas', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'AWS',
          request: { schema: { 'application/json': { foo: 'bar' }, 'text/plain': 'foo' } },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePostValidator
      ).to.deep.equal({
        Type: 'AWS::ApiGateway::RequestValidator',
        Properties: {
          RestApiId: { Ref: 'ApiGatewayRestApi' },
8:describe('#compileMethods()', () => {
63:  it('should have request validators/models defined when they are set', () => {
111:  it('should support multiple request schemas', () => {
160:  it('should have request parameters defined when they are set', () => {
220:  it('should not have integration RequestParameters when no request parameters are set', () => {
239:  it('should create method resources when http events given', () => {
268:  it('should support AWS integration type', () => {
308:  it('should support AWS_PROXY integration type', () => {
327:  it('should support HTTP integration type', () => {
380:  it('should support HTTP integration type with custom request options', () => {
411:  it('should support HTTP_PROXY integration type', () => {
461:  it('should support MOCK integration type', () => {
480:  it('should add request parameter when async config is used', () => {
501:  it('should add request parameter when integration type is AWS_PROXY and async', () => {
523:  it('should set authorizer config for AWS_IAM', () => {
544:  it('should set custom authorizer config with authorizerId', () => {
570:  it('should set authorizer config if given as ARN string', () => {
597:  it('should set authorizer config for a cognito user pool when given authorizer arn', () => {
639:  it('should set authorizer config for a cognito user pool when given authorizerId Ref', () => {
682:  it('should not scopes for a cognito user pool when given empty scopes array', () => {
708:  it('should set claims for a cognito user pool', () => {
738:  it('should set multiple claims for a cognito user pool', () => {
769:  it('should properly set claims for custom properties inside the cognito user pool', () => {
800:  it('should replace the extra claims in the template if there are none', () => {
826:  it('should not create method resources when http events are not given', () => {
836:  it('should update the method logical ids array', () => {
862:  it('should set api key as required if private endpoint', () => {
881:  it('should set api key as not required if private property is not specified', () => {
899:  it('should set the correct lambdaUri', () => {
954:  it('Should point target alias if set', () => {
990:  it('should add CORS origins to method only when CORS is enabled', () => {
1066:  describe('when dealing with request configuration', () => {
1067:    it('should setup a default "application/json" template', () => {
1095:    it('should setup a default "application/x-www-form-urlencoded" template', () => {
1123:    it('should use defined pass-through behavior', () => {
1152:    it('should use defined content-handling behavior', () => {
1181:    it('should set custom request templates', () => {
1218:    it('should be possible to overwrite default request templates', () => {
1252:  describe('when dealing with response configuration', () => {
1253:    it('should set the custom headers', () => {
1289:    it('should set the custom template', () => {
1318:  it('should add method responses for different status codes', () => {
1351:  it('should add integration responses for different status codes', () => {
1396:  it('should add fall back headers and template to statusCodes', () => {
1432:  it('should add custom response codes', () => {
1487:  it('should add multiple response templates for a custom response codes', () => {
1557:  it('should use defined content-handling behavior', () => {
1585:  it('should handle root resource methods', () => {
848-          method: 'get',
849-          path: 'users/list',
850-        },
851-      },
852-    ];
853-    return awsCompileApigEvents.compileMethods().then(() => {
854-      expect(awsCompileApigEvents.apiGatewayMethodLogicalIds.length).to.equal(2);
855-      expect(awsCompileApigEvents.apiGatewayMethodLogicalIds).to.deep.equal([
856-        'ApiGatewayMethodUsersCreatePost',
857-        'ApiGatewayMethodUsersListGet',
858-      ]);
859-    });
860-  });
861-
862-  it('should set api key as required if private endpoint', () => {
863-    awsCompileApigEvents.validated.events = [
864-      {
865-        functionName: 'First',
866-        http: {
867-          path: 'users/create',
868-          method: 'post',
869-          private: true,
870-        },
871-      },
872-    ];
873-    return awsCompileApigEvents.compileMethods().then(() => {
874-      expect(
875-        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
876:          .ApiGatewayMethodUsersCreatePost.Properties.ApiKeyRequired
877-      ).to.equal(true);
878-    });
879-  });
880-
881-  it('should set api key as not required if private property is not specified', () => {
882-    awsCompileApigEvents.validated.events = [
883-      {
884-        functionName: 'First',
885-        http: {
886-          path: 'users/create',
887-          method: 'post',
888-        },
889-      },
890-    ];
891-    return awsCompileApigEvents.compileMethods().then(() => {
892-      expect(
893-        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
894:          .ApiGatewayMethodUsersCreatePost.Properties.ApiKeyRequired
895-      ).to.equal(false);
896-    });
897-  });
898-
899-  it('should set the correct lambdaUri', () => {
3a6865db7 refactor(AWS Lambda): Generalize target alias resolution
2995f8fef fix(AWS APIGW): Fix handling of provisionedConcurrency: 0 setting
38f6ac125 fix(AWS APIGW): Ensure to point provisioned version
6af76ed23 refactor(AWS APIGW): Convert trailing arguments into options
e8b22d8a9 Make authorizer type check from #6150 case insensitive
08f55eb32 Add support for contentHandling - Fixes gh-6949
68a30818f Test multiple schema support
9fc08c449 #6162: Support multiple schemas, don't overwrite RequestModels for each
3a6865db7 refactor(AWS Lambda): Generalize target alias resolution

 .../aws/package/compile/events/apiGateway/lib/method/index.js    | 9 +++------
 1 file changed, 3 insertions(+), 6 deletions(-)
2995f8fef fix(AWS APIGW): Fix handling of provisionedConcurrency: 0 setting

 .../package/compile/events/apiGateway/lib/method/index.js    | 12 ++++++------
 1 file changed, 6 insertions(+), 6 deletions(-)
38f6ac125 fix(AWS APIGW): Ensure to point provisioned version

 .../compile/events/apiGateway/lib/method/index.js  | 22 +++++++++++++++++++---
 1 file changed, 19 insertions(+), 3 deletions(-)
6af76ed23 refactor(AWS APIGW): Convert trailing arguments into options

 lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
9fc08c449 #6162: Support multiple schemas, don't overwrite RequestModels for each

 lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)

~~~

#### 4. bash

~~~
sed -n 1,110p docs/providers/aws/events/apigateway.md; echo =======; sed -n 565,660p docs/providers/aws/events/apigateway.md; echo ======; sed -n 245,300p docs/providers/aws/guide/serverless.yml.md; cat lib/plugins/aws/package/compile/events/apiGateway/lib/cors.js | sed -n 1,110p; git log --oneline -5 -- docs/providers/aws/events/apigateway.md
~~~

**Result 4**

~~~
exit code 0, 0.2s
<!--
title: Serverless Framework - AWS Lambda Events - API Gateway
menuText: API Gateway
menuOrder: 1
description: Setting up AWS API Gateway Events with AWS Lambda via the Serverless Framework
layout: Doc
-->

<!-- DOCS-SITE-LINK:START automatically generated  -->

### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/apigateway)

<!-- DOCS-SITE-LINK:END -->

# API Gateway

- [API Gateway](#api-gateway)
  - [Lambda Proxy Integration](#lambda-proxy-integration)
    - [Simple HTTP Endpoint](#simple-http-endpoint)
    - [Example "LAMBDA-PROXY" event (default)](#example-lambda-proxy-event-default)
    - [HTTP Endpoint with Extended Options](#http-endpoint-with-extended-options)
    - [Enabling CORS](#enabling-cors)
    - [HTTP Endpoints with `AWS_IAM` Authorizers](#http-endpoints-with-aws_iam-authorizers)
    - [HTTP Endpoints with Custom Authorizers](#http-endpoints-with-custom-authorizers)
    - [Catching Exceptions In Your Lambda Function](#catching-exceptions-in-your-lambda-function)
    - [Setting API keys for your Rest API](#setting-api-keys-for-your-rest-api)
    - [Configuring endpoint types](#configuring-endpoint-types)
    - [Request Parameters](#request-parameters)
    - [Request Schema Validators](#request-schema-validators)
    - [Setting source of API key for metering requests](#setting-source-of-api-key-for-metering-requests)
  - [Lambda Integration](#lambda-integration)
    - [Example "LAMBDA" event (before customization)](#example-lambda-event-before-customization)
    - [Request templates](#request-templates)
      - [Default Request Templates](#default-request-templates)
      - [Custom Request Templates](#custom-request-templates)
      - [Pass Through Behavior](#pass-through-behavior)
    - [Responses](#responses)
      - [Custom Response Headers](#custom-response-headers)
      - [Custom Response Templates](#custom-response-templates)
    - [Status Codes](#status-codes)
      - [Available Status Codes](#available-status-codes)
      - [Using Status Codes](#using-status-codes)
      - [Custom Status Codes](#custom-status-codes)
  - [Setting an HTTP Proxy on API Gateway](#setting-an-http-proxy-on-api-gateway)
  - [Accessing private resources using VPC Link](#accessing-private-resources-using-vpc-link)
  - [Mock Integration](#mock-integration)
  - [Share API Gateway and API Resources](#share-api-gateway-and-api-resources)
    - [Easiest and CI/CD friendly example of using shared API Gateway and API Resources.](#easiest-and-cicd-friendly-example-of-using-shared-api-gateway-and-api-resources)
    - [Manually Configuring shared API Gateway](#manually-configuring-shared-api-gateway)
      - [Note while using authorizers with shared API Gateway](#note-while-using-authorizers-with-shared-api-gateway)
  - [Share Authorizer](#share-authorizer)
  - [Resource Policy](#resource-policy)
  - [Compression](#compression)
  - [Binary Media Types](#binary-media-types)
  - [AWS X-Ray Tracing](#aws-x-ray-tracing)
  - [Tags / Stack Tags](#tags--stack-tags)
  - [Logs](#logs)

_Are you looking for tutorials on using API Gateway? Check out the following resources:_

> - [Add a custom domain for your API Gateway](https://serverless.com/blog/serverless-api-gateway-domain/)
> - [Deploy multiple micro-services under the same domain](https://serverless.com/blog/api-gateway-multiple-services/)
> - [Create a Node REST API with Express.js](https://serverless.com/blog/serverless-express-rest-api/)
> - [Make a Serverless GraphQL API](https://serverless.com/blog/make-serverless-graphql-api-using-lambda-dynamodb/)

To create HTTP endpoints as Event sources for your AWS Lambda Functions, use the Serverless Framework's easy AWS API Gateway Events syntax.

There are five ways you can configure your HTTP endpoints to integrate with your AWS Lambda Functions:

- `lambda-proxy` / `aws-proxy` / `aws_proxy` (Recommended)
- `lambda` / `aws`
- `http`
- `http-proxy` / `http_proxy`
- `mock`

**The Framework uses the `lambda-proxy` method (i.e., everything is passed into your Lambda) by default unless another method is supplied by the user**

The difference between these is `lambda-proxy` (alternative writing styles are `aws-proxy` and `aws_proxy` for compatibility with the standard AWS integration type naming) automatically passes the content of the HTTP request into your AWS Lambda function (headers, body, etc.) and allows you to configure your response (headers, status code, body) in the code of your AWS Lambda Function. Whereas, the `lambda` method makes you explicitly define headers, status codes, and more in the configuration of each API Gateway Endpoint (not in code). We highly recommend using the `lambda-proxy` method if it supports your use-case, since the `lambda` method is highly tedious.

Use `http` for integrating with an HTTP back end, `http-proxy` for integrating with the HTTP proxy integration or `mock` for testing without actually invoking the back end.

## Lambda Proxy Integration

### Simple HTTP Endpoint

This setup specifies that the `hello` function should be run when someone accesses the API gateway at `hello` via
a `GET` request.

Here's an example:

```yml
# serverless.yml

functions:
  index:
    handler: handler.hello
    events:
      - http: GET hello
```

```javascript
// handler.js

'use strict';

module.exports.hello = function(event, context, callback) {
  console.log(event); // Contains incoming request data (e.g., query params, headers and more)

  const response = {
    statusCode: 200,
 =======
```yml
service: my-service
provider:
  name: aws
  apiKeys:
    - myFirstKey
    - ${opt:stage}-myFirstKey
    - ${env:MY_API_KEY} # you can hide it in a serverless variable
    - name: myThirdKey
      value: myThirdKeyValue
    - value: myFourthKeyValue # let cloudformation name the key (recommended when setting api key value)
      description: Api key description # Optional
  usagePlan:
    quota:
      limit: 5000
      offset: 2

...[115 characters omitted]...
 http:
          path: user/create
          method: get
          private: true
```

Please note that those are the API keys names, not the actual values. Once you deploy your service, the value of those API keys will be auto generated by AWS and printed on the screen for you to use. The values can be concealed from the output with the `--conceal` deploy option.

Clients connecting to this Rest API will then need to set any of these API keys values in the `x-api-key` header of their request. This is only necessary for functions where the `private` property is set to true.

You can also setup multiple usage plans for your API. In this case you need to map your usage plans to your api keys. Here's an example how this might look like:

```yml
service: my-service
provider:
  name: aws
  apiKeys:
    - free:
        - myFreeKey
        - ${opt:stage}-myFreeKey
    - paid:
        - myPaidKey
        - ${opt:stage}-myPaidKey
  usagePlan:
    - free:
        quota:
          limit: 5000
          offset: 2
          period: MONTH
        throttle:
          burstLimit: 200
          rateLimit: 100
    - paid:
        quota:
          limit: 50000
          offset: 1
          period: MONTH
        throttle:
          burstLimit: 2000
          rateLimit: 1000
functions:
  hello:
    events:
      - http:
          path: user/create
          method: get
          private: true
```

### Configuring endpoint types

API Gateway [supports regional endpoints](https://aws.amazon.com/about-aws/whats-new/2017/11/amazon-api-gateway-supports-regional-api-endpoints/) for associating your API Gateway REST APIs with a particular region. This can reduce latency if your requests originate from the same region as your REST API and can be helpful in building multi-region applications.

By default, the Serverless Framework deploys your REST API using the EDGE endpoint configuration. If you would like to use the REGIONAL or PRIVATE configuration, set the `endpointType` parameter in your `provider` block.

Here's an example configuration for setting the endpoint configuration for your service Rest API:

```yml
service: my-service
provider:
  name: aws
  endpointType: REGIONAL
functions:
  hello:
    events:
      - http:
          path: user/create
          method: get
```

API Gateway also supports the association of VPC endpoints if you have an API Gateway REST API using the PRIVATE endpoint configuration. This feature simplifies the invocation of a private API through the generation of the following AWS Route 53 alias:

```
======
        - .git/**
        - .travis.yml
      artifact: path/to/my-artifact.zip # Own package that should be use for this specific function. You must provide this file.
      individually: true # Enables individual packaging for specific function. If true you must provide package for each function. Defaults to false
    layers: # An optional list Lambda Layers to use
      - arn:aws:lambda:region:XXXXXX:layer:LayerName:Y # Layer Version ARN
    tracing: Active # optional, can be 'Active' or 'PassThrough' (overwrites the one defined on the provider level)
    condition: SomeCondition # optional, adds 'Condition' clause
    dependsOn: # optional, appends these additional resources to the 'DependsOn' list
      - MyThing
      - MyOtherThing
    destinations: # optional, destinations for async invocations
      onSuccess: functionName # function name or ARN of a target (externally managed lambda, EventBridge event bus, SQS queue or SNS topic)
      onFailure: xxx:xxx:target # function name or ARN of a target (externally managed lambda, EventBridge event bus, SQS queue or SNS topic)
    events: # The Events that trigger this Function
      - http: # This creates an API Gateway HTTP endpoint which can be used to trigger this function.  Learn more in "events/apigateway"
          path: users/create # Path for this endpoint
          method: get # HTTP method for this endpoint
          cors: true # Turn on CORS for this endpoint, but don't forget to return the right header in your response
          private: true # Requires clients to add API keys values in the `x-api-key` header of their request
          authorizer: # An AWS API Gateway custom authorizer function
            name: authorizerFunc # The name of the authorizer function (must be in this service)
            arn: xxx:xxx:Lambda-Name # Can be used instead of name to reference a function outside of service
            resultTtlInSeconds: 0
            identitySource: method.request.header.Authorization
            identityValidationExpression: someRegex
            type: token # token or request. Determines input to the authorizer function, called with the auth token or the entire request event. Defaults to token
      - httpApi: # HTTP API endpoint
          method: GET
          path: /some-get-path/{param}
          authorizer: # Optional
            name: someJwtAuthorizer # References by name authorizer defined in provider.httpApi.authorizers section
            scopes: # Optional
              - user.id
              - user.email
      - websocket:
          route: $connect
          routeResponseSelectionExpression: $default # optional, setting this enables callbacks on websocket requests for two-way communication
          authorizer:
            # name: auth    NOTE: you can either use "name" or arn" properties
            arn: arn:aws:lambda:us-east-1:1234567890:function:auth
            identitySource:
              - 'route.request.header.Auth'
              - 'route.request.querystring.Auth'
      - s3:
          bucket: photos
          event: s3:ObjectCreated:*
          rules:
            - prefix: uploads/
            - suffix: .jpg
          existing: true # optional, if you're using an existing Bucket
      - schedule:
          name: my scheduled event
          description: a description of my scheduled event's purpose
          rate: rate(10 minutes)
          enabled: false
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  compileCors() {
    _.forEach(this.validated.corsPreflight, (config, path) => {
      const resourceName = this.getResourceName(path);
      const resourceRef = this.getResourceId(path);
      const corsMethodLogicalId = this.provider.naming.getMethodLogicalId(resourceName, 'options');

      let origin = config.origin;
      let origins = config.origins && Array.isArray(config.origins) ? config.origins : undefined;

      if (origin && origin.indexOf(',') !== -1) {
        origins = origin.split(',').map(a => a.trim());
      }

      if (!_.isEmpty(origins)) {
        origin = origins[0];
      }

      if (!origin) {
        const errorMessage = 'must specify either origin or origins';
        throw new this.serverless.classes.Error(errorMessage);
      }

      const preflightHeaders = {
        'Access-Control-Allow-Origin': `'${origin}'`,
        'Access-Control-Allow-Headers': `'${config.headers.join(',')}'`,
        'Access-Control-Allow-Methods': `'${config.methods.join(',')}'`,
      };

      // Only set Access-Control-Allow-Credentials when explicitly allowed (omit if false)
      if (config.allowCredentials) {
        preflightHeaders['Access-Control-Allow-Credentials'] = `'${config.allowCredentials}'`;
      }

      // Enable CORS Max Age usage if set
      if (_.has(config, 'maxAge')) {
        if (_.isInteger(config.maxAge) && config.maxAge > 0) {
          preflightHeaders['Access-Control-Max-Age'] = `'${config.maxAge}'`;
        } else {
          const errorMessage = 'maxAge should be an integer over 0';
          throw new this.serverless.classes.Error(errorMessage);
        }
      }

      // Allow Cache-Control header if set
      if (_.has(config, 'cacheControl')) {
        preflightHeaders['Cache-Control'] = `'${config.cacheControl}'`;
      }

      if (_.includes(config.methods, 'ANY')) {
        preflightHeaders['Access-Control-Allow-Methods'] = preflightHeaders[
          'Access-Control-Allow-Methods'
        ].replace('ANY', 'DELETE,GET,HEAD,PATCH,POST,PUT');
      }

      this.apiGatewayMethodLogicalIds.push(corsMethodLogicalId);

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [corsMethodLogicalId]: {
          Type: 'AWS::ApiGateway::Method',
          Properties: {
            AuthorizationType: 'NONE',
            HttpMethod: 'OPTIONS',
            MethodResponses: this.generateCorsMethodResponses(preflightHeaders),
            RequestParameters: {},
            Integration: {
              Type: 'MOCK',
              RequestTemplates: {
                'application/json': '{statusCode:200}',
              },
              ContentHandling: 'CONVERT_TO_TEXT',
              IntegrationResponses: this.generateCorsIntegrationResponses(
                preflightHeaders,
                origins
              ),
            },
            ResourceId: resourceRef,
            RestApiId: this.provider.getApiGatewayRestApiId(),
          },
        },
      });
    });

    return BbPromise.resolve();
  },

  generateCorsMethodResponses(preflightHeaders) {
    const methodResponseHeaders = {};

    _.forEach(preflightHeaders, (value, header) => {
      methodResponseHeaders[`method.response.header.${header}`] = true;
    });

    return [
      {
        StatusCode: '200',
        ResponseParameters: methodResponseHeaders,
        ResponseModels: {},
      },
    ];
  },

  generateCorsIntegrationResponses(preflightHeaders, origins) {
    const responseParameters = _.mapKeys(
      preflightHeaders,
19012a906 feat(AWS APIGW): Support association of VPC endpoint ids (#7382)
9b701a405 feat(AWS APIGW): Support `logs.restApi.roleManagedExternally`  (#7333)
7abb23edc feat: Support `managedExternally` option for authorizers (#7327)
3399c9651 docs: Fix TOC link to "Request Schema Validators" (#7326)
02704d883 docs(AWS APIGW): Add link to API Gateway JSON Schema requirements (#7179)

~~~

**Assistant**

~~~
Now the tests, before touching the source.
~~~

#### 5. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js",
 "old": "  it('should set the correct lambdaUri', () => {",
 "new": "  it('should set operation name if operationName is specified', () => {\n    awsCompileApigEvents.validated.events = [\n      {\n        functionName: 'First',\n        http: {\n          path: 'users/create',\n          method: 'post',\n          operationName: 'CreateUser',\n        },\n      },\n    ];\n    return awsCompileApigEvents.compileMethods().then(() => {\n      expect(\n        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources\n          .ApiGatewayMethodUsersCreatePost.Properties.OperationName\n      ).to.equal('CreateUser');\n    });\n  });\n\n  ['AWS', 'AWS_PROXY', 'HTTP', 'HTTP_PROXY', 'MOCK'].forEach(integration => {\n    it(`should set operation name with ${integration} integration type`, () => {\n      awsCompileApigEvents.validated.events = [\n        {\n          functionName: 'First',\n          http: {\n            path: 'users/create',\n            method: 'post',\n            operationName: 'CreateUser',\n            integration,\n            request: { uri: 'https://example.com' },\n          },\n        },\n      ];\n      return awsCompileApigEvents.compileMethods().then(() => {\n        expect(\n          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources\n            .ApiGatewayMethodUsersCreatePost.Properties.OperationName\n        ).to.equal('CreateUser');\n      });\n    });\n  });\n\n  it('should set operation name only on the methods which specify it', () => {\n    awsCompileApigEvents.validated.events = [\n      {\n        functionName: 'First',\n        http: { path: 'users/create', method: 'post', operationName: 'CreateUser' },\n      },\n      {\n        functionName: 'Second',\n        http: { path: 'users/list', method: 'get' },\n      },\n    ];\n    return awsCompileApigEvents.compileMethods().then(() => {\n      const resources =\n        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources;\n      expect(resources.ApiGatewayMethodUsersCreatePost.Properties.OperationName).to.equal(\n        'CreateUser'\n      );\n      expect(resources.ApiGatewayMethodUsersListGet.Properties).to.not.have.property(\n        'OperationName'\n      );\n    });\n  });\n\n  it('should set the correct lambdaUri', () => {"
}
~~~

**Result 5**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
npx mocha lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js 2>&1 | grep -A60 passing | head -40
~~~

#### 7. bash

~~~
sed -n 540,564p docs/providers/aws/events/apigateway.md; grep -n "^### \|^## " docs/providers/aws/events/apigateway.md; grep -n "Setting source of API key" -A45 docs/providers/aws/events/apigateway.md | tail -45
~~~

**Result 6**

~~~
exit code 0, 2.3s
  45 passing (197ms)
  7 failing

  1) #compileMethods()
       should set operation name if operationName is specified:
     AssertionError: expected undefined to equal 'CreateUser'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:914:12
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:641:10)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:97:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  2) #compileMethods()
       should set operation name with AWS integration type:
     AssertionError: expected undefined to equal 'CreateUser'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:936:14
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:641:10)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:97:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  3) #compileMethods()
       should set operation name with AWS_PROXY integration type:
     AssertionError: expected undefined to equal 'CreateUser'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:936:14
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromiseCtx (node_modules/bluebird/js/release/promise.js:641:10)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:97:12)

~~~

**Result 7**

~~~
exit code 0, 0.1s
      - http:
          path: posts/create
          method: post
          async: true # default is false
```

### Catching Exceptions In Your Lambda Function

In case an exception is thrown in your lambda function AWS will send an error message with `Process exited before completing request`. This will be caught by the regular expression for the 500 HTTP status and the 500 status will be returned.

### Setting API keys for your Rest API

You can specify a list of API keys to be used by your service Rest API by adding an `apiKeys` array property to the
`provider` object in `serverless.yml`. You'll also need to explicitly specify which endpoints are `private` and require
one of the api keys to be included in the request by adding a `private` boolean property to the `http` event object you
want to set as private. API Keys are created globally, so if you want to deploy your service to different stages make sure
your API key contains a stage variable as defined below. When using API keys, you can optionally define usage plan quota
and throttle, using `usagePlan` object.

When setting the value, you need to be aware that changing value will require replacement and CloudFormation doesn't allow
two API keys with the same name. It means that you need to change the name also when changing the value. If you don't care
about the name of the key, it is recommended only to set the value and let CloudFormation name the key.

Here's an example configuration for setting API keys for your service Rest API:

11:### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/apigateway)
82:## Lambda Proxy Integration
84:### Simple HTTP Endpoint
127:### Example "LAMBDA-PROXY" event (default)
190:### HTTP Endpoint with Extended Options
206:### Enabling CORS
350:### HTTP Endpoints with `AWS_IAM` Authorizers
379:### HTTP Endpoints with Custom Authorizers
531:### Using asynchronous integration
546:### Catching Exceptions In Your Lambda Function
550:### Setting API keys for your Rest API
637:### Configuring endpoint types
676:### Request Parameters
714:### Request Schema Validators
756:### Setting source of API key for metering requests
790:## Lambda Integration
794:### Example "LAMBDA" event (before customization)
849:### Request templates
949:### Responses
999:### Status Codes
1096:## Setting an HTTP Proxy on API Gateway
1142:## Accessing private resources using VPC Link
1161:## Mock Integration
1185:## Share API Gateway and API Resources
1301:### Easiest and CI/CD friendly example of using shared API Gateway and API Resources.
1387:### Manually Configuring shared API Gateway
1444:## Share Authorizer
1491:## Resource Policy
1512:## Compression
1523:## Binary Media Types
1554:## AWS X-Ray Tracing
1567:## Tags / Stack Tags
1582:## Logs
757-
758-API Gateway provide a feature for metering your API's requests and you can choice [the source of key](https://docs.aws.amazon.com/apigateway/api-reference/resource/rest-api/#apiKeySource) which is used for metering. If you want to acquire that key from the request's X-API-Key header, set option like this:
759-
760-```yml
761-service: my-service
762-provider:
763-  name: aws
764-  apiGateway:
765-    apiKeySourceType: HEADER
766-functions:
767-  hello:
768-    events:
769-      - http:
770-          path: hello
771-          method: get
772-```
773-
774-Another option is AUTHORIZER. If you set this, API Gateway will acquire that key from UsageIdentifierKey which is provided by custom authorizer.
775-
776-```yml
777-service: my-service
778-provider:
779-  name: aws
780-  apiGateway:
781-    apiKeySourceType: AUTHORIZER
782-functions:
783-  hello:
784-    events:
785-      - http:
786-          path: hello
787-          method: get
788-```
789-
790-## Lambda Integration
791-
792-This method is more complicated and involves a lot more configuration of the `http` event syntax.
793-
794-### Example "LAMBDA" event (before customization)
795-
796-**Refer to this only if you're using the non-default `LAMBDA` integration method**
797-
798-```json
799-{
800-  "body": {},
801-  "method": "GET",

~~~

**Assistant**

~~~
All 7 fail for the issue's reason. Next come the fix and the docs.
~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js",
 "old": "        template.Properties.ApiKeyRequired = false;\n      }\n",
 "new": "        template.Properties.ApiKeyRequired = false;\n      }\n\n      if (event.http.operationName) {\n        template.Properties.OperationName = event.http.operationName;\n      }\n"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "docs/providers/aws/events/apigateway.md",
 "old": "## Lambda Integration\n\nThis method",
 "new": "### Setting an operation name\n\nYou can set the [`OperationName`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-apigateway-method.html#cfn-apigateway-method-operationname) of an API Gateway method with the `operationName` property. When the API is exported to Swagger / OpenAPI, AWS maps it to the `operationId` field, which client generators use to name the generated functions. It is supported with all integration types.\n\n```yml\nfunctions:\n  create:\n    handler: integrations.create\n    events:\n      - http:\n          path: integrations\n          method: post\n          operationName: CreateIntegration\n```\n\n## Lambda Integration\n\nThis method"
}
~~~

**Result 9**

~~~
Edited docs/providers/aws/events/apigateway.md (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/providers/aws/events/apigateway.md",
 "old": "(#setting-source-of-api-key-for-metering-requests)\n",
 "new": "(#setting-source-of-api-key-for-metering-requests)\n    - [Setting an operation name](#setting-an-operation-name)\n"
}
~~~

**Result 10**

~~~
Edited docs/providers/aws/events/apigateway.md (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "docs/providers/aws/guide/serverless.yml.md",
 "old": "header of their request\n          authorizer: # An AWS",
 "new": "header of their request\n          operationName: CreateUser # Optional, sets the OperationName of the API Gateway method (exported to Swagger / OpenAPI as operationId)\n          authorizer: # An AWS"
}
~~~

**Result 11**

~~~
Edited docs/providers/aws/guide/serverless.yml.md (1 replacement(s)).
~~~

#### 12. bash

~~~
npx mocha "lib/plugins/aws/package/compile/events/**/*.test.js" 2>&1 | grep -A40 passing | head -40; npx eslint lib/plugins/aws/package/compile/events/apiGateway/lib/method; npx prettier -c docs/providers/aws/events/apigateway.md docs/providers/aws/guide/serverless.yml.md "lib/plugins/aws/package/compile/events/apiGateway/lib/method/*.js"; git diff --stat
mkdir -p /tmp/svc && cd /tmp/svc && printf 'service: svc\nprovider:\n  name: aws\n  runtime: nodejs12.x\nfunctions:\n  create:\n    handler: h.create\n    events:\n      - http:\n          path: /integrations/\n          method: post\n          cors: true\n          operationName: CreateIntegration\n' > serverless.yml && echo 'exports.create=1' > h.js && SLS_TRACKING_DISABLED=1 AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=y timeout 60 node /testbed/bin/serverless.js package 2>&1 | tail -15; grep -rn -B8 -A2 OperationName .serverless/*update*.json
~~~

**Result 12**

~~~
exit code 0, 11.0s
  608 passing (2s)
  5 pending

Checking formatting...
All matched files use Prettier code style!
 Dockerfile                                         | 17 ++----
 docs/providers/aws/events/apigateway.md            | 16 ++++++
 docs/providers/aws/guide/serverless.yml.md         |  1 +
 .../compile/events/apiGateway/lib/method/index.js  |  4 ++
 .../events/apiGateway/lib/method/index.test.js     | 65 ++++++++++++++++++++++
 5 files changed, 90 insertions(+), 13 deletions(-)
(node:371) NOTE: The AWS SDK for JavaScript (v2) is in maintenance mode.
 SDK releases are limited to address critical bug fixes and security issues only.

Please migrate your code to use AWS SDK for JavaScript (v3).
For more information, check the blog post at https://a.co/cUPnyil
(Use `node --trace-warnings ...` to show where the warning was created)
Serverless: Packaging service...
Serverless: Excluding development dependencies...
252-        "RequestParameters": {},
253-        "ResourceId": {
254-          "Ref": "ApiGatewayResourceIntegrations"
255-        },
256-        "RestApiId": {
257-          "Ref": "ApiGatewayRestApi"
258-        },
259-        "ApiKeyRequired": false,
260:        "OperationName": "CreateIntegration",
261-        "AuthorizationType": "NONE",
262-        "Integration": {

~~~

**Assistant**

~~~
You can now set `operationName` on an `http` event, and it ends up as `OperationName` on the generated `AWS::ApiGateway::Method`. I packaged a small service with the issue's path, method and `operationName` (plus CORS turned on), and the generated CloudFormation contained `"OperationName": "CreateIntegration"`. I haven't deployed it to AWS or run a Swagger export.

- **Fix:** the change is in `apiGateway/lib/method/index.js` and works for all integration types (`lambda`, `lambda-proxy`, `http`, `http-proxy`, `mock`). If `operationName` is missing or empty, the property is left out, so existing templates don't change. The automatically created CORS `OPTIONS` methods don't get the name, which avoids duplicate operation IDs in the exported Swagger.
- **Docs:** I added a "Setting an operation name" section to `events/apigateway.md`, and the option to the reference in `guide/serverless.yml.md`.
- **Tests:** new cases in `method/index.test.js` cover the basic setting, each integration type, and a method without the option. They failed before the fix. All AWS event tests now pass, and lint and formatting checks are clean; I didn't run the full test suite.

I kept to REST API methods, as the issue asks, so `httpApi` and `websocket` events don't support `operationName`. The `documentation:` block in the issue's example isn't part of this change either. `Dockerfile` already had uncommitted changes when I started, and I left it alone.
~~~

Session completed.
