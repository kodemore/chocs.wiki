`Chocs` works around some concepts that might be familiar for most developers. This chapter touches those concepts and explains application flow.

## Application flow

The following diagram show abstracted `chocs`'s application flow. Presented flow works the same way across different environments (AWS, WSGI, etc).

![Application Flow](https://user-images.githubusercontent.com/578333/108623389-27894000-743f-11eb-830d-b991cae88966.png)

Client performs a HTTP request to your application, this request is handled by the framework layer and gets transformed to `chocs.HttpRequest` instance. Transformed request is then passed to middleware layer which can amend application behaviour by for example modifying request contents and passing it to user defined controller. The controller must return `chocs.HttpResponse` instance as a processing output. Returned response is passed back to middleware layer. Middleware then passes (modified) response object back to framework layer and valid HTTP Response object is served to the client.

## Application 

## Request

## Response

## Routing 

## Controller

## Middleware

