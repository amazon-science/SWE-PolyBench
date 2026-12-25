# serverless__serverless-8159

Local evaluation result: resolved.

Submitted patch SHA-256: `7e1a76ca7636f7d8f2f3174a1173c6b691e6e03f327de54549bc4c69d9865776`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd lib/plugins/aws/package/compile/events/apiGateway/lib; git log --oneline | head -3; cat method/integration.js; grep -n "emplate" -r . --include=*.js -l; grep -n "emplate" validate.js; ls . method
~~~

**Result 1**

~~~
exit code 0, 0.3s
56aa5aa15 feat(Standalone): Prevent accidental upgrades to a new major
230f34aa9 refactor(CLI): Do not notify of update when new major is published
83c4b167e feat(Analytics): Send info on reported deprecations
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
  getMethodIntegration(http, { lambdaLogicalId, lambdaAliasName }) {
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
      Object.assign(integration, {
        Uri: {
          'Fn::Join': [
            '',
            [
              'arn:',
              { Ref: 'AWS::Partition' },
              ':apigateway:',
              { Ref: 'AWS::Region' },
              ':lambda:path/2015-03-31/functions/',
              ...[],
              { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },
              ...(lambdaAliasName ? [':', lambdaAliasName] : []),
              '/invocations',
            ],
          ],
        },
      });
    } else if (type === 'HTTP' || type === 'HTTP_PROXY') {
      const integrationHttpMethod = (http.request && http.request.method) || http.method;
      Object.assign(integration, {
        Uri: http.request && http.request.uri,
        IntegrationHttpMethod: integrationHttpMethod.toUpperCase(),
      });
      if (http.connectionType) {
        Object.assign(integration, {
          ConnectionType: http.connectionType,
          ConnectionId: http.connectionId,
        });
      }
    } else if (type === 'MOCK') {
      // nothing to do but kept here for reference
    }

    if (type === 'AWS' || type === 'HTTP' || type === 'MOCK') {
      Object.assign(integration, {
        PassthroughBehavior: http.request && http.request.passThrough,
        ContentHandling: http.request && http.request.contentHandling,
        RequestTemplates: this.getIntegrationRequestTemplates(http, type === 'AWS'),
        IntegrationResponses: this.getIntegrationResponses(http),
      });
    }
    if (
      ((type === 'AWS' || type === 'HTTP' || type === 'HTTP_PROXY') &&
        http.request &&
        http.request.parameters &&
        Object.keys(http.request.parameters).length) ||
      http.async
    ) {
      Object.assign(integration, {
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
        let origin = http.cors.origin;

        // TODO remove once "origins" config is deprecated
        if (http.cors.origins && http.cors.origins.length) {
          origin = http.cors.origins.join(',');
        }

        _.merge(integrationResponseHeaders, {
          'Access-Control-Allow-Origin': `'${origin}'`,
        });

        // Only set Access-Control-Allow-Credentials when explicitly allowed (omit if false)
        if (http.cors.allowCredentials) {
          integrationResponseHeaders['Access-Control-Allow-Credentials'] = 'true';
        }
      }

      if (http.response.headers) {
        _.merge(integrationResponseHeaders, http.response.headers);
      }

      _.forEach(http.response.statusCodes, (config, statusCode) => {
        const responseParameters = _.mapKeys(
          integrationResponseHeaders,
          (value, header) => `method.response.header.${header}`
        );

        const integrationResponse = {
          StatusCode: statusCode,
          SelectionPattern: config.pattern || '',
          ResponseParameters: responseParameters,
          ResponseTemplates: {},
          ContentHandling: statusCode.startsWith('2') ? http.response.contentHandling : undefined,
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
      Object.assign(integrationRequestTemplates, {
        'application/json': this.DEFAULT_JSON_REQUEST_TEMPLATE,
        'application/x-www-form-urlencoded': this.DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE,
      });
    }

    // set custom request templates if provided
    if (http.request && typeof http.request.template === 'object') {
      Object.assign(integrationRequestTemplates, http.request.template);
    }

    return Object.keys(integrationRequestTemplates).length
      ? integrationRequestTemplates
      : undefined;
  },
  getIntegrationRequestParameters(http) {
    const parameters = {};
    if (http.request && http.request.parameters) {
      _.forEach(http.request.parameters, (value, key) => {
        parameters[`integration.${key.substring('method.'.length)}`] = value.mappedValue || key;
      });
    }

    if (http.async) {
      parameters['integration.request.header.X-Amz-Invocation-Type'] = "'Event'";
    }

    return parameters;
  },

  DEFAULT_JSON_REQUEST_TEMPLATE: `
    #set( $body = $input.json("$") )

    ${DEFAULT_COMMON_TEMPLATE}
  `,

  DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE: `
    #define( $body )
      {
      #foreach( $token in $input.path('$').split('&') )
        #set( $keyVal = $token.split('=') )
        #set( $keyValSize = $keyVal.size() )
        #if( $keyValSize >= 1 )
          #set( $key = $util.escapeJavaScript($util.urlDecode($keyVal[0])) )
          #if( $keyValSize >= 2 )
            #set($val = $util.escapeJavaScript($util.urlDecode($keyVal[1])).replaceAll("\\\\'","'"))
          #else
            #set( $val = '' )
          #end
          "$key": "$val"#if($foreach.hasNext),#end
        #end
      #end
      }
    #end

    ${DEFAULT_COMMON_TEMPLATE}
  `,
};
./validate.js
./usagePlan.test.js
./usagePlanKeys.test.js
./deployment.js
./apiKeys.js
./resources.js
./usagePlanKeys.js
./permissions.js
./deployment.test.js
./restApi.test.js
./cors.js
./resources.test.js
./hack/updateStage.test.js
./hack/updateStage.js
./validate.test.js
./cors.test.js
./restApi.js
./stage/index.js
./stage/index.test.js
./apiKeys.test.js
./authorizers.test.js
./authorizers.js
./usagePlan.js
./method/requestParameters.test.js
./method/index.js
./method/index.test.js
./method/integration.js
./permissions.test.js
502:      if (http.request.template && typeof http.request.template !== 'object') {
504:          'Template config must be provided as an object.',
552:    // for HTTP and MOCK integrations, where there is no default request template defined.
.:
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

method:
authorization.js
index.js
index.test.js
integration.js
requestParameters.test.js
responses.js

~~~

#### 2. bash

~~~
grep -n -i "template" docs/providers/aws/events/apigateway.md; grep -rn "x-www-form-urlencoded" lib --include=*.js | head -60; grep -n '"scripts"' -A25 package.json
~~~

**Result 2**

~~~
exit code 0, 0.2s
34:    - [Request templates](#request-templates)
35:      - [Default Request Templates](#default-request-templates)
36:      - [Custom Request Templates](#custom-request-templates)
40:      - [Custom Response Templates](#custom-response-templates)
280:Please note that since you can't send multiple values for [Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin), this configuration uses a response template to check if the request origin matches one of your provided `origins` and overrides the header with the following code:
549:If you are creating the Cognito User Pool in the `resources` section of the same template, you can refer to the ARN using the `Fn::GetAtt` attribute from CloudFormation. To do so, you _must_ give your authorizer a name and specify a type of `COGNITO_USER_POOLS`:
931:### Request templates
933:#### Default Request Templates
935:Serverless ships with the following default request templates you can use out of the box:
940:Both templates give you access to the following properties you can access with the help of the `event` object:
953:#### Custom Request Templates
955:However you can define and use your own request templates as follows (you can even overwrite the default request templates
956:by defining a new request template for an existing content type):
968:            template:
973:**Note:** The templates are defined as plain text here. However you can also reference an external file with the help of the `${file(templatefile)}` syntax.
989:            template:
999:[API Gateway](https://serverless.com/amazon-api-gateway/) provides multiple ways to handle requests where the Content-Type header does not match any of the specified mapping templates. When this happens, the request payload will either be passed through the integration request _without transformation_ or rejected with a `415 - Unsupported Media Type`, depending on the configuration.
1020:| NEVER             | Never                                        | No templates defined or Content-Type does not match a defined template |
1021:| WHEN_NO_MATCH     | Content-Type does not match defined template | Never                                                                  |
1022:| WHEN_NO_TEMPLATES | No templates were defined                    | One or more templates defined, but Content-Type does not match         |
1029:- API Gateway docs refer to "WHEN_NO_TEMPLATE" (singular), but this will fail during creation as the actual value should be "WHEN_NO_TEMPLATES" (plural)
1033:Serverless lets you setup custom headers and a response template for your `http` event.
1058:#### Custom Response Templates
1060:Sometimes you'll want to define a custom response template API Gateway should use to transform your lambdas output.
1075:            template: $input.path('$')
1078:**Note:** The template is defined as plain text here. However you can also reference an external file with the help of
1079:the `${file(templatefile)}` syntax.
1122:You can override the defaults status codes supplied by Serverless. You can use this to change the default status code, add/remove status codes, or change the templates and headers used for each status code. Use the pattern key to change the selection process that dictates what code is returned.
1140:            template: $input.path('$')
1146:                template: $input.path("$.errorMessage") # JSON return object
1151:You can also create varying response templates for each code and content type by creating an object with the key as the content type
1165:            template: $input.path('$')
1171:                template:
1180:To set up an HTTP proxy, you'll need two CloudFormation templates, one for the endpoint (known as resource in CF), and
1181:one for method. These two templates will work together to construct your proxy. So if you want to set `your-app.com/serverless` as a proxy for `serverless.com`, you'll need the following two templates in your `serverless.yml`:
1218:There's a lot going on in these two templates, but all you need to know to set up a simple proxy is setting the method &
1221:Now that you have these two CloudFormation templates defined in your `serverless.yml` file, you can simply run
1258:            template:
1261:            template: $input.path('$')
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1279:    it('should setup a default "application/x-www-form-urlencoded" template', () => {
lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1301:            'application/x-www-form-urlencoded'
lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:206:        'application/x-www-form-urlencoded': this.DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE,
200:  "scripts": {
201-    "commitlint": "commitlint -f HEAD@{15}",
202-    "coverage": "nyc npm test",
203-    "integration-test-cleanup": "node test/utils/aws-cleanup.js",
204-    "integration-test-run-all": "mocha-isolated --pass-through-aws-creds --skip-fs-cleanup-check --max-workers=20 test/integration-all/**/tests.js",
205-    "integration-test-run-basic": "mocha test/integration-basic/tests.js",
206-    "integration-test-run-package": "mocha-isolated --skip-fs-cleanup-check test/integration-package/**/*.tests.js",
207-    "lint": "eslint .",
208-    "lint:updated": "pipe-git-updated --ext=js -- eslint",
209-    "pkg:build": "node ./scripts/pkg/build.js",
210-    "pkg:generate-choco-package": "node ./scripts/pkg/generate-choco-package.js",
211-    "pkg:upload": "node ./scripts/pkg/upload/index.js",
212-    "postinstall": "node ./scripts/postinstall.js",
213-    "prepare-release": "standard-version && prettier --write CHANGELOG.md",
214-    "prettier-check": "prettier -c \"**/*.{css,html,js,json,md,yaml,yml}\"",
215-    "prettier-check:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier -c",
216-    "prettify": "prettier --write \"**/*.{css,html,js,json,md,yaml,yml}\"",
217-    "prettify:updated": "pipe-git-updated --ext=css --ext=html --ext=js --ext=json --ext=md --ext=yaml --ext=yml -- prettier --write",
218-    "test": "mocha \"!(node_modules)/**/*.test.js\"",
219-    "test:ci": "npm run prettier-check:updated && npm run lint:updated && npm run test:isolated",
220-    "test:isolated": "mocha-isolated"
221-  },
222-  "engines": {
223-    "node": ">=6.0"
224-  },
225-  "license": "MIT"

~~~

#### 3. bash

~~~
cd lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 470,600p validate.js; sed -n 1225,1500p method/index.test.js; grep -n "template" validate.test.js; grep -n "RequestTemplates" -r /testbed/lib /testbed/test --include=*.js | grep -v node_modules
~~~

**Result 3**

~~~
exit code 0, 0.2s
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
    locations.forEach(location => {
      // strip the plural s
      const singular = location.substring(0, location.length - 1);
      _.forEach(httpRequest.parameters[location], (value, key) => {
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
        response.statusCodes = Object.assign({}, response.statusCodes);

        if (!_.values(response.statusCodes).some(code => code.pattern === '')) {
          response.statusCodes['200'] = DEFAULT_STATUS_CODES['200'];
        }
      } else {
        response.statusCodes = DEFAULT_STATUS_CODES;
      }

      return response;
    }

    return {};
  },

  getLambdaName(arn) {
    const splitArn = arn.split(':');
    const splitLambdaName = splitArn[splitArn.length - 1].split('-');
            statusCodes: {
              200: {
                pattern: '',
              },
            },
          },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersCreatePost.Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Credentials']
      ).to.equal('true');

      // allowCredentials not enabled
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
          .ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Credentials']
      ).to.not.equal('true');
    });
  });

  describe('when dealing with request configuration', () => {
    it('should setup a default "application/json" template', () => {
      awsCompileApigEvents.validated.events = [
        {
          functionName: 'Second',
          http: {
            method: 'get',
            path: 'users/list',
            integration: 'AWS',
            response: {
              statusCodes: {
                200: {
                  pattern: '',
                },
              },
            },
          },
        },
      ];
      return awsCompileApigEvents.compileMethods().then(() => {
        expect(
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates[
            'application/json'

...[2886 characters omitted]...
     path: 'users/list',
            integration: 'AWS',
            response: {
              contentHandling: 'CONVERT_TO_BINARY',
              statusCodes: {
                200: {
                  pattern: '',
                },
                400: {
                  pattern: '400',
                },
              },
            },
          },
        },
      ];
      return awsCompileApigEvents.compileMethods().then(() => {
        expect(
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[0]
            .ContentHandling
        ).to.equal('CONVERT_TO_BINARY');
        expect(
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[1]
            .ContentHandling
        ).to.equal(undefined);
      });
    });

    it('should set custom request templates', () => {
      awsCompileApigEvents.validated.events = [
        {
          functionName: 'First',
          http: {
            method: 'GET',
            path: 'users/list',
            integration: 'AWS',
            request: {
              template: {
                'template/1': '{ "stage" : "$context.stage" }',
                'template/2': '{ "httpMethod" : "$context.httpMethod" }',
              },
            },
            response: {
              statusCodes: {
                200: {
                  pattern: '',
                },
              },
            },
          },
        },
      ];
      return awsCompileApigEvents.compileMethods().then(() => {
        expect(
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates['template/1']
        ).to.equal('{ "stage" : "$context.stage" }');

        expect(
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates['template/2']
        ).to.equal('{ "httpMethod" : "$context.httpMethod" }');
      });
    });

    it('should be possible to overwrite default request templates', () => {
      awsCompileApigEvents.validated.events = [
        {
          functionName: 'First',
          http: {
            method: 'GET',
            path: 'users/list',
            integration: 'AWS',
            request: {
              template: {
                'application/json': 'overwritten-request-template-content',
              },
            },
            response: {
              statusCodes: {
                200: {
                  pattern: '',
                },
              },
            },
          },
        },
      ];
      return awsCompileApigEvents.compileMethods().then(() => {
        expect(
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates[
            'application/json'
          ]
        ).to.equal('overwritten-request-template-content');
      });
    });
  });

  describe('when dealing with response configuration', () => {
    it('should set the custom headers', () => {
      awsCompileApigEvents.validated.events = [
        {
          functionName: 'First',
          http: {
            method: 'GET',
            path: 'users/list',
            integration: 'AWS',
            response: {
              statusCodes: {
                200: {
                  pattern: '',
                  headers: {
                    'Content-Type': "'text/plain'",
                    'My-Custom-Header': 'my/custom/header',
                  },
                },
              },
            },
          },
        },
      ];
      return awsCompileApigEvents.compileMethods().then(() => {
        expect(
          awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
            .ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[0]
            .ResponseParameters['method.response.header.Content-Type']
        ).to.equal("'text/plain'");
710:  it('should throw if request.template is malformed', () => {
720:                template: 'invalid',
953:                    template: "$input.path('$.errorMessage')",
976:        template: "$input.path('$.errorMessage')",
997:                    template: "$input.path('$.foo')",
1014:        template: "$input.path('$.foo')",
1206:  it('should throw an error if the template config is not an object', () => {
1215:                template: 'some string',
1651:                template: {
1652:                  'template/1': '{ "stage" : "$context.stage" }',
1653:                  'template/2': '{ "httpMethod" : "$context.httpMethod" }',
1657:                template: "$input.path('$.foo')",
1727:                template: {
1728:                  'template/1': '{ "stage" : "$context.stage" }',
1814:                template: {
1815:                  'template/1': '{ "stage" : "$context.stage" }',
1816:                  'template/2': '{ "httpMethod" : "$context.httpMethod" }',
1820:                template: "$input.path('$.foo')",
1888:                template: {
1889:                  'template/1': '{ "stage" : "$context.stage" }',
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/cors.js:73:              RequestTemplates: {
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:85:      const requestTemplates = template.Properties.Integration.RequestTemplates;
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:364:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:715:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:758:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:803:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:854:      const jsonRequestTemplatesString =
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:856:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:860:      const cognitoPoolClaimsString = jsonRequestTemplatesString.match(cognitoPoolClaimsRegex)[1];
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:884:      const jsonRequestTemplatesString =
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:886:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:890:      const cognitoPoolClaimsString = jsonRequestTemplatesString.match(cognitoPoolClaimsRegex)[1];
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:915:      const jsonRequestTemplatesString =
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:917:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:921:      const cognitoPoolClaimsString = jsonRequestTemplatesString.match(cognitoPoolClaimsRegex)[1];
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:947:          .ApiGatewayMethodUsersCreatePost.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1272:            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1300:            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1428:            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates['template/1']
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1433:            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates['template/2']
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1464:            .ApiGatewayMethodUsersListGet.Properties.Integration.RequestTemplates[
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:104:        RequestTemplates: this.getIntegrationRequestTemplates(http, type === 'AWS'),
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:198:  getIntegrationRequestTemplates(http, useDefaults) {
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:200:    const integrationRequestTemplates = {};
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:204:      Object.assign(integrationRequestTemplates, {
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:212:      Object.assign(integrationRequestTemplates, http.request.template);
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:215:    return Object.keys(integrationRequestTemplates).length
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js:216:      ? integrationRequestTemplates

~~~

#### 4. bash

~~~
sed -n 925,1030p docs/providers/aws/events/apigateway.md; grep -n "null" -r docs/providers/aws | head -20; grep -rn "template" lib/plugins/aws/provider/*.js lib/plugins/aws/package/compile/events/apiGateway/*.js| head -20; git log --oneline -8 -- lib/plugins/aws/package/compile/events/apiGateway/lib/method; grep -n "null" lib/classes/Variables.js lib/classes/Service.js; ls test/fixtures | head -60; grep -n -i "requestTempl\|template:" -r docs/providers/aws/guide/serverless.yml.md
~~~

**Result 4**

~~~
exit code 0, 0.3s
  },
  "stageVariables": {},
  "requestPath": "/request/path"
}
```

### Request templates

#### Default Request Templates

Serverless ships with the following default request templates you can use out of the box:

1. `application/json`
2. `application/x-www-form-urlencoded`

Both templates give you access to the following properties you can access with the help of the `event` object:

- body
- method
- principalId
- stage
- headers
- queryStringParameters
- path
- identity
- stageVariables
- requestPath

#### Custom Request Templates

However you can define and use your own request templates as follows (you can even overwrite the default request templates
by defining a new request template for an existing content type):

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
            template:
              text/xhtml: '{ "stage" : "$context.stage" }'
              application/json: '{ "httpMethod" : "$context.httpMethod" }'
```

**Note:** The templates are defined as plain text here. However you can also reference an external file with the help of the `${file(templatefile)}` syntax.

**Note 2:** In .yml, strings containing `:`, `{`, `}`, `[`, `]`, `,`, `&`, `*`, `#`, `?`, `|`, `-`, `<`, `>`, `=`, `!`, `%`, `@`, `` ` `` must be quoted.

If you want to map querystrings to the event object, you can use the `$input.params('hub.challenge')` syntax from API Gateway, as follows:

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
            template:
              application/json: '{ "foo" : "$input.params(''bar'')" }'
```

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

docs/providers/aws/guide/plugins.md:533:          remoteFunctionData: { type: 'null' },
docs/providers/aws/guide/variables.md:696:${strToBool(null)} => Error
docs/providers/aws/examples/hello-world/node/handler.js:10:  callback(null, message);
docs/providers/aws/examples/hello-world/fsharp/README.md:74:        "Key1": null,
docs/providers/aws/examples/hello-world/fsharp/README.md:75:        "Key2": null,
docs/providers/aws/examples/hello-world/fsharp/README.md:76:        "Key3": null
docs/providers/aws/examples/hello-world/csharp/README.md:76:        "Key1": null,
docs/providers/aws/examples/hello-world/csharp/README.md:77:        "Key2": null,
docs/providers/aws/examples/hello-world/csharp/README.md:78:        "Key3": null
docs/providers/aws/events/apigateway.md:119:  callback(null, response);
docs/providers/aws/events/apigateway.md:160:  "queryStringParameters": null,
docs/providers/aws/events/apigateway.md:161:  "pathParameters": null,
docs/providers/aws/events/apigateway.md:162:  "stageVariables": null,
docs/providers/aws/events/apigateway.md:170:      "cognitoIdentityPoolId": null,
docs/providers/aws/events/apigateway.md:171:      "accountId": null,
docs/providers/aws/events/apigateway.md:172:      "cognitoIdentityId": null,
docs/providers/aws/events/apigateway.md:173:      "caller": null,
docs/providers/aws/events/apigateway.md:176:      "accessKey": null,
docs/providers/aws/events/apigateway.md:177:      "cognitoAuthenticationType": null,
docs/providers/aws/events/apigateway.md:178:      "cognitoAuthenticationProvider": null,
lib/plugins/aws/provider/awsProvider.js:541:  // to the cloudformation template for regions where acceleration is not supported (ie, govcloud)
8c3c7c4e3 chore: Rename "tests" folder to "test"
d0edb5d85 fix(AWS API Gateway): Ensure correct type for StatusCode property  (#7977)
d60840242 test: Upgrade to @serverless/test v4.2
cad1f0af8 test: Upgrade @serverless/test to v4
56b335f99 feat(AWS API Gateway): Support integration mapping of request headers
4c3347621 refactor: Replace `_.isEmpty` with native counterparts (#7873)
4c6f8be5c refactor: Replace `_.map` with `array.map` (#7827)
22a4ed27e refactor: Replace `_.toUpper(string)` with `string.toUpperCase` (#7808)
lib/classes/Variables.js:541:      value !== null &&
lib/classes/Variables.js:969:      valueToPopulate === null ||
lib/classes/Service.js:18:    this.service = null;
lib/classes/Service.js:19:    this.serviceObject = null;
lib/classes/Service.js:56:          return null;
apiGateway
aws
configInvalid
configSchemaExtensions
configSyntaxError
configTypeJs
configTypeJsDeferred
configTypeJson
configTypeNonObject
configTypeYaml
configTypeYml
configTypeYmlAndJson
customProvider
function
functionCloudFront
functionDestinations
httpApi
httpApiCatchAll
httpApiExport
index.js
packageArtifact
serverlessTs
298:            template: # Optional custom request mapping templates that overwrite default templates
340:            inputTemplate: '{"time": <eventTime>, "key1": "value1"}'
397:            inputTemplate: '{"time": <eventTime>, "key1": "value1"}'
435:            inputTemplate: '{"time": <eventTime>, "key1": "value1"}'
472:            inputTemplate: '{"time": <eventTime>, "key1": "value1"}'

~~~

#### 5. bash

~~~
sed -n 1,190p lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js; sed -n 285,310p docs/providers/aws/guide/serverless.yml.md; sed -n 340,372p lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js; cat lib/plugins/aws/package/compile/events/apiGateway/lib/method/requestParameters.test.js; ls lib/plugins/aws/package/compile/events/apiGateway; grep -rn "template" lib/plugins/aws/package/compile/events/apiGateway/index.js; grep -n "request" lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js | head -40; grep -rn "null" lib/configSchema* lib/classes/ConfigSchema* lib/plugins/aws/provider/*.js| head; cat test/fixtures/apiGateway/serverless.yml
~~~

**Result 5**

~~~
exit code 0, 0.4s
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');

module.exports = {
  compileMethods() {
    this.permissionMapping = [];

    this.validated.events.forEach(event => {
      const resourceId = this.getResourceId(event.http.path);
      const resourceName = this.getResourceName(event.http.path);

      const requestParameters = {};
      if (event.http.request && event.http.request.parameters) {
        _.forEach(event.http.request.parameters, (value, key) => {
          requestParameters[key] = value.required === undefined ? value : value.required;
        });
      }

      const template = {
        Type: 'AWS::ApiGateway::Method',
        Properties: {
          HttpMethod: event.http.method.toUpperCase(),
          RequestParameters: requestParameters,
          ResourceId: resourceId,
          RestApiId: this.provider.getApiGatewayRestApiId(),
          OperationName: event.http.operationId,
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
        extraCognitoPoolClaims = claims.map(claim => {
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
            uri: http://url/{paramName} # Define http endpoint URL and map path parameters for HTTP and HTTP_PROXY requests
            parameters: # Optional request parameter configuration
              paths:
                paramName: true # mark path parameter as required
              headers:
                headerName: true # mark header required
                custom-header: # Optional add a new header to the request
                  required: true
                  mappedValue: context.requestId # map the header to a static value or integration request variable
              querystrings:
                paramName: true # mark query string
            schema: # Optional request schema validation; mapped by content type
              application/json: ${file(create_request.json)} # define the valid JSON Schema for a content-type
            template: # Optional custom request mapping templates that overwrite default templates
              application/json: '{ "httpMethod" : "$context.httpMethod" }'
            passThrough: NEVER # Optional define pass through behavior when content-type does not match any of the speci
...[956 characters omitted]...
nts.serverless.service.provider.compiledCloudFormationTemplate.Resources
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
'use strict';

const chai = require('chai');
const runServerless = require('../../../../../../../../../test/utils/run-serverless');
const fixtures = require('../../../../../../../../../test/fixtures');

chai.use(require('chai-as-promised'));

const { expect } = chai;

describe('ApiGatewayEvents', () => {
  after(fixtures.cleanup);

  describe('Request parameters', () => {
    let cfResources;
    let naming;
    before(() =>
      fixtures
        .extend('apiGateway', {
          functions: {
            foo: {
              events: [
                {
                  http: {
                    method: 'get',
                    path: '/foo',
                    integration: 'HTTP_PROXY',
                    request: {
                      uri: 'someUri',
                      parameters: {
                        headers: {
                          someRequiredHeader: true,
                          someOptionalHeader: false,
                          someRequiredMappedHeader: {
                            required: true,
                            mappedValue: 'someRequiredValue',
                          },
                          someOptionalMappedHeader: {
                            required: false,
                            mappedValue: 'someOptionalValue',
                          },
                        },
                        paths: {
                          somePathParam: true,
                          someMappedPathParam: {
                            required: true,
                            mappedValue: 'someValue',
                          },
                        },
                        querystrings: {
                          someQueryString: true,
                          someMappedQueryString: {
                            required: true,
                            mappedValue: 'someValue',
                          },
                        },
                      },
                    },
                  },
                },
              ],
            },
          },
        })
        .then(fixturePath =>
          runServerless({
            cwd: fixturePath,
            cliArgs: ['package'],
          }).then(({ cfTemplate, awsNaming }) => {
            ({ Resources: cfResources } = cfTemplate);
            naming = awsNaming;
          })
        )
    );

    it('Should set required headers, querystring, and path params', () => {
      const methodResourceProps = cfResources[naming.getMethodLogicalId('Foo', 'get')].Properties;
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.header.someRequiredHeader',
        true
      );
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.header.someOptionalHeader',
        false
      );
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.header.someRequiredMappedHeader',
        true
      );
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.header.someOptionalMappedHeader',
        false
      );
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.path.somePathParam',
        true
      );
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.path.someMappedPathParam',
        true
      );
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.querystring.someQueryString',
        true
      );
      expect(methodResourceProps.RequestParameters).to.have.property(
        'method.request.querystring.someMappedQueryString',
        true
      );
    });

    it('Should map integration request values', () => {
      const methodResourceProps = cfResources[naming.getMethodLogicalId('Foo', 'get')].Properties;
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.header.someRequiredHeader',
        'method.request.header.someRequiredHeader'
      );
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.header.someOptionalHeader',
        'method.request.header.someOptionalHeader'
      );
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.header.someRequiredMappedHeader',
        'someRequiredValue'
      );
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.header.someOptionalMappedHeader',
        'someOptionalValue'
      );
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.path.somePathParam',
        'method.request.path.somePathParam'
      );
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.path.someMappedPathParam',
        'someValue'
      );
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.querystring.someQueryString',
        'method.request.querystring.someQueryString'
      );
      expect(methodResourceProps.Integration.RequestParameters).to.have.property(
        'integration.request.querystring.someMappedQueryString',
        'someValue'
      );
    });
  });
});
index.js
index.test.js
lib
28:    pattern: '[\\s\\S]*(Process\\s?exited\\s?before\\s?completing\\s?request|\\[500\\])[\\s\\S]*',
81:            if (!http.request || !http.request.uri) {
83:                `You need to set the request uri when using the ${http.integration} integration.`,
99:            http.request = this.getRequest(http);
100:            http.request.passThrough = this.getRequestPassThrough(http);
108:            // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
109:            if (http.request) {
110:              const keys = Object.keys(http.request);
117:                const requestWarningMessage = [
118:                  `Warning! You're using the ${http.integration} in combination with a request`,
120:                  allowedKeys.map(value => `request.${value}`).join(', '),
125:                this.serverless.cli.log(requestWarningMessage);
128:                    delete http.request[key];
132:              if (Object.keys(http.request).length === 0) {
133:                // No keys left, delete the request object
134:                delete http.request;
136:                http.request = this.getRequest(http);
334:      identitySource = 'method.request.header.Authorization';
492:    if (http.request) {
493:      const request = http.request;
495:      if (typeof http.request !== 'object') {
502:      if (http.request.template && typeof http.request.template !== 'object') {
510:      if (request.parameters) {
511:        request.parameters = this.getRequestParameters(request);
514:      return request;
528:        parameters[`method.request.${singular}.${key}`] = value;
535:    const requestPassThroughBehaviors = ['NEVER', 'WHEN_NO_MATCH', 'WHEN_NO_TEMPLATES'];
537:    if (http.request.passThrough) {
538:      if (requestPassThroughBehaviors.indexOf(http.request.passThrough) === -1) {
541:          http.request.passThrough,
543:          requestPassThroughBehaviors.join(', '),
548:      return http.request.passThrough;
552:    // for HTTP and MOCK integrations, where there is no default request template defined.
555:      return requestPassThroughBehaviors[0];
lib/configSchema.js:54:                    properties: { __schemaWorkaround__: { const: null } },
lib/classes/ConfigSchemaHandler/normalizeAjvErrors.test.js:83:                      properties: { __schemaWorkaround__: { const: null } },
lib/classes/ConfigSchemaHandler/normalizeAjvErrors.test.js:155:              http: null,
lib/plugins/aws/provider/awsProvider.js:94:          callback(null, answer);
lib/plugins/aws/provider/awsProvider.js:261:    this.cachedCredentials = null;
lib/plugins/aws/provider/awsProvider.js:333:          provider.deploymentBucket = null;
lib/plugins/aws/provider/awsProvider.js:399:    if (process.env.SLS_DEBUG && options != null && !_.isObject(options)) {
lib/plugins/aws/provider/awsProvider.js:433:          let message = err.message != null ? err.message : err.code;
lib/plugins/aws/provider/awsProvider.js:494:    const stageUpper = this.getStage() ? this.getStage().toUpperCase() : null;
lib/plugins/aws/provider/awsProvider.js:610:    return firstVal ? firstVal.value : null;
service: service

configValidationMode: error

provider:
  name: aws

functions:
  foo:
    handler: index.handler
    events:
      - http:
          method: GET
          path: /foo
      - http:
          method: POST
          path: /some-post

  other:
    handler: index.handler
    events:
      - http:
          method: get
          path: /bar/{marko}

~~~

**Assistant**

~~~
The gap is clear. `request.template` can only add or overwrite content types, and a `null` value crashes on `value.replace`. `null` is the natural opt-out, so I'm writing the tests for that first.
~~~

#### 6. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js",
 "old": "        ).to.equal('overwritten-request-template-content');\n      });\n    });\n  });\n",
 "new": "        ).to.equal('overwritten-request-template-content');\n      });\n    });\n\n    describe('when removing request templates with null', () => {\n      const compileIntegration = (integration, request) => {\n        awsCompileApigEvents.validated.events = [\n          {\n            functionName: 'First',\n            http: {\n              method: 'GET',\n              path: 'users/list',\n              integration,\n              request,\n              response: { statusCodes: { 200: { pattern: '' } } },\n            },\n          },\n        ];\n        return awsCompileApigEvents\n          .compileMethods()\n          .then(\n            () =>\n              awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate\n                .Resources.ApiGatewayMethodUsersListGet.Properties.Integration\n          );\n      };\n\n      it('should remove the default \"application/x-www-form-urlencoded\" template', () =>\n        compileIntegration('AWS', {\n          template: { 'application/x-www-form-urlencoded': null },\n        }).then(({ RequestTemplates }) => {\n          expect(RequestTemplates).to.have.all.keys('application/json');\n          expect(RequestTemplates['application/json']).to.be.a('string').that.is.not.empty;\n        }));\n\n      it('should remove the default \"application/json\" template', () =>\n        compileIntegration('AWS', {\n          template: { 'application/json': null },\n        }).then(({ RequestTemplates }) => {\n          expect(RequestTemplates).to.have.all.keys('application/x-www-form-urlencoded');\n        }));\n\n      it('should support removal combined with custom templates', () =>\n        compileIntegration('AWS', {\n          template: {\n            'application/json': 'custom',\n            'application/x-www-form-urlencoded': null,\n            'text/xhtml': 'other',\n          },\n        }).then(({ RequestTemplates }) => {\n          expect(RequestTemplates).to.deep.equal({\n            'application/json': 'custom',\n            'text/xhtml': 'other',\n          });\n        }));\n\n      it('should not set request templates when all of them are removed', () =>\n        compileIntegration('AWS', {\n          template: { 'application/json': null, 'application/x-www-form-urlencoded': null },\n        }).then(({ RequestTemplates }) => {\n          expect(RequestTemplates).to.equal(undefined);\n        }));\n\n      for (const integration of ['HTTP', 'MOCK']) {\n        it(`should ignore null templates for ${integration} integration`, () =>\n          compileIntegration(integration, {\n            uri: 'https://example.com',\n            template: { 'application/json': null },\n          }).then(({ RequestTemplates }) => {\n            expect(RequestTemplates).to.equal(undefined);\n          }));\n      }\n\n      it('should keep both defaults when no template is configured', () =>\n        compileIntegration('AWS', { template: {} }).then(({ RequestTemplates }) => {\n          expect(RequestTemplates).to.have.all.keys(\n            'application/json',\n            'application/x-www-form-urlencoded'\n          );\n        }));\n    });\n  });\n"
}
~~~

**Result 6**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/requestTemplates.test.js",
 "content": "'use strict';\n\nconst { expect } = require('chai');\nconst runServerless = require('../../../../../../../../../test/utils/run-serverless');\nconst fixtures = require('../../../../../../../../../test/fixtures');\n\ndescribe('ApiGatewayEvents - Request templates', () => {\n  after(fixtures.cleanup);\n\n  it('Should support removal of default request template via configuration file', () =>\n    fixtures\n      .extend('apiGateway', {\n        functions: {\n          foo: {\n            events: [\n              {\n                http: {\n                  method: 'get',\n                  path: '/foo',\n                  integration: 'lambda',\n                  request: { template: { 'application/x-www-form-urlencoded': null } },\n                },\n              },\n            ],\n          },\n        },\n      })\n      .then(fixturePath => runServerless({ cwd: fixturePath, cliArgs: ['package'] }))\n      .then(({ cfTemplate, awsNaming }) => {\n        const { Integration } = cfTemplate.Resources[\n          awsNaming.getMethodLogicalId('Foo', 'get')\n        ].Properties;\n        expect(Integration.RequestTemplates).to.have.all.keys('application/json');\n      }));\n});\n"
}
~~~

**Result 7**

~~~
Created lib/plugins/aws/package/compile/events/apiGateway/lib/method/requestTemplates.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
npx mocha "lib/plugins/aws/package/compile/events/apiGateway/lib/method/*.test.js" 2>&1 | tail -90
~~~

**Result 8**

~~~
exit code 0, 3.1s
      at baseForOwn (node_modules/lodash/lodash.js:3032:24)
      at /testbed/node_modules/lodash/lodash.js:4936:18
      at Function.forEach (node_modules/lodash/lodash.js:9410:14)
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:86:9
      at Array.forEach (<anonymous>)
      at AwsCompileApigEvents.compileMethods (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:10:27)
      at compileIntegration (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1486:12)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1510:9)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  4) #compileMethods()
       when dealing with request configuration
         when removing request templates with null
           should not set request templates when all of them are removed:
     TypeError: Cannot read properties of null (reading 'replace')
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:91:39
      at /testbed/node_modules/lodash/lodash.js:4967:15
      at baseForOwn (node_modules/lodash/lodash.js:3032:24)
      at /testbed/node_modules/lodash/lodash.js:4936:18
      at Function.forEach (node_modules/lodash/lodash.js:9410:14)
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:86:9
      at Array.forEach (<anonymous>)
      at AwsCompileApigEvents.compileMethods (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:10:27)
      at compileIntegration (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1486:12)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1524:9)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  5) #compileMethods()
       when dealing with request configuration
         when removing request templates with null
           should ignore null templates for HTTP integration:
     TypeError: Cannot read properties of null (reading 'replace')
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:91:39
      at /testbed/node_modules/lodash/lodash.js:4967:15
      at baseForOwn (node_modules/lodash/lodash.js:3032:24)
      at /testbed/node_modules/lodash/lodash.js:4936:18
      at Function.forEach (node_modules/lodash/lodash.js:9410:14)
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:86:9
      at Array.forEach (<anonymous>)
      at AwsCompileApigEvents.compileMethods (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:10:27)
      at compileIntegration (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1486:12)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1532:11)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  6) #compileMethods()
       when dealing with request configuration
         when removing request templates with null
           should ignore null templates for MOCK integration:
     TypeError: Cannot read properties of null (reading 'replace')
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:91:39
      at /testbed/node_modules/lodash/lodash.js:4967:15
      at baseForOwn (node_modules/lodash/lodash.js:3032:24)
      at /testbed/node_modules/lodash/lodash.js:4936:18
      at Function.forEach (node_modules/lodash/lodash.js:9410:14)
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:86:9
      at Array.forEach (<anonymous>)
      at AwsCompileApigEvents.compileMethods (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:10:27)
      at compileIntegration (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1486:12)
      at Context.<anonymous> (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js:1532:11)
      at processTicksAndRejections (node:internal/process/task_queues:78:11)

  7) ApiGatewayEvents - Request templates
       Should support removal of default request template via configuration file:
     TypeError: Cannot read properties of null (reading 'replace')
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:91:39
      at /testbed/node_modules/lodash/lodash.js:4967:15
      at baseForOwn (node_modules/lodash/lodash.js:3032:24)
      at /testbed/node_modules/lodash/lodash.js:4936:18
      at Function.forEach (node_modules/lodash/lodash.js:9410:14)
      at /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:86:9
      at Array.forEach (<anonymous>)
      at AwsCompileApigEvents.compileMethods (lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.js:10:27)
  From previous event:
      at Object.package:compileEvents [as hook] (lib/plugins/aws/package/compile/events/apiGateway/index.js:68:12)
      at /testbed/lib/classes/PluginManager.js:498:55
  From previous event:
      at PluginManager.invoke (lib/classes/PluginManager.js:498:22)
      at /testbed/lib/classes/PluginManager.js:533:24
  From previous event:
      at PluginManager.run (lib/classes/PluginManager.js:533:8)
      at /testbed/lib/Serverless.js:137:33
  From previous event:
      at Serverless.run (lib/Serverless.js:124:74)
      at /testbed/node_modules/@serverless/test/run-serverless.js:268:30
      at processImmediate (node:internal/timers:466:21)
  From previous event:
      at /testbed/node_modules/@serverless/test/run-serverless.js:179:50




~~~

**Assistant**

~~~
They fail because `null` isn't supported, as expected. Now the fix and the docs.
~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "      Object.assign(integrationRequestTemplates, http.request.template);\n    }\n\n    return",
 "new": "      Object.assign(integrationRequestTemplates, http.request.template);\n    }\n\n    // `null` opts out from the template for the given content type\n    Object.keys(integrationRequestTemplates).forEach(contentType => {\n      if (integrationRequestTemplates[contentType] === null) {\n        delete integrationRequestTemplates[contentType];\n      }\n    });\n\n    return"
}
~~~

**Result 9**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/providers/aws/events/apigateway.md",
 "old": "#### Pass Through Behavior\n",
 "new": "To remove a default request template, set its content type to `null`. For example, to support only `application/json`:\n\n```yml\nfunctions:\n  create:\n    handler: posts.create\n    events:\n      - http:\n          method: get\n          path: whatever\n          integration: lambda\n          request:\n            template:\n              application/x-www-form-urlencoded: null\n```\n\nRequests with a content type that has no template are then handled according to the [pass through behavior](#pass-through-behavior).\n\n#### Pass Through Behavior\n"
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
 "old": "              application/json: '{ \"httpMethod\" : \"$context.httpMethod\" }'\n",
 "new": "              application/json: '{ \"httpMethod\" : \"$context.httpMethod\" }'\n              application/x-www-form-urlencoded: null # Set to null to remove a default template\n"
}
~~~

**Result 11**

~~~
Edited docs/providers/aws/guide/serverless.yml.md (1 replacement(s)).
~~~

#### 12. bash

~~~
npx mocha "lib/plugins/aws/package/compile/events/apiGateway/**/*.test.js" 2>&1 | tail -30; npx eslint lib/plugins/aws/package/compile/events/apiGateway; npx prettier -c docs/providers/aws/events/apigateway.md docs/providers/aws/guide/serverless.yml.md "lib/plugins/aws/package/compile/events/apiGateway/lib/method/*.js"; git status --short
~~~

**Result 12**

~~~
exit code 0, 7.9s
    ✓ should set "AWS_PROXY" as the default integration type
    ✓ should support LAMBDA integration
    ✓ should support HTTP integration
    ✓ should process request parameters for HTTP integration
    ✓ should throw if no uri is set in HTTP integration
    ✓ should support HTTP_PROXY integration
    ✓ should process request parameters for HTTP_PROXY integration
    ✓ should throw if no uri is set in HTTP_PROXY integration
    ✓ should show a warning message when using request / response config with HTTP-PROXY
    ✓ should not show a warning message when using request.parameter with HTTP-PROXY
    ✓ should remove non-parameter or uri request/response config with HTTP-PROXY
    ✓ should support MOCK integration
    ✓ should support async AWS integration
    ✓ should show a warning message when using request / response config with LAMBDA-PROXY
    ✓ should not show a warning message when using request.parameter with LAMBDA-PROXY
    ✓ should remove non-parameter request/response config with LAMBDA-PROXY
    ✓ should throw an error when an invalid integration type was provided
    ✓ should accept a valid passThrough
    ✓ should default pass through to NEVER for lambda
    ✓ should not set default pass through http
    ✓ should support HTTP_PROXY integration with VPC_LINK connection type
    ✓ should throw an error when connectionId is not provided with VPC_LINK
    ✓ should throw an error when connectionType is invalid
    ✓ should reject if http event is present and stage contains invalid chars
    ✓ should set default statusCodes to response for lambda by default


  239 passing (1s)
  5 pending

Checking formatting...
All matched files use Prettier code style!
 M Dockerfile
 M docs/providers/aws/events/apigateway.md
 M docs/providers/aws/guide/serverless.yml.md
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js
?? lib/plugins/aws/package/compile/events/apiGateway/lib/method/requestTemplates.test.js

~~~

**Assistant**

~~~
You can now remove a default request mapping template by setting its content type to `null`:

```yml
request:
  template:
    application/x-www-form-urlencoded: null
```

The method is then created with only the `application/json` template, so API Gateway should no longer list the form type under `consumes`. I couldn't check the Swagger export itself, since there's no AWS access here. Before this change, a `null` template crashed packaging with a `TypeError`.

- **Fix:** it's in `getIntegrationRequestTemplates` in `lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js`, which now drops any content type set to `null`. This works for either default and alongside custom templates. If you remove every template, `RequestTemplates` is left out entirely. HTTP and MOCK integrations, which have no defaults, simply ignore the `null`.
- **Unchanged:** if you don't set anything to `null`, both defaults are still created.
- **Unmatched content types:** requests with a removed content type follow your `passThrough` setting. The default is `NEVER`, so they are rejected with a 415.
- **Docs:** I added the option to `apigateway.md` and the `serverless.yml` reference.

I added tests for these cases, including one that packages a full service configuration. All API Gateway event tests pass, as do lint and formatting checks; I didn't run the rest of the test suite. `Dockerfile` also shows as modified in the working tree, but I didn't touch it.
~~~

Session completed.
