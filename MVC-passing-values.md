### The page will be directed to the form's action URL when the form is submitted. 
[Back Home](https://github.com/hellcy/Scanner/wiki)

`<form id="code" action="/Scanner/Index" method="post"> </form>`

* In the code above, the page will be directed to '/Scanner/Index' when the form is submitted. 'Scanner' is the controller and 'Index' is one action inside that controller.

* The method attribute specifies how to send form-data (the form-data is sent to the page specified in the action attribute).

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

### Get the entire table of data from SQL database to Controller

* In Model, make sure the column names and dataTypes are exactly the same as they are in SQL database. Also, make all variables nullable except string.

* Make sure capitalize all variables!!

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

### When a model is initialize ints will set to 0, if you want a different default value initialize them at the Model.
`        public int statusSort { get; set; } = -1;
`
* Or create a constructor.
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
            Count = 0;
        }
```
[Back Home](https://github.com/hellcy/Scanner/wiki)