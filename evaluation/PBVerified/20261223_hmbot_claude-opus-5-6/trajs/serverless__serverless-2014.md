# serverless__serverless-2014

Local evaluation result: unresolved.

Submitted patch SHA-256: `35656acf0925d1cb10d4cdf297ccfd5b55b4885c4c92bc1a01711311e00bee4d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rnil cors lib docs | grep -v node_modules; D=$(find lib -path '*apiGateway/lib' -type d); ls $D; cat $D/cors.js $D/validate.js; find lib -name 'cors.test.js' | xargs cat; grep -A12 '"scripts"' package.json
~~~

**Result 1**

~~~
exit code 0, 0.3s
dcb30fb1 Merge pull request #2299 from serverless/fix-wrong-status-code-in-api-gateway-readme
d430d3e6 Merge pull request #2291 from niroshannrsh/master
24b7f216 Merge pull request #2295 from erikerikson/clarify-aws-setup-docs
 M npm-shrinkwrap.json
lib/plugins/aws/deploy/compile/events/apiGateway/tests/methods.js
lib/plugins/aws/deploy/compile/events/apiGateway/lib/methods.js
docs/02-providers/aws/events/01-apigateway.md
apiKeys.js
authorizers.js
deployment.js
methods.js
permissions.js
resources.js
restApi.js
validate.js
/usr/bin/cat: lib/plugins/aws/deploy/compile/events/apiGateway/lib/cors.js: No such file or directory
'use strict';

const _ = require('lodash');
const BbPromise = require('bluebird');

module.exports = {
  validate() {
    // validate that path and method exists for each http event in service
    _.forEach(this.serverless.service.functions, (functionObject, functionName) => {
      functionObject.events.forEach(event => {
        if ({}.hasOwnProperty.call(event, 'http')) {
          let method;
          let path;

          if (!event.http) {
            const errorMessage = [
              `Empty http event in function "${functionName}"`,
              ' in serverless.yml.',
              ' If you define an http event, make sure you pass a valid value for it,',
              ' either as string syntax, or object syntax.',
              ' Please check the docs for more options.',
            ].join('');
            throw new this.serverless.classes.Error(errorMessage);
          }

          if (typeof event.http === 'object') {
            method = event.http.method;
            path = event.http.path;
          } else if (typeof event.http === 'string') {
            method = event.http.split(' ')[0];
            path = event.http.split(' ')[1];
          }

          if (!path) {
            const errorMessage = [
              `Missing "path" property in function "${functionName}"`,
              ' for http event in serverless.yml.',
              ' If you define an http event, make sure you pass a valid value for it,',
              ' either as string syntax, or object syntax.',
              ' Please check the docs for more options.',
            ].join('');
            throw new this.serverless.classes
              .Error(errorMessage);
          }

          if (!method) {
            const errorMessage = [
              `Missing "method" property in function "${functionName}"`,
              ' for http event in serverless.yml.',
              ' If you define an http event, make sure you pass a valid value for it,',
              ' either as string syntax, or object syntax.',
              ' Please check the docs for more options.',
            ].join('');
            throw new this.serverless.classes
              .Error(errorMessage);
          }
          method = method.toLowerCase();

          const allowedMethods = [
            'get', 'post', 'put', 'patch', 'options', 'head', 'delete', 'any',
          ];
          if (allowedMethods.indexOf(method) === -1) {
            const errorMessage = [
              `Invalid APIG method "${method}" in function "${functionName}".`,
              ` AWS supported methods are: ${allowedMethods.join(', ')}.`,
            ].join('');
            throw new this.serverless.classes.Error(errorMessage);
          }
        }
      });
    });

    return BbPromise.resolve();
  },
};
  "scripts": {
    "test": "istanbul cover node_modules/mocha/bin/_mocha tests/all -- -R spec --recursive",
    "lint": "eslint .",
    "integration-test": "mocha tests/integration_test"
  },
  "devDependencies": {
    "all-contributors-cli": "^3.0.6",
    "chai": "^3.5.0",
    "coveralls": "^2.11.12",
    "eslint": "^3.3.1",
    "eslint-config-airbnb": "^10.0.1",
    "eslint-config-airbnb-base": "^5.0.2",
    "eslint-plugin-import": "^1.13.0",

~~~

#### 2. bash

~~~
cd /testbed; grep -n -i cors -B3 -A25 docs/providers/aws/events/apigateway.md | head -200; F=$(find lib -path '*apiGateway/lib/validate.test.js'); grep -n "it('" $F; grep -n -i cors $F; git log --oneline -8 -- $(dirname $F)/cors.js
~~~

**Result 2**

~~~
exit code 128, 0.2s
/usr/bin/grep: docs/providers/aws/events/apigateway.md: No such file or directory
/usr/bin/dirname: missing operand
Try '/usr/bin/dirname --help' for more information.
fatal: /cors.js: '/cors.js' is outside repository at '/testbed'

~~~

#### 3. bash

~~~
cd /testbed/lib/plugins/aws/deploy/compile/events/apiGateway; cat -n lib/methods.js; ls tests; git log --oneline -12 -- lib/methods.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
     1	'use strict';
     2
     3	const BbPromise = require('bluebird');
     4	const _ = require('lodash');
     5
     6	module.exports = {
     7	  compileMethods() {
     8	    const corsConfig = {};
     9	    _.forEach(this.serverless.service.functions, (functionObject, functionName) => {
    10	      functionObject.events.forEach(event => {
    11	        if (event.http) {
    12	          let method;
    13	          let path;
    14	          let requestPassThroughBehavior = 'NEVER';
    15	          let integrationType = 'AWS_PROXY';
    16
    17	          if (typeof event.http === 'object') {
    18	            method = event.http.method;
    19	            path = event.http.path;
    20	          } else if (typeof event.http === 'string') {
    21	            method = event.http.split(' ')[0];
    22	            path = event.http.split(' ')[1];
    23	          } else {
    24	            const errorMessage = [
    25	              `HTTP event of function ${functionName} is not an object nor a string.`,
    26	              ' The correct syntax is: http: get users/list',
    27	              ' OR an object with "path" and "method" properties.',
    28	              ' Please check the docs for more info.',
    29	            ].join('');
    30	            throw new this.serverless.classes
    31	              .Error(errorMessage);
    32	          }
    33
    34	          // add default request templates
    35	          const DEFAULT_JSON_REQUEST_TEMPLATE = `
    36	            #define( $loop )
    37	              {
    38	              #foreach($key in $map.keySet())
    39	                  "$util.escapeJavaScript($key)":
    40	                    "$util.escapeJavaScript($map.get($key))"
    41	                    #if( $foreach.hasNext ) , #end
    42	              #end
    43	              }
    44	            #end
    45
    46	            {
    47	              "body": $input.json("$"),
    48	              "method": "$context.httpMethod",
    49	              "principalId": "$context.authorizer.principalId",
    50	              "stage": "$context.stage",
    51
    52	              #set( $map = $input.params().header )
    53	              "headers": $loop,
    54
    55	              #set( $map = $input.params().querystring )
    56	              "query": $loop,
    57
    58	              #set( $map = $input.params().path )
    59	              "path": $loop,
    60
    61	              #set( $map = $context.identity )
    62	              "identity": $loop,
    63
    64	              #set( $map = $stageVariables )
    65	              "stageVariables": $loop
    66	            }
    67	          `;
    68
    69	          const DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE = `
    70	            #define( $body )
    71	              {
    72	              #foreach( $token in $input.path('$').split('&') )
    73	                #set( $keyVal = $token.split('=') )
    74	                #set( $keyValSize = $keyVal.size() )
    75	                #if( $keyValSize >= 1 )
    76	                  #set( $key = $util.escapeJavaScript($util.urlDecode($keyVal[0])) )
    77	                  #if( $keyValSize >= 2 )
    78	                    #set( $val = $util.escapeJavaScript($util.urlDecode($keyVal[1])) )
    79	                  #else
    80	                    #set( $val = '' )
    81	                  #end
    82	                  "$key": "$val"#if($foreach.hasNext),#end
    83	                #end
    84	              #end
    85	              }
    86	            #end
    87
    88	            #define( $loop )
    89	              {
    90	              #foreach($key in $map.keySet())
    91	                  "$util.escapeJavaScript($key)":
    92	                    "$util.escapeJavaScript($map.get($key))"
    93	                    #if( $foreach.hasNext ) , #end
    94	              #end
    95	              }
    96	            #end
    97
    98	            {
    99	              "body": $body,
   100	              "method": "$context.httpMethod",
   101	              "principalId": "$context.authorizer.principalId",
   102	              "stage": "$context.stage",
   103
   104	              #set( $map = $input.params().header )
   105	              "headers": $loop,
   106
   107	              #set( $map = $input.params().querystring )
   108	              "query": $loop,
   109
   110	              #set( $map = $input.params().path )
   111	              "path": $loop,
   112
   113	              #set( $map = $context.identity )
   114	              "identity": $loop,
   115
   116	              #set( $map = $stageVariables )
   117	              "stageVariables": $loop
   118	            }
   119	          `;
   120
   121	          const integrationRequestTemplates = {
   122	            'application/json': DEFAULT_JSON_REQUEST_TEMPLATE,
   123	            'application/x-www-form-urlencoded': DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE,
   124	          };
   125
   126	          const requestPassThroughBehaviors = [
   127	            'NEVER', 'WHEN_NO_MATCH', 'WHEN_NO_TEMPLATES',
   128	          ];
   129
   130	          const parameters = {};
   131
   132	          // check if custom request configuration should be used
   133	          if (Boolean(event.http.request) === true) {
   134	            if (typeof event.http.request === 'object') {
   135	              // merge custom request templates if provided
   136	              if (Boolean(event.http.request.template) === true) {
   137	                if (typeof event.http.request.template === 'object') {
   138	                  _.forEach(event.http.request.template, (value, key) => {
   139	                    const requestTemplate = {};
   140	                    requestTemplate[key] = value;
   141	                    _.merge(integrationRequestTemplates, requestTemplate);
   142	                  });
   143	                } else {
   144	                  const errorMessage =
...[10899 characters omitted]...
   ].join('');
   376	                throw new this.serverless.classes.Error(errorMessage);
   377	              }
   378	              // map the Serverless integration to the corresponding CloudFormation types
   379	              // LAMBDA --> AWS
   380	              // LAMBDA-PROXY --> AWS_PROXY
   381	              if (normalizedIntegration === 'LAMBDA') {
   382	                integrationType = 'AWS';
   383	              } else if (normalizedIntegration === 'LAMBDA-PROXY') {
   384	                integrationType = 'AWS_PROXY';
   385	              } else {
   386	                // default to AWS_PROXY (just in case...)
   387	                integrationType = 'AWS_PROXY';
   388	              }
   389	            }
   390	          }
   391
   392	          // show a warning when request / response config is used with AWS_PROXY (LAMBDA-PROXY)
   393	          if (integrationType === 'AWS_PROXY' && (
   394	            (!!event.http.request) || (!!event.http.response)
   395	          )) {
   396	            const warningMessage = [
   397	              'Warning! You\'re using the LAMBDA-PROXY in combination with request / response',
   398	              ` configuration in your function "${functionName}".`,
   399	              ' This configuration will be ignored during deployment.',
   400	            ].join('');
   401	            this.serverless.cli.log(warningMessage);
   402	          }
   403
   404	          const methodTemplate = `
   405	            {
   406	              "Type" : "AWS::ApiGateway::Method",
   407	              "Properties" : {
   408	                "AuthorizationType" : "NONE",
   409	                "HttpMethod" : "${method.toUpperCase()}",
   410	                "MethodResponses" : ${JSON.stringify(methodResponses)},
   411	                "RequestParameters" : ${JSON.stringify(parameters)},
   412	                "Integration" : {
   413	                  "IntegrationHttpMethod" : "POST",
   414	                  "Type" : "${integrationType}",
   415	                  "Uri" : {
   416	                    "Fn::Join": [ "",
   417	                      [
   418	                        "arn:aws:apigateway:",
   419	                        {"Ref" : "AWS::Region"},
   420	                        ":lambda:path/2015-03-31/functions/",
   421	                        {"Fn::GetAtt" : ["${normalizedFunctionName}LambdaFunction", "Arn"]},
   422	                        "/invocations"
   423	                      ]
   424	                    ]
   425	                  },
   426	                  "RequestTemplates" : ${JSON.stringify(integrationRequestTemplates)},
   427	                  "PassthroughBehavior": "${requestPassThroughBehavior}",
   428	                  "IntegrationResponses" : ${JSON.stringify(integrationResponses)}
   429	                },
   430	                "ResourceId" : { "Ref": "${resourceLogicalId}" },
   431	                "RestApiId" : { "Ref": "ApiGatewayRestApi" }
   432	              }
   433	            }
   434	          `;
   435
   436	          const methodTemplateJson = JSON.parse(methodTemplate);
   437
   438	          // set authorizer config if available
   439	          if (event.http.authorizer) {
   440	            let authorizerName;
   441	            if (typeof event.http.authorizer === 'string') {
   442	              if (event.http.authorizer.indexOf(':') === -1) {
   443	                authorizerName = event.http.authorizer;
   444	              } else {
   445	                const authorizerArn = event.http.authorizer;
   446	                const splittedAuthorizerArn = authorizerArn.split(':');
   447	                const splittedLambdaName = splittedAuthorizerArn[splittedAuthorizerArn
   448	                  .length - 1].split('-');
   449	                authorizerName = splittedLambdaName[splittedLambdaName.length - 1];
   450	              }
   451	            } else if (typeof event.http.authorizer === 'object') {
   452	              if (event.http.authorizer.arn) {
   453	                const authorizerArn = event.http.authorizer.arn;
   454	                const splittedAuthorizerArn = authorizerArn.split(':');
   455	                const splittedLambdaName = splittedAuthorizerArn[splittedAuthorizerArn
   456	                  .length - 1].split('-');
   457	                authorizerName = splittedLambdaName[splittedLambdaName.length - 1];
   458	              } else if (event.http.authorizer.name) {
   459	                authorizerName = event.http.authorizer.name;
   460	              }
   461	            }
   462
   463	            const normalizedAuthorizerName = authorizerName[0]
   464	                .toUpperCase() + authorizerName.substr(1);
   465
   466	            const AuthorizerLogicalId = `${
   467	              normalizedAuthorizerName}ApiGatewayAuthorizer`;
   468
   469	            methodTemplateJson.Properties.AuthorizationType = 'CUSTOM';
   470	            methodTemplateJson.Properties.AuthorizerId = {
   471	              Ref: AuthorizerLogicalId,
   472	            };
   473	            methodTemplateJson.DependsOn = AuthorizerLogicalId;
   474	          }
   475
   476	          if (event.http.private) methodTemplateJson.Properties.ApiKeyRequired = true;
   477
   478	          const methodObject = {
   479	            [`ApiGatewayMethod${extractedResourceId}${normalizedMethod}`]:
   480	            methodTemplateJson,
   481	          };
   482
   483	          _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
   484	            methodObject);
   485
   486	          // store a method logical id in memory to be used
   487	          // by Deployment resources "DependsOn" property
   488	          if (this.methodDependencies) {
   489	            this.methodDependencies
   490	              .push(`ApiGatewayMethod${extractedResourceId}${normalizedMethod}`);
   491	          } else {
   492	            this.methodDependencies =
   493	              [`ApiGatewayMethod${extractedResourceId}${normalizedMethod}`];
   494	          }
   495	        }
   496	      });
   497	    });
   498
   499	    // If no paths have CORS settings, then CORS isn't required.
   500	    if (!_.isEmpty(corsConfig)) {
   501	      const allowOrigin = '"method.response.header.Access-Control-Allow-Origin"';
   502	      const allowHeaders = '"method.response.header.Access-Control-Allow-Headers"';
   503	      const allowMethods = '"method.response.header.Access-Control-Allow-Methods"';
   504
   505	      const preflightMethodResponse = `
   506	        ${allowOrigin}: true,
   507	        ${allowHeaders}: true,
   508	        ${allowMethods}: true
   509	      `;
   510
   511	      _.forOwn(corsConfig, (config, path) => {
   512	        const resourceLogicalId = this.resourceLogicalIds[path];
   513	        const preflightIntegrationResponse =
   514	        `
   515	          ${allowOrigin}: "'${config.origins.join(',')}'",
   516	          ${allowHeaders}: "'${config.headers.join(',')}'",
   517	          ${allowMethods}: "'${config.methods.join(',')}'"
   518	        `;
   519
   520	        const preflightTemplate = `
   521	          {
   522	            "Type" : "AWS::ApiGateway::Method",
   523	            "Properties" : {
   524	              "AuthorizationType" : "NONE",
   525	              "HttpMethod" : "OPTIONS",
   526	              "MethodResponses" : [
   527	                {
   528	                  "ResponseModels" : {},
   529	                  "ResponseParameters" : {
   530	                    ${preflightMethodResponse}
   531	                  },
   532	                  "StatusCode" : "200"
   533	                }
   534	              ],
   535	              "RequestParameters" : {},
   536	              "Integration" : {
   537	                "Type" : "MOCK",
   538	                "RequestTemplates" : {
   539	                  "application/json": "{statusCode:200}"
   540	                },
   541	                "IntegrationResponses" : [
   542	                  {
   543	                    "StatusCode" : "200",
   544	                    "ResponseParameters" : {
   545	                      ${preflightIntegrationResponse}
   546	                    },
   547	                    "ResponseTemplates" : {
   548	                      "application/json": ""
   549	                    }
   550	                  }
   551	                ]
   552	              },
   553	              "ResourceId" : { "Ref": "${resourceLogicalId}" },
   554	              "RestApiId" : { "Ref": "ApiGatewayRestApi" }
   555	            }
   556	          }
   557	        `;
   558
   559	        const extractedResourceId = resourceLogicalId.match(/ApiGatewayResource(.*)/)[1];
   560
   561	        const preflightObject = {
   562	          [`ApiGatewayMethod${extractedResourceId}Options`]:
   563	            JSON.parse(preflightTemplate),
   564	        };
   565
   566	        _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
   567	          preflightObject);
   568	      });
   569	    }
   570
   571	    return BbPromise.resolve();
   572	  },
   573	};
all.js
apiKeys.js
authorizers.js
deployment.js
index.js
methods.js
permissions.js
resources.js
restApi.js
validate.js
26b1ac95 Merge pull request #2056 from svdgraaf/feature/method-parameters
4ac6c330 fixed rebase with master
9e89979e escape body keys and values in default template
8ba191a5 Update misleading comment
0e9ad412 Remove resetting of request / response config and show a warning message instead
96537755 Update integrationResponses to be an array
090aa52b Reset / remove irrelevant configuration when AWS_PROXY is used
3b1eec61 Add Lambda proxy functionality for API Gateway
db31539d made implementation more portable
cb986712 added parameters to method
2f296c29 Fixed linting issues
4544bf3d Updated API Gateway integration to return 500 when Lambda functions time out

~~~

#### 4. bash

~~~
cd /testbed/lib/plugins/aws/deploy/compile/events/apiGateway; grep -n "it('" tests/methods.js; head -75 tests/methods.js; grep -n -i cors tests/methods.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
78:  it('should throw an error if http event type is not a string or an object', () => {
92:  it('should have request parameters defined when they are set', () => {
148:  it('should create method resources when http events given', () => awsCompileApigEvents
165:  it('should set authorizer config if given as string', () => {
182:  it('should set authorizer config if given as ARN string', () => {
199:  it('should set authorizer config if given as object', () => {
218:  it('should set authorizer config if given as ARN object', () => {
237:  it('should create methodDependencies array', () => awsCompileApigEvents
242:  it('should not create method resources when http events are not given', () => {
256:  it('should set api key as required if private endpoint', () => {
268:  it('should set the correct lambdaUri', () => {
293:  it('should add CORS origins to method only when CORS and LAMBDA integration are enabled', () => {
354:  it('should create preflight method for CORS enabled resource', () => {
425:    it('should setup a default "application/json" template', () => {
448:    it('should setup a default "application/x-www-form-urlencoded" template', () => {
471:    it('should use the default request pass-through behavior when none specified', () => {
493:    it('should use defined pass-through behavior', () => {
518:    it('should throw an error if an invalid pass-through value is provided', () => {
539:    it('should set custom request templates', () => {
573:    it('should be possible to overwrite default request templates', () => {
601:    it('should throw an error if the provided config is not an object', () => {
620:    it('should throw an error if the template config is not an object', () => {
643:    it('should set the custom headers', () => {
678:    it('should set the custom template', () => {
705:    it('should throw an error if the provided config is not an object', () => {
724:    it('should throw an error if the headers are not objects', () => {
746:  it('should add method responses for different status codes', () => {
797:  it('should add integration responses for different status codes', () => {
851:  it('should set "AWS_PROXY" as the default integration type', () =>
864:  it('should set users integration type if specified', () => {
898:  it('should throw an error when an invalid integration type was provided', () => {
916:  it('should show a warning message when using request / response config with LAMBDA-PROXY', () => {
'use strict';

const expect = require('chai').expect;
const sinon = require('sinon');
const AwsCompileApigEvents = require('../index');
const Serverless = require('../../../../../../../Serverless');

describe('#compileMethods()', () => {
  let serverless;
  let awsCompileApigEvents;

  beforeEach(() => {
    serverless = new Serverless();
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
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              path: 'users/create',
              method: 'POST',
              cors: true,
            },
          },
          {
            http: 'GET users/list',
          },
          {
            http: {
              path: 'users/update',
              method: 'PUT',
              cors: {
                origins: ['*'],
              },
            },
          },
          {
            http: {
              path: 'users/delete',
              method: 'DELETE',
              cors: {
                origins: ['*'],
                headers: ['CustomHeaderA', 'CustomHeaderB'],
              },
            },
          },
        ],
      },
    };
    awsCompileApigEvents.resourceLogicalIds = {
      'users/create': 'ApiGatewayResourceUsersCreate',
      'users/list': 'ApiGatewayResourceUsersList',
      'users/update': 'ApiGatewayResourceUsersUpdate',
      'users/delete': 'ApiGatewayResourceUsersDelete',
    };
42:              cors: true,
52:              cors: {
61:              cors: {
293:  it('should add CORS origins to method only when CORS and LAMBDA integration are enabled', () => {
304:              cors: true,
319:              cors: {
337:      // CORS not enabled!
354:  it('should create preflight method for CORS enabled resource', () => {

~~~

#### 5. bash

~~~
cd /testbed; grep -n -i cors -B3 -A28 docs/02-providers/aws/events/01-apigateway.md; grep -rn -i "cors" tests --include=* -l | head; node -v; grep -n '"lodash"' package.json
~~~

**Result 5**

~~~
exit code 0, 0.2s
133-};
134-```
135-
136:**Note:** If you want to use CORS with the lambda-proxy integration, remember to include `Access-Control-Allow-Origin` in your returned headers object.
137-
138-Take a look at the [AWS documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-create-api-as-simple-proxy-for-lambda.html)
139-for more information about this.
140-
141-### `lambda`
142-
143-The `lambda` integration type should be used if you want more control over the `request` and `response` configurations.
144-
145-Serverless ships with defaults for the request / response configuration (such as request templates, error code mappings,
146-default passthrough behaviour) but you can always configure those accordingly when you set the `integration` type to `lambda`.
147-
148-## Request templates
149-
150-**Note:** The request configuration can only be used when the integration type is set to `lambda`.
151-
152-### Default request templates
153-
154-Serverless ships with the following default request templates you can use out of the box:
155-
156-1. `application/json`
157-2. `application/x-www-form-urlencoded`
158-
159-Both templates give you access to the following properties you can access with the help of the `event` object:
160-
161-- body
162-- method
163-- principalId
164-- stage
--
430-
431-Clients connecting to this Rest API will then need to set any of these API keys values in the `x-api-key` header of their request. This is only necessary for functions where the `private` property is set to true.
432-
433:## Enabling CORS for your endpoints
434:To set CORS configurations for your HTTP endpoints, simply modify your event configurations as follows:
435-
436-```yml
437-functions:
438-  hello:
439-    handler: handler.hello
440-    events:
441-      - http:
442-          path: user/create
443-          method: get
444:          cors: true
445-```
446-
447-You can equally set your own attributes:
448-
449-```yml
450-functions:
451-  hello:
452-    handler: handler.hello
453-    events:
454-      - http:
455-          path: user/create
456-          method: get
457:          cors:
458-            origins:
459-              - '*'
460-            headers:
461-              - Content-Type
462-              - X-Amz-Date
463-              - Authorization
464-              - X-Api-Key
465-              - X-Amz-Security-Token
466-```
467-
468:This example is the default setting and is exactly the same as the previous example. The `Access-Control-Allow-Methods` header is set automatically, based on the endpoints specified in your service configuration with CORS enabled.
469-
470:**Note:** If you are using the default lambda proxy integration, remember to include `Access-Control-Allow-Origin` in your returned headers object otherwise CORS will fail.
471-
472-```
473-module.exports.hello = (event, context, cb) => {
474-  return cb(null, {
475-    statusCode: 200,
476-    headers: {
477-      'Access-Control-Allow-Origin': '*'
478-    },
479-    body: 'Hello World!'
480-  });
481-}
482-```
483-
484-## Setting an HTTP proxy on API Gateway
485-
486-To set up an HTTP proxy, you'll need two CloudFormation templates, one for the endpoint (known as resource in CF), and
487-one for method. These two templates will work together to construct your proxy. So if you want to set `your-app.com/serverless` as a proxy for `serverless.com`, you'll need the following two templates in your `serverless.yml`:
488-
489-```yml
490-# serverless.yml
491-service: service-name
492-provider: aws
493-functions:
494-  ...
495-
496-resources:
497-  Resources:
498-    ProxyResource:
v16.20.2
76:    "lodash": "^4.13.1",

~~~

#### 6. bash

~~~
cd /testbed/lib/plugins/aws/deploy/compile/events/apiGateway; sed -n 150,375p lib/methods.js; cat tests/all.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
              }

              // setup parameters if provided
              if (Boolean(event.http.request.parameters) === true) {
                // only these locations are currently supported
                const locations = ['querystrings', 'paths', 'headers'];
                _.each(locations, (location) => {
                  // strip the plural s
                  const singular = location.substring(0, location.length - 1);
                  _.each(event.http.request.parameters[location], (value, key) => {
                    parameters[`method.request.${singular}.${key}`] = value;
                  });
                });
              }
            } else {
              const errorMessage = [
                'Request config must be provided as an object.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }

            if (Boolean(event.http.request.passThrough) === true) {
              if (requestPassThroughBehaviors.indexOf(event.http.request.passThrough) === -1) {
                const errorMessage = [
                  'Request passThrough "',
                  event.http.request.passThrough,
                  '" is not one of ',
                  requestPassThroughBehaviors.join(', '),
                ].join('');

                throw new this.serverless.classes.Error(errorMessage);
              }

              requestPassThroughBehavior = event.http.request.passThrough;
            }
          }

          // setup CORS
          let cors;
          let corsEnabled = false;

          if (Boolean(event.http.cors) === true) {
            corsEnabled = true;
            const headers = [
              'Content-Type',
              'X-Amz-Date',
              'Authorization',
              'X-Api-Key',
              'X-Amz-Security-Token'];

            cors = {
              origins: ['*'],
              methods: ['OPTIONS'],
              headers,
            };

            if (typeof event.http.cors === 'object') {
              cors = event.http.cors;
              cors.methods = [];
              if (cors.headers) {
                if (!Array.isArray(cors.headers)) {
                  const errorMessage = [
                    'CORS header values must be provided as an array.',
                    ' Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes
                  .Error(errorMessage);
                }
              } else {
                cors.headers = headers;
              }

              if (!cors.methods.indexOf('OPTIONS') > -1) {
                cors.methods.push('OPTIONS');
              }

              if (!cors.methods.indexOf(method.toUpperCase()) > -1) {
                cors.methods.push(method.toUpperCase());
              }
            } else {
              cors.methods.push(method.toUpperCase());
            }

            if (corsConfig[path]) {
              cors.methods = _.union(cors.methods, corsConfig[path].methods);
              corsConfig[path] = _.merge(corsConfig[path], cors);
            } else {
              corsConfig[path] = cors;
            }
          }

          const resourceLogicalId = this.resourceLogicalIds[path];
          const normalizedMethod = method[0].toUpperCase() +
            method.substr(1).toLowerCase();
          const extractedResourceId = resourceLogicalId.match(/ApiGatewayResource(.*)/)[1];

          // default response configuration
          const methodResponseHeaders = [];
          const integrationResponseHeaders = [];
          let integrationResponseTemplate = null;

          // check if custom response configuration should be used
          if (Boolean(event.http.response) === true) {
            if (typeof event.http.response === 'object') {
              // prepare the headers if set
              if (Boolean(event.http.response.headers) === true) {
                if (typeof event.http.response.headers === 'object') {
                  _.forEach(event.http.response.headers, (value, key) => {
                    const methodResponseHeader = {};
                    methodResponseHeader[`method.response.header.${key}`] =
                      `method.response.header.${value.toString()}`;
                    methodResponseHeaders.push(methodResponseHeader);

                    const integrationResponseHeader = {};
                    integrationResponseHeader[`method.response.header.${key}`] =
                      `${value}`;
                    integrationResponseHeaders.push(integrationResponseHeader);
                  });
                } else {
                  const errorMessage = [
                    'Response headers must be provided as an object.',
                    ' Please check the docs for more info.',
                  ].join('');
                  throw new this.serverless.classes.Error(errorMessage);
                }
              }
              integrationResponseTemplate = event.http.response.template;
            } else {
              const errorMessage = [
                'Response config must be provided as an object.',
                ' Please check the docs for more info.',
              ].join('');
              throw new this.serverless.classes.Error(errorMessage);
            }
          }

          // scaffolds for method responses
          const methodResponses = [
            {
              ResponseModels: {},
              ResponseParameters: {},
              StatusCode: 200,
            },
          ];

          const integrationResponses = [
            {
              StatusCode: 200,
              ResponseParameters: {},
              ResponseTemplates: {},
            },
          ];

          // merge the response configuration
          methodResponseHeaders.forEach((header) => {
            _.merge(methodResponses[0].ResponseParameters, header);
          });
          integrationResponseHeaders.forEach((header) => {
            _.merge(integrationResponses[0].ResponseParameters, header);
          });
          if (integrationResponseTemplate) {
            _.merge(integrationResponses[0].ResponseTemplates, {
              'application/json': integrationResponseTemplate,
            });
          }

          if (corsEnabled) {
            const corsMethodResponseParameter = {
              'method.response.header.Access-Control-Allow-Origin':
                'method.response.header.Access-Control-Allow-Origin',
            };

            const corsIntegrationResponseParameter = {
              'method.response.header.Access-Control-Allow-Origin':
              `'${cors.origins.join('\',\'')}'`,
            };

            _.merge(methodResponses[0].ResponseParameters, corsMethodResponseParameter);
            _.merge(integrationResponses[0].ResponseParameters, corsIntegrationResponseParameter);
          }

          // add default status codes
          methodResponses.push(
            { StatusCode: 400 },
            { StatusCode: 401 },
            { StatusCode: 403 },
            { StatusCode: 404 },
            { StatusCode: 422 },
            { StatusCode: 500 },
            { StatusCode: 502 },
            { StatusCode: 504 }
          );

          integrationResponses.push(
            { StatusCode: 400, SelectionPattern: '.*\\[400\\].*' },
            { StatusCode: 401, SelectionPattern: '.*\\[401\\].*' },
            { StatusCode: 403, SelectionPattern: '.*\\[403\\].*' },
            { StatusCode: 404, SelectionPattern: '.*\\[404\\].*' },
            { StatusCode: 422, SelectionPattern: '.*\\[422\\].*' },
            { StatusCode: 500,
              SelectionPattern:
                // eslint-disable-next-line max-len
                '.*(Process\\s?exited\\s?before\\s?completing\\s?request|Task\\s?timed\\s?out\\s?|\\[500\\]).*' },
            { StatusCode: 502, SelectionPattern: '.*\\[502\\].*' },
            { StatusCode: 504, SelectionPattern: '.*\\[504\\].*' }
          );

          const normalizedFunctionName = functionName[0].toUpperCase()
            + functionName.substr(1);

          // check if LAMBDA or LAMBDA-PROXY was used for the integration type
          if (typeof event.http === 'object') {
            if (Boolean(event.http.integration) === true) {
              // normalize the integration for further processing
              const normalizedIntegration = event.http.integration.toUpperCase();
              // check if the user has entered a non-valid integration
              const allowedIntegrations = [
                'LAMBDA', 'LAMBDA-PROXY',
              ];
              if (allowedIntegrations.indexOf(normalizedIntegration) === -1) {
                const errorMessage = [
                  `Invalid APIG integration "${event.http.integration}"`,
                  ` in function "${functionName}".`,
                  ' Supported integrations are: lambda, lambda-proxy.',
                ].join('');
'use strict';

require('./index');
require('./validate');
require('./restApi');
require('./apiKeys');
require('./resources');
require('./methods');
require('./authorizers');
require('./deployment');
require('./permissions');

~~~

#### 7. bash

~~~
cd /testbed/lib/plugins/aws/deploy/compile/events/apiGateway; sed -n 290,424p tests/methods.js; cat lib/resources.js; cd /testbed; git log --oneline -S"corsConfig" -- lib | cat; node_modules/.bin/mocha lib/plugins/aws/deploy/compile/events/apiGateway/tests/all.js 2>&1 | tail -30
~~~

**Result 7**

~~~
exit code 0, 1.5s
    });
  });

  it('should add CORS origins to method only when CORS and LAMBDA integration are enabled', () => {
    const origin = '\'*\'';

    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              path: 'users/create',
              method: 'POST',
              integration: 'lambda',
              cors: true,
            },
          },
          {
            http: {
              path: 'users/list',
              method: 'GET',
              integration: 'lambda',
            },
          },
          {
            http: {
              path: 'users/update',
              method: 'PUT',
              integration: 'lambda',
              cors: {
                origins: ['*'],
              },
            },
          },
        ],
      },
    };

    return awsCompileApigEvents.compileMethods().then(() => {
      // Check origin.
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.equal(origin);

      // CORS not enabled!
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersListGet.Properties
          .Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.not.equal(origin);

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersUpdatePut.Properties
          .Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.equal(origin);
    });
  });

  it('should create preflight method for CORS enabled resource', () => {
    const origin = '\'*\'';
    const headers = '\'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token\'';

    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreateOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.equal(origin);

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreateOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Headers']
      ).to.equal(headers);

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreateOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Methods']
      ).to.equal('\'OPTIONS,POST\'');

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersUpdateOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.equal(origin);

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersUpdateOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Headers']
      ).to.equal(headers);

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersUpdateOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Methods']
      ).to.equal('\'OPTIONS,PUT\'');

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersDeleteOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Origin']
      ).to.equal(origin);

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersDeleteOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Headers']
      ).to.equal('\'CustomHeaderA,CustomHeaderB\'');

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersDeleteOptions
          .Properties.Integration.IntegrationResponses[0]
          .ResponseParameters['method.response.header.Access-Control-Allow-Methods']
      ).to.equal('\'OPTIONS,DELETE\'');
    });
  });

  describe('when dealing with request configuration', () => {
'use strict';

const BbPromise = require('bluebird');
const _ = require('lodash');

module.exports = {
  compileResources() {
    this.resourceFunctions = [];
    this.resourcePaths = [];
    this.resourceLogicalIds = {};

    _.forEach(this.serverless.service.functions, (functionObject, functionName) => {
      functionObject.events.forEach(event => {
        if (event.http) {
          let path;

          if (typeof event.http === 'object') {
            path = event.http.path;
          } else if (typeof event.http === 'string') {
            path = event.http.split(' ')[1];
          } else {
            const errorMessage = [
              `HTTP event of function ${functionName} is not an object nor a string.`,
              ' The correct syntax is: http: get users/list',
              ' OR an object with "path" and "method" proeprties.',
              ' Please check the docs for more info.',
            ].join('');
            throw new this.serverless.classes
              .Error(errorMessage);
          }

          while (path !== '') {
            if (this.resourcePaths.indexOf(path) === -1) {
              this.resourcePaths.push(path);
              this.resourceFunctions.push(functionName);
            }

            const splittedPath = path.split('/');
            splittedPath.pop();
            path = splittedPath.join('/');
          }
        }
      });
    });

    const capitalizeAlphaNumericPath = (path) => _.upperFirst(
      _.capitalize(path)
      .replace(/-/g, 'Dash')
      .replace(/\{(.*)\}/g, '$1Var')
      .replace(/[^0-9A-Za-z]/g, '')
    );

    // ['users', 'users/create', 'users/create/something']
    this.resourcePaths.forEach(path => {
      const resourcesArray = path.split('/');
      // resource name is the last element in the endpoint. It's not unique.
      const resourceName = path.split('/')[path.split('/').length - 1];
      const resourcePath = path;
      const normalizedResourceName = resourcesArray.map(capitalizeAlphaNumericPath).join('');
      const resourceLogicalId = `ApiGatewayResource${normalizedResourceName}`;
      this.resourceLogicalIds[resourcePath] = resourceLogicalId;
      resourcesArray.pop();

      let resourceParentId;
      if (resourcesArray.length === 0) {
        resourceParentId = '{ "Fn::GetAtt": ["ApiGatewayRestApi", "RootResourceId"] }';
      } else {
        const normalizedResourceParentName = resourcesArray
          .map(capitalizeAlphaNumericPath).join('');
        resourceParentId = `{ "Ref" : "ApiGatewayResource${normalizedResourceParentName}" }`;
      }

      const resourceTemplate = `
        {
          "Type" : "AWS::ApiGateway::Resource",
          "Properties" : {
            "ParentId" : ${resourceParentId},
            "PathPart" : "${resourceName}",
            "RestApiId" : { "Ref" : "ApiGatewayRestApi" }
          }
        }
      `;

      const resourceObject = {
        [resourceLogicalId]: JSON.parse(resourceTemplate),
      };

      _.merge(this.serverless.service.provider.compiledCloudFormationTemplate.Resources,
        resourceObject);
    });

    return BbPromise.resolve();
  },
};
e9e565e2 fixed cors bug
590ff32b Added check before setting origins and updated readme
      ✓ should throw an error if the template config is not an object
    when dealing with response configuration
      ✓ should set the custom headers
      ✓ should set the custom template
      ✓ should throw an error if the provided config is not an object
      ✓ should throw an error if the headers are not objects

  #compileAuthorizers()
    ✓ should create default authorizer resource if string is provided
    ✓ should create default authorizer resource if string ARN is provided
    ✓ should create authorizer with the given config object
    ✓ should create authorizer with the given config object with ARN
    ✓ throw error if authorizer property is not a string or object
    ✓ throw error if authorizer property is an object but no name or arn provided

  #compileDeployment()
    ✓ should create a deployment resource
    ✓ should add service endpoint output

  #awsCompilePermissions()
    ✓ should create permission resource when http events are given
    ✓ should create permission resources for authorizers when provided as string
    ✓ should create permission resources for authorizers when provided as ARN string
    ✓ should create permission resources for authorizers when provided as object
    ✓ should create permission resources for authorizers when provided as ARN object
    ✓ should not create permission resources when http events are not given


  65 passing (334ms)


~~~

**Solver note**

~~~
The merge overwrites earlier origins and headers by index, and `headers`-only events crash on `.join` since they lack `origins`. I'm writing the tests first, ordering merges newest-first as the existing methods do.


~~~

#### 8. edit

~~~
{
 "path": "lib/plugins/aws/deploy/compile/events/apiGateway/tests/methods.js",
 "old": "      ).to.equal('\\'OPTIONS,DELETE\\'');\n    });\n  });\n",
 "new": "      ).to.equal('\\'OPTIONS,DELETE\\'');\n    });\n  });\n\n  describe('when merging the CORS config of http events with the same path', () => {\n    const defaultHeaders =\n      'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token';\n\n    const getCorsHeader = (logicalId, name) =>\n      awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate\n        .Resources[logicalId].Properties.Integration.IntegrationResponses[0]\n        .ResponseParameters[`method.response.header.Access-Control-Allow-${name}`];\n\n    const httpEvent = (method, cors, path) => ({\n      http: { path: path || 'posts', method, cors },\n    });\n\n    beforeEach(() => {\n      awsCompileApigEvents.resourceLogicalIds = {\n        posts: 'ApiGatewayResourcePosts',\n        'posts/{id}': 'ApiGatewayResourcePostsIdVar',\n      };\n    });\n\n    it('should merge all preflight origins, headers and methods for a path', () => {\n      awsCompileApigEvents.serverless.service.functions = {\n        blog: {\n          events: [\n            httpEvent('get', { origins: ['http://example.com'] }),\n            httpEvent('post', { origins: ['http://example2.com'] }),\n            httpEvent('put', { headers: ['TestHeader'] }, 'posts/{id}'),\n            httpEvent('delete', { headers: ['TestHeader2'] }, 'posts/{id}'),\n          ],\n        },\n      };\n\n      return awsCompileApigEvents.compileMethods().then(() => {\n        const posts = 'ApiGatewayMethodPostsOptions';\n        expect(getCorsHeader(posts, 'Origin'))\n          .to.equal('\\'http://example2.com,http://example.com\\'');\n        expect(getCorsHeader(posts, 'Headers')).to.equal(`'${defaultHeaders}'`);\n        expect(getCorsHeader(posts, 'Methods')).to.equal('\\'OPTIONS,POST,GET\\'');\n\n        const post = 'ApiGatewayMethodPostsIdVarOptions';\n        expect(getCorsHeader(post, 'Origin')).to.equal('\\'*\\'');\n        expect(getCorsHeader(post, 'Headers')).to.equal('\\'TestHeader2,TestHeader\\'');\n        expect(getCorsHeader(post, 'Methods')).to.equal('\\'OPTIONS,DELETE,PUT\\'');\n      });\n    });\n\n    it('should merge without duplicates across functions', () => {\n      awsCompileApigEvents.serverless.service.functions = {\n        first: {\n          events: [httpEvent('get', { origins: ['http://a.com', 'http://b.com'], headers: ['A'] })],\n        },\n        second: {\n          events: [httpEvent('post', { origins: ['http://b.com'], headers: ['B', 'A'] })],\n        },\n        third: {\n          events: [httpEvent('put', { origins: ['http://c.com'], headers: ['C'] })],\n        },\n      };\n\n      return awsCompileApigEvents.compileMethods().then(() => {\n        const posts = 'ApiGatewayMethodPostsOptions';\n        expect(getCorsHeader(posts, 'Origin'))\n          .to.equal('\\'http://c.com,http://b.com,http://a.com\\'');\n        expect(getCorsHeader(posts, 'Headers')).to.equal('\\'C,B,A\\'');\n        expect(getCorsHeader(posts, 'Methods')).to.equal('\\'OPTIONS,PUT,POST,GET\\'');\n      });\n    });\n\n    it('should merge the default config with a custom config', () => {\n      awsCompileApigEvents.serverless.service.functions = {\n        first: {\n          events: [\n            httpEvent('get', true),\n            httpEvent('post', { origins: ['*'], headers: ['TestHeader'] }),\n          ],\n        },\n      };\n\n      return awsCompileApigEvents.compileMethods().then(() => {\n        const posts = 'ApiGatewayMethodPostsOptions';\n        expect(getCorsHeader(posts, 'Origin')).to.equal('\\'*\\'');\n        expect(getCorsHeader(posts, 'Headers')).to.equal(`'TestHeader,${defaultHeaders}'`);\n        expect(getCorsHeader(posts, 'Methods')).to.equal('\\'OPTIONS,POST,GET\\'');\n      });\n    });\n\n    it('should not add the config of http events without CORS', () => {\n      awsCompileApigEvents.serverless.service.functions = {\n        first: {\n          events: [\n            httpEvent('get', { origins: ['http://a.com'], headers: ['A'] }),\n            httpEvent('post', false),\n            { http: 'PUT posts' },\n          ],\n        },\n      };\n\n      return awsCompileApigEvents.compileMethods().then(() => {\n        const posts = 'ApiGatewayMethodPostsOptions';\n        expect(getCorsHeader(posts, 'Origin')).to.equal('\\'http://a.com\\'');\n        expect(getCorsHeader(posts, 'Headers')).to.equal('\\'A\\'');\n        expect(getCorsHeader(posts, 'Methods')).to.equal('\\'OPTIONS,GET\\'');\n      });\n    });\n\n    it('should keep the origins of the single methods and the service config untouched', () => {\n      const first = { origins: ['http://a.com'] };\n      const second = { origins: ['http://b.com'] };\n      awsCompileApigEvents.serverless.service.functions = {\n        first: { events: [httpEvent('get', first), httpEvent('post', second)] },\n      };\n\n      return awsCompileApigEvents.compileMethods().then(() => {\n        expect(getCorsHeader('ApiGatewayMethodPostsGet', 'Origin')).to.equal('\\'http://a.com\\'');\n        expect(getCorsHeader('ApiGatewayMethodPostsPost', 'Origin')).to.equal('\\'http://b.com\\'');\n        expect(first).to.deep.equal({ origins: ['http://a.com'] });\n        expect(second).to.deep.equal({ origins: ['http://b.com'] });\n      });\n    });\n\n    it('should support a CORS config object which is shared between http events', () => {\n      const shared = { origins: ['http://a.com'], headers: ['A'] };\n      awsCompileApigEvents.serverless.service.functions = {\n        first: {\n          events: [\n            httpEvent('get', shared),\n            httpEvent('post', shared),\n            httpEvent('put', shared, 'posts/{id}'),\n          ],\n        },\n      };\n\n      return awsCompileApigEvents.compileMethods().then(() => {\n        expect(getCorsHeader('ApiGatewayMethodPostsOptions', 'Methods'))\n          .to.equal('\\'OPTIONS,POST,GET\\'');\n        expect(getCorsHeader('ApiGatewayMethodPostsIdVarOptions', 'Methods'))\n          .to.equal('\\'OPTIONS,PUT\\'');\n      });\n    });\n\n    it('should throw an error if the CORS headers are not an array', () => {\n      awsCompileApigEvents.serverless.service.functions = {\n        first: { events: [httpEvent('get', { origins: ['*'], headers: 'TestHeader' })] },\n      };\n\n      expect(() => awsCompileApigEvents.compileMethods()).to.throw(/CORS header values/);\n    });\n  });\n"
}
~~~

**Result 8**

~~~
Edited lib/plugins/aws/deploy/compile/events/apiGateway/tests/methods.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed; node_modules/.bin/mocha lib/plugins/aws/deploy/compile/events/apiGateway/tests/all.js 2>&1 | grep -A90 passing | grep -v '^ *at '
~~~

**Result 9**

~~~
exit code 0, 1.1s
  67 passing (234ms)
  5 failing

  1) #compileMethods() when merging the CORS config of http events with the same path should merge all preflight origins, headers and methods for a path:
     TypeError: Cannot read properties of undefined (reading 'join')

  2) #compileMethods() when merging the CORS config of http events with the same path should merge without duplicates across functions:

      AssertionError: expected '\'http://c.com,http://b.com\'' to equal '\'http://c.com,http://b.com,http://a.com\''
      + expected - actual

      -'http://c.com,http://b.com'
      +'http://c.com,http://b.com,http://a.com'


  3) #compileMethods() when merging the CORS config of http events with the same path should merge the default config with a custom config:

      AssertionError: expected '\'TestHeader,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token\'' to equal '\'TestHeader,Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token\''
      + expected - actual

      -'TestHeader,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'
      +'TestHeader,Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'


  4) #compileMethods() when merging the CORS config of http events with the same path should keep the origins of the single methods and the service config untouched:

      AssertionError: expected { Object (origins, methods, ...) } to deeply equal { origins: [ 'http://a.com' ] }
      + expected - actual

       {
      -  "headers": [
      -    "Content-Type"
      -    "X-Amz-Date"
      -    "Authorization"
      -    "X-Api-Key"
      -    "X-Amz-Security-Token"
      -  ]
      -  "methods": [
      -    "OPTIONS"
      -    "POST"
      -    "GET"
      -  ]
         "origins": [
      -    "http://b.com"
      +    "http://a.com"
         ]
       }


  5) #compileMethods() when merging the CORS config of http events with the same path should support a CORS config object which is shared between http events:

      AssertionError: expected '\'OPTIONS,PUT\'' to equal '\'OPTIONS,POST,GET\''

