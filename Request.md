For each http request an application receives an instance of `chocs.HttpRequest` is created. 
A `chocs.HttpRequest ` stores everything about HTTP request and provides handy interface to ease work with HTTP protocol. 

`chocs.HttpRequest` class also provides an abstraction around WSGI's, AWS and in future other environments in which `chocs` may be running.


## Reading request contents

Accessing request's contents is similar to reading a file. When `chocs.HttpRequest.body` is accessed it returns a copy of `io.BytesIO` instance stored within the request object.

```python
import chocs

def handle_request(request:chocs.HttpRequest) -> chocs.HttpResponse:
    contents = request.body.read()
    
    return chocs.HttpResponse(contents)
```

## Accessing parsed request body

To simplify daily tasks with rest services, `chocs.HttpRequest` provides additional attribute `parsed_body`,


# API

## Attributes

**`chocs.Request.method`** : _`chocs.HttpMethod`_

Contains http request method for this request.


**`chocs.Request.path`** : _`str`_

