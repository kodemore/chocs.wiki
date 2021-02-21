`chocs.Application` class is a base block for building your applications. It is always your starting point, application provides features like:

- register controllers
- defining submodules (sub applications)
- registering middlewares
- dynamically loading modules

## Creating a new application

```python
import chocs

my_app = chocs.Application()
```

The above example is the simplest application you can ever create. It does nothing for now, but with it you can now; register controllers, define submodules and load modules on runtime.

## Registering new controller

```python
import chocs

my_app = chocs.Application()

@my_app.get("/hello")
def my_controller(request:chocs.HttpRequest) -> chocs.HttpResponse:
    return chocs.HttpResponse("Hello!")
```

