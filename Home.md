Welcome to the QRcodeScanner wiki!

* This page will list all the details and problems I encounter when working on this project.

* This project's goal is to create a order management website, use QRcode scanners to scan orders, and perform some actions including:

    * retrieve certain order details from database and display it.
    * insert new order details into the database.
    * search order details by their categories or status.

* Besides, a logging in system is also included, only authorized users can access certain pages.

* The page is created using ASP.NET MVC.

### Add jquery into cshtml file, include all jquery script in a @section. So that it can be recognized as a code script, not html.
```
@section Scripts {
        <script type="text/javascript">
            $('#submit').click(
               function () {
                    $("#code").submit();
                });
       </script>
    }
```

### The page will be directed to the form's action URL when the form is submitted. 

`<form id="code" action="/Scanner/Index" method="post"> </form>`

* In the code above, the page will be directed to '/Scanner/Index' when the form is submitted.
The method attribute specifies how to send form-data (the form-data is sent to the page specified in the action attribute).

### The form-data can be sent as URL variables (with method="get") or as HTTP post transaction (with method="post").

* Notes on GET:

    * Appends form-data into the URL in name/value pairs
    * The length of a URL is limited (about 3000 characters)
    * Never use GET to send sensitive data! (will be visible in the URL)
    * Useful for form submissions where a user want to bookmark the result
    * GET is better for non-secure data, like query strings in Google

* Notes on POST:

    * Appends form-data inside the body of the HTTP request (data is not shown is in URL)
    * Has no size limitations
    * Form submissions with POST cannot be bookmarked

### Use ViewBag to pass values from controller to view

* In Controller

`                            ViewBag.Error = "No information found in the database.";
`

* In View

`        <div style="color:red; font-size:40px">@ViewBag.Error @ViewBag.Upload</div>
`

### How to connect to the local SQL database using ASP.NET

* First, in your web.config file

   * This connection string contains many parameters
   * Data Source: the server that is running on your machine
   * Initial Catalog: the database that you want to connect to
   * Other parameters can be copy and paste.

```
  <connectionStrings>
    <add name="GramScanner" connectionString="Data Source=.\EXOSQL2008;Initial Catalog=SYDNEY_TEST;Integrated Security=True" providerName="System.Data.SqlClient" />
  </connectionStrings>
```

* Second, in your controller file
   * pass your connection string in a string variable using ConfigurationManager

`            string ConnStr = ConfigurationManager.ConnectionStrings["GramScanner"].ToString();
`
   * setup the sql connection

`            using (SqlConnection newCon = new SqlConnection(ConnStr))
`
   * create a new sql command

`                        SqlCommand newCmd2 = new SqlCommand(YOUR_SQL_COMMAND), newCon);
`
   * open the connection, execute the sql command and retrieve data from the database or insert data into the database depends on your sql command

```
                        newCon.Open();
                        SqlDataReader rdr2 = newCmd2.ExecuteReader();
                        ViewBag.Upload = "Data uploaded!";
                            rdr.Read();
                            if (!rdr.IsDBNull(0))
                                model.CoilDetails[i].ID = rdr.GetString(0);
                        model.CoilDetails[0].ID = "";
                        newCon.Close();
```
   * store the data in a model and return the View

`            return View(model);
`
### Store the SQL command in a procedure instead of display it in the controller

* use the correct database name
* use @name to pass variable into sql command

```
 USE [SYDNEY_TEST]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

CREATE PROCEDURE [dbo].[proc_insert_coil] 
@CoilId as varchar(150)
AS
BEGIN
	SET NOCOUNT ON;

	SELECT [Id]
      ,[BAddress]
      ,[BColor]
      ,[LatLng] 

  FROM [GramOnline].[dbo].[TB_BrancheLocs]
  order by [Id]
	
END 
```

### Remove all table rows except the headings

`                $('#data').find("tr:gt(0)").remove(); //remove all table rows except the headings
`
### trigger an event whenever the user wants to paste data or enter input 

`            $('#ID').on('paste input', function () {
`
### HTML helper

`                @Html.TextBoxFor(model => model.CoilDetails[0].ID, new { id = "ID" })
`
* is the same as

`        <input type="submit" id="id" name="id" />
`

### To make a non-nullable variable nullable, adds a question make behind the variable type

`        public double? Weight { get; set; }
`

### Use a constructor to initialize variables of a model

