# All MVC small problems I found will be listed here
[Back Home](https://github.com/hellcy/Scanner/wiki)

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

### BeginForm can specify the method of request GET or POST. But redirect can only has GET request.

### 'Static' keyword

* static is a keyword used to describe how objects are managed in memory. It means that the static object belongs specifically to the class, instead of instances of that class. Variables, methods, and nested classes can be static.

* Think of a class for a book. How many instances of class 'Book' could there be? If we created a variable for page count and did not make it static, that variable would be re-used every time a new instance of the 'Book' class was created. Instead, we can make the variable static and make it part of the class itself. The same holds true for classes themselves. A static class is really a class within a class. In fact, static classes are often called static nested classes.

[Back Home](https://github.com/hellcy/Scanner/wiki)