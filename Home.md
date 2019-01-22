Welcome to the QRcodeScanner wiki!

* This page will list all the details and problems I encounter when working on this project.

* This project's goal is to create a order management website, currently the workers are putting coils everywhere and it is hard to find a particular product. This management system will tell you where to put and find them. Also, it will track down the quantity of the raw materials and the workers who check them. More details can be read [here](https://github.com/hellcy/Scanner/wiki/Project-Details).

## Breakdown procedures

### When the raw coils come in

* scan them, the system will log the increase to the database and tell you where to put them.

### Raw coils will be cut into small coils

* produce new QRcode for these smaller coils, embed the Raw Coil ID at the front so we know where there are originated from. Embed the location details behind so we know where to find them when they are scanned.

### Smaller coils will be made into post, fences and other kinds of products.

* Same as before, add small coil ID and Raw coil ID at the front, location details in the end.

* Besides, a logging in system is also included, only authorized users can access certain pages. 

* The page is created using ASP.NET MVC.

* [jQuery](https://github.com/hellcy/Scanner/wiki/jQuery)
* [MVC passing values](https://github.com/hellcy/Scanner/wiki/MVC-passing-values)
* [Connect to local database](https://github.com/hellcy/Scanner/wiki/Connect-to-local-database)
* [MVC trivia](https://github.com/hellcy/Scanner/wiki/MVC-trivia)
* [Authentication and Session](https://github.com/hellcy/Scanner/wiki/Authentication-and-Session)
* [Table Sorting features](https://github.com/hellcy/Scanner/wiki/Table-Sorting-Feature)
* [Barcodes and printing features](https://github.com/hellcy/Scanner/wiki/Barcode-and-printing-features)
* [Use Visual Studio Efficiently](https://github.com/hellcy/Scanner/wiki/Use-Visual-Studio-Efficiently)
* [Read, Write and Save files](https://github.com/hellcy/Scanner/wiki/Read,-Write-and-Save-files)

