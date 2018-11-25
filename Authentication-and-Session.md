# Sometimes you only want certain authorized users to have access to certain pages, so we can give them authentication and store the user information in a session.
[Back Home](https://github.com/hellcy/Scanner/wiki)

### the authentication cookie setter 

* Some pages may contain sensitive information or need to login to have access. Otherwise people can just type the URL and access to them. So we need to check if the user have authorization. To do that, we give a ticket to the users who have logged in, and authorize their username and password by using a setter.

`FormsAuthentication.SetAuthCookie(user.Username + " " + user.passWord, false);`

* To check if they are authorized users

`  if (Request.IsAuthenticated)`

* To exclude unauthorized users from access certain pages, add a tag before the Action

`        [Authorize]
        public ActionResult SomeAction()`

### Pass value from a View to its URL and use Request.QueryString to get it from another View or Controller

* You need this gotoPage function to jump between Actions

```
        function gotoPage(pageName, ctrl, cons) {
        if (pageName != "#") {
            $("#frmMain").attr("onsubmit", "");
            var errMsg = checkSpecicalPage();
            if (errMsg != "") {
                showWarning(errMsg);
            } else {
                setValueBack2(0);

                var act = '@Url.Action("pageName", "Ctrl")';
                act = act.replace("pageName", pageName);
                act = act.replace("Ctrl", ctrl);

                if (cons != "") {
                    act += "?" + cons;
                }

                $("#frmMain").attr('action', act);
                $("#byClick").val("1");
                if ($("#actReq").length) {
                    $("#actReq").val("f");
                }
                $("#frmMain").submit();
            }
        }
        else {
            showInfo3("GRAMLINE WILL NOT BE TAKING ANY SMARTSLAT <br/>ORDERS AS OF THE 3RD SEPTEMBER 2018, <br/>DUE TO MACHINE BREAK DOWNS THAT REQUIRES <br/>REPAIRING, AN UPGRADE AND SERVICING.  <br/><br/>GRAM WILL RE-COMMENCE TAKING SMARTSLAT </br/>ORDERS ON THE 1ST OCTOBER 2018.");
        }
    }
```

* pass value to its URL

`<a onclick="gotoPage('WorkOrderLines','Scanner','ID=@Model.workOrder_HDRs[i].SEQNO')">@`

* gets value from another View using Request.Querystring

`<td>@Request.QueryString["ID"]</td>`

* gets value from a controller using Request.QueryString

`string SeqNo = Request.QueryString["ID"] + " from controller";`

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
[Back Home](https://github.com/hellcy/Scanner/wiki)
