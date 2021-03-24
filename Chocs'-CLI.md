Chocs comes with CLI tool to support your daily tasks. To get help about chocs' cli simply type in your terminal:
```shell
chocs help
```

Help will list all available commands with their description. To get detailed help about given command type in your terminal:

```shell
chocs help <command>
```

Where `<command>` is the name of the command you would like to inspect.


## Generating dataclasses from `openapi.yml` file

Chocs can automate process of generating dataclasses from your openapi documentation. The following command will generate dataclasses from the openapi documentation file available at `<openapi-path>`, and output will be dumped into single module in `<module-path>` file.


```shell
chocs generate:dto <openapi-path> --module-path=<module-path>
```

`generate:dto` command will look into your `components/schemas` section, each schema definition there will be visited and corresponding dataclass will be created. 
Keep in mind that during dataclass creation all rules set in the openapi documentation are respected, and generated class' attributes are also following this rule. This means if your attributes are not required they will be generated as `typing.Optional` types.
Additionally `generate:dto` command is smart enough to understand dependencies and uses class inheritance to represent those in some places.