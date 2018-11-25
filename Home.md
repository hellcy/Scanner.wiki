Welcome to the QRcodeScanner wiki!

* This page will list all the details and problems I encounter when working on this project.

* This project's goal is to create a order management website, use QRcode scanners to scan orders, and perform some actions including:

    * retrieve certain order details from database and display it.
    * insert new order details into the database.
    * search order details by their categories or status.

* Besides, a logging in system is also included, only authorized users can access certain pages.

* The page is created using ASP.NET MVC.

* [jQuery](https://github.com/hellcy/Scanner/wiki/jQuery)
* [MVC passing values](https://github.com/hellcy/Scanner/wiki/MVC-passing-values)
* [Connect to local database](https://github.com/hellcy/Scanner/wiki/Connect-to-local-database)
* [MVC trivia](https://github.com/hellcy/Scanner/wiki/MVC-trivia)
* [Authentication and Session](https://github.com/hellcy/Scanner/wiki/Authentication-and-Session)

### More about Authorize

* Sometimes the Authorize doesn't work and Request.IsAuthenticated always returns false, check your web.config file and make sure the following code exists.

```
    <authentication mode="Forms">
      <forms loginUrl="~/Home/Index" slidingExpiration="true" timeout="240" />
    </authentication>
```
* Also check the <module> tag and make sure FormAuthentication is not removed

```
    <modules>
      <remove name="ApplicationInsightsWebTracking"/>
      <add name="ApplicationInsightsWebTracking" type="Microsoft.ApplicationInsights.Web.ApplicationInsightsHttpModule, Microsoft.AI.Web" preCondition="managedHandler"/>
    </modules>
```

### SessionExpire
* Before we execute the Action, sometimes we need to check the user information stored in the session, if the session is null then it should redirect to the login page then after successful login the system should automatically redirect to the requested page.

`[SessionExpire]`
* In App_Start/FilterConfig

```
        public class SessionExpireAttribute : ActionFilterAttribute
        {
            public override void OnActionExecuting(ActionExecutingContext filterContext)
            {
                HttpContext ctx = HttpContext.Current;
                // check  sessions here
                if (HttpContext.Current.Session["User"] == null)
                {
                    filterContext.Result = new RedirectResult("~");
                    return;
                }
                base.OnActionExecuting(filterContext);
            }
        }
```
* If you want to store the returned URL and back to this page after user have logged in.

```
    public override void OnActionExecuting(ActionExecutingContext filterContext)  
    {  
  
  
        if (HttpContext.Current.Session["UserInfo"] == null)  
        {  
            FormsAuthentication.SignOut();  
           filterContext.Result =  
          new RedirectToRouteResult(new RouteValueDictionary   
            {  
             { "action", "Index" },  
            { "controller", "Login" },  
            { "returnUrl", filterContext.HttpContext.Request.RawUrl}  
             });  
  
            return;  
        }  
    }   
```

