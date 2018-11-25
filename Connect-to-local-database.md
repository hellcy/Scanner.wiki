# Connect to local database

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