# How to connect to the local SQL database using ASP.NET
[Back Home](https://github.com/hellcy/Scanner/wiki)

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

### Another way to connect

* The first step is the same, in your web.config file. Create a connection string with all the database details.

```
  <connectionStrings>
    <add name="GramScanner" connectionString="Data Source=.\EXOSQL2008;Initial Catalog=SYDNEY_TEST;Integrated Security=True" providerName="System.Data.SqlClient" />
  </connectionStrings>
```

* Next, in your Global.asax file, make the connection string globally so we can use it in all controllers without having to declare it in every file.

```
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
```

* Then, we can access to the database and get data using DbContext

```
            var sql = "select * from dbo.WORKSORD_HDR";

            try
            {
                using (var context = new DbContext(Global.ConnStr))
                {
                    orders.workOrder_HDRs = context.Database.SqlQuery<WorkOrder_HDR>(sql).ToList<WorkOrder_HDR>();
                }
            }
            catch (Exception e)
            {

            }
```

* We can also create a sql procedure and write more complicated sql command in the procedure to make the controller looks more clear and readable.

 `var sql = "exec dbo.proc_GetWorkOrders "`

* If we want to pass parameters to the sql procedure we can create one like the following

```
            var username= new SqlParameter("@username", orders.username);

            var sql = "exec dbo.proc_GetWorkOrders " +
                "@username";

            try
            {
                using (var context = new DbContext(Global.ConnStr))
                {
                    orders.workOrder_HDRs = context.Database.SqlQuery<WorkOrder_HDR>(sql,
                       username).ToList<WorkOrder_HDR>();
                }
            }
            catch (Exception e)
            {

            }
```

* Now in your sql procedure:

```
USE [GramOnline]
GO
/****** Object:  StoredProcedure [dbo].[proc_GetWorkOrders]    Script Date: 26/11/2018 8:43:20 AM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author:		<Charles CHENG>
-- Create date: <20/11/2018,,>
-- Description:	<Description,,>
-- =============================================
ALTER PROCEDURE [dbo].[proc_GetWorkOrders] 
@username as varchar(100) = 'String'

AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;
        
SELECT * FROM dbo.WORKSORD_HDR WHERE username = @username 

END
```
[Back Home](https://github.com/hellcy/Scanner/wiki)