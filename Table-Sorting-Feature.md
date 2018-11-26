## Sometimes we need some sorting features if one table is too large and contain too many records.

### Next Page, Previous Page and total number of records.

* First, add necessary parameters in the model, e.g. totalRows, totalPages, pageNum, rowsPerPage...

```
    public class WorkOrder_HDRs
    {
        public IList<WorkOrder_HDR> workOrder_HDRs { get; set; }
        public String errMsg { get; set; }
        public int totalRows { get; set; }
        public int totalPages { get; set; }
        public int pageNum { get; set; }
        public int rowsPerPage { get; set; }
        public string sortCol { get; set; }
        public string sortColType { get; set; }
        [StringLength(50, MinimumLength = 1, ErrorMessage = "* Search Text Input (Max 50 letters)")]
        [Display(Name = "Search Text")]
        public string whereStr { get; set; }
        public string orderBy { get; set; }
        public string table { get; set; }
        public string selStr { get; set; }
    }
```
* Pass these parameters to the database

```
var Role = new SqlParameter("@Role", ((Scanner.Models.User)Session["User"]).Role);
            var UserName = new SqlParameter("@UserName", ((Scanner.Models.User)Session["User"]).UserName);
            var pageNum = new SqlParameter("@pageNum", (orders.pageNum == 0) ? 1 : orders.pageNum);
            var rowsPerPage = new SqlParameter("@rowsPerPage", orders.rowsPerPage);
            var sortCol = new SqlParameter("@sortCol", orders.sortCol);
            var sortColType = new SqlParameter("@sortColType", orders.sortColType);
            var whereStr = new SqlParameter("@whereStr", orders.whereStr.ToString());

            var orderBy = (orders.orderBy == "glyphicon glyphicon-arrow-down") ?
                new SqlParameter("@orderBy", "desc") :
                new SqlParameter("@orderBy", "asc");


            var table = new SqlParameter("@table", "dbo.WORKSORD_HDR");
            var selStr = new SqlParameter("@selStr", "");

            var sql = "exec dbo.proc_GetWorkOrders " +
                "@Role," +
                "@UserName, " +
                "@pageNum, " +
                "@rowsPerPage, " +
                "@sortCol, " +
                "@sortColType, " +
                "@whereStr, " +
                "@orderBy, " +
                "@table, " +
                "@selStr";

            var oldMsg = "";

            if (orders.errMsg == null)
                orders.errMsg = "";
            else
                oldMsg = orders.errMsg;

            try
            {
                using (var context = new DbContext(Global.ConnStr))
                {
                    orders.workOrder_HDRs = context.Database.SqlQuery<WorkOrder_HDR>(sql,
                       Role,
                       UserName,
                       pageNum,
                       rowsPerPage,
                       sortCol,
                       sortColType,
                       whereStr,
                       orderBy,
                       table,
                       selStr).ToList<WorkOrder_HDR>();
                }
            }
            catch (Exception e)
            {
                orders.totalPages = 0;
                orders.totalRows = 0;
                orders.workOrder_HDRs = null;
                orders.errMsg = "No Record Found";
            }
```
* perform sql commands to get the number of rows returned, and based on the rows per page set by users we can calculate the total pages. These numbers will be returned to the controller.

```
USE [GramOnline]
GO
/****** Object:  StoredProcedure [dbo].[proc_table_paging_new]    Script Date: 26/11/2018 4:24:21 PM ******/
SET ANSI_NULLS OFF
GO
SET QUOTED_IDENTIFIER OFF
GO
ALTER PROCEDURE [dbo].[proc_table_paging_new]
@pageNum as int = 1,
@rowsPerPage as int = 1,
@sortCol as varchar(100),
@sortColType as varchar(100) = 'String',
@whereStr as varchar(1000) = '',
@orderBy as varchar(100) = '',
@table as varchar(100) = '',
@selStr as varchar(1000) = ''
AS
--Declare variables
DECLARE @uBound as int
DECLARE @lBound as int
DECLARE @rows as int
DECLARE @pages as int
DECLARE @maxPages as varchar(50)
DECLARE @operation as varchar(10)
DECLARE @sortColValStr as varchar(1000)
DECLARE @sortColValNum as float
DECLARE @sqlStr as nvarchar(4000)
DECLARE @whereSqlStr as nvarchar(1000)
Declare @OrderExt as varchar(100)


set @OrderExt = ''

--If @table = 'dbo.View_Orders_v1'
--	set @OrderExt = ' , LastUpdate desc'

Declare @BeginRow as varchar(20)
Declare @EndRow as varchar(20)

set @BeginRow = cast((@pageNum-1)*@rowsPerPage+1 as varchar(20)) 
set @EndRow  = cast(@BeginRow + @rowsPerPage-1 as varchar(20))

set @whereSqlStr =  @whereStr

SET @sqlStr = ''
SET @sqlStr = N'SELECT @rows = COUNT(*), @pages = COUNT(*)/' + CONVERT(varchar(10), @rowsPerPage) + N' FROM (SELECT * ' + @selStr + ' FROM ' + @table + ') a '  + @whereSqlStr
execute sp_executesql @sqlStr, N'@rows int OUTPUT, @pages int OUTPUT', @rows OUTPUT, @pages OUTPUT

IF @rows > 0
BEGIN

 IF @rows % @rowsPerPage != 0
 BEGIN
  SET @pages = @pages + 1
 END 

  SET @maxPages = CONVERT(varchar(50), @pages) 
  EXEC('SELECT *, ' + @maxPages + ' as ''maxPages'', ' + @rows  + ' as ''TotalRows''' + ' FROM (SELECT *, ROW_NUMBER() OVER (ORDER BY '+@orderBy+') AS RowNum FROM '+@table+' '+@whereSqlStr+') as a where RowNum BETWEEN '+@BeginRow+' AND '+@EndRow)    
  
 -- select 'SELECT *, ' + @maxPages + ' as ''maxPages'', ' + cast(@rows as varchar(20))  + ' as ''TotalRows''' + ' FROM (SELECT *, ROW_NUMBER() OVER (ORDER BY '+@orderBy+') AS RowNum FROM '+@table+' '+@whereSqlStr+') as a where RowNum BETWEEN '+@BeginRow+' AND '+@EndRow
  
  
END
ELSE
BEGIN
 SELECT 'maxPages' = 'No records found', 'TotalRows' = 0
END

```
* store these data into the model.
```
if (orders.workOrder_HDRs != null)
            {
                if (orders.workOrder_HDRs.Count > 0)
                {
                    orders.totalPages = orders.workOrder_HDRs[0].maxPages;
                    orders.totalRows = orders.workOrder_HDRs[0].TotalRows;
                }
            }
```
* Next step is easy, go to the View and display these information.

