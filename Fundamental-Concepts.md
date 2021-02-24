`Chocs` works around some concepts that might be familiar for most developers. This chapter touches those concepts and explains application flow.

## Application flow

The following diagram show abstracted `chocs`'s application flow. Presented flow works the same way across different environments (AWS, WSGI, etc).

![Application Flow](https://user-images.githubusercontent.com/578333/108623389-27894000-743f-11eb-830d-b991cae88966.png)

Client performs a HTTP request to your application, this request is handled by the framework layer and gets transformed to `chocs.HttpRequest` instance. Transformed request is then passed to middleware layer which can amend application behaviour by for example modifying request contents and passing it to user defined controller. The controller must return `chocs.HttpResponse` instance as a processing output. Returned response is passed back to middleware layer. Middleware then passes (modified) response object back to framework layer and valid HTTP Response object is served to the client.

## Application 

Application is a core part of chocs. It takes care of interpreting and transformig requests, passing requests' path to router and executing middleware and controllers. `chocs.Application` class also provides simple interface to register controllers and assign route patterns to them, so when request is made it can be routed to corresponding controller.

## Request
There are two concepts of requests:
- native request (those request varies depending on the environment in which application runs)
- internal request (instance of `chocs.HttpRequest` provides abstraction for native http requests)


## Response

## Routing 

## Controller

## Middleware

