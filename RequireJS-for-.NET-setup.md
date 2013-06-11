### Project structure

![Project structure](http://www.stefanprodan.eu/wp-content/uploads/2012/08/RequireJs-for-ASPNET.png)

The JavaScript code-behind structure is similar to the Views structure, for each action that returns a view there is a JavaScript file that contains the page specific code. On the server-side controller, in the action code, you can set and send options to the corresponding JavaScript module.

![Views structure](http://www.stefanprodan.eu/wp-content/uploads/2012/08/controllers.png)

### Configure module paths and dependencies

RequireJS.config
``` xml
<configuration>
  <paths>
	<path key="jquery" value="lib/vendor/jquery/jquery" />
	<path key="jquery-ui" value="lib/vendor/jquery/ui/jquery-ui" />
	<path key="jquery-ui-i18n" value="lib/vendor/jquery/ui/jquery-ui-i18n" />
	<path key="jquery-mobile" value="lib/vendor/jquery/mobile/jquery.mobile" />
	<path key="jquery-validate" value="lib/vendor/jquery/plugins/validate/jquery.validate" />
	<path key="jquery-validate-unobtrusive" value="lib/vendor/jquery/plugins/validate/jquery.validate.unobtrusive" />
	<path key="amplify" value="lib/vendor/amplify/amplify" />
	<path key="depend" value="lib/vendor/requirejs/depend" />
	<path key="context" value="lib/vendor/requirejs/context" />
  </paths>
  <shim>
	<dependencies for="jquery-ui" exports="">
		<add dependency="jquery"/>
	</dependencies>
	<dependencies for="jquery-ui-i18n" exports="">
	  <add dependency="jquery"/>
	  <add dependency="jquery-ui"/>
	</dependencies>
	<dependencies for="jquery-mobile" exports="">
	  <add dependency="jquery"/>
	</dependencies>
	<dependencies for="jquery-validate" exports="">
	  <add dependency="jquery"/>
	</dependencies>
	<dependencies for="jquery-validate-unobtrusive" exports="">
	  <add dependency="jquery"/>
	  <add dependency="jquery-validate"/>
	</dependencies>
	<dependencies for="amplify" exports="">
	  <add dependency="jquery"/>
	</dependencies>
  </shim>
</configuration>
```

The paths section is used for mapping the file location of a component to a short name, so that you don’t have to write the whole path each time you refer it in code:
``` javascript
//without paths config 
require([ 
        'lib/vendor/jquery/jquery', 
        'lib/vendor/amplify/amplify' 
], 
    function () {  } 
);
//with paths config 
require([ 
        'jquery', 
        'amplify' 
], 
    function () {  } 
);
```
The shim section lets you declare dependencies for components that are not programmed as RequireJS modules. When you are referring such a component, the RequireJS engine will load all the dependencies specified in the shim before executing your own code. In the shim section you can use the module short name set in the paths config.

If you create a JS module that uses Microsoft’s unobtrusive validator plugin, all the nested dependencies will be preloaded:
``` javascript
require([ 
        'jquery-validate-unobtrusive' 
], 
    function () {
        var myPage = function (opt) { 
            
            //jquery.js, jquery.validate.js and jquery.validate.unobtrusive.js 
            //are already loaded at this point 
            $.validator.unobtrusive.parse($(#myForm)); 
        } 
    } 
);
```
Although the above code works well and RequireJS is smart enough to load all the nested dependencies, I prefer to write in the require [ … ] area all the components that get loaded with a page. So it will be easier  to find out, in what pages a js component is being used, by just searching for the ‘com_name’ in all js files from the folder ~/Scripts/Controllers.

The xml configuration file is transformed into JavaScript code by the RequireJsHtmlHelpers extension methods, the resulting code resides in the  _RequireSetup.cshtml partial view, that is part of _Layout.cshtml:

``` c#
@using RequireJS
@{   
    var entryPointPath = Html.RequireJsEntryPoint();
    if(entryPointPath != null)
    {
    <script type="text/javascript">
        var requireConfig = {
            pageOptions: @ViewBag.PageOptions,
            websiteOptions: @ViewBag.WebsiteOptions
        };

        var require = {
            locale: '@Html.CurrentCulture()',
            baseUrl: '@Url.Content("~/Scripts")',
            paths: '@Html.GetRequireJsPaths()',
            shim: '@Html.GetRequireJsShim()'
        };

    </script>

    <script data-main="@entryPointPath" src="@Url.Content("~/Scripts/require.js")"></script>
    }
}
```
Further reading [Programming with RequireJS for ASP.NET MVC](http://www.stefanprodan.eu/2012/09/intro-requirejs-for-asp-net-mvc/)