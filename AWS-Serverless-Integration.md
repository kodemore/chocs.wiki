This tutorial will rely on [serverless framework](https://www.serverless.com) and assumes you have the following software installed on your local machine:

 - node.js and npm
 - python 3.7 or greater

## Setting up the project

```bash
pip install poetry
poetry init
```

Follow the creator steps when asked for defining main dependencies answer `no`, same for interactively defining dependencies and confirm generation.

```bash
npm install -g serverless
```

The above will install globally serverless framework on your machine

## Adding dependencies

```bash
poetry add chocs
```

## Setting up serverless

Run below command and follow the prompts

```bash
npm init
```

In next step we will add serverless python requirements to our package.json project, which simplifies packaging and deploying python projects to AWS:

```bash
npm add serverless-python-requirements
```

Generated file should look like the following one:
```json
{
  "name": "serverless-test",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "serverless-python-requirements": "^5.1.0"
  }
}
```

## Application code

`handler.py`
```python
import logging
import chocs

logger = logging.getLogger()
logger.setLevel(logging.INFO)
http = chocs.Application()


@http.get("/hello/{name}")
def hello_handler(request: chocs.HttpRequest) -> chocs.HttpResponse:
    logger.info("Hello AWS!")
    return chocs.HttpResponse(f"Hello {request.path_parameters.get('name')}")

__all__ = ["hello_handler"]
```

## Serveless configuration and deployment

`serverless.yml`
```yaml
service: aws-hello-name

provider:
  name: aws
  runtime: python3.8

plugins:
  - serverless-python-requirements

custom:
  pythonRequirements:
    dockerizePip: true

functions:
  hello_name:
    handler: handler.hello_handler
    events:
      - httpApi:
          method: GET
          path: /hello/{name}
```

This will register new lambda function `hello_name` and point it to your python function `hello_handler`. More detailed documentation how to use and configure serverless application can be found on the serverless framework's [documentation](https://www.serverless.com/framework/docs/getting-started/).

Last step is deploying our application, make sure your [environment variables are correctly configured](http://slss.io/aws-creds-setup) and run the following command:

```bash
serverless deploy
```
