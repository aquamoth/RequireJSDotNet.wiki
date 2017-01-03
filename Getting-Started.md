This tutorial describes how to get started using RequireJS.Net in an MVC.Net web application. 

It is a broad overview of the basic functionality needed to succeed with a real life project and should provide all information required to enable require.js in existing production code, or can work as boiler plate for a new project.

[All code in this tutorial is available on Github here](https://github.com/aquamoth/RequireJS.Net-GettingStarted) and is licensed under the MIT license. At the end of each chapter is a reference to the code at the end of that chapter.

The tutorial is created with:

1. Visual Studio Community 2015 with Update 3
2. .Net Framework 4.6.1
3. RequireJS.Net 3.0
4. Typescript 2.0.6

## 1. Scaffold an empty web application
Create a new ASP.NET Web Application for .NET Framework 4.6.1. We name it **Getting Started** and place it in the new solution folder **RequireJS Demos**.

Select the ASP.NET 4.6.1 Template **MVC**, and select to only add folders and core references for MVC. We won't use Web Forms or Web API in this demo. As this is a simple getting started demo we also skip unit tests.

Click on **Change Authentication** and select **No Authentication**. Again, this is just a demo and we don't need the complexity.

Finally click **OK** to scaffold an empty project. When the project is created you can run it to make sure it is working on your computer. Then stop it and continue the tutorial.

[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-1)

## 2. Install basic RequireJS support
Open the `Package Manager Console`. If it is not already visible you find it in the menu under `View | Other Windows | Package Manager Console`.

Ensure the **Default project** dropdown has the **Getting Started** project selected. As we only have one project in our solution this shouldn't be a problem.

Type `Install-Package RequireJSNet` and press `Enter`. This installs the html-helpers we need to correctly instantiate require.js for each page.

Type `Install-Package RequireJSNet.Scripts` and press `Enter`. This installs the official require.js component in _/Scripts/Components/RequireJS/_ together with `i18n.js` and `text.js`. For now only `require.js` is really required and you can of course point to your own file if you so prefer.

Create a new shared partial view for enabling require.js on pages. We call it **/Views/Shared/_RequireJS.cshtml** and insert the following code:

	@using RequireJsNet
	@using RequireJsNet.Configuration
	@Html.RenderRequireJsSetup(new RequireRendererConfiguration
	{
		// the url from where require.js will be loaded
		RequireJsUrl = Url.Content("~/Scripts/Components/RequireJS/require.js"),
		// baseUrl to be passed to require.js, will be used when composing urls for scripts
		BaseUrl = Url.Content("~/Scripts/"),
		// a list of all the configuration files you want to load
		ConfigurationFiles = new[] { "~/RequireJS.json" },
		// root folder for your js controllers, will be used for composing paths to entrypoint
		EntryPointRoot = "~/Scripts/",
		// whether we should load overrides or not, used for autoBundles, disabled on debug mode
		LoadOverrides = !HttpContext.Current.IsDebuggingEnabled,
		// compute the value you want locale to have, used for i18n
		LocaleSelector = html => System.Threading.Thread.CurrentThread.CurrentUICulture.Name.Split('-')[0],
		// store config in aspnet cache to avoid IO operations at each request
		ConfigCachingPolicy = HttpContext.Current.IsDebuggingEnabled ? ConfigCachingPolicy.None : ConfigCachingPolicy.Permanent,
		CacheConfigObject = !HttpContext.Current.IsDebuggingEnabled,
		// instance of IRequireJsLogger
		Logger = null,
		// extensability point for the config object
		ProcessConfig = config => { },
		// extensability point for the options object
		ProcessOptions = options => { },
		// value for urlArgs to be passed to require.js, used for versioning
		UrlArgs = null
	})

Call on the above partial by inserting the following to **/Views/Shared/_Layout.cshtml** just before the end of the body tag:

	@Html.Partial("_RequireJS")

The partial above expects a client side configuration file called **/RequireJS.json**. This is the client side configuration file but it is also used to describe RequireJS.Net's unique auto-bundling support. For now it must exist but can be an empty json object:

	{ }

Finally, to kick off require.js for each page, we must create a corresponding javascript action script. Without it, require.js is not getting loaded for that page. We create an action script for the start-page (route _/Home/Index_) and name it **/Scripts/Controllers/Root/Home/Index.js**. We just write an alert to see that everything is setup correctly for now:

	alert("Hello World from the Home/Index controller");

Notice `Root` in the scripts path? This is the name of the default Area. Replace `Root` with the area's name if you use multiple areas in your web application.

Now run the web application and see how require.js gets loaded and how it in turn pull in your action script that is immediately run. 

_Since we havn't added any cache-busting techniques yet, you may have to force-reload all scripts in the browser to see your changes come through. Just bear with it a bit longer._

[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-2)

## 3. Actually requiring dependencies
The code above runs in parallell with any scripts manually loaded on the page, and that isn't too helpful. Lets require them as dependencies instead!

Create the file **/Scripts/Controllers/Shared/_Layout.js**. This file will house code that is reused on all pages. Add the following code to it:
		
	define(function () {
		alert('Hello World from Shared/_Layout');
	});	

Now register a dependency for the shared layout in **/Scripts/Controllers/Root/Home/Index.js** by replacing its content with:
	
	define(['../Shared/_Layout'], function () {
		alert('Hello World from the Home/Index controller');
	});

Run the web application again and notice how the alert from the layout is called first and then the alert from the `Home/Index` action controller. Now we can start requiring objects and use them to their fullest!

[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-3)

## 4. Require JQuery - setting up require.js paths's
The layout we scaffolded is based on _Bootstrap_ which in turn requires _JQuery_. We need to require those scripts through _require.js_ instead of loading them manually from `_Layout.cshtml`. 

_JQuery_ already supports AMD modules natively, which _require.js_ implements, but must be required through its name `jquery`. For this we need to configure its path in **/RequireJS.json**. 

_Bootstrap_ on the other hand doesn't support _require.js_ on its own. It still depends on `JQuery` being loaded first so we need to setup a shim that tells _require.js_ to load `JQuery` before `Bootstrap`. We replace **/RequireJS.json** with this content:
			
	{
	  "paths": {
		"jquery": "jquery-1.10.2"
	  },
	  "shim": {
		"bootstrap": { "deps": [ "jquery" ] }
	  }
	}

Then we tell our layout script controller to depend on _bootstrap.js_ by url's relative to the base directory defined in `_RequireJS.cshtml`. Just to prove we can we depend on _respond.js_ by url relative to the current scripts directory instead. Replace the content of **/Scripts/Controllers/Root/Shared/_Layout.js** with:

	define(['bootstrap', '../../../respond'], function () {
		alert('Hello World from Shared/_Layout');
	});

Then open up **/Views/Shared/_Layout.cshtml** and delete the following rows:

	@Scripts.Render("~/bundles/jquery")
	@Scripts.Render("~/bundles/bootstrap")

Fire up the web application again and see in the how `jquery-1.10.2.js`, `bootstrap.js` and `respond.js` are required before the alerts are displayed.

[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-4)

## 5. Cache-busting the required files
So far all is well, but you may already have noticed how you need to force the browser to not cache the scripts to see the changes you make. We need to consider two different caching needs though:

* During development we want to cache-bust each individual call to make sure our script changes are immediately visible.
* In production we want version-controlled caching and force a reload when the web application is updated.

There are plenty of topics on how to do cache-busting in _require.js_ but we implement a method that is supported by _require.js_ itself.

Open up **/Views/Shared/_Layout.cshtml** again. We change the `UrlArgs` property so the file now looks like this:
	
	@using RequireJsNet
	@using RequireJsNet.Configuration
	@Html.RenderRequireJsSetup(new RequireRendererConfiguration
	{
		// the url from where require.js will be loaded
		RequireJsUrl = Url.Content("~/Scripts/Components/RequireJS/require.js"),
		// baseUrl to be passed to require.js, will be used when composing urls for scripts
		BaseUrl = Url.Content("~/Scripts/"),
		// a list of all the configuration files you want to load
		ConfigurationFiles = new[] { "~/RequireJS.json" },
		// root folder for your js controllers, will be used for composing paths to entrypoint
		EntryPointRoot = "~/Scripts/",
		// whether we should load overrides or not, used for autoBundles, disabled on debug mode
		LoadOverrides = !HttpContext.Current.IsDebuggingEnabled,
		// compute the value you want locale to have, used for i18n
		LocaleSelector = html => System.Threading.Thread.CurrentThread.CurrentUICulture.Name.Split('-')[0],
		// store config in aspnet cache to avoid IO operations at each request
		ConfigCachingPolicy = HttpContext.Current.IsDebuggingEnabled ? ConfigCachingPolicy.None : ConfigCachingPolicy.Permanent,
		CacheConfigObject = !HttpContext.Current.IsDebuggingEnabled,
		// instance of IRequireJsLogger
		Logger = null,
		// extensability point for the config object
		ProcessConfig = config => { },
		// extensability point for the options object
		ProcessOptions = options => { },
		// value for urlArgs to be passed to require.js, used for versioning
		UrlArgs = "v=" + (HttpContext.Current.IsDebuggingEnabled ? DateTime.UtcNow.Ticks.ToString() : typeof(MvcApplication).Assembly.GetName().Version.ToString())
	})


This directly solves the problem in development mode; For each call the server's current time is appended to the request by _require.js_. 

In production the code instead injects the version of the web application. However, we still need to make sure that version is automatically updated during builds. We do that by opening **Properties/AssemblyInfo.cs**. At the bottom of the file, replace the setters of `AssemblyVersion` and `AssemblyFileVersion` with only this:

	[assembly: AssemblyVersion("1.0.*")]

Run the web application in the debugger and see how the requests for our assets change between each reload. 

Open `Web.Config` and locate `<compilation debug="true" ... />`. Temporarily change to `debug="false"` and start the web application **without** debugging (menu `Debug | Start Without Debugging`). See how the assets get retrieved once and are then cached between reloads. Finally recompile the code and see how the assets are again retrieved with a new version number and then cached between reloads. Voila! _Don't forget to reset the debug property to **true** again_.
		
[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-5)

## 6. Enable bundling and minification in release mode
When you require all parts of your application it quickly tends to be a lot of scripts to load over the network. To alleviate this _require.js_ provides a `node.js`compression tool called `r.js` that bundles the scripts into single files. `RequireJS.Net` has its own compressor tool that is better integrated into `Visual Studio` and we will use that instead.

There are lots of different strategies on how to bundle files. We will create one bundle for our base scripts and another for all scripts used by the root area controllers.

Open the `Package Manager Console` again and type `install-package RequireJSNet.Compressor` to install the compressor into the web application. This automatically inserts a new build step in the project file.

Configure bundling and minification by adding the "autoBundles" property to **/RequireJS.json**. Its content should then be:
	
	{
	  "paths": {
		"jquery": "jquery-1.10.2"
	  },
	  "shim": {
		"bootstrap": { "deps": [ "jquery" ] }
	  },
	  "autoBundles": {
		"layoutBundle": {
		  "outputPath": "Bundles/",
		  "compressionType": "standard",
		  "include": [
			{ "file": "Controllers/Root/Shared/_Layout" }
		  ]
		},
		"rootBundle": {
		  "outputPath": "Bundles/",
		  "compressionType": "standard",
		  "include": [
			{ "directory": "Controllers/Root" }
		  ],
		  "exclude": [
			{ "file": "Controllers/Root/Shared/_Layout" }
		  ]
		}
	  }
	}

Rebuild the project and see how two new javascript files have been created under _/Scripts/Bundles/_. You may need to enable `Show all files` and `Reload` the `Solution Explorer` to see the files if you don't look in the filesystem directly. 

You should also see a file called **/RequireJS.override.json**. This file tells `require.js` what bundles to load to find the resources when `overrides` are enabled. The file is automatically generated on build so don't try to edit it manually.

Start the web application without debugging (ie. set `debug="false"` again) and see how the browser loads the two bundles instead of all the small scripts. _Again, don't forget to restore debug="true" when you are done testing._

**NOTE:** If you for some reason want to bundle files without compressing them, you set `compressionType="none"` instead of `"standard"` in _RequireJS.json_.

[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-6)

## 7. Install TypeScript support
Some of us just love `TypeScript` and want to use it together with `require.js`.

Open the menu item `Tools | Extensions and Updates`. Change to Online on the left and search for **typescript** in the upper right textbox. Select to install `TypeScript 2.0.6 for Visual Studio 2015` or any newer version you find. Restart Visual Studio as required during installation. You may even have to restart your computer.

The project doesn't really support TypeScript until you create your first typescript file. Right-click the **/Scripts** folder in the `Solution Explorer` and choose `Add | Typescript File`. Name the file **test** for now. This file is temporary and will soon be deleted again. 

`Visual Studio` displays an alert _Your project has been configured to support TypeScript_ and asks if you would like to search for `typings` in the `NuGet Package Manager`. We choose not to to that at this time. 

You can now delete **test.ts** again. We only used this file to force TypeScript to be configured properly.
	
[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-7)

## 8. Using RequireJS.Net with Typescript
Now lets configure TypeScript to generate `AMD` files, which is the format require.js uses. Open the `Properties` dialog for the **Getting Started** project. You should be able to select the `TypeScript Build` tab to the left under `Code Analysis`. If you don't see it TypeScript is not yet enabled for the project.

Make sure `ECMAScript 5` is selected, as that is what browsers currently support. Then select **AMD** as `Module system` and close the dialog.

Delete the layout-controller **/Scripts/Controllers/Root/Shared/_Layout.js**. Instead create a new TypeScript file under **/Scripts/Controllers/Root/Shared/** and name it **_Layout**. Note that VS will automatically add the extension `.ts` and configure it to use the `Build Action` `TypeScriptCompile` if you do this through the context menu. Add the following code to **_Layout.ts**:

	import 'bootstrap';
	import '../../../respond';
	alert('Hello World from TS Shared/_Layout');

When you save the file a corresponding `_Layout.js` should be automatically created looking something like this:
	
	define(["require", "exports", 'bootstrap', '../../../respond'], function (require, exports) {
		"use strict";
		alert('Hello World from TS Shared/_Layout');
	});
	//# sourceMappingURL=_Layout.js.map

Replace **/Scripts/Controllers/Root/Home/Index.js** in similar fashion with its corresponding TypeScript file with this content:
	
	import '../Shared/_Layout';
	alert('Hello World from TS Home/Index controller');

Run the web application again. See how the alert boxes now include text text `TS`.

[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-8)

## 9. Requiring and using a module
You are now ready to further extend your application. Place your components under _/Scripts/Components/_ and import them into your controllers with `import` statements. While most of this syntax is outside the scope of this article, here is a simple final example of that.

Create the TypeScript file **/Scripts/Components/Log.ts** with this content:

	export function showMessage(msg: string) {
		alert(`Log: ${msg}`);
	};

Change **Shared/_Layout.ts** to this:

	import 'bootstrap';
	import '../../../respond';
	import * as log from '../../../Components/Log';
	log.showMessage('Shared/_Layout running');

And finally change **Home/Index.ts** to this:

	import '../Shared/_Layout';
	import * as log from '../../../Components/Log';
	log.showMessage('Home/Index running');

Run the application again and see how both scripts alerts the user through the same component, and that it is only loaded in the browser once.

**NOTE:** You should also exclude the new _Log_ component from the `autoBundle` _rootBundle_ since it will already be available from the _layoutBundle_. I leave that as an exercise for the reader. :)

[Download the code after this step](https://github.com/aquamoth/RequireJS.Net-GettingStarted/releases/tag/step-9)