~~~

**Assistant**

~~~
These fail for the issue's reason or from the in-place mutation behind it. Now the fix.
~~~

#### 10. edit

~~~
{
 "path": "lib/plugins/aws/deploy/compile/events/apiGateway/lib/methods.js",
 "old": "            cors = {\n              origins: ['*'],\n              methods: ['OPTIONS'],\n              headers,\n            };\n\n            if (typeof event.http.cors === 'object') {\n              cors = event.http.cors;\n              cors.methods = [];\n              if (cors.headers) {\n                if (!Array.isArray(cors.headers)) {\n                  const errorMessage = [\n                    'CORS header values must be provided as an array.',\n                    ' Please check the docs for more info.',\n                  ].join('');\n                  throw new this.serverless.classes\n                  .Error(errorMessage);\n                }\n              } else {\n                cors.headers = headers;\n              }\n\n              if (!cors.methods.indexOf('OPTIONS') > -1) {\n                cors.methods.push('OPTIONS');\n              }\n\n              if (!cors.methods.indexOf(method.toUpperCase()) > -1) {\n                cors.methods.push(method.toUpperCase());\n              }\n            } else {\n              cors.methods.push(method.toUpperCase());\n            }\n\n            if (corsConfig[path]) {\n              cors.methods = _.union(cors.methods, corsConfig[path].methods);\n              corsConfig[path] = _.merge(corsConfig[path], cors);\n            } else {\n              corsConfig[path] = cors;\n            }\n          }",
 "new": "            cors = {\n              origins: ['*'],\n              methods: _.union(['OPTIONS'], [method.toUpperCase()]),\n              headers,\n            };\n\n            if (typeof event.http.cors === 'object') {\n              if (event.http.cors.headers) {\n                if (!Array.isArray(event.http.cors.headers)) {\n                  const errorMessage = [\n                    'CORS header values must be provided as an array.',\n                    ' Please check the docs for more info.',\n                  ].join('');\n                  throw new this.serverless.classes\n                  .Error(errorMessage);\n                }\n                cors.headers = event.http.cors.headers;\n              }\n\n              if (event.http.cors.origins) {\n                cors.origins = event.http.cors.origins;\n              }\n            }\n\n            // the preflight response of a path has to cover all the http events with this path\n            const pathCorsConfig = corsConfig[path] || {};\n            corsConfig[path] = _.mapValues(cors, (values, key) =>\n              _.union(values, pathCorsConfig[key]));\n          }"
}
~~~

