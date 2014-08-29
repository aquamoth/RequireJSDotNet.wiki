There are two collections available that you can use for passing various settings between your application and the front-end.

You can modify these collections using ```RequireJsOptions.Add```. There are two scopes available, ```global``` (the values will be found in ```requireConfig.websiteOptions```) and page (the values will be found in ```requireConfig.pageOptions```).

It is often times useful to always have some values that don't change passed to the front-end. To accomplish this, you can call the ```RequireJsOptions.Add``` method from a [filter](https://github.com/vtfuture/RequireJSDotNet/blob/master/RequireJsNet.Examples/Attributes/RequireOptionFilter.cs)  or using [controller inheritance](https://github.com/vtfuture/RequireJSDotNet/blob/master/RequireJsNet.Examples/Controllers/BaseController.cs).

Please note that the collections are stored in the current request's ```Items``` hashset, so attempting to set any options outside of a thread that has a request attached will result in an exception.

**Example**

Set global options using an action filter:
``` cs
public class RequireOptionFilter : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext filterContext)
    {
        var url = new UrlHelper(filterContext.RequestContext);
        RequireJsOptions.Add("globalUrlViaFilter", url.Action("Index", "Contact"), RequireJsOptionsScope.Global);
    }
}
```

Set page options inside an action:
``` cs
public ActionResult Index()
{
    RequireJsOptions.Add("ids", new[] { 1, 2, 3 }, RequireJsOptionsScope.Page);
    return View();
}
```

Read both options inside the js code-behind module:
``` cs
require([
], function () {

    var indexPage = function () {
        //read global options sent by RequireOptionFilter
        console.log("Website Options: " + requireConfig.websiteOptions.globalUrlViaFilter);
        //read page options, sent by HomeController.Index
        console.log("Page Options: " + requireConfig.pageOptions.ids);
    };
});
```