# serverless__serverless-6987

Local evaluation result: unresolved.

Submitted patch SHA-256: `d7ff08ffcf253f8bfef6999f01861dda7b44a8b4599c9225b9d5686e92d04ecc`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; grep -rn -i "binaryMediaTypes\|contentHandling\|CONVERT_TO" lib docs --include=*.js --include=*.md | head -60; ls lib/plugins/aws/package/compile/events/apiGateway/lib lib/plugins/aws/package/compile/events/apiGateway/lib/method; grep -n '"scripts"' -A25 package.json
~~~

**Result 1**

~~~
exit code 0, 0.2s
05eec837e Merge pull request #6985 from serverless/release
553a59b9a Release v1.58.0
d0cabef75 Bump dependencies
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.test.js:47:          BinaryMediaTypes: undefined,
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.test.js:78:          BinaryMediaTypes: undefined,
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.test.js:117:      binaryMediaTypes: ['*/*'],
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.test.js:126:          BinaryMediaTypes: ['*/*'],
lib/plugins/aws/package/compile/events/apiGateway/lib/cors.js:72:              ContentHandling: 'CONVERT_TO_TEXT',
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.js:18:    let BinaryMediaTypes;
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.js:19:    if (apiGateway.binaryMediaTypes) {
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.js:20:      BinaryMediaTypes = apiGateway.binaryMediaTypes;
lib/plugins/aws/package/compile/events/apiGateway/lib/restApi.js:45:          BinaryMediaTypes,
docs/providers/aws/guide/serverless.yml.md:75:    binaryMediaTypes: # Optional binary media types the API might return
docs/providers/aws/events/apigateway.md:1486:Configuring API Gateway to return binary media can be done via the `binaryMediaTypes` config:
docs/providers/aws/events/apigateway.md:1491:    binaryMediaTypes:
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
53:  "scripts": {
54-    "test": "mocha \"!(node_modules)/**/*.test.js\"",
55-    "test-ci": "npm run prettier-check-updated && npm run lint-updated && npm run test-isolated",
56-    "test-isolated": "mocha-isolated",
57-    "coverage": "nyc npm test",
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
76-    "lib/plugins/create/templates/**",
77-    "lib/plugins/aws/customResources/node_modules/**"
78-  ],

~~~

#### 2. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; cat method/integration.js method/index.js method/responses.js permissions.js restApi.js; git log --oneline -8 -- method/integration.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
'use strict';

const _ = require('lodash');

const DEFAULT_COMMON_TEMPLATE = `
  #define( $loop )
    {
    #foreach($key in $map.keySet())
        #set( $k = $util.escapeJavaScript($key) )
        #set( $v = $util.escapeJavaScript($map.get($key)).replaceAll("\\\\'", "'") )
        "$k":
          "$v"
          #if( $foreach.hasNext ) , #end
    #end
    }
  #end

  {
    "body": $body,
    "method": "$context.httpMethod",
    "principalId": "$context.authorizer.principalId",
    "stage": "$context.stage",

    "cognitoPoolClaims" : {
       extraCognitoPoolClaims
       "sub": "$context.authorizer.claims.sub"
    },

    #set( $map = $context.authorizer )
    "enhancedAuthContext": $loop,

    #set( $map = $input.params().header )
    "headers": $loop,

    #set( $map = $input.params().querystring )
    "query": $loop,

    #set( $map = $input.params().path )
    "path": $loop,

    #set( $map = $context.identity )
    "identity": $loop,

    #set( $map = $stageVariables )
    "stageVariables": $loop,

    "requestPath": "$context.resourcePath"
  }
`;

module.exports = {
  getMethodIntegration(http, lambdaLogicalId) {
    const type = http.integration || 'AWS_PROXY';
    const integration = {
      IntegrationHttpMethod: 'POST',
      Type: type,
    };

    // Valid integrations are:
    // * `HTTP` for integrating with an HTTP back end,
    // * `AWS` for any AWS service endpoints,
    // * `MOCK` for testing without actually invoking the back end,
    // * `HTTP_PROXY` for integrating with the HTTP proxy integration, or
    // * `AWS_PROXY` for integrating with the Lambda proxy integration type (the default)
    if (type === 'AWS' || type === 'AWS_PROXY') {
      _.assign(integration, {
        Uri: {
          'Fn::Join': [
            '',
            [
              'arn:',
              { Ref: 'AWS::Partition' },
              ':apigateway:',
              { Ref: 'AWS::Region' },
              ':lambda:path/2015-03-31/functions/',
              { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },
              '/invocations',
            ],
          ],
        },
      });
    } else if (type === 'HTTP' || type === 'HTTP_PROXY') {
      _.assign(integration, {
        Uri: http.request && http.request.uri,
        IntegrationHttpMethod: _.toUpper((http.request && http.request.method) || http.method),
      });
      if (http.connectionType) {
        _.assign(integration, {
          ConnectionType: http.connectionType,
          ConnectionId: http.connectionId,
        });
      }
    } else if (type === 'MOCK') {
      // nothing to do but kept here for reference
    }

    if (type === 'AWS' || type === 'HTTP' || type === 'MOCK') {
      _.assign(integration, {
        PassthroughBehavior: http.request && http.request.passThrough,
        RequestTemplates: this.getIntegrationRequestTemplates(http, type === 'AWS'),
        IntegrationResponses: this.getIntegrationResponses(http),
      });
    }
    if (
      ((type === 'AWS' || type === 'HTTP' || type === 'HTTP_PROXY') &&
        (http.request && !_.isEmpty(http.request.parameters))) ||
      http.async
    ) {
      _.assign(integration, {
        RequestParameters: this.getIntegrationRequestParameters(http),
      });
    }

    return {
      Properties: {
        Integration: integration,
      },
    };
  },

  getIntegrationResponses(http) {
    const integrationResponses = [];

    if (http.response) {
      const integrationResponseHeaders = [];

      if (http.cors) {
        // TODO remove once "origins" config is deprecated
        let origin = http.cors.origin;
        if (http.cors.origins && http.cors.origins.length) {
          origin = http.cors.origins.join(',');
        }

        _.merge(integrationResponseHeaders, {
          'Access-Control-Allow-Origin': `'${origin}'`,
        });
      }

      if (http.response.headers) {
        _.merge(integrationResponseHeaders, http.response.headers);
      }

      _.each(http.response.statusCodes, (config, statusCode) => {
        const responseParameters = _.mapKeys(
          integrationResponseHeaders,
          (value, header) => `method.response.header.${header}`
        );

        const integrationResponse = {
          StatusCode: parseInt(statusCode, 10),
          SelectionPattern: config.pattern || '',
          ResponseParameters: responseParameters,
          ResponseTemplates: {},
        };

        if (config.headers) {
          _.merge(
            integrationResponse.ResponseParameters,
            _.mapKeys(config.headers, (value, header) => `method.response.header.${header}`)
          );
        }

        if (http.response.template) {
          _.merge(integrationResponse.ResponseTemplates, {
            'application/json': http.response.template,
          });
        }

        if (config.template) {
          const template =
            typeof config.template === 'string'
              ? { 'application/json': config.template }
              : config.template;

          _.merge(integrationResponse.ResponseTemplates, template);
        }

        integrationResponses.push(integrationResponse);
      });
    }

    return integrationResponses;
  },

  getIntegrationRequestTemplates(http, useDefaults) {
    // default request templates
    const integrationRequestTemplates = {};

    // Only set defaults for AWS (lambda) integration
    if (useDefaults) {
      _.assign(integrationRequestTemplates, {
        'application/json': this.DEFAULT_JSON_REQUEST_TEMPLATE,
        'application/x-www-form-urlencoded': this.DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE,
      });
    }

    // set custom request templates if provided
    if (http.request && typeof http.request.template === 'object') {
      _.assign(integrationRequestTemplates, http.request.template);
    }

    return !_.isEmpty(integrationRequestTemplates) ? integrationRequestTemplates : undefined;
  },
  getIntegrationRequestParameters(http) {
    const parameters = {};
    if (http.request &&
...[3625 characters omitted]...
place('extraCognitoPoolClaims', claimsString);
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
'use strict';

const _ = require('lodash');

module.exports = {
  getMethodResponses(http) {
    const methodResponses = [];

    if (http.integration === 'AWS' || http.integration === 'HTTP' || http.integration === 'MOCK') {
      if (http.response) {
        const methodResponseHeaders = [];

        if (http.cors) {
          // TODO remove once "origins" config is deprecated
          let origin = http.cors.origin;
          if (http.cors.origins && http.cors.origins.length) {
            origin = http.cors.origins.join(',');
          }

          _.merge(methodResponseHeaders, {
            'Access-Control-Allow-Origin': `'${origin}'`,
          });
        }

        if (http.response.headers) {
          _.merge(methodResponseHeaders, http.response.headers);
        }

        _.each(http.response.statusCodes, (config, statusCode) => {
          const methodResponse = {
            ResponseParameters: {},
            ResponseModels: {},
            StatusCode: parseInt(statusCode, 10),
          };

          _.merge(
            methodResponse.ResponseParameters,
            this.getMethodResponseHeaders(methodResponseHeaders)
          );

          if (config.headers) {
            _.merge(
              methodResponse.ResponseParameters,
              this.getMethodResponseHeaders(config.headers)
            );
          }

          methodResponses.push(methodResponse);
        });
      }
    }

    return {
      Properties: {
        MethodResponses: methodResponses,
      },
    };
  },

  getMethodResponseHeaders(headers) {
    const methodResponseHeaders = {};

    Object.keys(headers).forEach(header => {
      methodResponseHeaders[`method.response.header.${header}`] = true;
    });

    return methodResponseHeaders;
  },
};
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');
const awsArnRegExs = require('../../../../../utils/arnRegularExpressions');

module.exports = {
  compilePermissions() {
    this.permissionMapping.forEach(singlePermissionMapping => {
      const lambdaPermissionLogicalId = this.provider.naming.getLambdaApiGatewayPermissionLogicalId(
        singlePermissionMapping.event.functionName
      );

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [lambdaPermissionLogicalId]: {
          Type: 'AWS::Lambda::Permission',
          Properties: {
            FunctionName: {
              'Fn::GetAtt': [singlePermissionMapping.lambdaLogicalId, 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
            SourceArn: {
              'Fn::Join': [
                '',
                [
                  'arn:',
                  { Ref: 'AWS::Partition' },
                  ':execute-api:',
                  { Ref: 'AWS::Region' },
                  ':',
                  { Ref: 'AWS::AccountId' },
                  ':',
                  this.provider.getApiGatewayRestApiId(),
                  '/*/*',
                ],
              ],
            },
          },
        },
      });

      if (
        singlePermissionMapping.event.http.authorizer &&
        singlePermissionMapping.event.http.authorizer.arn
      ) {
        const authorizer = singlePermissionMapping.event.http.authorizer;
        const authorizerPermissionLogicalId = this.provider.naming.getLambdaApiGatewayPermissionLogicalId(
          authorizer.name
        );

        if (
          typeof authorizer.arn === 'string' &&
          awsArnRegExs.cognitoIdpArnExpr.test(authorizer.arn)
        ) {
          return;
        }

        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
          [authorizerPermissionLogicalId]: {
            Type: 'AWS::Lambda::Permission',
            Properties: {
              FunctionName: authorizer.arn,
              Action: 'lambda:InvokeFunction',
              Principal: 'apigateway.amazonaws.com',
            },
          },
        });
      }
    });

    return BbPromise.resolve();
  },
};
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  compileRestApi() {
    const apiGateway = this.serverless.service.provider.apiGateway || {};

    // immediately return if we're using an external REST API id
    if (apiGateway.restApiId) {
      return BbPromise.resolve();
    }

    this.apiGatewayRestApiLogicalId = this.provider.naming.getRestApiLogicalId();

    let endpointType = 'EDGE';
    let BinaryMediaTypes;
    if (apiGateway.binaryMediaTypes) {
      BinaryMediaTypes = apiGateway.binaryMediaTypes;
    }

    if (this.serverless.service.provider.endpointType) {
      const validEndpointTypes = ['REGIONAL', 'EDGE', 'PRIVATE'];
      endpointType = this.serverless.service.provider.endpointType;

      if (typeof endpointType !== 'string') {
        throw new this.serverless.classes.Error('endpointType must be a string');
      }

      if (!_.includes(validEndpointTypes, endpointType.toUpperCase())) {
        const message =
          'endpointType must be one of "REGIONAL" or "EDGE" or "PRIVATE". ' +
          `You provided ${endpointType}.`;
        throw new this.serverless.classes.Error(message);
      }
      endpointType = endpointType.toUpperCase();
    }

    _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
      [this.apiGatewayRestApiLogicalId]: {
        Type: 'AWS::ApiGateway::RestApi',
        Properties: {
          Name: this.provider.naming.getApiGatewayName(),
          BinaryMediaTypes,
          EndpointConfiguration: {
            Types: [endpointType],
          },
        },
      },
    });

    if (!_.isEmpty(this.serverless.service.provider.resourcePolicy)) {
      const policy = {
        Version: '2012-10-17',
        Statement: this.serverless.service.provider.resourcePolicy,
      };
      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          this.apiGatewayRestApiLogicalId
        ].Properties,
        {
          Policy: policy,
        }
      );
    }

    if (!_.isEmpty(apiGateway.apiKeySourceType)) {
      const apiKeySourceType = apiGateway.apiKeySourceType.toUpperCase();
      const validApiKeySourceType = ['HEADER', 'AUTHORIZER'];

      if (!_.includes(validApiKeySourceType, apiKeySourceType)) {
        const message =
          'apiKeySourceType must be one of "HEADER" or "AUTHORIZER". ' +
          `You provided ${apiKeySourceType}.`;
        return BbPromise.reject(new this.serverless.classes.Error(message));
      }

      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          this.apiGatewayRestApiLogicalId
        ].Properties,
        { ApiKeySourceType: apiKeySourceType }
      );
    }

    if (!_.isUndefined(apiGateway.minimumCompressionSize)) {
      const minimumCompressionSize = apiGateway.minimumCompressionSize;

      if (!_.isInteger(minimumCompressionSize)) {
        const message =
          'minimumCompressionSize must be an integer. ' +
          `You provided ${JSON.stringify(minimumCompressionSize)}.`;
        return BbPromise.reject(new this.serverless.classes.Error(message));
      }

      if (minimumCompressionSize < 0 || minimumCompressionSize > 10485760) {
        const message =
          'minimumCompressionSize must be between 0 and 10485760. ' +
          `You provided ${minimumCompressionSize}.`;
        return BbPromise.reject(new this.serverless.classes.Error(message));
      }

      _.merge(
        this.serverless.service.provider.compiledCloudFormationTemplate.Resources[
          this.apiGatewayRestApiLogicalId
        ].Properties,
        { MinimumCompressionSize: minimumCompressionSize }
      );
    }

    return BbPromise.resolve();
  },
};
2ea0f0646 Merge branch 'master' into feature/vpc-link-integration
562b7131e Added requestPath to lambda integration request template. Closes #6364.
37177bfbc Add support for vpc link integration discussed as part of #5025
4944f471b Prettify
6d8263147 Support for asynchronous lambda invocation with integration type AWS
5c886b5b2 Merge branch 'master' into sls-govcloud
818f58ac8 Pass authorizer custom context to target lambda
8ee6e1955 Fix regressions