**Result 10**

~~~
Edited lib/plugins/aws/deploy/compile/events/apiGateway/lib/methods.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "docs/02-providers/aws/events/01-apigateway.md",
 "old": "based on the endpoints specified in your service configuration with CORS enabled.\n",
 "new": "based on the endpoints specified in your service configuration with CORS enabled.\n\nIf CORS is enabled for multiple `http` events with the same path, their `origins`, `headers` and methods are merged into the one preflight (`OPTIONS`) response of this path.\n"
}
~~~

**Result 11**

~~~
Edited docs/02-providers/aws/events/01-apigateway.md (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; node_modules/.bin/mocha lib/plugins/aws/deploy/compile/events/apiGateway/tests/all.js 2>&1 | grep -A60 passing; node_modules/.bin/eslint lib/plugins/aws/deploy/compile/events/apiGateway; node_modules/.bin/mocha tests/all 2>&1 | grep -A40 passing; git status --short",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 0, 3.8s
  72 passing (212ms)

(node:305) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:305) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:305) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
  23 passing (110ms)
  3 failing

  1) Serverless #run() should track if tracking is enabled:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /testbed/lib/classes/PluginManager.js
- /testbed/lib/Serverless.js
- /testbed/tests/classes/Serverless.js
- /testbed/tests/all.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
  Error: Cannot find module 'testPlugin'
  Require stack:
  - /testbed/lib/classes/PluginManager.js
  - /testbed/lib/Serverless.js
  - /testbed/tests/classes/Serverless.js
  - /testbed/tests/all.js
      at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
      at Function.Module._load (node:internal/modules/cjs/loader:873:27)
      at Function.Module._load (node_modules/mock-require/index.js:14:22)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at lib/classes/PluginManager.js:53:22
      at Array.forEach (<anonymous>)
      at PluginManager.loadPlugins (lib/classes/PluginManager.js:52:13)
      at PluginManager.loadServicePlugins (lib/classes/PluginManager.js:77:10)
      at PluginManager.loadAllPlugins (lib/classes/PluginManager.js:48:10)
      at lib/Serverless.js:63:28
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  2) Serverless #run() "before each" hook for "should get the correct Serverless version":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)

  3) Serverless #run() "before each" hook for "should get the correct Serverless version":
     TypeError: Cannot read properties of undefined (reading 'call')
      at processImmediate (node:internal/timers:466:21)


 M docs/02-providers/aws/events/01-apigateway.md
 M lib/plugins/aws/deploy/compile/events/apiGateway/lib/methods.js
 M lib/plugins/aws/deploy/compile/events/apiGateway/tests/methods.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
