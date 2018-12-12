### After installed the Zen Barcode Nuget Package, we are able to generate Barcodes (including QRcodes) and print them out on a label.

[Back Home](https://github.com/hellcy/Scanner/wiki)

`PM > Install-Package Zen.Barcode.Rendering.Framework -Version 3.1.10729.1`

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

[Back Home](https://github.com/hellcy/Scanner/wiki)