```
        public CoilModel()
        {
            Weight = null;
            Width = null;
            Gauge = null;
            Order = null;
            Date_inwh = null;
            Date_transfer = null;
            Last_stocktake_date = null;
            Clength = null;
        }
```

### BeginForm and specify the form details in the shared _LayOut file, so we don't need a form in every View. 

`    @using (Html.BeginForm(actName, ctrlName, FormMethod.Post, new { @id = formId, @class = formClass }))
`

* specify the form details at the begining

```
    if (ViewBag.Title == "Scanner Page")
    {
        ctrlName = "Scanner";
        actName = "Index";
        formId = "frmMain";
        formClass = "";
    }
```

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

### Get the entire table of data from SQL database to Controller

* In Model, make sure the column names and dataTypes are exactly the same as they are in SQL database. Also, make all variables nullable except string.

```
        public Nullable<int> SEQNO { get; set; }
        public string BILLCODE { get; set; }
        public string PRODCODE { get; set; }
        public string BATCHCODE { get; set; }
        public Nullable<DateTime> TRANSDATE { get; set; }
        public Nullable<DateTime> PRODDATE { get; set; }
        public Nullable<DateTime> DUEDATE { get; set; }
        public Nullable<int> ORDSTATUS { get; set; }
        public Nullable<int> SALESORDNO { get; set; }
        public string NOTES { get; set; }
        public Nullable<double> PRODQTY { get; set; }
        public Nullable<double> ACTUALQTY { get; set; }
        public Nullable<int> PRODLOCNO { get; set; }
        public string REFERENCE { get; set; }
        public Nullable<int> STAFFNO { get; set; }
        public Nullable<int> COMPONENTLOCNO { get; set; }
        public Nullable<DateTime> EXPIRY_DATE { get; set; }
        public Nullable<int> X_BR_ORDER { get; set; }
        public string X_BR_ACCNO { get; set; }
        public string X_BR_INVNO { get; set; }
        public string X_BR { get; set; }
```
* using Entity Framework and create a global variable of ConnectionString so that you can use it anywhere

`using System.Data.Entity;
`
```
namespace Scanner
{
    public class WebApiApplication : System.Web.HttpApplication
    {
        protected void Application_Start()
        {
            AreaRegistration.RegisterAllAreas();
            //GlobalConfiguration.Configure(WebApiConfig.Register);
            //  GlobalConfiguration.Configure((WebApiConfig.RegisterRoutes);
            RegisterRoutes(RouteTable.Routes);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);


            Global.ConnStr = ConfigurationManager.ConnectionStrings["GramLineConn"].ToString();

        }
}
}
```
* get the data in Controller and make sure the model types are match

```
            try
            {
                using (var context = new DbContext(Global.ConnStr))
                {
                    orders.workOrder_HDRs = context.Database.SqlQuery<WorkOrder_HDR>(sql).ToList<WorkOrder_HDR>();
                }
            }
            catch (Exception e)
            {
                orders.errMsg = "No Record Found.";
            }
```
* Display data in the View

```
@if (Model.errMsg == "")
                    {
                    <table>
                        @for (int i = 0; i < Model.workOrder_HDRs.Count; i++)
                        {
                        <tr>
                            <td style="width:100px;">
                                @if (@Model.workOrder_HDRs[i].BILLCODE != null)
                                {@Model.workOrder_HDRs[i].BILLCODE.ToString()}
                            </td>
                            <td style="width:100px;">
                                @if (@Model.workOrder_HDRs[i].PRODCODE != null)
                                {@Model.workOrder_HDRs[i].PRODCODE.ToString()}
                            </td>
                            <td style="width:100px;">
                                @if (@Model.workOrder_HDRs[i].BATCHCODE != null)
                                {@Model.workOrder_HDRs[i].BATCHCODE.ToString()}
                            </td>
                            <td style="width:100px;">@Model.workOrder_HDRs[i].TRANSDATE.ToString()</td>
                            <td style="width:100px;">@Model.workOrder_HDRs[i].PRODDATE.ToString()</td>
                            <td style="width:100px;">@Model.workOrder_HDRs[i].DUEDATE.ToString()</td>
                            <td style="width:30px;">@Model.workOrder_HDRs[i].ORDSTATUS.ToString()</td>
                            <td style="width:50px;">@Model.workOrder_HDRs[i].SALESORDNO.ToString()</td>
}
}
```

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

