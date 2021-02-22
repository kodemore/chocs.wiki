Dataclass Support Library contains helper methods to simplify initialising and extracting complex dataclasses. 
This might come handy when you want to transform your request's data to well defined and easy to understand objects or when there is a need  to hydrate database records.  

Library also ensures type integrity and provides simple interface. It is used in `chocs.middleware.ParsedBodyMiddleware` as part of a non-strict implementation.

## Instantiating simple dataclass
```python
import chocs



```

## API

## `chocs.dataclasses.init_dataclass(value: dict, type_name)`

`init_dataclass` function is instantiating dataclass of specified `type_name` and will hydrate the instance 
with values passed in `value` dictionary. Each of the passed dictionary's keys must correspond to dataclass'
attributes in order to be properly interpreted. 

This function support complex and nested hydration, which means if your dataclass aggregates other dataclasses 
or defines complex typing, `init_dataclass` function will respect your type annotations and will cast values 
to match the defined types. 

If attributes in your dataclass do not specify the type value will be hydrated in to a newly created instance as is.

## `chocs.dataclasses.asdict(value)`

`asdict` is the opposite of `init_dataclass` function, it takes an instance of dataclass as argument, and
extracts its members to a dictionary, so the returned data can be stored as json object orn easily serialised to any other format.

## Supported data types

`bool`

Passed value is automatically hydrated to boolean with python's built-in `bool` on hydration and extraction.

`dict`

Passed value is automatically hydrated to dict with python's built-in `dict` on hydration and extraction.

`float`

Passed value is automatically hydrated to float with python's built-in `float` on hydration and extraction.

`frozenset`

Passed value is automatically hydrated to frozen set with python's built-in `frozenset` and extracted to `list`.

`int`

Passed value is automatically hydrated to int with python's built-in `int` on hydration and extraction.

`list`

Passed value is automatically hydrated to list with python's built-in `list` on hydration and extraction.

`set`

Passed value is automatically hydrated to set with python's built-in `set` and extracted to `list`.

`str`

Passed value is automatically hydrated to string with python's built-in `str` on hydration and extraction.

`tuple`

Passed value is automatically hydrated to tuple with python's built-in `tuple` and extracted to `list`.

`collections.namedtuple`

Passed value is automatically hydrated to named tuple and extracted to `list`.

`collections.deque`

Passed value is automatically hydrated to an instance of `collections.deque` and extracted to `list`.

`collections.OrderedDict`

Passed value is automatically hydrated to an instance of `collections.OrderedDict` and extracted to `dict`.

`datetime.date`

Passed value must be valid ISO-8601 date string, then it is automatically hydrated to an instance of `datetime.date` 
class and extracted to ISO-8601 format compatible string.

`datetime.datetime`

Passed value must be valid ISO-8601 date time string, then it is automatically hydrated to an instance of `datetime.datetime` 
class and extracted to ISO-8601 format compatible string.

`datetime.time`

Passed value must be valid ISO-8601 time string, then it is automatically hydrated to an instance of `datetime.time` 
class and extracted to ISO-8601 format compatible string.

`datetime.timedelta`

Passed value must be valid ISO-8601 duration string, then it is automatically hydrated to an instance of `datetime.timedelta`
class and extracted to ISO-8601 format compatible string.

`decimal.Decimal`

Passed value must be a string containing valid decimal number representation, for more please read python's manual
about [`decimal.Decimal`](https://docs.python.org/3/library/decimal.html#decimal.Decimal), on extraction value is
extracted back to string.

`enum.Enum`

Supports hydration of all instances of `enum.Enum` subclasses as long as value can be assigned
to one of the members defined in the specified `enum.Enum` subclass. During extraction the value is
extracted to value of the enum member.

`enum.IntEnum`

Same as `enum.Enum`.

`typing.Any`

Passed value is unchanged during hydration and extraction process.

`typing.AnyStr`

Same as `str`

`typing.Deque`

Same as `collection.dequeue` with one exception, if subtype is defined, eg `typing.Deque[int]` each item inside queue
is hydrated accordingly to subtype.

`typing.Dict`

Same as `dict` with exception that keys and values are respectively hydrated and extracted to match
annotated type.

`typing.FrozenSet`

Same as `frozenset` with exception that values of a frozen set are respectively hydrated and extracted to
match annotated type.

`typing.List`

Same as `list` with exception that values of a list are respectively hydrated and extracted to match annotated type.

`typing.NamedTuple`

Same as `namedtuple`.

`typing.Optional`

Optional types can carry additional `None` value which chocs' hydration process will respect, so for example 
if your type is `typing.Optional[int]` `None` value is not hydrated to `int`.

`typing.Set`

Same as `set` with exception that values of a set are respectively hydrated and extracted to match annotated type.

`typing.Tuple`

Same as `tuple` with exception that values of a set are respectively hydrated and extracted to match annotated types.
Ellipsis operator (`...`) is also supported.

`typing.TypedDict`

Same as `dict` but values of a dict are respectively hydrated and extracted to match annotated types. 
