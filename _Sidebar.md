### [Chocs](/kodemore/chocs/wiki/Home)
- [Features](/kodemore/chocs/wiki/Home#features)
- [Requirements](/kodemore/chocs/wiki/Home#requirements)
- [Installation](/kodemore/chocs/wiki/Home#installation)
- [Quick start](/kodemore/chocs/wiki/Home#quick-start)

### [Fundamental Concepts](/kodemore/chocs/wiki/Fundamental-concepts)
- [Application flow](/kodemore/chocs/wiki/Fundamental-concepts#application-flow)
- [Application](/kodemore/chocs/wiki/Fundamental-concepts#application)
- [Request](/kodemore/chocs/wiki/Fundamental-concepts#request)
- [Response](/kodemore/chocs/wiki/Fundamental-concepts#response)
- [Routing](/kodemore/chocs/wiki/Fundamental-concepts#routing)
- [Controller](/kodemore/chocs/wiki/Fundamental-concepts#controller)
- [Middleware](/kodemore/chocs/wiki/Fundamental-concepts#middleware)

### [Application](https://github.com/kodemore/chocs/wiki/Application)

- [Creating new application](/kodemore/chocs/wiki/Application#creating-new-application)
- [Registering a controller](/kodemore/chocs/wiki/Application#registering-a-controller)
- [Grouping controllers](/kodemore/chocs/wiki/Application#grouping-controllers)
- [Registering middleware](/kodemore/chocs/wiki/Application#registering-middleware)
- [Dynamically loading modules](/kodemore/chocs/wiki/Application#dynamically-loading-modules)

### [WSGI Integration](/kodemore/chocs/wiki/WSGI-Integration)
- [Running application with build-in bjoern support](/kodemore/chocs/wiki/WSGI-Integration#running-application-with-build-in-bjoern-support)
- [Running application with WSGI server](/kodemore/chocs/wiki/WSGI-Integration#running-application-with-wsgi-server)

### [AWS Serverless Integration](/kodemore/chocs/wiki/AWS-Serverless-Integration)

### Azure Functions Integration
TBA

### Google Functions Integration
TBA

### [Routing](/kodemore/chocs/wiki/routing)
- [Parametrised routes](/kodemore/chocs/wiki/routing#parametrised-routes)
- [Wildcard routes](/kodemore/chocs/wiki/routing#wildcard-routes)
- [Route groups](/kodemore/chocs/wiki/routing#route-groups)

### [Request](/kodemore/chocs/wiki/request)
- [Reading request's body](/kodemore/chocs/wiki/request#reading-requests-body)
- [Accessing request's parsed body](/kodemore/chocs/wiki/request#accessing-requests-parsed-body)
- [Accessing request's headers](/kodemore/chocs/wiki/request#accessing-requests-headers)
- [Accessing path's parameters](/kodemore/chocs/wiki/request#accessing-paths-parameters)
- [Reading client cookies](/kodemore/chocs/wiki/request#reading-client-cookies)
- [Comparing requests objects](/kodemore/chocs/wiki/request#comparing-requests-objects)
- [API](/kodemore/chocs/wiki/request#api)

### [Response](/kodemore/chocs/wiki/response)
- [Creating an empty response](/kodemore/chocs/wiki/response#creating-an-empty-response)
- [Creating response with body and status code](/kodemore/chocs/wiki/response#creating-response-with-body-and-status-code)
- [Working with cookies](/kodemore/chocs/wiki/response#working-with-cookies)
- [Sending the response](/kodemore/chocs/wiki/response#sending-the-response)
- [API](/kodemore/chocs/wiki/response#api)

### [Middleware](/kodemore/chocs/wiki/middleware)
- [Defining and registering middleware function](/kodemore/chocs/wiki/middleware#defining-and-registering-middleware-function)
- [Defining and registering middleware class](/kodemore/chocs/wiki/middleware#defining-and-registering-middleware-class)

### [Parsed body middleware](/kodemore/chocs/wiki/parsed-body-middleware)

- [Strict mode](/kodemore/chocs/wiki/parsed-body-middleware#strict-mode)
- [Non-strict mode](/kodemore/chocs/wiki/parsed-body-middleware#non-strict-mode-aka-auto-hydration)

### [Validation and OpenAPI Integration](/kodemore/chocs/wiki/OpenAPI-Integration)
- [Features](/kodemore/chocs/wiki/OpenAPI-Integration#features)
- [Using your OpenAPI file](/kodemore/chocs/wiki/OpenAPI-Integration#using-your-openapi-file)
- [Validating request body](/kodemore/chocs/wiki/OpenAPI-Integration#validating-request-body)
- [JSON Schema Support](/kodemore/chocs/wiki/OpenAPI-Integration#json-schema-support)

### [Dataclass Support](/kodemore/chocs/wiki/dataclass-support)
- [Instantiating simple dataclass](/kodemore/chocs/wiki/dataclass-support#instantiating-simple-dataclass)
- [Transforming dataclass back to a dict](/kodemore/chocs/wiki/dataclass-support#transforming-dataclass-back-to-a-dict)
- [Instantiating nested dataclasses](/kodemore/chocs/wiki/dataclass-support#instantiating-nested-dataclasses)
- [Using default values](/kodemore/chocs/wiki/dataclass-support#using-default-values)
- [Hiding fields from hydration/deserialisation](/kodemore/chocs/wiki/dataclass-support#hiding-fields-from-hydrationdeserialisation)
- [Hiding fields from extraction/serialisation](/kodemore/chocs/wiki/dataclass-support#hiding-fields-from-extractionserialisation)
- [Working with `Generic` types](/kodemore/chocs/wiki/dataclass-support#working-with-generic-types)
- [Supported data types](/kodemore/chocs/wiki/dataclass-support#supported-data-types)
- [API](/kodemore/chocs/wiki/dataclass-support#api)

### [CLI Tool](/kodemore/chocs/wiki/cli-tool)
- [Generating dataclasses from `openapi.yml` file](/kodemore/chocs/wiki/cli-tool#generating-dataclasses-from-openapiyml-file)

### [Test Client](/kodemore/chocs/wiki/test-client)
- [Example request to an endpoint](/kodemore/chocs/wiki/test-client#example-request-to-an-endpoint)