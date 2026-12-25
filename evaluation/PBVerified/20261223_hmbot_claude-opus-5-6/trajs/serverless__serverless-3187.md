# serverless__serverless-3187

Local evaluation result: unresolved.

Submitted patch SHA-256: `e3d8745bd1b2d212afb5bcb05cd1898fd1a2bb1c7447233fc26cfa1d0330463a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; grep -rn -i "claims\|cognitoPoolClaims" lib docs --include=* | grep -v node_modules | head -80; grep -n '"scripts"' -A12 package.json
~~~

**Result 1**

~~~
exit code 0, 0.2s
53c96088 Merge pull request #3178 from serverless/DavidWells-patch-2
8ff0b30c Update README.md
0c48f52f Merge pull request #3173 from zerkella/master
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.js:192:    let claims;
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.js:215:      claims = authorizer.claims || [];
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.js:235:        && typeof arn === 'string' && arn.match(/^arn:aws:cognito-idp/) && authorizer.claims) {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.js:237:        'Cognito claims can\'t be retrieved when using lambda-proxy as the integration type',
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.js:248:      claims,
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:239:  it('should throw if an cognito claims are being with a lambda proxy', () => {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/validate.test.js:250:                claims: [
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js:45:      let extraCognitoPoolClaims;
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js:47:        const claims = event.http.authorizer.claims || [];
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js:48:        extraCognitoPoolClaims = _.map(claims, claim =>
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js:49:            `"${claim}": "$context.authorizer.claims.${claim}",`
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js:55:          value.replace('extraCognitoPoolClaims', extraCognitoPoolClaims || '');
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js:204:  it('should set claims for a cognito user pool', () => {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js:212:            claims: ['email'],
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js:230:  it('should replace the extra claims in the template if there are none', () => {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js:251:          ).to.not.match(/extraCognitoPoolClaims/);
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/integration.js:24:    "cognitoPoolClaims" : {
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/integration.js:25:       extraCognitoPoolClaims
lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/integration.js:26:       "sub": "$context.authorizer.claims.sub"
docs/providers/aws/events/apigateway.md:234:By default the `sub` claim will be exposed in `events.cognitoPoolClaims`, you can add extra claims like so:
docs/providers/aws/events/apigateway.md:247:            claims:
docs/providers/aws/events/apigateway.md:252:Note: Since claims must be explicitly listed to be exposed, you must use `integration: lambda` integration type to access any claims.
52:  "scripts": {
53-    "test": "istanbul cover -x '**/*.test.js' node_modules/mocha/bin/_mocha '!(node_modules)/**/*.test.js' -- -R spec --recursive",
54-    "lint": "eslint . --cache",
55-    "docs": "node scripts/generate-readme.js",
56-    "simple-integration-test": "jest --maxWorkers=5 simple-suite",
57-    "complex-integration-test": "jest --maxWorkers=5 integration",
58-    "postinstall": "node ./scripts/postinstall.js",
59-    "preuninstall": "node ./scripts/preuninstall.js"
60-  },
61-  "jest": {
62-    "testRegex": "(\\.|/)(tests)\\.js$",
63-    "setupTestFrameworkScriptFile": "<rootDir>/tests/setupTests.js"
64-  },

~~~

#### 2. bash

~~~
cd /testbed; ls -R lib/plugins/aws/package/compile/events/apiGateway lib/plugins/aws/deploy/compile/events/apiGateway 2>/dev/null; git log --oneline -Sclaims | head
~~~

**Result 2**

~~~
exit code 0, 1.5s
lib/plugins/aws/deploy/compile/events/apiGateway:
index.js
index.test.js
lib

lib/plugins/aws/deploy/compile/events/apiGateway/lib:
apiKeys.js
apiKeys.test.js
authorizers.js
authorizers.test.js
cors.js
cors.test.js
deployment.js
deployment.test.js
method
permissions.js
permissions.test.js
resources.js
resources.test.js
restApi.js
restApi.test.js
validate.js
validate.test.js

lib/plugins/aws/deploy/compile/events/apiGateway/lib/method:
authorization.js
index.js
index.test.js
integration.js
responses.js
b68bcce7 Add events documentation
a01d080f Add OpenWhisk docs
565afd43 Throw an error if cognito claims are used in lambda-proxy mode
c92c3339 Refactor the integrations templates to remove duplication
577ebfd3 Expose the cognito user pool claims
b95a5032 updates
874734b0 updates
5539a51d remove node modules folder
932cb77b changes

~~~

#### 3. bash

~~~
cd /testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib; cat method/index.js method/integration.js; sed -n 185,275p validate.js; sed -n 225,255p /testbed/docs/providers/aws/events/apigateway.md
~~~

**Result 3**

~~~
exit code 0, 0.2s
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
        extraCognitoPoolClaims = _.map(claims, claim =>
            `"${claim}": "$context.authorizer.claims.${claim}",`
        );
      }
      const requestTemplates = template.Properties.Integration.RequestTemplates;
      _.forEach(requestTemplates, (value, key) => {
        requestTemplates[key] =
          value.replace('extraCognitoPoolClaims', extraCognitoPoolClaims || '');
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
    handler: posts.create
    events:
      - http:
          path: posts/create
          method: post
          authorizer:
            arn: arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ
```

