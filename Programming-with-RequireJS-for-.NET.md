### Server-side setup

Create an abstract controller derived from `RequireJSController`, usually you’ll make an abstract controller for each area in your app
Implement in your abstract controller the `RegisterGlobalOptions` method in order to send options to app-global class
Create a controller derived from the abstract one
In my case I have created a controller named `HomeController` derived from `PublicController` that inherits `RequireJsController`, because I have multiple areas in my project where I want to set different global options based on the area, in the `PublicController` I will set options used in all public views and on the `AdminController` I will set options used only in the `Admin` area and so on. Here is the code:

`RequireJsController.cs`
``` c#
[RequireJsConfig]
public abstract class RequireJsController : Controller
{
    public RequireJsOptions RequireJsOptions;
    protected RequireJsController()
    {
        RequireJsOptions = new RequireJsOptions(this);
    }
    public abstract void RegisterGlobalOptions();
}
```
The `RequireJsOptions` object is used by the `RequireJsConfigAttribute` to save in `ViewBag` all the options needed in `app-global.js` and in `home-index.js` (code-behind for Home/Index.cshtml).

`PublicController.cs`
``` c#
public abstract class PublicController : RequireJsController
{
    public override void RegisterGlobalOptions()
    {
        RequireJsOptions.Add(
            "homeUrl",
            Url.Action("Index", "Home", new { area = "" }),
            RequireJsOptionsScope.Website
            );
        RequireJsOptions.Add(
            "adminUrl",
            Url.Action("Index", "Dashboard", new { area = "Admin" }),
            RequireJsOptionsScope.Website
            );
    }
}
```
Using the `RegisterGlobalOptions` we can send options to `app-global.js`, in my case `homeUrl` and `adminUrl`. Because all the controllers in the root area are derived from `PublicController` these options will always be available to `app-global`.

`HomeController.cs`
``` c#
public class HomeController : PublicController
{
    public ActionResult Index()
    {
        RequireJsOptions.Add("ids", new List<int> { 1, 2, 3 });
        return View();
    }
}
```
In the `HomeController` you can use `RequireJsOptions.Add` inside the action code to send options to the `home-index.js` module. An option can be a string or any other .NET type as long as it gets serialized by the Newtonsoft Json convert.

### Front end setup

Now you have to create the view `Index.cshtml`, do not refer or write JavaScript in the html code.

After the view is done, create a file named `home-index.js` under `~/Scripts/Controllers/Root/Home` folder. Below is an example of how to declare a module and read the options send from the server.

`home-index.js`
``` javascript
require([ 
        'jquery', 
        'app-global' 
], function () {
    //constructor 
    var HomeIndex = function (opt) {
        this.options = $.extend(true, {}, opt);

        //init 
        this.create(); 
    }

    //methods 
    HomeIndex.prototype = $.extend(true, HomeIndex.prototype, {

        create: function () {          
            //access the id list send by Home/Index 
            var ids = this.options.ids;
        } 
    });

    //create object 
    $(document).ready(function () { 
        //load options sent by the server-side controller 
        var page = new HomeIndex(requireConfig.pageOptions); 
    });

});
```

### Working with JavaScript Modules

The RequireJS for .NET project uses two kinds of modules:

a reusable self-executing module like app-global using the syntax `define([ ], function() { } );`
an anonymous module like home-index using the syntax `require([ ], function() { } );`
The difference between the two is that `app-global` returns a function and can be used (required) by other modules, the `home-index` class does not return an object, it’s purpose is to manage the behavior of a single web page. The module `app-global` will self-execute every time a web page is loaded in the browser.

`app-global.js`
``` javascript
define([
    'jquery'
], function () {
    //constructor
    var Global = function (opt) {
        this.options = $.extend(true, {}, opt);
        this.create();
    }

    Global.prototype = $.extend(true, Global.prototype, {
        create: function () {
            //app wide UI behavior in here
        }
    });

    //self-executing module
    $(document).ready(function () {
        var myModule = new Global(requireConfig.websiteOptions);
    });
    
    //reusable module
    return Global;
});
```

When a browser first calls your website, `require.js` along with all the modules required by the home page are downloaded, when the browser navigates to another page, all the scripts downloaded for the home page will be available from cache, this way `app-global.js` will get download once and loaded in all pages.

