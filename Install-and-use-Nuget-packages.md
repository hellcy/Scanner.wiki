## Sometimes we need the help from others to make our code more efficient and powerful.
[Back](https://github.com/hellcy/Scanner/wiki/Use-Visual-Studio-Efficiently)

* I need to generate a barcode from a string and print it. But it is hard for me think of a way to transfer a string into a barcode and save it as a image. So I looked up online and found a package about [Render Barcode](https://github.com/ScoreBig/barcoderender) . 

* But I don't know how to use it, then I realize it is a Nuget package, so I searched in the Nuget manager and installed it in Visual Studio. To install a Nuget package, in your visual studio IDE, click **Tools** -> **NuGet package manager** -> **manage NuGet package for solution**, and under **Browse** tab, search for the package you want to install and click **Install** button to the right. It may take sometime to finish install depends on your solution.

* Then I try to use it and managed to saved my string into a System.Drawing.Image variable

```
using Zen.Barcode;

            Code39BarcodeDraw barcode39 = BarcodeDrawFactory.Code39WithoutChecksum;

            Image img = null;

            if (lines.workOrder_HDR.BILLCODE != null)
            {
                img = barcode39.Draw(lines.workOrder_HDR.BILLCODE, 50);
            }
```

* However, I still don't know how to display this image variable on html page, then I found out [this](https://stackoverflow.com/questions/13572424/use-a-system-drawing-image-in-an-html-tag) discussion on StackOverFlow.
So I added the following code and a private variable at the beginning.

```
            byte[] imgBytes = turnImageToByteArray(img);
            string imgString = Convert.ToBase64String(imgBytes);
            ViewBag.Barcode = String.Format("<img src=\"data:image/bmp;base64,{0}\"/>", imgString);
```
```
        // used at WorkOrderLines to decode System.Drawing image
        private byte[] turnImageToByteArray(System.Drawing.Image img)
        {
            MemoryStream ms = new MemoryStream();
            img.Save(ms, System.Drawing.Imaging.ImageFormat.Bmp);
            return ms.ToArray();
        }
```

* Next is to display it as raw html and call the printer for it.
```
        var mywindow = window.open('', 'PRINT', 'height=400,width=700');
           mywindow.document.write('<html><head><title>ORDER PRINT PREVIEW (Print By:@loginUserName)</title>');
           mywindow.document.write('</head><body>');

           mywindow.document.write('<div>BillCode: @Model.workOrder_HDR.BILLCODE    Work Order: @Model.workOrder_HDR.SEQNO</div>');
           mywindow.document.write('@Html.Raw(ViewBag.Barcode)');


           mywindow.document.write('</body></html>');
           mywindow.document.close();
           mywindow.focus();
           mywindow.print();
           mywindow.close();
```
[Back](https://github.com/hellcy/Scanner/wiki/Use-Visual-Studio-Efficiently)