By default the `sub` claim will be exposed in `events.cognitoPoolClaims`, you can add extra claims like so:

```yml
functions:
  create:
    handler: posts.create
    events:
      - http:
          path: posts/create
          method: post
          integration: lambda
          authorizer:
            arn: arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ
            claims:
              - email
              - nickname
```

Note: Since claims must be explicitly listed to be exposed, you must use `integration: lambda` integration type to access any claims.

### Catching Exceptions In Your Lambda Function


~~~

#### 4. bash

~~~
cd /testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib; sed -n 1,50p method/index.test.js; sed -n 150,330p method/index.test.js; sed -n 200,275p validate.test.js; git show 577ebfd3 c92c3339 --stat
~~~

**Result 4**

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
          },
          path: 'users/create',
          method: 'post',
        },
      },
    ];
    return awsCompileApigEvents.compileMethods().then(() => {
      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties.AuthorizationType
      ).to.equal('CUSTOM');

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties.AuthorizerId.Ref
      ).to.equal('AuthorizerApiGatewayAuthorizer');
    });
  });

  it('should set authorizer config for a cognito user pool', () => {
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
          .Resources.ApiGatewayMethodUsersCreatePost.Properties.AuthorizationType
      ).to.equal('COGNITO_USER_POOLS');

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties.AuthorizerId.Ref
      ).to.equal('AuthorizerApiGatewayAuthorizer');

      expect(
        awsCompileApigEvents.serverless.service.provider.compiledCloudFormationTemplate
          .Resources.ApiGatewayMethodUsersCreatePost.Properties
          .Integration.RequestTemplates['application/json']
          ).to.not.match(/undefined/);
    });
  });

  it('should set claims for a cognito user pool', () => {
    awsCompileApigEvents.validated.events = [
      {
        functionName: 'First',
        http: {
          authorizer: {
            name: 'authorizer',
            arn: 'arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ',
            claims: ['email'],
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
          ).to.match(/email/);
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
    expect(validated.events[1].http).to.have.property('path', 'foo/bar');
  });

  it('should throw if an authorizer is an invalid value', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'foo/bar',
              authorizer: true,
            },
          },
        ],
      },
    };

    expect(() => awsCompileApigEvents.validate()).to.throw(Error);
  });

  it('should throw if an authorizer is an empty object', () => {
    awsCompileApigEvents.serverless.service.functions = {
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'foo/bar',
              authorizer: {},
            },
          },
        ],
      },
    };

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

  it('should accept an authorizer as a string', () => {
    awsCompileApigEvents.serverless.service.functions = {
      foo: {},
      first: {
        events: [
          {
            http: {
              method: 'GET',
              path: 'foo/bar',
              authorizer: 'foo',
            },
          },
commit 577ebfd35058cbe7d646811a05a31f83005afd76
Author: [author removed]
Date:   Sun Nov 6 14:33:17 2016 +1100

    Expose the cognito user pool claims

 docs/providers/aws/events/apigateway.md            | 20 ++++++++
 .../compile/events/apiGateway/lib/authorizers.js   | 18 +++----
 .../compile/events/apiGateway/lib/method/index.js  | 14 +++++-
 .../events/apiGateway/lib/method/index.test.js     | 57 ++++++++++++++++++++++
 .../events/apiGateway/lib/method/integration.js    | 10 ++++
 .../compile/events/apiGateway/lib/validate.js      |  3 ++
 6 files changed, 112 insertions(+), 10 deletions(-)

commit c92c33399e2b6fd02eac2311d4bf75f0d8ade572
Author: [author removed]
Date:   Sun Nov 20 09:44:45 2016 +1100

    Refactor the integrations templates to remove duplication

    The two templates DEFAULT_JSON_REQUEST_TEMPLATE and
    DEFAULT_FORM_URL_ENCODED_REQUEST_TEMPLATE contained a lot of duplicated
    content.

 .../events/apiGateway/lib/method/integration.js    | 111 ++++++++-------------
 1 file changed, 43 insertions(+), 68 deletions(-)

~~~

**Assistant**

~~~
The cause is clear: each claim string already ends in a comma, and `value.replace` coerces the array to a string, which adds another between items. I'll write the tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js",
 "old": "  it('should replace the extra claims in the template if there are none', () => {",
 "new": "  [\n    { description: 'no claims property', claims: undefined },\n    { description: 'an empty claims list', claims: [] },\n    { description: 'a single claim', claims: ['email'] },\n    { description: 'two claims', claims: ['email', 'name'] },\n    { description: 'three claims', claims: ['email', 'name', 'custom:score'] },\n  ].forEach((testCase) => {\n    ['application/json', 'application/x-www-form-urlencoded'].forEach((contentType) => {\n      it(`should create valid cognitoPoolClaims for ${testCase.description} (${contentType})`,\n        () => {\n          awsCompileApigEvents.validated.events = [\n            {\n              functionName: 'First',\n              http: {\n                authorizer: {\n                  name: 'authorizer',\n                  arn: 'arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ',\n                  claims: testCase.claims,\n                },\n                integration: 'AWS',\n                path: 'users/create',\n                method: 'post',\n              },\n            },\n          ];\n\n          const expectedClaims = { sub: '$context.authorizer.claims.sub' };\n          (testCase.claims || []).forEach((claim) => {\n            expectedClaims[claim] = `$context.authorizer.claims.${claim}`;\n          });\n\n          return awsCompileApigEvents.compileMethods().then(() => {\n            const requestTemplate = awsCompileApigEvents.serverless.service.provider\n              .compiledCloudFormationTemplate.Resources.ApiGatewayMethodUsersCreatePost\n              .Properties.Integration.RequestTemplates[contentType];\n            const claimsJson = requestTemplate.match(/\"cognitoPoolClaims\" : ({[^}]*})/)[1];\n\n            expect(JSON.parse(claimsJson)).to.deep.equal(expectedClaims);\n          });\n        });\n    });\n  });\n\n  it('should replace the extra claims in the template if there are none', () => {"
}
~~~

**Result 5**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; node_modules/.bin/mocha lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js 2>&1 | grep -v "^ *at " | head -120
~~~

**Result 6**

~~~
exit code 0, 2.0s


  #compileMethods()
    ✓ should have request parameters defined when they are set
    ✓ should create method resources when http events given
    ✓ should set authorizer config if given as ARN string
    ✓ should set authorizer config for a cognito user pool
    ✓ should set claims for a cognito user pool
    ✓ should create valid cognitoPoolClaims for no claims property (application/json)
    ✓ should create valid cognitoPoolClaims for no claims property (application/x-www-form-urlencoded)
    ✓ should create valid cognitoPoolClaims for an empty claims list (application/json)
    ✓ should create valid cognitoPoolClaims for an empty claims list (application/x-www-form-urlencoded)
    ✓ should create valid cognitoPoolClaims for a single claim (application/json)
    ✓ should create valid cognitoPoolClaims for a single claim (application/x-www-form-urlencoded)
    1) should create valid cognitoPoolClaims for two claims (application/json)
    2) should create valid cognitoPoolClaims for two claims (application/x-www-form-urlencoded)
    3) should create valid cognitoPoolClaims for three claims (application/json)
    4) should create valid cognitoPoolClaims for three claims (application/x-www-form-urlencoded)
    ✓ should replace the extra claims in the template if there are none
    ✓ should not create method resources when http events are not given
    ✓ should create methodLogicalIds array
    ✓ should set api key as required if private endpoint
    ✓ should set the correct lambdaUri
    ✓ should add CORS origins to method only when CORS is enabled
    ✓ should add method responses for different status codes
    ✓ should add integration responses for different status codes
    ✓ should add fall back headers and template to statusCodes
    ✓ should add custom response codes
    ✓ should add multiple response templates for a custom response codes
    ✓ should handle root resource methods
    when dealing with request configuration
      ✓ should setup a default "application/json" template
      ✓ should setup a default "application/x-www-form-urlencoded" template
      ✓ should use defined pass-through behavior
      ✓ should set custom request templates
      ✓ should be possible to overwrite default request templates
    when dealing with response configuration
      ✓ should set the custom headers
      ✓ should set the custom template


  30 passing (219ms)
  4 failing

  1) #compileMethods() should create valid cognitoPoolClaims for two claims (application/json):
     SyntaxError: Unexpected token , in JSON at position 53

  2) #compileMethods() should create valid cognitoPoolClaims for two claims (application/x-www-form-urlencoded):
     SyntaxError: Unexpected token , in JSON at position 53

  3) #compileMethods() should create valid cognitoPoolClaims for three claims (application/json):
     SyntaxError: Unexpected token , in JSON at position 53

  4) #compileMethods() should create valid cognitoPoolClaims for three claims (application/x-www-form-urlencoded):
     SyntaxError: Unexpected token , in JSON at position 53




