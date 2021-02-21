## Running application with build-in bjoern support


## Running application with WSGI server
This tutorial will use Gunicorn as example server, this tutorial also assumes you have installed on your local machine:

 - poetry
 - python 3.7 or greater

### Setting up the project

```bash
poetry init
```

Follow the creator steps when asked for defining main dependencies answer `no`, same for interactively defining dependencies and confirm generation.

### Adding dependencies

```bash
poetry add chocs
poetry add gunicorn
```

### Creating example application

`main.py`
```python
import chocs

http = chocs.Application()


@http.get("/hello/{name}")
def hello(request: chocs.HttpRequest) -> chocs.HttpResponse:
    return chocs.HttpResponse(f"Hello {request.path_parameters.get('name')}!")

app = chocs.create_wsgi_handler(http, debug=False)
```

### Running your application

```bash
poetry shell
gunicorn main:app
```