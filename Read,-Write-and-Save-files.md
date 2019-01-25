## Sometimes we need to read data from a file and make changes to the database based on it or write new files.

[Back Home](https://github.com/hellcy/Scanner/wiki)

### This page will show how to read Excel file with extension .xlsx and .csv file.

### For Excel files, install EPplus package.

### Using input type = file to browser a file in your computer

* 
```
<label for="UploadedFile" class="btn btn-primary btn-lg" style="height:40px; width: 120px; margin-bottom:10px;margin-top:10px;">
    SELECT FILE
</label>
<span id="file-selected"></span>&nbsp;&nbsp;
<input type="file" id="UploadedFile" name="UploadedFile" style="display: none " />
```

* In your controller, get the selected file information and use ExcelPackage to read its information. You must have EPplus package to use it.
```
HttpPostedFileBase file = Request.Files["UploadedFile"];

                if ((file != null) && (file.ContentLength > 0) && !string.IsNullOrEmpty(file.FileName))
                {
                    string fileName = file.FileName;
                    string extension = System.IO.Path.GetExtension(fileName).ToLower();
                    string fileContentType = file.ContentType;
                    byte[] fileBytes = new byte[file.ContentLength];
                    var data = file.InputStream.Read(fileBytes, 0, Convert.ToInt32(file.ContentLength));

                    if (extension.Equals(".xlsx"))
                    {
                        var package = new ExcelPackage(file.InputStream);

                        ExcelWorksheet workSheet = package.Workbook.Worksheets.First();

                        for (int i = workSheet.Dimension.Start.Row;
                                 i <= workSheet.Dimension.End.Row;
                                 i++)
                        {
                            for (int j = workSheet.Dimension.Start.Column;
                                     j <= workSheet.Dimension.End.Column;
                                     j++)
                            {
                                object cellValue = workSheet.Cells[i, j].Value;
                                master.excelCoilIDs.Add(Convert.ToString(cellValue));
                            }
                        }
                    }
```

* For .csv file, we can read it directly because it is plain text, but for security reasons we cannot get the full path of a file in the clients computer, so we need to save the csv file temporarily in a folder, read data from the temporary file, then delete it afterwards.

```
else if (extension.Equals(".csv"))
                    {
                        Guid gid = Guid.NewGuid();
                        file.SaveAs(Server.MapPath(@"~\TmpFiles\" + gid.ToString() + ".csv"));

                        string[] lineArr;
                        if ((System.IO.File.Exists(Server.MapPath(@"~\TmpFiles\" + gid.ToString() + ".csv"))) == true)
                        {
                            foreach (string line in System.IO.File.ReadLines(Server.MapPath(@"~\TmpFiles\" + gid.ToString() + ".csv")))
                            {
                                lineArr = line.Split(',');
                                master.excelCoilIDs.Add(lineArr[0]);
                            }
                            System.IO.File.Delete(Server.MapPath(@"~\TmpFiles\" + gid.ToString() + ".csv"));
                        }
                    }
```

* Sometimes it will be access permission issues when you are trying to access the file you saved at some directory in the server. You need to check the properties of the folder containing the file you want to access, and give full control to the IIS users.

[Back Home](https://github.com/hellcy/Scanner/wiki)