~~~

**Assistant**

~~~
Only the cases with multiple claims fail, and for the reason in the issue. Now the fix.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js",
 "old": "      let extraCognitoPoolClaims;\n      if (event.http.authorizer) {\n        const claims = event.http.authorizer.claims || [];\n        extraCognitoPoolClaims = _.map(claims, claim =>\n            `\"${claim}\": \"$context.authorizer.claims.${claim}\",`\n        );\n      }",
 "new": "      let extraCognitoPoolClaims = '';\n      if (event.http.authorizer) {\n        const claims = event.http.authorizer.claims || [];\n        // each claim brings its own trailing comma, as \"sub\" always follows in the template\n        extraCognitoPoolClaims = _.map(claims, claim =>\n            `\"${claim}\": \"$context.authorizer.claims.${claim}\",`\n        ).join('');\n      }"
}
~~~

**Result 7**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "/testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js",
 "old": "extraCognitoPoolClaims || '');",
 "new": "extraCognitoPoolClaims);"
}
~~~

**Result 8**

~~~
Edited /testbed/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js (1 replacement(s)).
~~~

#### 9. bash

~~~
cd /testbed; node_modules/.bin/mocha --recursive 'lib/plugins/aws/deploy/**/*.test.js' 2>&1 | tail -30; node_modules/.bin/eslint lib/plugins/aws/deploy/compile/events/apiGateway; git status --short
~~~