~~~

**Solver note**

~~~
The policy diff in the issue probably isn't the cause, since `*/*` already covers `GET/hello`. I suspect `ContentHandling` is missing from the lambda integrations, so I'm checking the CORS sibling, the validation code, the tests and the docs next.


~~~

#### 3. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 40,125p cors.js; git log --oneline -S"CONVERT_TO_TEXT" -- . ; for c in $(git log --format=%h -S"CONVERT_TO_TEXT" -- .); do git show --stat --format='%h %s%n%b' $c | head -20; done; git log --oneline -S"passThrough" -- /testbed/lib /testbed/docs | cat
~~~

**Result 3**

~~~
exit code 0, 0.8s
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
      (value, header) => `method.response.header.${header}`
    );

    return [
      {
        StatusCode: '200',
        ResponseParameters: responseParameters,
        ResponseTemplates: {
          'application/json':
            Array.isArray(origins) && origins.length
              ? this.generateCorsResponseTemplate(origins)
              : '',
        },
      },
    ];
  },

  regexifyWildcards(orig) {
    return orig.map(str => str.replace(/\./g, '[.]').replace('*', '.*'));
611e43cdf fix: binary support for OPTIONS method
611e43cdf fix: binary support for OPTIONS method


 lib/plugins/aws/package/compile/events/apiGateway/lib/cors.js | 1 +
 1 file changed, 1 insertion(+)
f73e4438e Updated unit tests
b0e48157e Do not use default templates for non AWS integrations. Only use NEVER for AWS passthrough.
b68bcce72 Add events documentation
a01d080fe Add OpenWhisk docs
8ba2f19a3 refactor apiGateway resources and methods
3f96c0d77 refactor(methods): Request parameters
87a0bd3b7 feat(methods): Add custom codes support
0ea8ab732 Make tests for config clearing when using AWS_PROXY more explicit
12a069d2f Fixing #1168 - adding ability to specify APIG pass through behavior

~~~

#### 4. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 1,75p validate.js; grep -n -i "request\|response\|integration" validate.js; echo; sed -n '/getRequest(http/,/^  },/p;/getResponse(/,/^  },/p;/getIntegration(/,/^  },/p' validate.js; cat method/index.js | head -75
~~~

**Result 4**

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
27:    pattern: '[\\s\\S]*(Process\\s?exited\\s?before\\s?completing\\s?request|\\[500\\])[\\s\\S]*',
77:          http.integration = this.getIntegration(http, functionName);
79:          if (http.integration === 'HTTP' || http.integration === 'HTTP_PROXY') {
80:            if (!http.request || !http.request.uri) {
82:                `You need to set the request uri when using the ${http.integration} integration.`,
97:          if (http.integration === 'AWS' || http.integration === 'HTTP') {
98:            http.request = this.getRequest(http);
99:            http.request.passThrough = this.getRequestPassThrough(http);
100:            http.response = this.getResponse(http);
101:            if (http.integration === 'AWS' && _.isEmpty(http.response)) {
102:              http.response = {
106:          } else if (http.integration === 'AWS_PROXY' || http.integration === 'HTTP_PROXY') {
107:            // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
108:            if (http.request) {
109:              const keys = Object.keys(http.request);
111:                http.integration === 'AWS_PROXY'
116:                const requestWarningMessage = [
117:                  `Warning! You're using the ${http.integration} in combination with a request`,
119:                  _.map(allowedKeys, value => `request.${value}`).join(', '),
120:                  ` configs are available in conjunction with ${http.integration}.`,
124:                this.serverless.cli.log(requestWarningMessage);
127:                    delete http.request[key];
131:              if (Object.keys(http.request).length === 0) {
132:                // No keys left, delete the request object
133:                delete http.request;
135:                http.request = this.getRequest(http);
138:            if (http.response) {
140:                `Warning! You're using the ${http.integration} in combination with response`,
146:              delete http.response;
287:      identitySource = 'method.request.header.Authorization';
290:    const integration = this.getIntegration(http);
292:      integration === 'AWS_PROXY' &&
299:        'Cognito claims can only be filtered when using the lambda integration type',
380:  getIntegration(http, functionName) {
381:    if (http.integration) {
382:      // normalize the integration for further processing
383:      const normalizedIntegration = http.integration.toUpperCase().replace('-', '_');
384:      const allowedIntegrations = [
393:      // check if the user has entered a non-valid integration
394:      if (allowedIntegrations.indexOf(normalizedIntegration) === NOT_FOUND) {
396:          `Invalid APIG integration "${http.integration}"`,
398:          ' Supported integrations are:',
403:      if (normalizedIntegration === 'LAMBDA') {
405:      } else if (normalizedIntegration === 'LAMBDA_PROXY') {
408:      return normalizedIntegration;
439:  getRequest(http) {
440:    if (http.request) {
441:      const request = http.request;
443:      if (typeof http.request !== 'object') {
445:          'Request config must be provided as an object.',
450:      if (http.request.template && typeof http.request.template !== 'object') {
458:      if (request.parameters) {
459:        request.parameters = this.getRequestParameters(request);
462:      return request;
468:  getRequestParameters(httpRequest) {
475:      _.each(httpRequest.parameters[location], (value, key) => {
476:        parameters[`method.request.${singular}.${key}`] = value;
482:  getRequestPassThrough(http) {
483:    const requestPassThroughBehaviors = ['NEVER', 'WHEN_NO_MATCH', 'WHEN_NO_TEMPLATES'];
485:    if (http.request.passThrough) {
486:      if (requestPassThroughBehaviors.indexOf(http.request.passThrough) === -1) {
488:          'Request passThrough "',
489:          http.request.pas
...[5920 characters omitted]...
oyment.',
                  ' before deployment.',
                  ' before deployment.',
                ].join('');
                ].join('');
                ].join('');
                this.serverless.cli.log(requestWarningMessage);
                this.serverless.cli.log(requestWarningMessage);
                this.serverless.cli.log(requestWarningMessage);
                for (const key of keys) {
                for (const key of keys) {
                for (const key of keys) {
                  if (!_.includes(allowedKeys, key)) {
                  if (!_.includes(allowedKeys, key)) {
                  if (!_.includes(allowedKeys, key)) {
                    delete http.request[key];
                    delete http.request[key];
                    delete http.request[key];
                  }
                  }
                  }
                }
                }
                }
              }
              }
              }
              if (Object.keys(http.request).length === 0) {
              if (Object.keys(http.request).length === 0) {
              if (Object.keys(http.request).length === 0) {
                // No keys left, delete the request object
                // No keys left, delete the request object
                // No keys left, delete the request object
                delete http.request;
                delete http.request;
                delete http.request;
              } else {
              } else {
              } else {
                http.request = this.getRequest(http);
                http.request = this.getRequest(http);
                http.request = this.getRequest(http);
              }
              }
              }
            }
            }
            }
            if (http.response) {
            if (http.response) {
            if (http.response) {
              const warningMessage = [
              const warningMessage = [
              const warningMessage = [
                `Warning! You're using the ${http.integration} in combination with response`,
                `Warning! You're using the ${http.integration} in combination with response`,
                `Warning! You're using the ${http.integration} in combination with response`,
                ` configuration in your function "${functionName}".`,
                ` configuration in your function "${functionName}".`,
                ` configuration in your function "${functionName}".`,
                ' Serverless will remove this configuration automatically before deployment.',
                ' Serverless will remove this configuration automatically before deployment.',
                ' Serverless will remove this configuration automatically before deployment.',
              ].join('');
              ].join('');
              ].join('');
              this.serverless.cli.log(warningMessage);
              this.serverless.cli.log(warningMessage);
              this.serverless.cli.log(warningMessage);



              delete http.response;
              delete http.response;
              delete http.response;
            }
            }
            }
          }
          }
          }



          events.push({
          events.push({
          events.push({
            functionName,
            functionName,
            functionName,
            http,
            http,
            http,
          });
          });
          });
        }
        }
        }
      });
      });
      });
    });
    });
    });



    return {
    return {
    return {
      events,
      events,
      events,
      corsPreflight,
      corsPreflight,
      corsPreflight,
    };
    };
    };
  },
  },
  },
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
      authorizerId,
      resultTtlInSeconds,
      identitySource,
      identityValidationExpression,
      claims,
      scopes,
    };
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

      const singlePermissionMapping = { resourceName, lambdaLogicalId, event };
      this.permissionMapping.push(singlePermissionMapping);

      _.merge(
        template,
        this.getMethodAuthorization(event.http),
        this.getMethodIntegration(event.http, lambdaLogicalId, methodLogicalId),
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


~~~

#### 5. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 1,75p method/index.test.js; grep -n "  it(\|describe(" method/index.test.js; grep -n -i -B3 -A45 "passthrough" method/index.test.js | head -190; grep -n -i "passthrough" *.test.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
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
8:describe('#compileMethods()', () => {
60:  it('should have request validators/models defined when they are set', () => {
108:  it('should support multiple request schemas', () => {
157:  it('should have request parameters defined when they are set', () => {
217:  it('should not have integration RequestParameters when no request parameters are set', () => {
236:  it('should create method resources when http events given', () => {
265:  it('should support AWS integration type', () => {
305:  it('should support AWS_PROXY integration type', () => {
324:  it('should support HTTP integration type', () => {
377:  it('should support HTTP integration type with custom request options', () => {
408:  it('should support HTTP_PROXY integration type', () => {
458:  it('should support MOCK integration type', () => {
477:  it('should add request parameter when async config is used', () => {
498:  it('should add request parameter when integration type is AWS_PROXY and async', () => {
520:  it('should set authorizer config for AWS_IAM', () => {
541:  it('should set custom authorizer config with authorizerId', () => {
567:  it('should set authorizer config if given as ARN string', () => {
594:  it('should set authorizer config for a cognito user pool when given authorizer arn', () => {
636:  it('should set authorizer config for a cognito user pool when given authorizerId Ref', () => {
679:  it('should not scopes for a cognito user pool when given empty scopes array', () => {
705:  it('should set claims for a cognito user pool', () => {
735:  it('should set multiple claims for a cognito user pool', () => {
766:  it('should properly set claims for custom properties inside the cognito user pool', () => {
797:  it('should replace the extra claims in the template if there are none', () => {
823:  it('should not create method resources when http events are not given', () => {
833:  it('should update the method logical ids array', () => {
859:  it('should set api key as required if private endpoint', () => {
878:  it('should set api key as not required if private property is not specified', () => {
896:  it('should set the correct lambdaUri', () => {
951:  it('should add CORS origins to method only when CORS is enabled', () => {
1027:  describe('when dealing with request configuration', () => {
1028:    it('should setup a default "application/json" template', () => {
1056:    it('should setup a default "application/x-www-form-urlencoded" template', () => {
1084:    it('should use defined pass-through behavior', () => {
1113:    it('should set custom request templates', () => {
1150:    it('should be possible to overwrite default request templates', () => {
1184:  describe('when dealing with response configuration', () => {
1185:    it('should set the custom headers', () => {
1221:    it('should set the custom template', () => {
1250:  it('should add method responses for different status codes', () => {
1283:  it('should add integration responses for different status codes', () => {
1326:  it('should add fall back headers and template to statusCodes', () => {
1362:  it('should add custom response codes', () => {
1417:  it('should add multiple response templates for a custom response codes', () => {
1487:  it('should handle root resource methods', () => {
1090-            path: 'users/list',
1091-            integration: 'AWS',
1092-            request: {
1093:              passThrough: 'WHEN_NO_TEMPLATES',
1094-            },
1095-            response: {
1096-              statusCodes: {
1097-                200: {
1098-                  pattern: '',
1099-                },
1100-              },
1101-            },
1102-          },
1103-        },
1104-      ];
1105-      return awsCompileApigEvents.compileMethods().then(() => {
1106-        expect(
1107-          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
1108:            .ApiGatewayMethodUsersListGet.Properties.Integration.PassthroughBehavior
1109-        ).to.equal('WHEN_NO_TEMPLATES');
1110-      });
1111-    });
1112-
1113-    it('should set custom request templates', () => {
1114-      awsCompileApigEvents.validated.events = [
1115-        {
1116-          functionName: 'First',
1117-          http: {
1118-            method: 'GET',
1119-            path: 'users/list',
1120-            integration: 'AWS',
1121-            request: {
1122-              template: {
1123-                'template/1': '{ "stage" : "$context.stage" }',
1124-                'template/2': '{ "httpMethod" : "$context.httpMethod" }',
1125-              },
1126-            },
1127-            response: {
1128-              statusCodes: {
1129-                200: {
1130-                  pattern: '',
1131-                },
1132-              },
1133-            },
1134-          },
1135-        },
1136-      ];
1137-      return awsCompileApigEvents.compileMethods().then(() => {
1138-        expect(
1139-          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
1140-            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates['template/1']
1141-        ).to.equal('{ "stage" : "$context.stage" }');
1142-
1143-        expect(
1144-          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
1145-            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates['template/2']
1146-        ).to.equal('{ "httpMethod" : "$context.httpMethod" }');
1147-      });
1148-    });
1149-
1150-    it('should be possible to overwrite default request templates', () => {
1151-      awsCompileApigEvents.validated.events = [
1152-        {
1153-          functionName: 'First',
validate.test.js:612:  it('should throw if request.passThrough is invalid', () => {
validate.test.js:622:                passThrough: 'INVALID',
validate.test.js:1837:  it('should accept a valid passThrough', () => {
validate.test.js:1847:                passThrough: 'WHEN_NO_MATCH',
validate.test.js:1859:    expect(validated.events[0].http.request.passThrough).to.equal('WHEN_NO_MATCH');
validate.test.js:1881:    expect(validated.events[0].http.request.passThrough).to.equal('NEVER');
validate.test.js:1907:    expect(validated.events[0].http.request.passThrough).to.equal(undefined);

~~~

#### 6. bash

~~~
cd /testbed; sed -n 1470,1520p docs/providers/aws/events/apigateway.md; grep -n "^#\|assThrough" docs/providers/aws/events/apigateway.md; sed -n 60,95p docs/providers/aws/guide/serverless.yml.md; grep -n -A45 "  - http:" docs/providers/aws/guide/serverless.yml.md | head -70; grep -rn "getMethodIntegration\|getIntegrationResponses\|getIntegrationRequest" lib | grep -v "test.js"
~~~

**Result 6**

~~~
exit code 0, 0.2s

## Compression

API Gateway allows for clients to receive [compressed payloads](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-gzip-compression-decompression.html), and supports various [content encodings](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-enable-compression.html#api-gateway-supported-content-encodings).

```yml
provider:
  name: aws
  apiGateway:
    minimumCompressionSize: 1024
```

## Binary Media Types

API Gateway makes it possible to return binary media such as images or files as responses.

Configuring API Gateway to return binary media can be done via the `binaryMediaTypes` config:

```yml
provider:
  apiGateway:
    binaryMediaTypes:
      - '*/*'
```

In your Lambda function you need to ensure that the correct `content-type` header is set. Furthermore you might want to return the response body in base64 format.

## AWS X-Ray Tracing

API Gateway supports a form of out of the box distributed tracing via [AWS X-Ray](https://aws.amazon.com/xray/) though enabling [active tracing](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-xray.html). To enable this feature for your serverless application's API Gateway add the following to your `serverless.yml`

```yml
# serverless.yml

provider:
  name: aws
  tracing:
    apiGateway: true
```

## Tags / Stack Tags

API Gateway stages will be tagged with the `tags` and `stackTags` values defined at the `provider` level:

```yml
# serverless.yml

provider:
  name: aws
  stackTags:
    stackTagKey: stackTagValue
11:### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/apigateway)
15:# API Gateway
82:## Lambda Proxy Integration
84:### Simple HTTP Endpoint
92:# serverless.yml
127:### Example "LAMBDA-PROXY" event (default)
190:### HTTP Endpoint with Extended Options
195:# serverless.yml
206:### Enabling CORS
211:# serverless.yml
281:#set($origin = $input.params("Origin")
282:#if($origin == "http://example.com" || $origin == "http://*.amazonaws.com") #set($context.responseOverride.header.Access-Control-Allow-Origin = $origin) #end
348:### HTTP Endpoints with `AWS_IAM` Authorizers
377:### HTTP Endpoints with Custom Authorizers
508:### Using asynchronous integration
523:### Catching Exceptions In Your Lambda Function
527:### Setting API keys for your Rest API
614:### Configuring endpoint types
635:### Request Parameters
673:### Request Schema Validators
715:### Setting source of API key for metering requests
749:## Lambda Integration
753:### Example "LAMBDA" event (before customization)
808:### Request templates
810:#### Default Request Templates
830:#### Custom Request Templates
874:#### Pass Through Behavior
890:            passThrough: NEVER
908:### Responses
912:#### Custom Response Headers
935:#### Custom Response Templates
958:### Status Codes
971:#### Available Status Codes
984:#### Using Status Codes
997:#### Custom Status Codes
1055:## Setting an HTTP Proxy on API Gateway
1101:## Accessing private resources using VPC Link
1120:## Mock Integration
1144:## Share API Gateway and API Resources
1260:### Easiest and CI/CD friendly example of using shared API Gateway and API Resources.
1346:### Manually Configuring shared API Gateway
1357:#### Note while using authorizers with shared API Gateway
1403:## Share Authorizer
1450:## Resource Policy
1471:## Compression
1482:## Binary Media Types
1497:## AWS X-Ray Tracing
1502:# serverless.yml
1510:## Tags / Stack Tags
1515:# serverless.yml
1525:## Logs
1530:# serverless.yml
1548:# serverless.yml
1559:# serverless.yml
  endpointType: regional # Optional endpoint configuration for API Gateway REST API. Default is Edge.
  apiKeys: # List of API keys to be used by your service API Gateway REST API
    - myFirstKey
    - ${opt:stage}-myFirstKey
    - ${env:MY_API_KEY} # you can hide it in a serverless variable
  apiGateway: # Optional API Gateway global config
    restApiId: xxxxxxxxxx # REST API resource ID. Default is generated by the framework
    restApiRootResourceId: xxxxxxxxxx # Root resource ID, represent as / path
    restApiResources: # List of existing resources that were created in the REST API. This is required or the stack will be conflicted
      '/users': xxxxxxxxxx
      '/users/create': xxxxxxxxxx
    websocketApiId: # Websocket API resource ID. Default is generated by the framewok
    apiKeySourceType: HEADER # Source of API key for usage plan. HEADER or AUTHORIZER.
    minimumCompressionSize: 1024 # Compress response when larger than specified size in bytes (must be between 0 and 10485760)
    description: Some Description # Optional description for the API Gateway stage deployment
    binaryMediaTypes: # Optional binary media types the API might return
      - '*/*'
  usagePlan: # Optional usage plan configuration
    quota:
      limit: 5000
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
200:      - http: # This creates an API Gateway HTTP endpoint which can be used to trigger this function.  Learn more in "events/apigateway"
201-          path: users/create # Path for this endpoint
202-          method: get # HTTP method for this endpoint
203-          cors: true # Turn on CORS for this endpoint, but don't forget to return the right header in your response
204-          private: true # Requires clients to add API keys values in the `x-api-key` header of their request
205-          authorizer: # An AWS API Gateway custom authorizer function
206-            name: authorizerFunc # The name of the authorizer function (must be in this service)
207-            arn: xxx:xxx:Lambda-Name # Can be used instead of name to reference a function outside of service
208-            resultTtlInSeconds: 0
209-            identitySource: method.request.header.Authorization
210-            identityValidationExpression: someRegex
211-            type: token # token or request. Determines input to the authorier function, called with the auth token or the entire request event. Defaults to token
212-      - websocket:
213-          route: $connect
214-          authorizer:
215-            # name: auth    NOTE: you can either use "name" or arn" properties
216-            arn: arn:aws:lambda:us-east-1:1234567890:function:auth
217-            identitySource:
218-              - 'route.request.header.Auth'
219-              - 'route.request.querystring.Auth'
220-      - s3:
221-          bucket: photos
222-          event: s3:ObjectCreated:*
223-          rules:
224-            - prefix: uploads/
225-            - suffix: .jpg
226-          existing: true # optional, if you're using an existing Bucket
227-      - schedule:
228-          name: my scheduled event
229-          description: a description of my scheduled event's purpose
230-          rate: rate(10 minutes)
231-          enabled: false
232-          # Note, you can use only one of input, inputPath, or inputTransformer
233-          input:
234-            key1: value1
235-            key2: value2
236-            stageParams:
237-              stage: dev
238-          inputPath: '$.stageVariables'
239-          inputTransformer:
240-            inputPathsMap:
241-              eventTime: '$.time'
242-            inputTemplate: '{"time": <eventTime>, "key1": "value1"}'
243-      - sns:
244-          topicName: aggregate
245-          displayName: Data aggregation pipeline
lib/plugins/aws/package/compile/events/apiGateway/index.js:20:const getMethodIntegration = require('./lib/method/integration');
lib/plugins/aws/package/compile/events/apiGateway/index.js:47:      getMethodIntegration,
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:47:        this.getMethodIntegration(event.http, lambdaLogicalId, methodLogicalId),
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:52:  getMethodIntegration(http, lambdaLogicalId) {
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:100:        RequestTemplates: this.getIntegrationRequestTemplates(http, type === 'AWS'),
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:101:        IntegrationResponses: this.getIntegrationResponses(http),
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:110:        RequestParameters: this.getIntegrationRequestParameters(http),
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:121:  getIntegrationResponses(http) {
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:185:  getIntegrationRequestTemplates(http, useDefaults) {
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:204:  getIntegrationRequestParameters(http) {

~~~

**Solver note**

~~~
The API Gateway workaround works because re-saving the function in the AWS console sets ContentHandling to CONVERT_TO_TEXT, which lets the mapping template run on binary requests; the same fix went into cors.js for OPTIONS in 611e43cdf. Writing tests first.


~~~

#### 7. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 265,475p method/index.test.js; sed -n 605,640p validate.test.js; sed -n 1835,1910p validate.test.js; sed -n 480,505p validate.js; sed -n 870,960p /testbed/docs/providers/aws/events/apigateway.md; grep -n "CONVERT_TO\|ContentHandling" -r /testbed/tests | head
~~~

**Result 7**

~~~
exit code 0, 0.2s
  it('should support AWS integration type', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'AWS',
          request: {
            parameters: {
              'method.request.querystring.foo': true,
              'method.request.querystring.bar': false,
              'method.request.path.foo': true,
              'method.request.path.bar': false,
              'method.request.header.foo': true,
              'method.request.header.bar': false,
            },
          },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Type
      ).to.equal('AWS');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestParameters
      ).to.deep.equal({
        'integration.request.querystring.foo': 'method.request.querystring.foo',
        'integration.request.querystring.bar': 'method.request.querystring.bar',
        'integration.request.path.foo': 'method.request.path.foo',
        'integration.request.path.bar': 'method.request.path.bar',
        'integration.request.header.foo': 'method.request.header.foo',
        'integration.request.header.bar': 'method.request.header.bar',
      });
    });
  });

  it('should support AWS_PROXY integration type', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'AWS_PROXY',
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Type
      ).to.equal('AWS_PROXY');
    });
  });

  it('should support HTTP integration type', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'HTTP',
          request: {
            uri: 'https://example.com',
            parameters: {
              'method.request.querystring.foo': true,
              'method.request.querystring.bar': false,
              'method.request.path.foo': true,
              'method.request.path.bar': false,
              'method.request.header.foo': true,
              'method.request.header.bar': false,
            },
          },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Type
      ).to.equal('HTTP');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Uri
      ).to.equal('https://example.com');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.IntegrationHttpMethod
      ).to.equal('POST');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates
      ).to.equal(undefined);
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestParameters
      ).to.deep.equal({
        'integration.request.querystring.foo': 'method.request.querystring.foo',
        'integration.request.querystring.bar': 'method.request.querystring.bar',
        'integration.request.path.foo': 'method.request.path.foo',
        'integration.request.path.bar': 'method.request.path.bar',
        'integration.request.header.foo': 'method.request.header.foo',
        'integration.request.header.bar': 'method.request.header.bar',
      });
    });
  });

  it('should support HTTP integration type with custom request options', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'HTTP',
          request: {
            uri: 'https://example.com',
            method: 'put',
          },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Type
      ).to.equal('HTTP');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Uri
      ).to.equal('https://example.com');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.IntegrationHttpMethod
      ).to.equal('PUT');
    });
  });

  it('should support HTTP_PROXY integration type', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'HTTP_PROXY',
          request: {
            uri: 'https://example.com',
            method: 'patch',
            parameters: {

...[302 characters omitted]...
  },
          },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Type
      ).to.equal('HTTP_PROXY');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Uri
      ).to.equal('https://example.com');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.IntegrationHttpMethod
      ).to.equal('PATCH');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestParameters
      ).to.deep.equal({
        'integration.request.querystring.foo': 'method.request.querystring.foo',
        'integration.request.querystring.bar': 'method.request.querystring.bar',
        'integration.request.path.foo': 'method.request.path.foo',
        'integration.request.path.bar': 'method.request.path.bar',
        'integration.request.header.foo': 'method.request.header.foo',
        'integration.request.header.bar': 'method.request.header.bar',
      });
    });
  });

  it('should support MOCK integration type', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'MOCK',
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.Type
      ).to.equal('MOCK');
    });
  });
        ],
      },
    };

    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
  });

  it('should throw if request.passThrough is invalid', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'POST',
              path: '/foo/bar',
              integration: 'lambda',
              request: {
                passThrough: 'INVALID',
              },
            },
          },
        ],
      },
    };

    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
  });

  it('should throw if request.template is malformed', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'POST',
              path: '/foo/bar',
  });

  it('should accept a valid passThrough', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'users/list',
              integration: 'lambda',
              request: {
                passThrough: 'WHEN_NO_MATCH',
              },
            },
          },
        ],
      },
    };

    const validated = awsCompileApigEvents.validate();
    expect(validated.events)
      .to.be.an('Array')
      .with.length(1);
    expect(validated.events[0].http.request.passThrough).to.equal('WHEN_NO_MATCH');
  });

  it('should default pass through to NEVER for lambda', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'users/list',
              integration: 'lambda',
            },
          },
        ],
      },
    };

    const validated = awsCompileApigEvents.validate();
    expect(validated.events)
      .to.be.an('Array')
      .with.length(1);
    expect(validated.events[0].http.request.passThrough).to.equal('NEVER');
  });

  it('should not set default pass through http', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'users/list',
              integration: 'http',
              integrationMethod: 'GET',
              request: {
                uri: 'http://my.uri/me',
              },
            },
          },
        ],
      },
    };

    const validated = awsCompileApigEvents.validate();
    expect(validated.events)
      .to.be.an('Array')
      .with.length(1);
    expect(validated.events[0].http.request.passThrough).to.equal(undefined);
  });

  it('should support HTTP_PROXY integration with VPC_LINK connection type', () => {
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
**Note:** Notice when using single-quoted strings, any single quote `'` inside its contents must be doubled (`''`) to escape it.
You can then access the query string `https://example.com/dev/whatever?bar=123` by `event.foo` in the lambda function.
If you want to spread a string into multiple lines, you can use the `>` or `|` syntax, but the following strings have to be all indented with the same amount, [read more about `>` syntax](http://stackoverflow.com/questions/3790454/in-yaml-how-do-i-break-a-string-over-multiple-lines).

#### Pass Through Behavior

[API Gateway](https://serverless.com/amazon-api-gateway/) provides multiple ways to handle requests where the Content-Type header does not match any of the specified mapping templates. When this happens, the request payload will either be passed through the integration request _without transformation_ or rejected with a `415 - Unsupported Media Type`, depending on the configuration.

You can define this behaviour as follows (if not specified, a value of **NEVER** will be used):

```yml
functions:
  create:
    handler: posts.create
    events:
      - http:
          method: get
          path: whatever
          integration: lambda
          request:
            passThrough: NEVER
```

There are 3 available options:

| Value             | Passed Through When                          | Rejected When                                                          |
| ----------------- | -------------------------------------------- | ---------------------------------------------------------------------- |
| NEVER             | Never                                        | No templates defined or Content-Type does not match a defined template |
| WHEN_NO_MATCH     | Content-Type does not match defined template | Never                                                                  |
| WHEN_NO_TEMPLATES | No templates were defined                    | One or more templates defined, but Content-Type does not match         |

See the [api gateway documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/integration-passthrough-behaviors.html) for detailed descriptions of these options.

**Notes:**

- A missing/empty request Content-Type is considered to be the API Gateway default (`application/json`)
- API Gateway docs refer to "WHEN_NO_TEMPLATE" (singular), but this will fail during creation as the actual value should be "WHEN_NO_TEMPLATES" (plural)

### Responses

Serverless lets you setup custom headers and a response template for your `http` event.

#### Custom Response Headers

Here's an example which shows you how you can setup a custom response header:

```yml
functions:
  create:
    handler: posts.create
    events:
      - http:
          method: get
          path: whatever
          integration: lambda
          response:
            headers:
              Content-Type: integration.response.header.Content-Type
              Cache-Control: "'max-age=120'"
```

**Note:** You're able to use the [integration response variables](http://docs.aws.amazon.com/apigateway/latest/developerguide/request-response-data-mappings.html#mapping-response-parameters)
for your header values. Headers are passed to API Gateway exactly like you define them. Passing the `Cache-Control` header
as `"'max-age=120'"` means API Gateway will receive the value as `'max-age=120'` (enclosed with single quotes).

#### Custom Response Templates

Sometimes you'll want to define a custom response template API Gateway should use to transform your lambdas output.
Here's an example which will transform the return value of your lambda so that the browser renders it as HTML:

```yml
functions:
  create:
    handler: posts.create
    events:
      - http:
          method: get
          path: whatever
          integration: lambda
          response:
            headers:
              Content-Type: "'text/html'"
            template: $input.path('$')
```

**Note:** The template is defined as plain text here. However you can also reference an external file with the help of
the `${file(templatefile)}` syntax.

### Status Codes

Serverless ships with default status codes you can use to e.g. signal that a resource could not be found (404) or that

~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js",
 "old": "  describe('when dealing with response configuration', () => {\n",
 "new": "  describe('when dealing with content handling', () => {\n    const compileIntegration = http => {\n      awsCompileApigEvents.validated.events = [\n        { functionName: 'First', http: Object.assign({ method: 'GET', path: 'users/list' }, http) },\n      ];\n      return awsCompileApigEvents\n        .compileMethods()\n        .then(\n          () =>\n            awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate\n              .Resources.ApiGatewayMethodUsersListGet.Properties.Integration\n        );\n    };\n    const statusCodes = { 200: { pattern: '' }, 404: { pattern: '404' } };\n\n    it('should convert requests to text for a validated lambda integration', () => {\n      serverless.service.provider.apiGateway = { binaryMediaTypes: ['*/*'] };\n      serverless.service.functions = {\n        hello: { events: [{ http: { method: 'GET', path: 'users/list', integration: 'lambda' } }] },\n      };\n      return compileIntegration(awsCompileApigEvents.validate().events[0].http).then(\n        integration => {\n          expect(integration.ContentHandling).to.equal('CONVERT_TO_TEXT');\n          integration.IntegrationResponses.forEach(response =>\n            expect(response).to.not.have.property('ContentHandling')\n          );\n        }\n      );\n    });\n\n    ['AWS', 'MOCK'].forEach(integrationType => {\n      it(`should convert requests to text by default for ${integrationType}`, () =>\n        compileIntegration({ integration: integrationType }).then(integration => {\n          expect(integration.ContentHandling).to.equal('CONVERT_TO_TEXT');\n        }));\n    });\n\n    ['AWS_PROXY', 'HTTP', 'HTTP_PROXY'].forEach(integrationType => {\n      it(`should not set request content handling by default for ${integrationType}`, () =>\n        compileIntegration({ integration: integrationType }).then(integration => {\n          expect(integration.ContentHandling).to.equal(undefined);\n        }));\n    });\n\n    ['AWS', 'HTTP', 'MOCK'].forEach(integrationType => {\n      it(`should use the configured content handling for ${integrationType}`, () =>\n        compileIntegration({\n          integration: integrationType,\n          request: { contentHandling: 'CONVERT_TO_BINARY' },\n          response: { contentHandling: 'CONVERT_TO_TEXT', statusCodes },\n        }).then(integration => {\n          expect(integration.ContentHandling).to.equal('CONVERT_TO_BINARY');\n          expect(integration.IntegrationResponses.map(r => r.ContentHandling)).to.deep.equal([\n            'CONVERT_TO_TEXT',\n            'CONVERT_TO_TEXT',\n          ]);\n        }));\n    });\n  });\n\n  describe('when dealing with response configuration', () => {\n"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js",
 "old": "  it('should accept a valid passThrough', () => {\n",
 "new": "  ['request', 'response'].forEach(section => {\n    const validateContentHandling = (contentHandling, integration) => {\n      awsCompileApigEvents.serverless.service.functions = {\n        first: {\n          events: [\n            {\n              http: {\n                method: 'GET',\n                path: 'foo/bar',\n                integration,\n                request: { uri: 'http://my.uri/me' },\n                [section]: { uri: 'http://my.uri/me', contentHandling },\n              },\n            },\n          ],\n        },\n      };\n      return awsCompileApigEvents.validate();\n    };\n\n    ['lambda', 'http', 'mock'].forEach(integration => {\n      it(`should accept a valid ${section}.contentHandling for ${integration}`, () => {\n        ['CONVERT_TO_TEXT', 'CONVERT_TO_BINARY'].forEach(value => {\n          const validated = validateContentHandling(value, integration);\n          expect(validated.events[0].http[section].contentHandling).to.equal(value);\n        });\n      });\n\n      it(`should throw if ${section}.contentHandling is invalid for ${integration}`, () => {\n        expect(() => validateContentHandling('INVALID', integration)).to.throw(\n          Error,\n          `${section}.contentHandling \"INVALID\" is invalid`\n        );\n      });\n    });\n  });\n\n  it('should accept a valid passThrough', () => {\n"
}
~~~

**Result 9**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
The sibling `passThrough` error reads `Request passThrough "X" is not one of ...`. I'll match that wording in the tests and run them before touching the source.
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js",
 "old": "          `${section}.contentHandling \"INVALID\" is invalid`\n        );",
 "new": "          'contentHandling \"INVALID\" is not one of CONVERT_TO_TEXT, CONVERT_TO_BINARY'\n        );"
}
~~~

**Result 10**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
cd /testbed; npx mocha "lib/plugins/aws/package/compile/events/apiGateway/**/*.test.js" 2>&1 | grep -A70 "passing" | head -90
~~~

#### 12. bash

~~~
cd /testbed; sed -n 75,150p lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js; sed -n 500,520p lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js; sed -n 1120,1143p docs/providers/aws/events/apigateway.md; sed -n 15,82p docs/providers/aws/events/apigateway.md
~~~

**Result 11**

~~~
exit code 0, 3.0s
  214 passing (850ms)
  5 pending
  12 failing

  1) #compileMethods()
       when dealing with content handling
         should convert requests to text for a validated lambda integration:
     AssertionError: expected undefined to equal 'CONVERT_TO_TEXT'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1206:50
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:93:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  2) #compileMethods()
       when dealing with content handling
         should convert requests to text by default for AWS:
     AssertionError: expected undefined to equal 'CONVERT_TO_TEXT'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1217:50
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:93:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  3) #compileMethods()
       when dealing with content handling
         should convert requests to text by default for MOCK:
     AssertionError: expected undefined to equal 'CONVERT_TO_TEXT'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1217:50
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:93:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  4) #compileMethods()
       when dealing with content handling
         should use the configured content handling for AWS:
     AssertionError: expected undefined to equal 'CONVERT_TO_BINARY'
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1235:50
      at tryCatcher (node_modules/bluebird/js/release/util.js:16:23)
      at Promise._settlePromiseFromHandler (node_modules/bluebird/js/release/promise.js:547:31)
      at Promise._settlePromise (node_modules/bluebird/js/release/promise.js:604:18)
      at Promise._settlePromise0 (node_modules/bluebird/js/release/promise.js:649:10)
      at Promise._settlePromises (node_modules/bluebird/js/release/promise.js:729:18)
      at _drainQueueStep (node_modules/bluebird/js/release/async.js:93:12)
      at _drainQueue (node_modules/bluebird/js/release/async.js:86:9)
      at Async._drainQueues (node_modules/bluebird/js/release/async.js:102:5)
      at Immediate.Async.drainQueues [as _onImmediate] (node_modules/bluebird/js/release/async.js:15:14)
      at processImmediate (node:internal/timers:466:21)

  5) #compileMethods()
       when dealing with content handling
         should use the configured content handling for HTTP:

~~~

**Result 12**

~~~
exit code 0, 0.2s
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
## Mock Integration

Mocks allow developers to offer simulated methods for an API, with this, responses can be defined directly, without the need for a integration backend. A simple mock response example is provided below:

```yml
functions:
  hello:
    handler: handler.hello
    events:
      - http:
          path: hello
          cors: true
          method: get
          integration: mock
          request:
            template:
              application/json: '{"statusCode": 200}'
          response:
            template: $input.path('$')
            statusCodes:
              201:
                pattern: ''
```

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
    - [Request Schema Validation](#request-schema-validation)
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

~~~

**Assistant**

~~~
Twelve tests fail, and the ones shown fail because the setting is missing. Next is the source and docs.
~~~

#### 13. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "        PassthroughBehavior: http.request && http.request.passThrough,\n",
 "new": "        PassthroughBehavior: http.request && http.request.passThrough,\n        ContentHandling: this.getIntegrationRequestContentHandling(http, type),\n"
}
~~~

**Result 13**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "  getIntegrationResponses(http) {\n",
 "new": "  getIntegrationRequestContentHandling(http, type) {\n    if (http.request && http.request.contentHandling) {\n      return http.request.contentHandling;\n    }\n\n    // Lambda and mock integrations rely on request templates, which API Gateway can only apply\n    // to text. Without the conversion, requests matching `binaryMediaTypes` fail with a 500.\n    // It has no effect on requests which are not treated as binary.\n    // HTTP back ends may expect the binary payload, so there it's left to the user.\n    return type === 'AWS' || type === 'MOCK' ? 'CONVERT_TO_TEXT' : undefined;\n  },\n\n  getIntegrationResponses(http) {\n"
}
~~~

**Result 14**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "          ResponseTemplates: {},\n        };\n\n",
 "new": "          ResponseTemplates: {},\n        };\n\n        if (http.response.contentHandling) {\n          integrationResponse.ContentHandling = http.response.contentHandling;\n        }\n\n"
}
~~~

**Result 15**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "              delete http.response;\n            }\n          }\n\n",
 "new": "              delete http.response;\n            }\n          }\n\n          this.validateContentHandling('Request', http.request);\n          this.validateContentHandling('Response', http.response);\n\n"
}
~~~

**Result 16**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "  getResponse(http) {\n",
 "new": "  validateContentHandling(section, config) {\n    const allowedValues = ['CONVERT_TO_TEXT', 'CONVERT_TO_BINARY'];\n    const contentHandling = config && config.contentHandling;\n\n    if (contentHandling && !_.includes(allowedValues, contentHandling)) {\n      const errorMessage = [\n        `${section} contentHandling \"${contentHandling}\" is not one of `,\n        allowedValues.join(', '),\n      ].join('');\n      throw new this.serverless.classes.Error(errorMessage);\n    }\n  },\n\n  getResponse(http) {\n"
}
~~~

**Result 17**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "docs/providers/aws/events/apigateway.md",
 "old": "In your Lambda function you need to ensure that the correct `content-type` header is set. Furthermore you might want to return the response body in base64 format.\n",
 "new": "In your Lambda function you need to ensure that the correct `content-type` header is set. Furthermore you might want to return the response body in base64 format.\n\nWith the `lambda` and `mock` integrations, request payloads which match one of the `binaryMediaTypes` are converted to (base64 encoded) text by default, as API Gateway can't apply request templates to binary data.\n\nThe conversion of request and response payloads can be configured via `contentHandling` for the `lambda`, `http` and `mock` integrations. Supported values are `CONVERT_TO_TEXT` and `CONVERT_TO_BINARY`:\n\n```yml\nfunctions:\n  image:\n    handler: handler.image\n    events:\n      - http:\n          path: image\n          method: get\n          integration: lambda\n          request:\n            contentHandling: CONVERT_TO_TEXT # default for the lambda and mock integrations\n          response:\n            contentHandling: CONVERT_TO_BINARY # not set by default\n```\n\nSee the [API Gateway documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-payload-encodings-workflow.html) for a detailed description of the conversions.\n"
}
~~~

**Result 18**

~~~
Edited docs/providers/aws/events/apigateway.md (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; npx mocha \"lib/plugins/aws/**/*.test.js\" 2>&1 | grep -A60 \"passing\" | head -80; F=$(git diff --name-only); npx prettier -c $F; npx eslint $(echo \"$F\" | grep js$); git status --short",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 9.6s
  1308 passing (3s)
  8 pending

 Notice: Some tests were skipped due to following environment issues:

 - AwsInvokeLocal: #invokeLocalPython: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Python runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: context.remainingTimeInMillis: should become lower over time (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed

 - AwsInvokeLocal: #invokeLocalRuby: calling a class method: should execute (in: lib/plugins/aws/invokeLocal/index.test.js)

   Ruby runtime is not installed


Checking formatting...
[error] No parser could be inferred for file: Dockerfile
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js
Code style issues found in the above file(s). Forgot to run Prettier?
 M Dockerfile
 M docs/providers/aws/events/apigateway.md
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js

~~~

#### 20. bash

~~~
cd /testbed; git diff --stat Dockerfile; f=lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js; npx prettier $f | diff $f -; git show HEAD:$f | npx prettier --stdin-filepath $f | diff <(git show HEAD:$f) - && echo base clean
~~~

**Result 20**

~~~
exit code 1, 2.5s
 Dockerfile | 17 ++++-------------
 1 file changed, 4 insertions(+), 13 deletions(-)
107c107
<         (http.request && !_.isEmpty(http.request.parameters))) ||
---
>         http.request && !_.isEmpty(http.request.parameters)) ||
106c106
<         (http.request && !_.isEmpty(http.request.parameters))) ||
---
>         http.request && !_.isEmpty(http.request.parameters)) ||

~~~

**Assistant**

~~~
Requests that match `binaryMediaTypes` should no longer return 500 with `integration: lambda`, and the config in the issue needs no changes. All AWS plugin tests pass, including the new ones. I couldn't deploy from here, so I've only checked the generated CloudFormation, not a live endpoint.

**Cause:** the Lambda permission wasn't the problem, since the existing `/*/*` policy already covers `GET /hello`. With `*/*`, API Gateway treats every request as binary and can't apply the lambda integration's request template to it. The generated method never set `ContentHandling`. Re-saving the function in the AWS console most likely sets it, which would explain why the workaround helped. The framework's CORS `OPTIONS` methods already had this same fix.

**Changes** (in `method/integration.js` and `validate.js`):
- **Default:** `lambda` and `mock` integrations now set `ContentHandling: CONVERT_TO_TEXT` on the request. It applies even without `binaryMediaTypes`, so shared APIs that define those types elsewhere are covered too. It has no effect on ordinary text requests.
- **Unchanged:** `http` gets no default, because the back end may want the raw binary. Proxy integrations are not affected.
- **New options:** I added `request.contentHandling` and `response.contentHandling` for `lambda`, `http` and `mock`. They accept `CONVERT_TO_TEXT` or `CONVERT_TO_BINARY`, and anything else gives a clear error.
- **Docs:** the "Binary Media Types" section of `apigateway.md` now covers the default and the new options.

**Worth knowing:**
- **Request bodies:** a body that matches a binary type reaches the function as base64 text. With `*/*`, that includes JSON bodies.
- **Responses:** I left response conversion unset, because forcing text would break endpoints that return base64 images. If a response still comes back wrong under `*/*`, set `response.contentHandling: CONVERT_TO_TEXT`.

Prettier flags one line in `integration.js`, but it was already flagged before my change, so I left it. `Dockerfile` also shows as modified in the working tree; I didn't touch it.
~~~

Session completed.
