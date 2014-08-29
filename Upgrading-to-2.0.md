* Upgrade your nuget package
* Stop inheriting your controllers from RequireController
* Move the code from your init [todo] method to a filter/a base controller [todo]
* Use the RequireJsOptions static class instead of the RequireJsOptions property (you shouldn't have to change anything of you haven't referenced the property explicitely)
* Change the way you call RenderRequire.. [todo] so that it matches the new signature
* (Optional) Convert your .config file to .json. The XML format of the config file is now deprecated and will be removed in 3.0