**Result 9**

~~~
exit code 0, 7.1s
    ✓ should update IamPolicyLambdaExecution with a logging resource for the function
    ✓ should update IamPolicyLambdaExecution with a logging resource for the function
    ✓ should update IamPolicyLambdaExecution with each function's logging resources
    ✓ should not add the default role and policy if all functions have an ARN role
    ✓ should not add default role / policy if all functions have an ARN role
    ✓ should not add the IamPolicyLambdaExecution if role is defined on the provider level
    ✓ should not add the IamRoleLambdaExecution if role is defined on the provider level

  uploadArtifacts
    #uploadCloudFormationFile()
Serverless: Uploading CloudFormation file to S3...
      ✓ should upload the CloudFormation file to the S3 bucket
    #uploadZipFile()
      ✓ should throw for null artifact paths
      ✓ should throw for empty artifact paths
      ✓ should upload the .zip file to the S3 bucket
    #uploadFunctions()
Serverless: Uploading service .zip file to S3 (0 B)...
      ✓ should upload the service artifact file to the S3 bucket
Serverless: Uploading function .zip files to S3...
      ✓ should upload the function .zip files to the S3 bucket
Serverless: Uploading service .zip file to S3 (1 KB)...
      ✓ should log artifact size
    #uploadArtifacts()
      ✓ should resolve if no deploy
      ✓ should run promise chain in order


  268 passing (959ms)

(node:242) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
(node:242) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:242) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
 M Dockerfile
 M lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js
 M lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js
 M npm-shrinkwrap.json
?? artifact.zip
?? test.zip

~~~

**Assistant**

~~~
The test run may have left the two zip files behind, so I'll check that.
~~~

#### 10. bash

~~~
cd /testbed; date; ls -la --time-sync 2>/dev/null; ls -la --time-style=full-iso artifact.zip test.zip Dockerfile npm-shrinkwrap.json; grep -rn "artifact.zip\|test.zip" lib/plugins/aws/deploy --include=*.test.js | head; git diff lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js
~~~

**Result 10**