`                <span style="margin-right:350px; float:right; font-weight:bold">Total Orders : @Model.totalRows.ToString(),&nbsp;&nbsp;&nbsp;Page: @Model.pageNum.ToString()</span>
`
`                    <a onclick="backNavpage()"><span class="glyphicon glyphicon-backward"></span></a>&nbsp;
                    @Html.TextBoxFor(o => o.pageNum, new { style = "width:30px;font-size:14px;font-weight:bold;border:solid 1px #666; height:28px;font-color:black;", onkeyup = "goNavpage(event.keyCode)" })
                    &nbsp;<a onclick="forwardNavpage()"><span class="glyphicon glyphicon-forward"></span></a>`

* Then some Jquery function to handle page turning.

```
    function submitNavpage(ini) {
        if (ini == 0) {
            if ($("#pageNum").val().replace(/ /g, "") == "") {
                $("#pageNum").val("1");
            }
        }
        else {
            $("#pageNum").val("1");
        }

        var flag = isPosInteger($("#pageNum").val());
        if (!flag) {
            showWarning("Page Number input is not a valid number.");
            $("#pageNum").val($("#pageNum").val().replace(/\D/g, ''));

            if ($("#pageNum").val() == "0") {
                $("#pageNum").val("1");
            }
        }
        else {
            if (parseInt($("#pageNum").val()) < 1) {
                $("#pageNum").val(1);
            }

            if (parseInt($("#pageNum").val()) > parseInt($("#totalPages").val())) {
                $("#pageNum").val($("#totalPages").val());
            }

            $("#byClick").val("1");

            if (ini == 1) {
                $("#sortCol").val("DefaultSort");
            }

            var url = '@Url.Action("-1", "-2")';
            url = url.replace("-1", "WorkOrderHeaders").replace("-2", "Scanner");
            $("#frmMain").attr('action', url);
            $("#frmMain").submit();
        }
    }

    function goNavpage(keyCode) {
        if (keyCode == 13) {
            submitNavpage(0);
        }
    }

    function forwardNavpage() {
        if ($("#pageNum").val().replace(/ /g, "") == "") {
            $("#pageNum").val("1");
        }

        var flag = isPosInteger($("#pageNum").val());
        if (!flag) {
            showWarning("Page Number input is not a valid number.");
        }
        else {
            if (parseInt($("#pageNum").val()) < 1) {
                $("#pageNum").val(1);
            }

            if (parseInt($("#pageNum").val()) > parseInt($("#totalPages").val())) {
               $("#pageNum").val($("#totalPages").val());
            }

            if (parseInt($("#pageNum").val()) < parseInt($("#totalPages").val())) {
                $("#pageNum").val(parseInt($("#pageNum").val()) + 1);
            }
            $("#byClick").val("1");
            var url = '@Url.Action("-1", "-2")';
            url = url.replace("-1", "WorkOrderHeaders").replace("-2", "Scanner");
            $("#frmMain").attr('action', url);
            $("#frmMain").submit();
        }
    }


    function backNavpage() {
        if ($("#pageNum").val().replace(/ /g, "") == "") {
            $("#pageNum").val("1");
        }

        var flag = isPosInteger($("#pageNum").val());
        if (!flag) {
            showWarning("Page Number input is not a valid number.");
        }
        else {
            if (parseInt($("#pageNum").val()) > parseInt($("#totalPages").val())) {
               $("#pageNum").val($("#totalPages").val());
            }

            if (parseInt($("#pageNum").val()) < 1) {
                $("#pageNum").val(1);
            }

            if (parseInt($("#pageNum").val()) > 1) {
                $("#pageNum").val(parseInt($("#pageNum").val()) - 1);
            }

            $("#byClick").val("1");
            var url = '@Url.Action("-1", "-2")';
            url = url.replace("-1", "WorkOrderHeaders").replace("-2", "Scanner");
            $("#frmMain").attr('action', url);
            $("#frmMain").submit();
        }
    }



    function reloadWorkOrders() {
        $("#byClick").val("1");
        var url = '@Url.Action("-1", "-2")';
        url = url.replace("-1", "WorkOrderHeaders").replace("-2", "Scanner");
        $("#frmMain").attr('action', url);
        $("#frmMain").submit();
    }
```