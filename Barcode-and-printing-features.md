### After installed the Zen Barcode Nuget Package, we are able to generate Barcodes (including QRcodes) and print them out on a label.

[Back Home](https://github.com/hellcy/Scanner/wiki)

`PM > Install-Package Zen.Barcode.Rendering.Framework -Version 3.1.10729.1`

### The Barcodes are generated and stored in a Image variable (img_QRcode, img_Barcode), in order to pass it to the View, I first turn it into a Byte array, then turn it to a base64 string and stored it as Raw Html.

```
using Zen.Barcode;
using System.Drawing;
using System.Drawing.Printing;

CodeQrBarcodeDraw QRcode = BarcodeDrawFactory.CodeQr; // to generate QR code
Code128BarcodeDraw barcode128 = BarcodeDrawFactory.Code128WithChecksum; // to generate barcode
Image img_QRcode = null;
Image img_Barcode = null;
byte[] imgBytes;
string imgString;

BarcodeMetrics barcodeMetrics = QRcode.GetDefaultMetrics(150);
barcodeMetrics.Scale = 3; //qrcode size
                        
img_QRcode = QRcode.Draw(slitLabels[i - 1], barcodeMetrics);                        
imgBytes = turnImageToByteArray(img_QRcode);                        
imgString = Convert.ToBase64String(imgBytes);                        
slits.QRcodes[i - 1] = String.Format("<img src=\"data:image/png;base64,{0}\"/>",imgString);                        
img_Barcode = barcode128.Draw(slitLabels[i - 1], 100);                        
imgBytes = turnImageToByteArray(img_Barcode);                     
imgString = Convert.ToBase64String(imgBytes);                 
slits.Barcodes[i - 1] = String.Format("<img src=\"data:image/png;base64,{0}\"/>",imgString);
```
### In the View, I opened a new window and write raw html in it. Model.Barcodes and Model.QRcodes are two list of strings that can be displayed in a for loop. Then mywindow.print will execute the printing function.

```
    function PrintSlitLabel()
    {
        if (@Model.slitWidth != 0)
        {
            var mywindow = window.open('', 'PRINT', 'height=600,width=700');
            mywindow.document.write('<html><head><title>SLIT LABEL PRINT PREVIEW (Print By:@loginUserName)</title>');
            mywindow.document.write('</head><body>');

            /* Printing Settings
            * Browser: Chrome
            * Layout: Landscape
            * Paper Size: User Defined
            * Margins: Default
            * Scale: 100 
            */

            //For big label, 1.5cm margin-top on printer preference
            //mywindow.document.write('@if (Model.QRcodes != null){for (int i = 0; i < Model.CoilSlitLabels.Count; i++){<br/><br/><br/><br/><br/><br/><table><tr><td>@Html.Raw(Model.QRcodes[i])</td><td><div>&emsp;@Html.Raw(Model.Barcodes[i])</div><div style="font-size:150%">&emsp;@Html.Raw(Model.CoilSlitLabels[i])</div></td></tr></table><br/><br/><br/>}}');
            
            //For small label, no margin on printer preference
            mywindow.document.write('@if (Model.QRcodes != null){for (int i = 0; i < Model.CoilSlitLabels.Count; i++){<table><tr><td>@Html.Raw(Model.QRcodes[i])</td><td><div>&emsp;&emsp;&emsp;@Html.Raw(Model.Barcodes[i])</div><div style="font-size:150%">&emsp;&emsp;@Html.Raw(Model.CoilSlitLabels[i])</div></td></tr></table><br/><br/><br/><br/><br/><br/><br/><br/>}}');

            mywindow.document.write('</body></html>');
            mywindow.document.close();
            setTimeout(function ()
            {
                mywindow.focus();
                mywindow.print();
                mywindow.close();
            }, 0);
            $('#printFlag').val('print');
            $("#frmMain").submit();
        }
        else
        {
            $('#printErr').text('Please fill required information here.');
        }
    }
```

[Back Home](https://github.com/hellcy/Scanner/wiki)