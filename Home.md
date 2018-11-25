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
