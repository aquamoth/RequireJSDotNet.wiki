* Upgrade your nuget package
* Search in your code and views for `RequireJS` namespace and replace it with `RequireJsNet`, make sure you don't miss the `@RequireJS` in Razor views
* Stop inheriting your controllers from ```RequireController```
* Move the code from the ```RequireJsControllers.RequireRegisterGlobalOptions``` method to a [filter/base controller](https://github.com/vtfuture/RequireJSDotNet/wiki/Passing-values-between-ASP.NET-and-JavaScript)
* Use the RequireJsOptions static class instead of the RequireJsOptions property (you shouldn't have to change anything if you haven't referenced the property explicitly)
* Change the way you call ```RequireRendererConfiguration``` so that it matches the [new signature](https://github.com/vtfuture/RequireJSDotNet/wiki/Rendering-the-configuration-entrypoint)
* (Optional) Convert your XML (.config) file to [JSON (.json)](https://github.com/vtfuture/RequireJSDotNet/wiki/Configuration-files). The XML format of the config file is now deprecated and will be removed in 3.0