`home-index.js`
``` javascript
require([
        'jquery',
        'app-global'
], function () {
    //constructor
    var HomeIndex = function (opt) {
        this.options = $.extend(true, {}, opt);
        this.create();
    }

    HomeIndex.prototype = $.extend(true, HomeIndex.prototype, {
        create: function () {
            //page UI behavior in here
        }
    });

    //create object on DOM ready
    $(document).ready(function () {
        var myPage = new HomeIndex(requireConfig.pageOptions);
    });
});
```
On DOM ready the app-global `create()` function will be called before home-index `create()`.

### Using modules inside a code-behind JavaScript class

If you want a collection of JavaScript functions to be  available in your code-behind classes, you can make a module, let’s call it `app-utils.js`, that is similar to `app-global` but does not self-execute on DOM ready. This JavaScript module is the equivalent to `public static class Utils { }` in C# that contains only public static methods.

`app-utils.js`
``` javascript
define([
    'jquery'
], function () {
    return {
        removeCaps: function (str) {
            str += '';
            if (str == str.toUpperCase()) {
                return str.charAt(0) + str.substr(1).toLowerCase();
            }
            return str;
        },

        isWP: function () {
            return /Windows Phone/i.test(navigator.userAgent);
        }
    }
});
```
All you have to do now is add the `app-utils` dependency to your page and pass it as a parameter to the anonymous function, like this:

`home-index.js`
``` javascript
require([
        'app-utils',
        'app-global'
], function (utils) {
    //utils param points to the first dependency

    var Page = function (opt) {
        this.options = $.extend(true, {}, opt);
        this.create();
    }

    Page.prototype = $.extend(true, Page.prototype, {
        create: function () {
            //call functions defined in app-utils.js
            console.log(utils.removeCaps('TEST'));
        }
    });

    //create object on DOM ready
    $(document).ready(function () {
        var myPage = new Page(requireConfig.pageOptions);
    });
});
```

### Using `this` inside a JavaScript Module like in a C# class

JavaScript’s functional scoping makes the language very flexible, so depending on the scope, `this` refers different objects, in order to make `this` consistent in a Module, you need to use jQuery’s `$.proxy` every time the scope changes from Module scope to some anonymous function.

Inside a Module I want to access the options object from any function declared in my module. If, for example, I want to know the `homeUrl` (options set by the server controller) value inside an on click handler I cant, because calling `this.options.homeUrl` will return undefined, inside the handler, `this` refers to the anchor DOM object and not my module object. The solution to this problem is to wrap the handler with `$.proxy` and set the context back to your module, like this:
``` javascript
require([
        'jquery',
        'app-global'
], function () {
    //constructor
    var Page = function (opt) {

        //memebers
        this.options = $.extend(true, {}, opt);
    }

    //methods
    Page.prototype = $.extend(true, Page.prototype, {

        registerEventsWithoutProxy: function () {

            $('a').on('click', function (e) {
                e.preventDefault();

                //<this> refers the anchor DOM element
                $link = $(this);
                console.log($link.text());

                //<this.options> is undefined
                //the Page object is not accesible
                console.log(this.options.homeUrl);

            });
        },

        registerEventsWithProxy: function () {

            //use $.proxy in order to acces 
            //the module context <this> inside the function
            $('a').on('click', $.proxy(function (e) {
                e.preventDefault();

                //use $(e.currentTarget) instead of $(this)
                $link = $(e.currentTarget);
                console.log($link.text());

                //<this> refers the Page object
                console.log(this.options.homeUrl);

            }, this));
        }

    });

    //init object
    $(function () {
        //load options sent by the server-side controller
        var myPage = new Page(requireConfig.pageOptions);
    });
});
```
You can use the same technique in writing iteration or any other procedure that involves scope changing, just use `$.proxy(function() { }, this)`, it makes `this` consistent in your code and avoids confusion.
``` javascript
iterateItems: function () {
    //use $.proxy in order to acces 
    //the module context <this> inside the function
    $('p').each($.proxy(function(index, item) {
                
        //access the current <p> DOM object
        $item = $(item);

        //<this> refers the Page object
        console.log(this.options);

    }, this));
}
```

[Original blog post](http://www.stefanprodan.eu/2012/09/intro-requirejs-for-asp-net-mvc/)