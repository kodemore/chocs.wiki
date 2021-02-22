`chocs.HttpResponse` class is a part of request-response flow. Controllers must return instance of `chocs.HttpResponse` as an output, only then output is recognised by `chocs.Application` and used to generate real response to serve it to the client.

## Creating an empty response

```python
import chocs
response = chocs.HttpResponse()
```

## Creating response with body and status code

```python
import chocs
import json

response = chocs.HttpResponse("Response body", chocs.HttpStatus.OK)

json_response = chocs.HttpResponse(json.dumps({
    "name": "John",
    "last_name": "Doe",
}))
```

`chocs.HttpStatus` is another convenience class to make the code easier to read and understand, `int` values, like `200` are also accepted by initialiser but it is recommended to use `chocs.HttpStatus` instead.

Learn more about [`chocs.HttpStatus`](/kodemore/chocs/blob/master/chocs/http_status.py#L4)

## Working with cookies

```python
import chocs
from datetime import datetime

response = chocs.HttpResponse()
# simple cookie interface 
response.cookies['simple-cookie'] = "Simple cookie for simple people"

# complex cookie
complex_cookie = chocs.HttpCookie("complex-cookie", "This cookie will expire in 2030-01-01", expires=datetime(2030, 1, 1))
response.cookies.append(complex_cookie)
```

`Chocs` support dict-like interface in `chocs.HttpResponse.cookie` attribute which is really convenient for simple cookie usage. When more control is needed it is recommended to rely on `chocs.HttpCookie` class like in the example above.

## Sending the response

```python
import chocs

app = chocs.Application()


@app.get("/example")
def hello(request: chocs.HttpRequest) -> chocs.HttpResponse:
    response = chocs.HttpResponse("Response body", chocs.HttpStatus.OK)

    return response

chocs.serve(app)
```

# API

## Attributes

**`chocs.HttpResponse.headers`** : _`chocs.HttpHeaders`_

Contains dict like object which simplifies working with http headers. 


**`chocs.HttpResponse.status_code`** : _`chocs.HttpStatus`_

Status code returned back to the client. By default status code is `200 OK`.


**`chocs.HttpResponse.body`** : _`typing.Union[str, bytes, io.BytesIO]`_

Data returned as a part of response object to the client. Supports multiple types by special setter defined inside the class, which casts all the supported types to `io.BytesIO` instance. When accessed instance `io.BytesIO` object is always returned.

**`chocs.HttpResponse.parsed_body`** : _`typing.Union[str, bytes, io.BytesIO]`_

Read only attribute, returns body that is parsed to specified type.
Depending on the HTTP response's content type header parsed body might be an instance of one of the following classes:
- `chocs.FormHttpMessage` when content type header is set to `application/x-www-form-urlencoded`
- `chocs.MultipartHttpMessage` when content type header is set to `multipart/form-data`
- `chocs.JsonHttpMessage` when content type header is set to `application/json`
- `chocs.YamlHttpMessage` when content type header is set to `text/yaml`, `text/x-yaml`, `application/x-yaml`

**`chocs.HttpResponse.encoding`** : _`str`_

Contains response's encoding, by default encoding is set to `utf8`.


**`chocs.HttpRequest.cookies`** : _`chocs.HttpCookieJar`_

Contains HTTP cookies stored as a dict like object.


**`chocs.HttpRequest.writable`** : _`bool`_

Read only attribute. Checks if body is writable.

## Methods


**`chocs.HttpRespose.write`**(`data`: _`typing.Union[str, bytes, bytearray]`_) -> _`None`_

Writes contents into response's body.

**`chocs.HttpRespose.close`**() -> _`None`_

Closes the stream and prevents body from being written. 


**`chocs.HttpResponse.as_str()`** -> _`str`_

Returns HTTP response's string representation.

**`chocs.HttpRespose.as_dict()`** -> _`dict`_

Returns HTTP response's dict representation if any available