The full run stops early on failures in `Serverless #run()`. I'll check whether an untouched copy of HEAD does the same.
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; T=$(mktemp -d); git archive HEAD | tar x -C $T; ln -s /testbed/node_modules $T/node_modules; cd $T; node_modules/.bin/mocha tests/all 2>&1 | grep -A6 ' passing'; rm -rf $T",
 "timeout_s": 300
}
~~~

**Result 13**

~~~
exit code 0, 1.5s
  23 passing (126ms)
  3 failing

  1) Serverless #run() should track if tracking is enabled:
     Uncaught Cannot find module 'testPlugin'
Require stack:
- /tmp/tmp.Dmvfo9Rekw/lib/classes/PluginManager.js

~~~

**Assistant**

~~~
`http` events that share a path now have their CORS origins, headers and methods merged into the one `OPTIONS` response. All 72 API Gateway tests pass, including 7 new ones, and lint is clean on that plugin.

The full suite (`tests/all`) stops early with 3 failures in `Serverless #run()` (`Cannot find module 'testPlugin'`). An untouched copy of HEAD gives the same 23 passing and 3 failing, so this change didn't cause them. It does mean the rest of the full suite never ran.

**What was wrong** (`apiGateway/lib/methods.js`)
- **Overwritten values:** only methods were properly combined. Origins and headers were merged by position, so a later event's values replaced the earlier ones.
- **Crash on the issue's example:** an event with `cors.headers` but no `origins` threw an error.
- **Changed user config:** the code edited the CORS settings from `serverless.yml` directly, so events sharing one `cors` object could end up with the wrong methods.

**What it does now**
- Origins, headers and methods are all combined the same way, without duplicates. The newest event comes first, as methods already did.
- If `origins` is missing, it defaults to `*`, matching the documented default.
- Your `cors` settings are no longer modified, and each method's own response still lists only its own origins.

I also added a short note on the merging to the API Gateway docs.

**Multiple origins in browsers:** the merged origins go out as a comma-separated list, as the issue asks and as the code already did for several origins. Browsers accept only a single origin or `*` in `Access-Control-Allow-Origin`, so they will reject that list. Supporting several origins properly would mean returning the caller's own origin on each request, which would be a separate change.
~~~

Session completed.
