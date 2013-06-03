If you use one or more [[Delivery modules]] in your build, you include the configuration for them in a Module configuration file.

### How the module configuration file is loaded

Whenever a build runs, it looks for a file with a name that matches this pattern:

```
[ScriptName]Modules.yml
```

where *ScriptName* is the name of the build script (ending in .ps1).

For example, if your script was named "RecipeManager", powerdelivery would expect to find the following module configuration file:

```
RecipeManagerModules.yml
```