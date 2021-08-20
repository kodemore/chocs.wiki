Chocs is a modern HTTP framework for building AWS HTTP API/REST API and WSGI compatible applications. 
Chocs aims to be small, expressive, and robust. 
It provides an elegant API for writing fault-proof, extensible microservices.  

## Features

 - AWS Serverless integration
 - Open api integration (with openapi middleware)
 - Elegant and easy API
 - No additional bloat like built-in template engines, session handlers, etc.
 - Compatible with all WSGI servers
 - Loosely coupled components which can be used separately
 - Multipart body parsing (with parsed-body middleware)
 - Graceful error handling
 - HTTP middleware support
 - Fast routing

## Requirements

- Python version 3.8 or better. 

- _Optional `bjoern` package for using `chocs.serve` function._ locally. Or one of following wsgi servers: gunicorn, cherrypy, generic wsgi server.



## Installation
With pip

```
pip install chocs
```

or poetry

```
poetry add chocs
```


## Quick start

```python
import chocs

http = chocs.Application()

@http.get("/hello/{name}")
def hello(request: chocs.HttpRequest) -> chocs.HttpResponse:
    return chocs.HttpResponse(f"Hello {request.path_parameters.get('name')}!")

chocs.serve(http)
```

> Keep in mind that the `serve()` function is using the `bjoern` package, so make sure you included it in your project
> dependencies before using it. You are able to use any WSGI compatible server.
