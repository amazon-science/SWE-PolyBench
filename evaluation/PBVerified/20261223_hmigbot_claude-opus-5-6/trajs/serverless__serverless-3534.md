# serverless__serverless-3534

Local evaluation result: unresolved.

Submitted patch SHA-256: `379a153bf5f63e181d35eedb81702dff1b59ce6111429842fdfe5d04ffd4b978`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short; cat package.json | head -60; cd lib/plugins/aws; find . -path '*apiGateway*' | grep -v node_modules; grep -rniE "http[-_ ]?proxy|HTTP_PROXY|AWS_PROXY" /testbed/lib /testbed/docs -l
~~~

**Result 1**

~~~
exit code 0, 0.3s
c868e63d Merge pull request #3575 from serverless/cross-service-communication
7c7b2bc8 added more test for cf vars
f7b26a49 added cross service communication feature via cf variable source
2f658ed9 Merge pull request #3572 from serverless/updateDocNav
a28e1cee update doc nav menu
 M Dockerfile
 M npm-shrinkwrap.json
{
  "name": "serverless",
  "version": "1.12.1",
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
    "npm-shrinkwrap.json",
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
./package/compile/events/apiGateway
./package/compile/events/apiGateway/index.js
./package/compile/events/apiGateway/lib
./package/compile/events/apiGateway/lib/validate.js
./package/compile/events/apiGateway/lib/deployment.js
./package/compile/events/apiGateway/lib/apiKeys.js
./package/compile/events/apiGateway/lib/resources.js
./package/compile/events/apiGateway/lib/permissions.js
./package/compile/events/apiGateway/lib/deployment.test.js
./package/compile/events/apiGateway/lib/restApi.test.js
./package/compile/events/apiGateway/lib/cors.js
./package/compile/events/apiGateway/lib/resources.test.js
./package/compile/events/apiGateway/lib/validate.test.js
./package/compile/events/apiGateway/lib/cors.test.js
./package/compile/events/apiGateway/lib/restApi.js
./package/compile/events/apiGateway/lib/apiKeys.test.js
./package/compile/events/apiGateway/lib/authorizers.test.js
./package/compile/events/apiGateway/lib/authorizers.js
./package/compile/events/apiGateway/lib/method
./package/compile/events/apiGateway/lib/method/index.js
./package/compile/events/apiGateway/lib/method/index.test.js
./package/compile/events/apiGateway/lib/method/integration.js
./package/compile/events/apiGateway/lib/method/authorization.js
./package/compile/events/apiGateway/lib/method/responses.js
./package/compile/events/apiGateway/lib/permissions.test.js
./package/compile/events/apiGateway/index.test.js
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
/testbed/lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js
/testbed/lib/plugins/aws/provider/awsProvider.js
/testbed/docs/providers/aws/events/apigateway.md

~~~

#### 2. bash

~~~
cd /testbed/lib/plugins/aws; d=$(find . -type d -path '*events/apiGateway*' | head -1); cat $d/lib/validate.js; ls $d/lib/method $d/lib; cat $d/lib/method/*.js 2>/dev/null | head -700
~~~

**Result 2**

~~~
exit code 0, 0.2s
'use strict';

const _ = require('lodash');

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
    pattern: '[\\s\\S]*\\[504\\][\\s\\S]*',
  },
};

module.exports = {
  validate() {
    const events = [];
    const corsPreflight = {};

    _.forEach(this.serverless.service.functions, (functionObject, functionName) => {
      _.forEach(functionObject.events, (event) => {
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
            cors.allowCredentials = cors.allowCredentials || http.cors.allowCredentials;

            corsPreflight[http.path] = cors;
          }

          http.integration = this.getIntegration(http, functionName);

          if (http.integration === 'AWS') {
            if (http.request) {
              http.request = this.getRequest(http);

              if (http.request.parameters) {
                http.request.parameters = this.getRequestParameters(http.request);
              }
            } else {
              http.request = {};
            }

            http.request.passThrough = this.getRequestPassThrough(http);

            if (http.response) {
              http.response = this.getResponse(http);
            } else {
              http.response = {};
            }

            if (http.response.statusCodes) {
              http.response.statusCodes = _.assign({}, http.response.statusCodes);

              if (!_.some(http.response.statusCodes, code => code.pattern === '')) {
                http.response.statusCodes['200'] = DEFAULT_STATUS_CODES['200'];
              }
            } else {
              http.response.statusCodes = DEFAULT_STATUS_CODES;
            }
          } else if (http.integration === 'AWS_PROXY') {
           // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
            if (http.request || http.response) {
              const warningMessage = [
                'Warning! You\'re using the LAMBDA-PROXY in combination with request / response',
                ` configuration in your function "${functionName}".`,
                ' Serverless will remove this configuration automatically before deployment.',
              ].join('');
              this.serverless.cli.log(warningMessage);

              delete http.request;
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
      `Invalid http event in function "${functionName}"`,
      ' in serverless.yml.',
      ' If you define an http event, make sure you pass a valid value for it,',
      ' either as string syntax, or object syntax.',
      ' Please check the docs for more options.',
    ].join('');
    throw new this.serverless.classes.Error(errorMessage);
  },

  getHttpPath(http, functionName) {
    if (typeof http.path === 'string') {
      return http.path.replace(/^\//, '').replace(/\/$/, '');
    }
    const errorMessage = [
      `Missing or invalid "path" property in function "${functionName}"`,
      ' for http event in serverless.yml.',
      ' If you define an http event, make sure you pass a valid value for it,',
      ' either as string syntax, or object syntax.',
      ' Please check the docs for more options.',
    ].join('');
    throw new this.serverless.classes.Error(errorMessage);
  },

  getHttpMethod(http, functionName) {
    if (typeof http.method === 'string') {
      const method = http.method.toLowerCase();

      const allowedMethods = [
        'get', 'post', 'put', 'patch', 'options', 'head', 'delete', 'any',
      ];
      if (allowedMethods.indexOf(method) === -1) {
        const errorMessage = [
          `Invalid APIG method "${http.method}" in function "${functionName}".`,
          ` AWS supported methods are: ${allowedMethods.join(', ')}.`,
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      return method;
    }
    const errorMessage = [
      `Missing or invalid "method" property in function "${functionName}"`,
      ' for http event in serverless.yml.',
      ' If you define an http event, make sure you pass a valid value for it,',
      ' either as string syntax, or object syntax.',
      ' Please check the docs for more options.',
    ].join('');
    throw new this.serverless.classes.Error(errorMessage);
  },

  getAuthorizer(http, functionName) {
    const authorizer = http.authorizer;

    let name;
    let arn;
    let identitySource;
    let resultTtlInSeconds;
    let identityValidationExpres
...[20285 characters omitted]...
aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ',
            claims: ['email', 'custom:score'],
          },
          integration: 'AWS',
          path: 'users/create',
          method: 'post',
        },
      },
    ];

    return awsCompileApigEvents.compileMethods().then(() => {
      const jsonRequestTemplatesString = awsCompileApigEvents.serverless.service.provider
          .compiledCloudFormationTemplate.Resources.ApiGatewayMethodUsersCreatePost.Properties
          .Integration.RequestTemplates['application/json'];
      const cognitoPoolClaimsRegex = /"cognitoPoolClaims"\s*:\s*(\{[^}]*\})/;
      const cognitoPoolClaimsString = jsonRequestTemplatesString.match(cognitoPoolClaimsRegex)[1];
      const cognitoPoolClaims = JSON.parse(cognitoPoolClaimsString);
      expect(cognitoPoolClaims.email).to.equal('$context.authorizer.claims.email');
      expect(cognitoPoolClaims.score).to.equal('$context.authorizer.claims[\'custom:score\']');
    });
  });


  it('should replace the extra claims in the template if there are none', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          authorizer: {
            name: 'authorizer',
            arn: 'arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ',
          },
          integration: 'AWS',
          path: 'users/create',
          method: 'post',
        },
      },
    ];

    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .Integration.RequestTemplates['application/json']
          ).to.not.match(/extraCognitoPoolClaims/);
    });
  });

  it('should not create method resources when http events are not given', () => {
    awsCompileApigEvents.validated.events = [];

    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate.Resources
      ).to.deep.equal({});
    });
  });

  it('should create methodLogicalIds array', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
        },
      },
      {
        functionName: 'Second',
        http: {
          method: 'get',
          path: 'users/list',
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(awsCompileApigEvents.apiGatewayMethodLogicalIds.length).to.equal(2);
    });
  });

  it('should set api key as required if private endpoint', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          private: true,
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties.ApiKeyRequired
      ).to.equal(true);
    });
  });

  it('should set the correct lambdaUri', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
        },
      },
      {
        functionName: 'Second',
        http: {
          method: 'get',
          path: 'users/list',
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(awsCompileApigEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .ApiGatewayMethodUsersCreatePost.Properties.Integration.Uri
      ).to.deep.equal({
        'Fn::Join': [
          '', [
            'arn:aws:apigateway:', { Ref: 'AWS::Region' },
            ':lambda:path/2015-03-31/functions/', { 'Fn::GetAtt': ['FirstLambdaFunction', 'Arn'] },
            '/invocations',
          ],
        ],
      });
      expect(awsCompileApigEvents.serverless.service
        .provider.compiledCloudFormationTemplate.Resources
        .ApiGatewayMethodUsersListGet.Properties.Integration.Uri
      ).to.deep.equal({
        'Fn::Join': [
          '', [
            'arn:aws:apigateway:', { Ref: 'AWS::Region' },
            ':lambda:path/2015-03-31/functions/', { 'Fn::GetAtt': ['SecondLambdaFunction', 'Arn'] },
            '/invocations',
          ],
        ],
      });
    });
  });

  it('should add CORS origins to method only when CORS is enabled', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
          integration: 'AWS',
          cors: {
            origins: ['*'],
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
      {
        functionName: 'Third',
        http: {
          path: 'users/update',
          method: 'PUT',
          integration: 'AWS',
          response: {
            statusCodes: {
              200: {
                pattern: '',
              },
            },
          },
          cors: {
            origins: ['*'],
          },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      // Check origin.
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.equal('\'*\'');

      // CORS not enabled!
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties
          .Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.not.equal('\'*\'');

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersUpdatePut.Properties
          .Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.equal('\'*\'');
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
        expect(awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties
          .Integration.RequestTemplates['application/json']
        ).to.have.length.above(0);
      });
    });

    it('should setup a default "application/x-www-form-urlencoded" template', () => {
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
        expect(awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties
          .Integration.RequestTemplates['application/x-www-form-urlencoded']
        ).to.have.length.above(0);
      });
    });

    it('should use defined pass-through behavior', () => {
      awsCompileApigEvents.validated.events = [
        {
          functionName: 'First',
          http: {
            method: 'GET',
            path: 'users/list',
            integration: 'AWS',
            request: {
              passThrough: 'WHEN_NO_TEMPLATES',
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
        expect(awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.PassthroughBehavior
        ).to.equal('WHEN_NO_TEMPLATES');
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

~~~

#### 3. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 175,460p validate.js
~~~

**Result 3**

~~~
exit code 0, 0.1s
      `Missing or invalid "method" property in function "${functionName}"`,
      ' for http event in serverless.yml.',
      ' If you define an http event, make sure you pass a valid value for it,',
      ' either as string syntax, or object syntax.',
      ' Please check the docs for more options.',
    ].join('');
    throw new this.serverless.classes.Error(errorMessage);
  },

  getAuthorizer(http, functionName) {
    const authorizer = http.authorizer;

    let name;
    let arn;
    let identitySource;
    let resultTtlInSeconds;
    let identityValidationExpression;
    let claims;

    if (typeof authorizer === 'string') {
      if (authorizer.indexOf(':') === -1) {
        name = authorizer;
        arn = this.getLambdaArn(authorizer);
      } else {
        arn = authorizer;
        name = this.provider.naming.extractAuthorizerNameFromArn(arn);
      }
    } else if (typeof authorizer === 'object') {
      if (authorizer.arn) {
        arn = authorizer.arn;
        name = this.provider.naming.extractAuthorizerNameFromArn(arn);
      } else if (authorizer.name) {
        name = authorizer.name;
        arn = this.getLambdaArn(name);
      } else {
        throw new this.serverless.classes.Error('Please provide either an authorizer name or ARN');
      }

      resultTtlInSeconds = Number.parseInt(authorizer.resultTtlInSeconds, 10);
      resultTtlInSeconds = Number.isNaN(resultTtlInSeconds) ? 300 : resultTtlInSeconds;
      claims = authorizer.claims || [];

      identitySource = authorizer.identitySource;
      identityValidationExpression = authorizer.identityValidationExpression;
    } else {
      const errorMessage = [
        `authorizer property in function ${functionName} is not an object nor a string.`,
        ' The correct format is: authorizer: functionName',
        ' OR an object containing a name property.',
        ' Please check the docs for more info.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }

    if (typeof identitySource === 'undefined') {
      identitySource = 'method.request.header.Authorization';
    }

    const integration = this.getIntegration(http);
    if (integration === 'AWS_PROXY'
        && typeof arn === 'string' && arn.match(/^arn:aws:cognito-idp/) && authorizer.claims) {
      const errorMessage = [
        'Cognito claims can\'t be retrieved when using lambda-proxy as the integration type',
      ];
      throw new this.serverless.classes.Error(errorMessage);
    }

    return {
      name,
      arn,
      resultTtlInSeconds,
      identitySource,
      identityValidationExpression,
      claims,
    };
  },

  getCors(http) {
    const headers = [
      'Content-Type',
      'X-Amz-Date',
      'Authorization',
      'X-Api-Key',
      'X-Amz-Security-Token',
    ];

    let cors = {
      origins: ['*'],
      methods: ['OPTIONS'],
      headers,
      allowCredentials: false,
    };

    if (typeof http.cors === 'object') {
      cors = http.cors;
      cors.methods = cors.methods || [];
      cors.allowCredentials = Boolean(cors.allowCredentials);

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
    } else {
      cors.methods.push(http.method.toUpperCase());
    }

    return cors;
  },

  getIntegration(http, functionName) {
    if (http.integration) {
      const allowedIntegrations = [
        'LAMBDA-PROXY', 'LAMBDA',
      ];
      // normalize the integration for further processing
      const normalizedIntegration = http.integration.toUpperCase();
      // check if the user has entered a non-valid integration
      if (allowedIntegrations.indexOf(normalizedIntegration) === NOT_FOUND) {
        const errorMessage = [
          `Invalid APIG integration "${http.integration}"`,
          ` in function "${functionName}".`,
          ' Supported integrations are: lambda, lambda-proxy.',
        ].join('');
        throw new this.serverless.classes.Error(errorMessage);
      }
      if (normalizedIntegration === 'LAMBDA') {
        return 'AWS';
      }
    }
    return 'AWS_PROXY';
  },

  getRequest(http) {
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

    return http.request;
  },

  getRequestParameters(httpRequest) {
    const parameters = {};
    // only these locations are currently supported
    const locations = ['querystrings', 'paths', 'headers'];
    _.each(locations, (location) => {
      // strip the plural s
      const singular = location.substring(0, location.length - 1);
      _.each(httpRequest.parameters[location], (value, key) => {
        parameters[`method.request.${singular}.${key}`] = value;
      });
    });
    return parameters;
  },

  getRequestPassThrough(http) {
    const requestPassThroughBehaviors = [
      'NEVER', 'WHEN_NO_MATCH', 'WHEN_NO_TEMPLATES',
    ];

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

    return requestPassThroughBehaviors[0];
  },

  getResponse(http) {
    if (typeof http.response !== 'object') {
      const errorMessage = [
        'Response config must be provided as an object.',
        ' Please check the docs for more info.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }
    if (http.response.headers && typeof http.response.headers !== 'object') {
      const errorMessage = [
        'Response headers must be provided as an object.',
        ' Please check the docs for more info.',
      ].join('');
      throw new this.serverless.classes.Error(errorMessage);
    }
    return http.response;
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

~~~

#### 4. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; cat method/index.js method/integration.js method/responses.js permissions.js
~~~

**Result 4**

~~~
exit code 0, 0.1s
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');

module.exports = {

  compileMethods() {
    this.apiGatewayMethodLogicalIds = [];
    this.permissionMapping = [];

    this.validated.events.forEach((event) => {
      const resourceId = this.getResourceId(event.http.path);
      const resourceName = this.getResourceName(event.http.path);
      const requestParameters = (event.http.request && event.http.request.parameters) || {};

      const template = {
        Type: 'AWS::ApiGateway::Method',
        Properties: {
          HttpMethod: event.http.method.toUpperCase(),
          RequestParameters: requestParameters,
          ResourceId: resourceId,
          RestApiId: { Ref: this.apiGatewayRestApiLogicalId },
        },
      };

      if (event.http.private) {
        template.Properties.ApiKeyRequired = true;
      }

      const methodLogicalId = this.provider.naming
        .getMethodLogicalId(resourceName, event.http.method);
      const lambdaLogicalId = this.provider.naming
        .getLambdaLogicalId(event.functionName);

      const singlePermissionMapping = { resourceName, lambdaLogicalId, event };
      this.permissionMapping.push(singlePermissionMapping);

      _.merge(template,
        this.getMethodAuthorization(event.http),
        this.getMethodIntegration(event.http, lambdaLogicalId, methodLogicalId),
        this.getMethodResponses(event.http)
      );

      let extraCognitoPoolClaims;
      if (event.http.authorizer) {
        const claims = event.http.authorizer.claims || [];
        extraCognitoPoolClaims = _.map(claims, (claim) => {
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

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [methodLogicalId]: template,
      });
    });

    return BbPromise.resolve();
  },
};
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

    #set( $map = $input.params().header )
    "headers": $loop,

    #set( $map = $input.params().querystring )
    "query": $loop,

    #set( $map = $input.params().path )
    "path": $loop,

    #set( $map = $context.identity )
    "identity": $loop,

    #set( $map = $stageVariables )
    "stageVariables": $loop
  }
`;

module.exports = {
  getMethodIntegration(http, lambdaLogicalId) {
    const integration = {
      IntegrationHttpMethod: 'POST',
      Type: http.integration,
      Uri: {
        'Fn::Join': ['',
          [
            'arn:aws:apigateway:',
            { Ref: 'AWS::Region' },
            ':lambda:path/2015-03-31/functions/',
            { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },
            '/invocations',
          ],
        ],
      },
    };

    if (http.integration === 'AWS') {
      _.assign(integration, {
        PassthroughBehavior: http.request && http.request.passThrough,
        RequestTemplates: this.getIntegrationRequestTemplates(http),
        IntegrationResponses: this.getIntegrationResponses(http),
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
        _.merge(integrationResponseHeaders, {
          'Access-Control-Allow-Origin': `'${http.cors.origins.join(',')}'`,
        });
      }

      if (http.response.headers) {
        _.merge(integrationResponseHeaders, http.response.headers);
      }

      _.each(http.response.statusCodes, (config, statusCode) => {
        const responseParameters = _.mapKeys(integrationResponseHeaders,
          (value, header) => `method.response.header.${header}`);

        const integrationResponse = {
          StatusCode: parseInt(statusCode, 10),
          SelectionPattern: config.pattern || '',
          ResponseParameters: responseParameters,
          ResponseTemplates: {},
        };

        if (config.headers) {
          _.merge(integrationResponse.ResponseParameters, _.mapKeys(config.headers,
            (value, header) => `method.response.header.${header}`));
        }

        if (http.response.template) {
          _.merge(integrationResponse.ResponseTemplates, {
            'application/json': http.response.template,
          });
        }

        if (config.template) {
          const template = typeof config.template === 'string' ?
            { 'application/json': config.template }
            : config.template;

          _.merge(integrationResponse.ResponseTemplates, template);
        }

        integrationResponses.push(integrationResponse);
      });
    }

    return integrationResponses;
  },

  getIntegrationRequestTemplates(http) {
    // default request templates
    const integrationRequestTemplates = {
      'application/json': this.DEFAULT_JSON_REQUEST_TEMPLATE,
      'application/x-www-form-urlencoded': this.DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE,
    };

    // set custom request templates if provided
    if (http.request && typeof http.request.template === 'object') {
      _.assign(integrationRequestTemplates, http.request.template);
    }

    return integrationRequestTemplates;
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
'use strict';

const _ = require('lodash');

module.exports = {

  getMethodResponses(http) {
    const methodResponses = [];

    if (http.integration === 'AWS') {
      if (http.response) {
        const methodResponseHeaders = [];

        if (http.cors) {
          _.merge(methodResponseHeaders, {
            'Access-Control-Allow-Origin': `'${http.cors.origins.join(',')}'`,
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

          _.merge(methodResponse.ResponseParameters,
            this.getMethodResponseHeaders(methodResponseHeaders));

          if (config.headers) {
            _.merge(methodResponse.ResponseParameters,
              this.getMethodResponseHeaders(config.headers));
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

module.exports = {

  compilePermissions() {
    this.permissionMapping.forEach((singlePermissionMapping) => {
      const lambdaPermissionLogicalId = this.provider.naming
        .getLambdaApiGatewayPermissionLogicalId(singlePermissionMapping.event.functionName);

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [lambdaPermissionLogicalId]: {
          Type: 'AWS::Lambda::Permission',
          Properties: {
            FunctionName: {
              'Fn::GetAtt': [singlePermissionMapping.lambdaLogicalId, 'Arn'],
            },
            Action: 'lambda:InvokeFunction',
            Principal: 'apigateway.amazonaws.com',
            SourceArn: { 'Fn::Join': ['',
              [
                'arn:aws:execute-api:',
                { Ref: 'AWS::Region' },
                ':',
                { Ref: 'AWS::AccountId' },
                ':',
                { Ref: this.apiGatewayRestApiLogicalId },
                '/*/*',
              ],
            ] },
          },
        },
      });

      if (singlePermissionMapping.event.http.authorizer) {
        const authorizer = singlePermissionMapping.event.http.authorizer;
        const authorizerPermissionLogicalId = this.provider.naming
          .getLambdaApiGatewayPermissionLogicalId(authorizer.name);

        if (typeof authorizer.arn === 'string' && authorizer.arn.match(/^arn:aws:cognito-idp/)) {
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

~~~

#### 5. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; cat method/authorization.js cors.js resources.js; grep -niE "proxy|integration|^ *it\(" validate.test.js; grep -n "it(\|describe(" method/index.test.js; tail -80 method/index.test.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
'use strict';

module.exports = {
  getMethodAuthorization(http) {
    if (http.authorizer) {
      const authorizerLogicalId = this.provider.naming
        .getAuthorizerLogicalId(http.authorizer.name);

      let authorizationType;
      const authorizerArn = http.authorizer.arn;
      if (typeof authorizerArn === 'string' && authorizerArn.match(/^arn:aws:cognito-idp/)) {
        authorizationType = 'COGNITO_USER_POOLS';
      } else {
        authorizationType = 'CUSTOM';
      }

      return {
        Properties: {
          AuthorizationType: authorizationType,
          AuthorizerId: { Ref: authorizerLogicalId },
        },
        DependsOn: authorizerLogicalId,
      };
    }
    return {
      Properties: {
        AuthorizationType: 'NONE',
      },
    };
  },
};
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {

  compileCors() {
    _.forEach(this.validated.corsPreflight, (config, path) => {
      const resourceName = this.getResourceName(path);
      const resourceRef = this.getResourceId(path);
      const corsMethodLogicalId = this.provider.naming
        .getMethodLogicalId(resourceName, 'options');

      const preflightHeaders = {
        'Access-Control-Allow-Origin': `'${config.origins.join(',')}'`,
        'Access-Control-Allow-Headers': `'${config.headers.join(',')}'`,
        'Access-Control-Allow-Methods': `'${config.methods.join(',')}'`,
        'Access-Control-Allow-Credentials': `'${config.allowCredentials}'`,
      };

      if (_.includes(config.methods, 'ANY')) {
        preflightHeaders['Access-Control-Allow-Methods'] =
          preflightHeaders['Access-Control-Allow-Methods']
            .replace('ANY', 'DELETE,GET,HEAD,PATCH,POST,PUT');
      }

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
              IntegrationResponses: this.generateCorsIntegrationResponses(preflightHeaders),
            },
            ResourceId: resourceRef,
            RestApiId: { Ref: this.apiGatewayRestApiLogicalId },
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

  generateCorsIntegrationResponses(preflightHeaders) {
    const responseParameters = _.mapKeys(preflightHeaders,
      (value, header) => `method.response.header.${header}`);

    return [
      {
        StatusCode: '200',
        ResponseParameters: responseParameters,
        ResponseTemplates: {
          'application/json': '',
        },
      },
    ];
  },

};
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');

module.exports = {

  compileResources() {
    const resourcePaths = this.getResourcePaths();

    this.apiGatewayResourceNames = {};
    this.apiGatewayResourceLogicalIds = {};

    // ['users', 'users/create', 'users/create/something']
    resourcePaths.forEach(path => {
      const pathArray = path.split('/');
      const resourceName = this.provider.naming.normalizePath(path);
      const resourceLogicalId = this.provider.naming.getResourceLogicalId(path);
      const pathPart = pathArray.pop();
      const parentPath = pathArray.join('/');
      const parentRef = this.getResourceId(parentPath);

      this.apiGatewayResourceNames[path] = resourceName;
      this.apiGatewayResourceLogicalIds[path] = resourceLogicalId;

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources, {
        [resourceLogicalId]: {
          Type: 'AWS::ApiGateway::Resource',
          Properties: {
            ParentId: parentRef,
            PathPart: pathPart,
            RestApiId: { Ref: this.apiGatewayRestApiLogicalId },
          },
        },
      });
    });
    return BbPromise.resolve();
  },

  getResourcePaths() {
    const paths = _.reduce(this.validated.events, (resourcePaths, event) => {
      let path = event.http.path;

      while (path !== '') {
        if (resourcePaths.indexOf(path) === -1) {
          resourcePaths.push(path);
        }

        const splittedPath = path.split('/');
        splittedPath.pop();
        path = splittedPath.join('/');
      }
      return resourcePaths;
    }, []);
    // (stable) sort so that parents get processed before children
    return _.sortBy(paths, path => path.split('/').length);
  },

  getResourceId(path) {
    if (path === '') {
      return { 'Fn::GetAtt': [this.apiGatewayRestApiLogicalId, 'RootResourceId'] };
    }
    return { Ref: this.apiGatewayResourceLogicalIds[path] };
  },

  getResourceName(path) {
    if (path === '') {
      return '';
    }
    return this.apiGatewayResourceNames[path];
  },
};
23:  it('should ignore non-http events', () => {
37:  it('should reject an invalid http event', () => {
50:  it('should throw an error if http event type is not a string or an object', () => {
64:  it('should validate the http events "path" property', () => {
80:  it('should validate the http events "method" property', () => {
96:  it('should validate the http events object syntax method is case insensitive', () => {
120:  it('should validate the http events string syntax method is case insensitive', () => {
138:  it('should throw an error if the method is invalid', () => {
155:  it('should filter non-http events', () => {
181:  it('should discard a starting slash from paths', () => {
203:  it('should throw if an authorizer is an invalid value', () => {
221:  it('should throw if an authorizer is an empty object', () => {
239:  it('should throw if an cognito claims are being with a lambda proxy', () => {
247:              integration: 'lambda-proxy',
264:  it('should accept an authorizer as a string', () => {
304:  it('should set authorizer defaults', () => {
327:  it('should accept authorizer config', () => {
355:  it('should accept authorizer config when resultTtlInSeconds is 0', () => {
383:  it('should process cors defaults', () => {
408:  it('should throw if request is malformed', () => {
416:              integration: 'lambda',
427:  it('should throw if request.passThrough is invalid', () => {
435:              integration: 'lambda',
448:  it('should throw if request.template is malformed', () => {
456:              integration: 'lambda',
469:  it('should throw if response is malformed', () => {
477:              integration: 'lambda',
488:  it('should throw if response.headers are malformed', () => {
496:              integration: 'lambda',
509:  it('should throw if cors headers are not an array', () => {
529:  it('should process cors options', () => {
558:  it('should merge all preflight origins, method, headers and allowCredentials for a path', () => {
621:  it('should add default statusCode to custom statusCodes', () => {
629:              integration: 'lambda',
663:  it('should allow custom statusCode with default pattern', () => {
671:              integration: 'lambda',
696:  it('should handle expicit methods', () => {
718:  it('should throw an error if the method is invalid', () => {
735:  it('should set authorizer.arn when provided a name string', () => {
759:  it('should set authorizer.arn when provided an ARN string', () => {
780:  it('should handle authorizer.name object', () => {
809:  it('should handle an authorizer.arn object', () => {
832:  it('should throw an error if the provided config is not an object', () => {
850:  it('should throw an error if the template config is not an object', () => {
870:  it('should process request parameters', () => {
876:              integration: 'lambda',
913:  it('should throw an error if the provided response config is not an object', () => {
931:  it('should throw an error if the response headers are not objects', () => {
951:  it('throw error if authorizer property is not a string or object', () => {
968:  it('throw error if authorizer property is an object but no name or arn provided', () => {
985:  it('should set "AWS_PROXY" as the default integration type', () => {
1000:    expect(validated.events[0].http.integration).to.equal('AWS_PROXY');
1003:  it('should support LAMBDA integration', () => {
1011:              integration: 'LAMBDA',
1018:              integration: 'lambda',
1025:              integration: 'lambda-proxy',
1034:    expect(validated.events[0].http.integration).to.equal('AWS');
1035:    expect(validated.events[1].http.integration).to.equal('AWS');
1036:    expect(validated.events[2].http.integration).to.equal('AWS_PROXY');
1039:  it('should show a warning message when using request / response config with LAMBDA-PROXY', () => {
1047:              integration: 'lambda-proxy',
1073:  it('should remove request/response config with LAMBDA-PROXY', () => {
1081:              integration: 'lambda-proxy',
1105:  it('should throw an error when an invalid integration type was provided', () => {
1113:              integration: 'INVALID',
1123:  it('should accept a valid passThrough', () => {
1131:              integration: 'lambda',
1146:  it('should default pass through to NEVER', () => {
1154:              integration: 'lambda',
8:describe('#compileMethods()', () => {
52:  it('should have request parameters defined when they are set', () => {
114:  it('should create method resources when http events given', () => {
143:  it('should set authorizer config if given as ARN string', () => {
169:  it('should set authorizer config for a cognito user pool', () => {
204:  it('should set claims for a cognito user pool', () => {
232:  it('should set multiple claims for a cognito user pool', () => {
261:  it('should properly set claims for custom properties inside the cognito user pool', () => {
291:  it('should replace the extra claims in the template if there are none', () => {
316:  it('should not create method resources when http events are not given', () => {
326:  it('should create methodLogicalIds array', () => {
348:  it('should set api key as required if private endpoint', () => {
367:  it('should set the correct lambdaUri', () => {
412:  it('should add CORS origins to method only when CORS is enabled', () => {
492:  describe('when dealing with request configuration', () => {
493:    it('should setup a default "application/json" template', () => {
519:    it('should setup a default "application/x-www-form-urlencoded" template', () => {
545:    it('should use defined pass-through behavior', () => {
573:    it('should set custom request templates', () => {
610:    it('should be possible to overwrite default request templates', () => {
642:  describe('when dealing with response configuration', () => {
643:    it('should set the custom headers', () => {
679:    it('should set the custom template', () => {
708:  it('should add method responses for different status codes', () => {
741:  it('should add integration responses for different status codes', () => {
784:  it('should add fall back headers and template to statusCodes', () => {
820:  it('should add custom response codes', () => {
875:  it('should add multiple response templates for a custom response codes', () => {
945:  it('should handle root resource methods', () => {
                template: '$input.path(\'$.foo\')',
                headers: {
                  'Content-Type': 'text/csv',
                },
              },
              404: {
                pattern: '.*"statusCode":404,.*',
                template: {
                  'application/json': '$input.path(\'$.errorMessage\')',
                  'application/xml': '$input.path(\'$.xml.errorMessage\')',
                },
                headers: {
                  'Content-Type': 'text/html',
                },
              },
            },
          },
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[0]
          .ResponseTemplates['application/json']
      ).to.equal("$input.path('$.foo')");
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[0]
          .SelectionPattern
      ).to.equal('');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Content-Type']
      ).to.equal('text/csv');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[1]
          .ResponseTemplates['application/json']
      ).to.equal("$input.path('$.errorMessage')");
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[1]
          .ResponseTemplates['application/xml']
      ).to.equal("$input.path('$.xml.errorMessage')");
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[1]
          .SelectionPattern
      ).to.equal('.*"statusCode":404,.*');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties.Integration.IntegrationResponses[1]
          .ResponseParameters['method.response.header.Content-Type']
      ).to.equal('text/html');
    });
  });

  it('should handle root resource methods', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: '',
          method: 'GET',
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
        .Resources.ApiGatewayMethodGet.Properties.ResourceId).to.deep.equal({
          'Fn::GetAtt': [
            'ApiGatewayRestApi',
            'RootResourceId',
          ],
        });
    });
  });
});

~~~

#### 6. bash

~~~
cd /testbed; grep -n "^#\|proxy\|PROXY\|^  *- \[" docs/providers/aws/events/apigateway.md; grep -rn "integration" docs/providers/aws/guide/serverless.yml.md lib/plugins/aws/info lib/plugins/create/templates | head; git log --oneline -8 -- lib/plugins/aws/package/compile/events/apiGateway lib/plugins/aws/deploy/compile/events/apiGateway; head -20 CHANGELOG.md
~~~

**Result 6**

~~~
exit code 0, 0.2s
10:### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/apigateway)
13:# API Gateway
18:* lambda-proxy (Recommended)
21:The difference between these is `lambda-proxy` automatically passes the content of the HTTP request into your AWS Lambda function (headers, body, etc.) and allows you to configure your response (headers, status code, body) in the code of your AWS Lambda Function.  Whereas, the `lambda` method makes you explicitly define headers, status codes, and more in the configuration of each API Gateway Endpoint (not in code).  We highly recommend using the `lambda-proxy` method if it supports your use-case, since the `lambda` method is highly tedious.
23:By default, the Framework uses the `lambda-proxy` method (i.e., everything is passed into your Lambda), and nothing is required by you to enable it.
25:## Lambda Proxy Integration
27:### Simple HTTP Endpoint
35:# serverless.yml
70:### HTTP Endpoint with Extended Options
75:# serverless.yml
86:### Enabling CORS
90:# serverless.yml
126:If you want to use CORS with the lambda-proxy integration, remember to include the `Access-Control-Allow-*` headers in your headers object, like this:
148:### HTTP Endpoints with Custom Authorizers
254:### Catching Exceptions In Your Lambda Function
258:### Setting API keys for your Rest API
291:## Lambda Integration
295:### Request Parameters
336:### Request templates
338:#### Default Request Templates
357:#### Custom Request Templates
401:#### Pass Through Behavior
434:### Responses
438:#### Custom Response Headers
461:### Custom Response Templates
484:### Status codes
489:#### Available Status Codes
502:#### Using Status Codes
515:#### Custom Status Codes
573:## Setting an HTTP Proxy on API Gateway
575:To set up an HTTP proxy, you'll need two CloudFormation templates, one for the endpoint (known as resource in CF), and
576:one for method. These two templates will work together to construct your proxy. So if you want to set `your-app.com/serverless` as a proxy for `serverless.com`, you'll need the following two templates in your `serverless.yml`:
593:        PathPart: serverless # the endpoint in your API that is set as proxy
603:        HttpMethod: GET # the method of your proxy. Is it GET or POST or ... ?
609:          Uri: http://serverless.com # the URL you want to set a proxy to
614:There's a lot going on in these two templates, but all you need to know to set up a simple proxy is setting the method &
615:endpoint of your proxy, and the URI you want to set a proxy to.
618:`serverless deploy` and that will deploy these custom resources for you along with your service and set up a proxy on your Rest API.
lib/plugins/create/templates/aws-python3/handler.py:16:    # Use this code if you don't use the http event with the LAMBDA-PROXY integration
lib/plugins/create/templates/aws-nodejs/handler.js:14:  // Use this code if you don't use the http event with the LAMBDA-PROXY integration
lib/plugins/create/templates/aws-python/handler.py:16:    # Use this code if you don't use the http event with the LAMBDA-PROXY integration
9631fa9c fixed some tests in package plugin
e38f2258 seperated packaging and deployment
8d348da0 Merge master into PR
0784680f Merge pull request #3304 from jmannau/master
0d7c66fd Fix linting issues
4654ce33 support other properties with colon (e.g. cognito:username)
13c71707 Updated to use _.includes to check if the method includes 'ANY'
2bef69c6 Corrected Access-Control-Allow-Methods for ANY HTTP events
# 1.12.1 (27.04.2017)
- Fix bug when using the package command with the variable system (#3527)

## Meta
- [Comparison since last release](https://github.com/serverless/serverless/compare/v1.12.0...v1.12.1)


# 1.12.0 (26.04.2017)
- Separated packaging and deployment with a new package command (#3344)
- Extend OpenWhisk runtime support (#3454)
- Upgrade gradle wrapper to 3.5 (#3466)
- Fixed bug when using event streams with custom roles (#3457)
- Fixed bug with SNS events (#3443)
- Fixed bug when using custom deployment bucket (#3479)
- Added support for Python 3.6 for Lambda (#3483)
- Added new syntax to specify ARN for SNS events (#3505)

# 1.11.0 (12.04.2017)
- Add CloudWatch Logs Event Source (#3407)
- Add version description from function (#3429)

~~~

#### 7. bash

~~~
cd /testbed; f=lib/plugins/aws/package/compile/events/apiGateway/lib; sed -n 235,262p $f/validate.test.js; sed -n 1000,1175p $f/validate.test.js; sed -n 1,140p $f/method/index.test.js; grep -n "integration" $f/*.js lib/plugins/aws/package/compile/events/apiGateway/index.js | grep -v "validate"
~~~

**Result 7**

~~~
exit code 0, 0.2s

    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
  });

  it('should throw if an cognito claims are being with a lambda proxy', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'foo/bar',
              integration: 'lambda-proxy',
              authorizer: {
                arn: 'arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ',
                claims: [
                  'email',
                  'nickname',
                ],
              },
            },
          },
        ],
      },
    };

    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
  });
    expect(validated.events[0].http.integration).to.equal('AWS_PROXY');
  });

  it('should support LAMBDA integration', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'users/list',
              integration: 'LAMBDA',
            },
          },
          {
            http: {
              method: 'PUT',
              path: 'users/list',
              integration: 'lambda',
            },
          },
          {
            http: {
              method: 'POST',
              path: 'users/list',
              integration: 'lambda-proxy',
            },
          },
        ],
      },
    };

    const validated = awsCompileApigEvents.validate();
    expect(validated.events).to.be.an('Array').with.length(3);
    expect(validated.events[0].http.integration).to.equal('AWS');
    expect(validated.events[1].http.integration).to.equal('AWS');
    expect(validated.events[2].http.integration).to.equal('AWS_PROXY');
  });

  it('should show a warning message when using request / response config with LAMBDA-PROXY', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'users/list',
              integration: 'lambda-proxy',
              request: {
                template: {
                  'template/1': '{ "stage" : "$context.stage" }',
                  'template/2': '{ "httpMethod" : "$context.httpMethod" }',
                },
              },
              response: {
                template: "$input.path('$.foo')",
              },
            },
          },
        ],
      },
    };
    // initialize so we get the log method from the CLI in place
    serverless.init();

    const logStub = sinon.stub(serverless.cli, 'log');

    awsCompileApigEvents.validate();

    expect(logStub.calledOnce).to.be.equal(true);
    expect(logStub.args[0][0].length).to.be.at.least(1);
  });

  it('should remove request/response config with LAMBDA-PROXY', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'users/list',
              integration: 'lambda-proxy',
              request: {
                template: {
                  'template/1': '{ "stage" : "$context.stage" }',
                },
              },
              response: {},
            },
          },
        ],
      },
    };
    // initialize so we get the log method from the CLI in place
    serverless.init();

    // don't want to print the logs in this test
    sinon.stub(serverless.cli, 'log');

    const validated = awsCompileApigEvents.validate();
    expect(validated.events).to.be.an('Array').with.length(1);
    expect(validated.events[0].http.request).to.equal(undefined);
    expect(validated.events[0].http.response).to.equal(undefined);
  });

  it('should throw an error when an invalid integration type was provided', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'users/list',
              integration: 'INVALID',
            },
          },
        ],
      },
    };

    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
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
    expect(validated.events).to.be.an('Array').with.length(1);
    expect(validated.events[0].http.request.passThrough).to.equal('WHEN_NO_MATCH');
  });

  it('should default pass through to NEVER', () => {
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
    expect(validated.events).to.be.an('Array').with.length(1);
    expect(validated.events[0].http.request.passThrough).to.equal('NEVER');
  });
});
'use strict';

const expect = require('chai').expect;
const AwsCompileApigEvents = require('../../index');
const Serverless = require('../../../../../../../../Serverless');
const AwsProvider = require('../../../../../../provider/awsProvider');

describe('#compileMethods()', () => {
  let serverless;
  let awsCompileApigEvents;

  beforeEach(() => {
    serverless = new Serverless();
    serverless.setProvider('aws', new AwsProvider(serverless));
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
    const options = {
      stage: 'dev',
      region: 'us-east-1',
    };
    awsCompileApigEvents = new AwsCompileApigEvents(serverless, options);
    awsCompileApigEvents.validated = {};
    awsCompileApigEvents.apiGatewayRestApiLogicalId = 'ApiGatewayRestApi';
    awsCompileApigEvents.apiGatewayResourceLogicalIds = {
      'users/create': 'ApiGatewayResourceUsersCreate',
      'users/list': 'ApiGatewayResourceUsersList',
      'users/update': 'ApiGatewayResourceUsersUpdate',
      'users/delete': 'ApiGatewayResourceUsersDelete',
    };
    awsCompileApigEvents.apiGatewayResourceNames = {
      'users/create': 'UsersCreate',
      'users/list': 'UsersList',
      'users/update': 'UsersUpdate',
      'users/delete': 'UsersDelete',
    };
  });

  it('should have request parameters defined when they are set', () => {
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
              'method.request.header.foo': true,
              'method.request.header.bar': false,
              'method.request.path.foo': true,
              'method.request.path.bar': false,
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
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .RequestParameters['method.request.header.foo']
      ).to.equal(true);
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .RequestParameters['method.request.header.bar']
      ).to.equal(false);
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .RequestParameters['method.request.querystring.foo']
      ).to.equal(true);
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .RequestParameters['method.request.querystring.bar']
      ).to.equal(false);
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .RequestParameters['method.request.path.foo']
      ).to.equal(true);
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .RequestParameters['method.request.path.bar']
      ).to.equal(false);
    });
  });

  it('should create method resources when http events given', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          path: 'users/create',
          method: 'post',
        },
      },
      {
        functionName: 'Second',
        http: {
          method: 'get',
          path: 'users/list',
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Type
      ).to.equal('AWS::ApiGateway::Method');
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Type
      ).to.equal('AWS::ApiGateway::Method');
    });
lib/plugins/aws/package/compile/events/apiGateway/index.js:15:const getMethodIntegration = require('./lib/method/integration');

~~~

#### 8. bash

~~~
cd /testbed; sed -n 10,26p docs/providers/aws/events/apigateway.md; sed -n 286,336p docs/providers/aws/events/apigateway.md; sed -n 565,640p docs/providers/aws/events/apigateway.md; grep -rn "http:" -A8 docs/providers/aws/guide/serverless.yml.md
~~~

**Result 8**

~~~
exit code 0, 0.2s
### [Read this on the main serverless docs site](https://www.serverless.com/framework/docs/providers/aws/events/apigateway)
<!-- DOCS-SITE-LINK:END -->

# API Gateway

To create HTTP endpoints as Event sources for your AWS Lambda Functions, use the Serverless Framework's easy AWS API Gateway Events syntax.

There are two ways you can configure your HTTP endpoints to integrate with your AWS Lambda Functions:
* lambda-proxy (Recommended)
* lambda

The difference between these is `lambda-proxy` automatically passes the content of the HTTP request into your AWS Lambda function (headers, body, etc.) and allows you to configure your response (headers, status code, body) in the code of your AWS Lambda Function.  Whereas, the `lambda` method makes you explicitly define headers, status codes, and more in the configuration of each API Gateway Endpoint (not in code).  We highly recommend using the `lambda-proxy` method if it supports your use-case, since the `lambda` method is highly tedious.

By default, the Framework uses the `lambda-proxy` method (i.e., everything is passed into your Lambda), and nothing is required by you to enable it.

## Lambda Proxy Integration


Please note that those are the API keys names, not the actual values. Once you deploy your service, the value of those API keys will be auto generated by AWS and printed on the screen for you to use.

Clients connecting to this Rest API will then need to set any of these API keys values in the `x-api-key` header of their request. This is only necessary for functions where the `private` property is set to true.

## Lambda Integration

This method is more complicated and involves a lot more configuration of the `http` event syntax.

### Request Parameters

To pass optional and required parameters to your functions, so you can use them in API Gateway tests and SDK generation, marking them as `true` will make them required, `false` will make them optional.

```yml
functions:
  create:
    handler: posts.create
    events:
      - http:
          path: posts/create
          method: post
          integration: lambda
          request:
            parameters:
              querystrings:
                url: true
              headers:
                foo: false
                bar: true
              paths:
                bar: false
```

In order for path variables to work, API Gateway also needs them in the method path itself, like so:

```yml
functions:
  create:
    handler: posts.post_detail
    events:
      - http:
          path: posts/{id}
          method: get
          integration: lambda
          request:
            parameters:
              paths:
                id: true
```

### Request templates
                    pattern: '.*"statusCode":409,.*' # JSON response
                    template:
                      application/json: $input.path("$.errorMessage") # JSON return object
                      application/xml: $input.path("$.body.errorMessage") # XML return object
                    headers:
                      Content-Type: "'application/json+hal'"
```

## Setting an HTTP Proxy on API Gateway

To set up an HTTP proxy, you'll need two CloudFormation templates, one for the endpoint (known as resource in CF), and
one for method. These two templates will work together to construct your proxy. So if you want to set `your-app.com/serverless` as a proxy for `serverless.com`, you'll need the following two templates in your `serverless.yml`:

```yml
service: service-name
provider: aws
functions:
  ...

resources:
  Resources:
    ProxyResource:
      Type: AWS::ApiGateway::Resource
      Properties:
        ParentId:
          Fn::GetAtt:
            - ApiGatewayRestApi # our default Rest API logical ID
            - RootResourceId
        PathPart: serverless # the endpoint in your API that is set as proxy
        RestApiId:
          Ref: ApiGatewayRestApi
    ProxyMethod:
      Type: AWS::ApiGateway::Method
      Properties:
        ResourceId:
          Ref: ProxyResource
        RestApiId:
          Ref: ApiGatewayRestApi
        HttpMethod: GET # the method of your proxy. Is it GET or POST or ... ?
        MethodResponses:
          - StatusCode: 200
        Integration:
          IntegrationHttpMethod: POST
          Type: HTTP
          Uri: http://serverless.com # the URL you want to set a proxy to
          IntegrationResponses:
            - StatusCode: 200
```

There's a lot going on in these two templates, but all you need to know to set up a simple proxy is setting the method &
endpoint of your proxy, and the URI you want to set a proxy to.

Now that you have these two CloudFormation templates defined in your `serverless.yml` file, you can simply run
`serverless deploy` and that will deploy these custom resources for you along with your service and set up a proxy on your Rest API.
80:      - http: # This creates an API Gateway HTTP endpoint which can be used to trigger this function.  Learn more in "events/apigateway"
81-          path: users/create # Path for this endpoint
82-          method: get # HTTP method for this endpoint
83-          cors: true # Turn on CORS for this endpoint, but don't forget to return the right header in your response
84-          private: true # Requires clients to add API keys values in the `x-api-key` header of their request
85-          authorizer: # An AWS API Gateway custom authorizer function
86-            name: authorizerFunc # The name of the authorizer function (must be in this service)
87-            arn:  xxx:xxx:Lambda-Name # Can be used instead of name to reference a function outside of service
88-            resultTtlInSeconds: 0
--
162:      Export: ${self:service}:${opt:stage}:UsersTableArn # see Fn::ImportValue to use in other services and http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html for documentation on use.
163-```

~~~

**Assistant**

~~~
Before touching the source, I'll write the tests. They use the `http` event's existing `integration` and `request` settings.
~~~

#### 9. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js",
 "old": "  it('should throw an error when an invalid integration type was provided', () => {",
 "new": "  describe('when using the HTTP integrations', () => {\n    const setHttpEvents = (httpEvents) => {\n      awsCompileApigEvents.serverless.service.functions = {\n        first: {\n          events: httpEvents.map(http => ({ http })),\n        },\n      };\n    };\n    const uri = 'http://myapp.com/oldEndpoint/';\n\n    it('should support all spellings of the integration types', () => {\n      const integrations = {\n        'http-proxy': 'HTTP_PROXY',\n        'HTTP-PROXY': 'HTTP_PROXY',\n        http_proxy: 'HTTP_PROXY',\n        HTTP_PROXY: 'HTTP_PROXY',\n        http: 'HTTP',\n        HTTP: 'HTTP',\n        aws: 'AWS',\n        AWS_PROXY: 'AWS_PROXY',\n        lambda_proxy: 'AWS_PROXY',\n      };\n      Object.keys(integrations).forEach((integration) => {\n        setHttpEvents([{ method: 'GET', path: 'users/list', integration, request: { uri } }]);\n        serverless.cli = { log: sinon.stub() };\n\n        const validated = awsCompileApigEvents.validate();\n        expect(validated.events[0].http.integration).to.equal(integrations[integration]);\n      });\n    });\n\n    it('should keep uri, method and parameters with HTTP-PROXY without a warning', () => {\n      setHttpEvents([{\n        method: 'GET',\n        path: 'users/{id}',\n        integration: 'http-proxy',\n        request: { uri, method: 'get', parameters: { paths: { id: true } } },\n      }]);\n      serverless.cli = { log: sinon.stub() };\n\n      const validated = awsCompileApigEvents.validate();\n      expect(validated.events[0].http.request).to.deep.equal({\n        uri,\n        method: 'get',\n        parameters: { 'method.request.path.id': true },\n      });\n      expect(serverless.cli.log.called).to.equal(false);\n    });\n\n    it('should warn about and remove unsupported request / response config with HTTP-PROXY', () => {\n      setHttpEvents([{\n        method: 'GET',\n        path: 'users/list',\n        integration: 'http-proxy',\n        request: { uri, passThrough: 'NEVER', template: { 'template/1': '{}' } },\n        response: { template: \"$input.path('$.foo')\" },\n      }]);\n      serverless.cli = { log: sinon.stub() };\n\n      const validated = awsCompileApigEvents.validate();\n      expect(validated.events[0].http.request).to.deep.equal({ uri });\n      expect(validated.events[0].http.response).to.equal(undefined);\n      expect(serverless.cli.log.calledOnce).to.equal(true);\n      expect(serverless.cli.log.args[0][0]).to.match(/HTTP-PROXY/);\n    });\n\n    it('should throw an error if no request uri is given', () => {\n      ['http', 'http-proxy'].forEach((integration) => {\n        [undefined, null, {}, { uri: '' }, { method: 'get' }].forEach((request) => {\n          setHttpEvents([{ method: 'GET', path: 'users/list', integration, request }]);\n          expect(() => awsCompileApigEvents.validate()).to.throw(Error, /uri/);\n        });\n      });\n    });\n\n    it('should throw if cognito claims are used with HTTP-PROXY', () => {\n      setHttpEvents([{\n        method: 'GET',\n        path: 'users/list',\n        integration: 'http-proxy',\n        request: { uri },\n        authorizer: {\n          arn: 'arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ',\n          claims: ['email'],\n        },\n      }]);\n      expect(() => awsCompileApigEvents.validate()).to.throw(Error, /claims/);\n    });\n\n    it('should process cors with HTTP-PROXY', () => {\n      setHttpEvents([{\n        method: 'GET', path: 'users/list', integration: 'http-proxy', request: { uri }, cors: true,\n      }]);\n      const validated = awsCompileApigEvents.validate();\n      expect(validated.corsPreflight['users/list'].methods).to.deep.equal(['OPTIONS', 'GET']);\n    });\n\n    it('should map the status codes of the backend by default with HTTP', () => {\n      setHttpEvents([{\n        method: 'GET', path: 'users/list', integration: 'http', request: { uri },\n      }]);\n      const http = awsCompileApigEvents.validate().events[0].http;\n      expect(http.request).to.deep.equal({ uri });\n      expect(http.response.statusCodes['200']).to.deep.equal({ pattern: '' });\n      expect(http.response.statusCodes['404']).to.deep.equal({ pattern: '404' });\n    });\n\n    it('should use the given request / response config with HTTP', () => {\n      setHttpEvents([{\n        method: 'GET',\n        path: 'users/list',\n        integration: 'http',\n        request: { uri, passThrough: 'WHEN_NO_TEMPLATES' },\n        response: { statusCodes: { 404: { pattern: '4\\\\d{2}' } } },\n      }]);\n      const http = awsCompileApigEvents.validate().events[0].http;\n      expect(http.request.passThrough).to.equal('WHEN_NO_TEMPLATES');\n      expect(http.response.statusCodes).to.deep.equal({\n        200: { pattern: '' },\n        404: { pattern: '4\\\\d{2}' },\n      });\n    });\n  });\n\n  it('should throw an error when an invalid integration type was provided', () => {"
}
~~~

**Result 9**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js",
 "old": "  it('should add CORS origins to method only when CORS is enabled', () => {",
 "new": "  describe('when using the HTTP integrations', () => {\n    const uri = 'http://myapp.com/oldEndpoint/';\n    const compile = (http) => {\n      awsCompileApigEvents.validated.events = [\n        {\n          functionName: 'First',\n          http: Object.assign({ path: 'users/create', method: 'post' }, http),\n        },\n      ];\n      return awsCompileApigEvents.compileMethods().then(() =>\n        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate\n          .Resources.ApiGatewayMethodUsersCreatePost.Properties);\n    };\n\n    it('should set the uri and default to the method of the endpoint with HTTP_PROXY', () =>\n      compile({ integration: 'HTTP_PROXY', request: { uri } }).then((properties) => {\n        expect(properties.HttpMethod).to.equal('POST');\n        expect(properties.MethodResponses).to.deep.equal([]);\n        expect(properties.Integration).to.deep.equal({\n          IntegrationHttpMethod: 'POST',\n          Type: 'HTTP_PROXY',\n          Uri: uri,\n        });\n      })\n    );\n\n    it('should use the request method for the backend', () =>\n      compile({ integration: 'HTTP_PROXY', request: { uri, method: 'get' } })\n        .then((properties) => {\n          expect(properties.HttpMethod).to.equal('POST');\n          expect(properties.Integration.IntegrationHttpMethod).to.equal('GET');\n        })\n    );\n\n    it('should forward request parameters to the backend', () =>\n      compile({\n        integration: 'HTTP_PROXY',\n        request: { uri: 'http://myapp.com/{id}', parameters: { 'method.request.path.id': true } },\n      }).then((properties) => {\n        expect(properties.RequestParameters).to.deep.equal({ 'method.request.path.id': true });\n        expect(properties.Integration.RequestParameters).to.deep.equal({\n          'integration.request.path.id': 'method.request.path.id',\n        });\n      })\n    );\n\n    it('should set request templates and responses with HTTP', () =>\n      compile({\n        integration: 'HTTP',\n        request: { uri, template: { 'application/json': '{}' }, passThrough: 'NEVER' },\n        response: { statusCodes: { 200: { pattern: '' } } },\n      }).then((properties) => {\n        expect(properties.MethodResponses[0].StatusCode).to.equal(200);\n        expect(properties.Integration.Type).to.equal('HTTP');\n        expect(properties.Integration.Uri).to.equal(uri);\n        expect(properties.Integration.PassthroughBehavior).to.equal('NEVER');\n        expect(properties.Integration.RequestTemplates).to.deep.equal({ 'application/json': '{}' });\n        expect(properties.Integration.IntegrationResponses[0].StatusCode).to.equal(200);\n      })\n    );\n\n    it('should not send the default lambda templates to the backend with HTTP', () =>\n      compile({\n        integration: 'HTTP',\n        request: { uri },\n        response: { statusCodes: { 200: { pattern: '' } } },\n      }).then((properties) => {\n        expect(properties.Integration.RequestTemplates).to.deep.equal({});\n      })\n    );\n  });\n\n  it('should add CORS origins to method only when CORS is enabled', () => {"
}
~~~

**Result 10**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
cd /testbed; npx mocha --require=sinon-bluebird -R dot --recursive 'lib/plugins/aws/package/compile/events/apiGateway/**/*.test.js' 2>&1 | grep -v "^ *at " | head -90
~~~

**Result 11**

~~~
exit code 0, 3.1s


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!!!!․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!!!!!!!

  97 passing (1s)
  13 failing

  1) #compileMethods() when using the HTTP integrations should set the uri and default to the method of the endpoint with HTTP_PROXY:

      AssertionError: expected { Object (IntegrationHttpMethod, Type, ...) } to deeply equal { Object (IntegrationHttpMethod, Type, ...) }
      + expected - actual

       {
         "IntegrationHttpMethod": "POST"
         "Type": "HTTP_PROXY"
      -  "Uri": {
      -    "Fn::Join": [
      -      ""
      -      [
      -        "arn:aws:apigateway:"
      -        {
      -          "Ref": "AWS::Region"
      -        }
      -        ":lambda:path/2015-03-31/functions/"
      -        {
      -          "Fn::GetAtt": [
      -            "FirstLambdaFunction"
      -            "Arn"
      -          ]
      -        }
      -        "/invocations"
      -      ]
      -    ]
      -  }
      +  "Uri": "http://myapp.com/oldEndpoint/"
       }


  2) #compileMethods() when using the HTTP integrations should use the request method for the backend:

      AssertionError: expected 'POST' to equal 'GET'
      + expected - actual

      -POST
      +GET


  3) #compileMethods() when using the HTTP integrations should forward request parameters to the backend:
     AssertionError: expected undefined to deeply equal { Object (integration.request.path.id) }

  4) #compileMethods() when using the HTTP integrations should set request templates and responses with HTTP:
     TypeError: Cannot read properties of undefined (reading 'StatusCode')

  5) #compileMethods() when using the HTTP integrations should not send the default lambda templates to the backend with HTTP:
     AssertionError: expected undefined to deeply equal {}

  6) #validate() when using the HTTP integrations should support all spellings of the integration types:
     ServerlessError: Invalid APIG integration "http-proxy" in function "first". Supported integrations are: lambda, lambda-proxy.

  7) #validate() when using the HTTP integrations should keep uri, method and parameters with HTTP-PROXY without a warning:
     ServerlessError: Invalid APIG integration "http-proxy" in function "first". Supported integrations are: lambda, lambda-proxy.

  8) #validate() when using the HTTP integrations should warn about and remove unsupported request / response config with HTTP-PROXY:
     ServerlessError: Invalid APIG integration "http-proxy" in function "first". Supported integrations are: lambda, lambda-proxy.

  9) #validate() when using the HTTP integrations should throw an error if no request uri is given:
     AssertionError: expected [Function] to throw error matching /uri/ but got 'Invalid APIG integration "http" in function "first". Supported integrations are: lambda, lambda-proxy.'

  10) #validate() when using the HTTP integrations should throw if cognito claims are used with HTTP-PROXY:
     AssertionError: expected [Function] to throw error matching /claims/ but got 'Invalid APIG integration "http-proxy" in function "undefined". Supported integrations are: lambda, lambda-proxy.'

  11) #validate() when using the HTTP integrations should process cors with HTTP-PROXY:
     ServerlessError: Invalid APIG integration "http-proxy" in function "first". Supported integrations are: lambda, lambda-proxy.

  12) #validate() when using the HTTP integrations should map the status codes of the backend by default with HTTP:
     ServerlessError: Invalid APIG integration "http" in function "first". Supported integrations are: lambda, lambda-proxy.

  13) #validate() when using the HTTP integrations should use the given request / response config with HTTP:
     ServerlessError: Invalid APIG integration "http" in function "first". Supported integrations are: lambda, lambda-proxy.




~~~

#### 12. bash

~~~
cd /testbed/lib/plugins/aws/package/compile/events/apiGateway/lib; grep -n "http.integration = this" -A52 validate.js
~~~

**Result 12**

~~~
exit code 0, 0.1s
66:          http.integration = this.getIntegration(http, functionName);
67-
68-          if (http.integration === 'AWS') {
69-            if (http.request) {
70-              http.request = this.getRequest(http);
71-
72-              if (http.request.parameters) {
73-                http.request.parameters = this.getRequestParameters(http.request);
74-              }
75-            } else {
76-              http.request = {};
77-            }
78-
79-            http.request.passThrough = this.getRequestPassThrough(http);
80-
81-            if (http.response) {
82-              http.response = this.getResponse(http);
83-            } else {
84-              http.response = {};
85-            }
86-
87-            if (http.response.statusCodes) {
88-              http.response.statusCodes = _.assign({}, http.response.statusCodes);
89-
90-              if (!_.some(http.response.statusCodes, code => code.pattern === '')) {
91-                http.response.statusCodes['200'] = DEFAULT_STATUS_CODES['200'];
92-              }
93-            } else {
94-              http.response.statusCodes = DEFAULT_STATUS_CODES;
95-            }
96-          } else if (http.integration === 'AWS_PROXY') {
97-           // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
98-            if (http.request || http.response) {
99-              const warningMessage = [
100-                'Warning! You\'re using the LAMBDA-PROXY in combination with request / response',
101-                ` configuration in your function "${functionName}".`,
102-                ' Serverless will remove this configuration automatically before deployment.',
103-              ].join('');
104-              this.serverless.cli.log(warningMessage);
105-
106-              delete http.request;
107-              delete http.response;
108-            }
109-          }
110-
111-          events.push({
112-            functionName,
113-            http,
114-          });
115-        }
116-      });
117-    });
118-

~~~

#### 13. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "module.exports = {\n  validate() {",
 "new": "// HTTP backends are matched by their status code rather than by a Lambda error message\nconst DEFAULT_HTTP_STATUS_CODES = _.mapValues(DEFAULT_STATUS_CODES,\n  (config, statusCode) => ({ pattern: config.pattern && statusCode }));\n\n// maps the (normalized) integrations a user can enter to the API Gateway integration types\nconst INTEGRATION_TYPES = {\n  LAMBDA: 'AWS',\n  LAMBDA_PROXY: 'AWS_PROXY',\n  AWS: 'AWS',\n  AWS_PROXY: 'AWS_PROXY',\n  HTTP: 'HTTP',\n  HTTP_PROXY: 'HTTP_PROXY',\n};\n\nmodule.exports = {\n  validate() {"
}
~~~

**Result 13**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "          if (http.integration === 'AWS') {\n            if (http.request) {",
 "new": "          const isHttpIntegration = _.includes(['HTTP', 'HTTP_PROXY'], http.integration);\n\n          if (isHttpIntegration && !_.get(http, 'request.uri')) {\n            const errorMessage = [\n              `Missing \"request.uri\" property in function \"${functionName}\"`,\n              ' for http event in serverless.yml.',\n              ' The http and http-proxy integrations need the uri of the HTTP endpoint',\n              ' requests should be forwarded to.',\n              ' Please check the docs for more info.',\n            ].join('');\n            throw new this.serverless.classes.Error(errorMessage);\n          }\n\n          if (http.integration === 'AWS' || http.integration === 'HTTP') {\n            if (http.request) {"
}
~~~

**Result 14**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "            http.request.passThrough = this.getRequestPassThrough(http);\n",
 "new": "            // without templates \"NEVER\" would reject every request, so it's no default for HTTP\n            if (http.integration === 'AWS' || http.request.passThrough) {\n              http.request.passThrough = this.getRequestPassThrough(http);\n            }\n"
}
~~~

**Result 15**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "              http.response.statusCodes = DEFAULT_STATUS_CODES;\n            }",
 "new": "              http.response.statusCodes = isHttpIntegration\n                ? DEFAULT_HTTP_STATUS_CODES\n                : DEFAULT_STATUS_CODES;\n            }"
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
 "old": "              delete http.request;\n              delete http.response;\n            }\n          }",
 "new": "              delete http.request;\n              delete http.response;\n            }\n          } else if (http.integration === 'HTTP_PROXY') {\n            const supportedRequest = _.pick(http.request, ['uri', 'method', 'parameters']);\n\n            // show a warning when config is used which has no effect with HTTP_PROXY (HTTP-PROXY)\n            if (http.response || _.size(supportedRequest) !== _.size(http.request)) {\n              const warningMessage = [\n                'Warning! You\\'re using the HTTP-PROXY in combination with response configuration',\n                ' or request configuration other than \"uri\", \"method\" and \"parameters\"',\n                ` in your function \"${functionName}\".`,\n                ' Serverless will remove this configuration automatically before deployment.',\n              ].join('');\n              this.serverless.cli.log(warningMessage);\n\n              delete http.response;\n            }\n\n            http.request = supportedRequest;\n            if (http.request.parameters) {\n              http.request.parameters = this.getRequestParameters(http.request);\n            }\n          }"
}
~~~

**Result 17**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "    const integration = this.getIntegration(http);\n    if (integration === 'AWS_PROXY'\n        && typeof arn === 'string' && arn.match(/^arn:aws:cognito-idp/) && authorizer.claims) {\n      const errorMessage = [\n        'Cognito claims can\\'t be retrieved when using lambda-proxy as the integration type',\n      ];",
 "new": "    const integration = this.getIntegration(http, functionName);\n    if (_.includes(['AWS_PROXY', 'HTTP_PROXY'], integration)\n        && typeof arn === 'string' && arn.match(/^arn:aws:cognito-idp/) && authorizer.claims) {\n      const integrationName = integration === 'AWS_PROXY' ? 'lambda-proxy' : 'http-proxy';\n      const errorMessage = [\n        `Cognito claims can't be retrieved when using ${integrationName} as the integration type`,\n      ];"
}
~~~

**Result 18**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js",
 "old": "      const allowedIntegrations = [\n        'LAMBDA-PROXY', 'LAMBDA',\n      ];\n      // normalize the integration for further processing\n      const normalizedIntegration = http.integration.toUpperCase();\n      // check if the user has entered a non-valid integration\n      if (allowedIntegrations.indexOf(normalizedIntegration) === NOT_FOUND) {\n        const errorMessage = [\n          `Invalid APIG integration \"${http.integration}\"`,\n          ` in function \"${functionName}\".`,\n          ' Supported integrations are: lambda, lambda-proxy.',\n        ].join('');\n        throw new this.serverless.classes.Error(errorMessage);\n      }\n      if (normalizedIntegration === 'LAMBDA') {\n        return 'AWS';\n      }\n    }",
 "new": "      // normalize the integration for further processing\n      const normalizedIntegration = http.integration.toUpperCase().replace('-', '_');\n      // check if the user has entered a non-valid integration\n      if (!_.has(INTEGRATION_TYPES, normalizedIntegration)) {\n        const errorMessage = [\n          `Invalid APIG integration \"${http.integration}\"`,\n          ` in function \"${functionName}\".`,\n          ' Supported integrations are: lambda, lambda-proxy, http, http-proxy,',\n          ' aws, aws-proxy.',\n        ].join('');\n        throw new this.serverless.classes.Error(errorMessage);\n      }\n      return INTEGRATION_TYPES[normalizedIntegration];\n    }"
}
~~~

**Result 19**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/responses.js",
 "old": "    if (http.integration === 'AWS') {",
 "new": "    if (http.integration === 'AWS' || http.integration === 'HTTP') {"
}
~~~

**Result 20**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/responses.js (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "    const integration = {\n      IntegrationHttpMethod: 'POST',\n      Type: http.integration,\n      Uri: {\n        'Fn::Join': ['',\n          [\n            'arn:aws:apigateway:',\n            { Ref: 'AWS::Region' },\n            ':lambda:path/2015-03-31/functions/',\n            { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },\n            '/invocations',\n          ],\n        ],\n      },\n    };\n\n    if (http.integration === 'AWS') {",
 "new": "    const integration = {\n      Type: http.integration,\n    };\n\n    if (http.integration === 'HTTP' || http.integration === 'HTTP_PROXY') {\n      const request = http.request || {};\n\n      _.assign(integration, {\n        IntegrationHttpMethod: (request.method || http.method).toUpperCase(),\n        Uri: request.uri,\n      });\n\n      if (!_.isEmpty(request.parameters)) {\n        integration.RequestParameters = this.getIntegrationRequestParameters(request.parameters);\n      }\n    } else {\n      _.assign(integration, {\n        // Lambda functions are always invoked via POST\n        IntegrationHttpMethod: 'POST',\n        Uri: {\n          'Fn::Join': ['',\n            [\n              'arn:aws:apigateway:',\n              { Ref: 'AWS::Region' },\n              ':lambda:path/2015-03-31/functions/',\n              { 'Fn::GetAtt': [lambdaLogicalId, 'Arn'] },\n              '/invocations',\n            ],\n          ],\n        },\n      });\n    }\n\n    if (http.integration === 'AWS' || http.integration === 'HTTP') {"
}
~~~

**Result 21**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "  getIntegrationResponses(http) {",
 "new": "  // forwards the parameters of the method request to the backend, e.g.\n  // \"method.request.path.id\" is passed on as \"integration.request.path.id\"\n  getIntegrationRequestParameters(parameters) {\n    return _.reduce(_.keys(parameters), (integrationParameters, parameter) =>\n      _.assign(integrationParameters, {\n        [parameter.replace(/^method\\./, 'integration.')]: parameter,\n      }), {});\n  },\n\n  getIntegrationResponses(http) {"
}
~~~

**Result 22**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js",
 "old": "    // default request templates\n    const integrationRequestTemplates = {\n      'application/json': this.DEFAULT_JSON_REQUEST_TEMPLATE,\n      'application/x-www-form-urlencoded': this.DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE,\n    };",
 "new": "    // default request templates (they create a Lambda event, HTTP backends get the plain request)\n    const integrationRequestTemplates = http.integration === 'HTTP' ? {} : {\n      'application/json': this.DEFAULT_JSON_REQUEST_TEMPLATE,\n      'application/x-www-form-urlencoded': this.DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE,\n    };"
}
~~~

**Result 23**

~~~
Edited lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js (1 replacement(s)).
~~~

#### 24. bash

~~~
cd /testbed; cat > /tmp/new.txt <<'E'
E
npx mocha --require=sinon-bluebird -R dot --recursive 'lib/plugins/aws/**/*.test.js' 2>&1 | grep -v "^ *at " | tail -40; npx eslint lib/plugins/aws/package; git diff lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js | head -120; grep -n "Setting an HTTP Proxy" -B3 docs -r; grep -rn "setting-an-http-proxy" docs README.md
~~~

**Result 24**

~~~
exit code 1, 27.8s
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․Serverless: Creating Stack...
․Serverless: Creating Stack...
․Serverless: Creating Stack...
․Serverless: Updating Stack...
․Serverless: Updating Stack...
․Serverless: Updating Stack...
․Serverless: Updating Stack...
․․․․․․․․․․․․․․․․․․․․․․․․․․․․testtest․testtest․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․/bin/sh: 1: npm: not found
․/bin/sh: 1: npm: not found
․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․Serverless: 'Too many requests' received, sleeping 5 seconds
․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․Serverless: Getting all objects in S3 bucket...
․Serverless: Getting all objects in S3 bucket...
․Serverless: Removing objects in S3 bucket...
․Serverless: Removing objects in S3 bucket...
․․Serverless: Removing Stack...
․Serverless: Removing Stack...
․․․․․․․․․․․․․․․․

  642 passing (22s)
  3 failing

  1) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  2) AwsInvokeLocal #extendedValidate() should not throw error when there are no input data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  3) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.



(node:786) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:786) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:786) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
diff --git a/lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js b/lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
index 60c3f1eb..f0fb4e45 100644
--- a/lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
+++ b/lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
@@ -33,6 +33,20 @@ const DEFAULT_STATUS_CODES = {
   },
 };

+// HTTP backends are matched by their status code rather than by a Lambda error message
+const DEFAULT_HTTP_STATUS_CODES = _.mapValues(DEFAULT_STATUS_CODES,
+  (config, statusCode) => ({ pattern: config.pattern && statusCode }));
+
+// maps the (normalized) integrations a user can enter to the API Gateway integration types
+const INTEGRATION_TYPES = {
+  LAMBDA: 'AWS',
+  LAMBDA_PROXY: 'AWS_PROXY',
+  AWS: 'AWS',
+  AWS_PROXY: 'AWS_PROXY',
+  HTTP: 'HTTP',
+  HTTP_PROXY: 'HTTP_PROXY',
+};
+
 module.exports = {
   validate() {
     const events = [];
@@ -65,7 +79,20 @@ module.exports = {

           http.integration = this.getIntegration(http, functionName);

-          if (http.integration === 'AWS') {
+          const isHttpIntegration = _.includes(['HTTP', 'HTTP_PROXY'], http.integration);
+
+          if (isHttpIntegration && !_.get(http, 'request.uri')) {
+            const errorMessage = [
+              `Missing "request.uri" property in function "${functionName}"`,
+              ' for http event in serverless.yml.',
+              ' The http and http-proxy integrations need the uri of the HTTP endpoint',
+              ' requests should be forwarded to.',
+              ' Please check the docs for more info.',
+            ].join('');
+            throw new this.serverless.classes.Error(errorMessage);
+          }
+
+          if (http.integration === 'AWS' || http.integration === 'HTTP') {
             if (http.request) {
               http.request = this.getRequest(http);

@@ -76,7 +103,10 @@ module.exports = {
               http.request = {};
             }

-            http.request.passThrough = this.getRequestPassThrough(http);
+            // without templates "NEVER" would reject every request, so it's no default for HTTP
+            if (http.integration === 'AWS' || http.request.passThrough) {
+              http.request.passThrough = this.getRequestPassThrough(http);
+            }

             if (http.response) {
               http.response = this.getResponse(http);
@@ -91,7 +121,9 @@ module.exports = {
                 http.response.statusCodes['200'] = DEFAULT_STATUS_CODES['200'];
               }
             } else {
-              http.response.statusCodes = DEFAULT_STATUS_CODES;
+              http.response.statusCodes = isHttpIntegration
+                ? DEFAULT_HTTP_STATUS_CODES
+                : DEFAULT_STATUS_CODES;
             }
           } else if (http.integration === 'AWS_PROXY') {
            // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
@@ -106,6 +138,26 @@ module.exports = {
               delete http.request;
               delete http.response;
             }
+          } else if (http.integration === 'HTTP_PROXY') {
+            const supportedRequest = _.pick(http.request, ['uri', 'method', 'parameters']);
+
+            // show a warning when config is used which has no effect with HTTP_PROXY (HTTP-PROXY)
+            if (http.response || _.size(supportedRequest) !== _.size(http.request)) {
+              const warningMessage = [
+                'Warning! You\'re using the HTTP-PROXY in combination with response configuration',
+                ' or request configuration other than "uri", "method" and "parameters"',
+                ` in your function "${functionName}".`,
+                ' Serverless will remove this configuration automatically before deployment.',
+              ].join('');
+              this.serverless.cli.log(warningMessage);
+
+              delete http.response;
+            }
+
+            http.request = supportedRequest;
+            if (http.request.parameters) {
+              http.request.parameters = this.getRequestParameters(http.request);
+            }
           }

           events.push({
@@ -230,11 +282,12 @@ module.exports = {
       identitySource = 'method.request.header.Authorization';
     }

-    const integration = this.getIntegration(http);
-    if (integration === 'AWS_PROXY'
+    const integration = this.getIntegration(http, functionName);
+    if (_.includes(['AWS_PROXY', 'HTTP_PROXY'], integration)
         && typeof arn === 'string' && arn.match(/^arn:aws:cognito-idp/) && authorizer.claims) {
+      const integrationName = integration === 'AWS_PROXY' ? 'lambda-proxy' : 'http-proxy';
       const errorMessage = [
-        'Cognito claims can\'t be retrieved when using lambda-proxy as the integration type',
+        `Cognito claims can't be retrieved when using ${integrationName} as the integration type`,
       ];
       throw new this.serverless.classes.Error(errorMessage);
     }
@@ -298,23 +351,19 @@ module.exports = {

   getIntegration(http, functionName) {
     if (http.integration) {
-      const allowedIntegrations = [
-        'LAMBDA-PROXY', 'LAMBDA',
-      ];
docs/providers/aws/events/apigateway.md-570-                      Content-Type: "'application/json+hal'"
docs/providers/aws/events/apigateway.md-571-```
docs/providers/aws/events/apigateway.md-572-
docs/providers/aws/events/apigateway.md:573:## Setting an HTTP Proxy on API Gateway

~~~

**Solver note**

~~~
The API Gateway tests and lint pass, though three invoke-plugin tests fail on stdin timeouts that I'll look into separately. Next I'm swapping the documented CloudFormation workaround for the new syntax.


~~~

#### 25. bash

~~~
cd /testbed; for t in invoke invokeLocal; do timeout 60 npx mocha --require=sinon-bluebird -R dot lib/plugins/aws/$t/index.test.js 2>&1 </dev/null | grep -A8 "passing"; done; git stash list; git status --short
~~~

#### 26. edit

~~~
{
 "path": "docs/providers/aws/events/apigateway.md",
 "old": "To set up an HTTP proxy, you'll need two CloudFormation templates, one for the endpoint (known as resource in CF), and\none for method. These two templates will work together to construct your proxy. So if you want to set `your-app.com/serverless` as a proxy for `serverless.com`, you'll need the following two templates in your `serverless.yml`:\n",
 "new": "To put an endpoint of your API in front of another HTTP endpoint, use the `http-proxy` integration and set the `uri` requests should be forwarded to:\n\n```yml\nfunctions:\n  myEndpoint:\n    handler: handler.hello # required by the Framework, but not called by this endpoint\n    events:\n      - http:\n          path: my/endpoint\n          method: get\n          integration: http-proxy\n          request:\n            uri: http://myapp.com/oldEndpoint/\n            method: get # optional, defaults to the method of the endpoint\n```\n\nAPI Gateway passes the request to the given `uri` and returns its response as is. If you turn on `cors`, the `OPTIONS` preflight request is answered by API Gateway, but your HTTP endpoint needs to return the `Access-Control-Allow-*` headers itself.\n\nTo use path variables in the `uri`, define them as request parameters:\n\n```yml\nfunctions:\n  myEndpoint:\n    handler: handler.hello\n    events:\n      - http:\n          path: users/{id}\n          method: get\n          integration: http-proxy\n          request:\n            uri: http://myapp.com/oldUsers/{id}\n            parameters:\n              paths:\n                id: true\n```\n\n`uri`, `method` and `parameters` are the only `request` settings `http-proxy` supports, and it does not support `response`. If you need to transform requests or responses, use the `http` integration. It needs a `uri` as well and takes the same `request` and `response` configuration as the [lambda integration](#lambda-integration), with these differences:\n\n- There are no default request templates and there is no default `passThrough`, so the request body is passed on unchanged.\n- The `pattern` of a status code is matched against the status code your HTTP endpoint returns (e.g. `404`). By default, the [available status codes](#available-status-codes) are passed on.\n\n### Setting up an HTTP proxy with CloudFormation\n\nYou can also set up an HTTP proxy without a function. For this you'll need two CloudFormation templates, one for the endpoint (known as resource in CF), and\none for method. These two templates will work together to construct your proxy. So if you want to set `your-app.com/serverless` as a proxy for `serverless.com`, you'll need the following two templates in your `serverless.yml`:\n"
}
~~~

**Result 25**

~~~
exit code 0, 7.9s
  18 passing (2s)
  1 failing

  1) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)


  29 passing (2s)
  1 failing

  1) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)


 M Dockerfile
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/responses.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js
 M npm-shrinkwrap.json

~~~

#### 27. edit

~~~
{
 "path": "docs/providers/aws/events/apigateway.md",
 "old": "## Lambda Proxy Integration\n",
 "new": "If you want to forward requests to another HTTP endpoint instead of a Lambda function, use the `http-proxy` or `http` integration (see [Setting an HTTP Proxy on API Gateway](#setting-an-http-proxy-on-api-gateway)).\n\n## Lambda Proxy Integration\n"
}
~~~

**Result 26**

~~~
Edited docs/providers/aws/events/apigateway.md (1 replacement(s)).
~~~

**Result 27**

~~~
Edited docs/providers/aws/events/apigateway.md (1 replacement(s)).
~~~

**Assistant**

~~~
I'll check that those timeouts also happen on the untouched code, and run a full config from yml through to the template.
~~~

#### 28. bash

~~~
cd /testbed; mkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules
(cd /tmp/base; for t in invoke invokeLocal; do timeout 60 node_modules/.bin/mocha --require=sinon-bluebird -R dot lib/plugins/aws/$t/index.test.js 2>&1 </dev/null | grep -A4 "passing"; done)
npx mocha --require=sinon-bluebird -R dot --recursive 'lib/plugins/aws/package/compile/events/apiGateway/**/*.test.js' 2>&1 </dev/null | grep -A5 passing
mkdir -p /tmp/svc; cd /tmp/svc; echo 'exports.hello=()=>{}' > handler.js
printf 'service: svc\nprovider:\n  name: aws\n  runtime: nodejs6.10\nfunctions:\n  a:\n    handler: handler.hello\n    events:\n      - http:\n          path: users/{id}\n          method: any\n          cors: true\n          integration: http-proxy\n          request:\n            uri: http://myapp.com/old/{id}\n            method: get\n            parameters:\n              paths:\n                id: true\n' > serverless.yml
AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=y timeout 60 node /testbed/bin/serverless package 2>&1 </dev/null | grep -v Warning | tail -15
node -e 'const r=require("/tmp/svc/.serverless/cloudformation-template-update-stack.json").Resources;for(const k in r)if(/Method/.test(k)&&!/Options/.test(k))console.log(k,JSON.stringify(r[k],null,1))'
rm -rf /tmp/base /tmp/svc /tmp/new.txt; cd /testbed; git status --short
~~~

**Result 28**

~~~
exit code 0, 11.0s
  18 passing (2s)
  1 failing

  1) AwsInvoke #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
  29 passing (2s)
  1 failing

  1) AwsInvokeLocal #extendedValidate() should resolve if path is not given:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
  110 passing (2s)

Serverless: Packaging service...
ApiGatewayMethodUsersIdVarAny {
 "Type": "AWS::ApiGateway::Method",
 "Properties": {
  "HttpMethod": "ANY",
  "RequestParameters": {
   "method.request.path.id": true
  },
  "ResourceId": {
   "Ref": "ApiGatewayResourceUsersIdVar"
  },
  "RestApiId": {
   "Ref": "ApiGatewayRestApi"
  },
  "AuthorizationType": "NONE",
  "Integration": {
   "Type": "HTTP_PROXY",
   "IntegrationHttpMethod": "GET",
   "Uri": "http://myapp.com/old/{id}",
   "RequestParameters": {
    "integration.request.path.id": "method.request.path.id"
   }
  },
  "MethodResponses": []
 }
}
 M Dockerfile
 M docs/providers/aws/events/apigateway.md
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/index.test.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/integration.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/method/responses.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/validate.js
 M lib/plugins/aws/package/compile/events/apiGateway/lib/validate.test.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
You can now point an `http` event at another HTTP endpoint with `integration: http-proxy`, so the issue's example becomes:

```yml
functions:
  myEndpoint:
    handler: handler.hello   # still required by the Framework, but not called
    events:
      - http:
          path: my/endpoint
          method: get
          integration: http-proxy
          request:
            uri: http://myapp.com/oldEndpoint/
            method: get      # optional, defaults to the endpoint's method
```

I used the `http` event's existing `integration` and `request` settings instead of the top-level `proxy:` block, which the issue only offered as "something like". The target address is therefore `request.uri`, not `url`.

**Testing:** All 110 API Gateway tests pass, including 13 new ones, and lint is clean on the package plugin. Running `serverless package` on a sample service gave the expected `HTTP_PROXY` method; I didn't deploy to AWS. In the wider AWS plugin tests, "should resolve if path is not given" times out for both `invoke` and `invoke local`, and it does the same on the original code. A third `invoke local` test timed out once in the full run but passed when I ran that file alone.

**How it behaves**
- **Path variables:** `request.parameters` are forwarded to the backend, so a `uri` like `http://myapp.com/{id}` works.
- **Missing `uri`:** this gives a clear error.
- **Unsupported settings:** with `http-proxy`, `response` and any other `request` settings are removed with a warning, as `lambda-proxy` already does.
- **Cognito claims:** these are rejected with `http-proxy`, also as with `lambda-proxy`.

**Also added**
- **`http` integration:** this is the non-proxy version, for when you need to transform requests or responses. By default it sends the request body unchanged and passes on the backend's common status codes.
- **Other spellings:** `http_proxy`, `aws` and `aws_proxy` are accepted too.
- **Docs:** the API Gateway page now covers the new syntax and keeps the CloudFormation approach as the option that needs no function.

**Limitation:** the endpoint still has to sit under a function, so that function is deployed and API Gateway gets permission to invoke it, even though it's never called.
~~~

Session completed.