~~~
exit code 0, 0.4s
Tue Dec 22 16:12:17 UTC 2026
-rw-rw-r-- 1 root root    130 2025-08-28 02:29:58.000000000 +0000 Dockerfile
-rw-r--r-- 1 root root      6 2026-12-22 16:12:07.156404742 +0000 artifact.zip
-rw-rw-r-- 1 root root 531492 2025-08-28 02:30:23.000000000 +0000 npm-shrinkwrap.json
-rw-r--r-- 1 root root      6 2026-12-22 16:12:07.157404742 +0000 test.zip
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:57:          { Key: `${s3Key}/151224711231-2016-08-18T15:42:00/artifact.zip` },
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:59:          { Key: `${s3Key}/141264711231-2016-08-18T15:43:00/artifact.zip` },
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:61:          { Key: `${s3Key}/141321321541-2016-08-18T11:23:02/artifact.zip` },
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:63:          { Key: `${s3Key}/142003031341-2016-08-18T12:46:04/artifact.zip` },
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:65:          { Key: `${s3Key}/113304333331-2016-08-18T13:40:06/artifact.zip` },
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:67:          { Key: `${s3Key}/903940390431-2016-08-18T23:42:08/artifact.zip` },
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:78:            { Key: `${s3Key}${s3Key}/141321321541-2016-08-18T11:23:02/artifact.zip` });
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:84:            { Key: `${s3Key}${s3Key}/142003031341-2016-08-18T12:46:04/artifact.zip` });
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:90:            { Key: `${s3Key}${s3Key}/151224711231-2016-08-18T15:42:00/artifact.zip` });
lib/plugins/aws/deploy/lib/cleanupS3Bucket.test.js:96:            { Key: `${s3Key}${s3Key}/903940390431-2016-08-18T23:42:08/artifact.zip` });
diff --git a/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js b/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js
index aa5cbe4b..92fedc50 100644
--- a/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js
+++ b/lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js
@@ -42,17 +42,18 @@ module.exports = {
         this.getMethodResponses(event.http)
       );

-      let extraCognitoPoolClaims;
+      let extraCognitoPoolClaims = '';
       if (event.http.authorizer) {
         const claims = event.http.authorizer.claims || [];
+        // each claim brings its own trailing comma, as "sub" always follows in the template
         extraCognitoPoolClaims = _.map(claims, claim =>
             `"${claim}": "$context.authorizer.claims.${claim}",`
-        );
+        ).join('');
       }
       const requestTemplates = template.Properties.Integration.RequestTemplates;
       _.forEach(requestTemplates, (value, key) => {
         requestTemplates[key] =
-          value.replace('extraCognitoPoolClaims', extraCognitoPoolClaims || '');
+          value.replace('extraCognitoPoolClaims', extraCognitoPoolClaims);
       });

       this.apiGatewayMethodLogicalIds.push(methodLogicalId);

~~~

**Assistant**

~~~
Both zips are 6-byte files written at 16:12:07, during my test run, so I'll delete them.
~~~

#### 11. bash

~~~
cd /testbed; rm artifact.zip test.zip; git status --short
~~~

**Result 11**

~~~
exit code 0, 0.3s
 M Dockerfile
 M lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js
 M lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.test.js
 M npm-shrinkwrap.json

~~~

**Assistant**

~~~
Listing several claims for an authorizer now produces a valid `cognitoPoolClaims` block, with one comma between fields. All 268 tests under `lib/plugins/aws/deploy` pass and ESLint reports nothing on the API Gateway code. I didn't run the rest of the test suite or deploy to a real API Gateway.

**Cause:** in `lib/plugins/aws/deploy/compile/events/apiGateway/lib/method/index.js`, each claim was already written with a trailing comma. The list of claims was then passed to `String.replace` as an array, which joins its items with another comma. With one claim there was nothing to join, so the bug only showed up with two or more.

**Fix:** the claims are now joined explicitly with no separator. This happens before the text goes into the templates, so it covers both `application/json` and `application/x-www-form-urlencoded`. Output for no claims or a single claim is unchanged.

**Tests:** in `method/index.test.js` I added cases for no claims, an empty list, and one, two and three claims, each for both content types. They parse the generated block as JSON and compare the exact fields. Before the fix, only the two- and three-claim cases failed, because of the extra comma.

`Dockerfile` and `npm-shrinkwrap.json` also show as modified in git, but those changes were there before I started and I left them alone.
~~~

Session completed.
