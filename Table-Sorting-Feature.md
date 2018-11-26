## Sometimes we need some sorting features if one table is too large and contain too many records.
[Back Home](https://github.com/hellcy/Scanner/wiki)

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

# Sort table by their columns

* Because we have parameter called SortCol to track which column users want to sort, so we can perform such sql commands in the sql.

```
USE [GramOnline]
GO
/****** Object:  StoredProcedure [dbo].[proc_GetWorkOrders]    Script Date: 26/11/2018 11:38:09 AM ******/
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
@Role as varchar(30),
@UserName as varchar(50),
@pageNum as int = 1,
@rowsPerPage as int = 1,
@sortCol as varchar(100),
@sortColType as varchar(100) = 'String',
@whereStr as varchar(1000) = '',
@orderBy as varchar(100) = '',
@table as varchar(100) = '',
@selStr as varchar(1000) = ''
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;
	if @sortCol <> 'DefaultSort' 
		set @orderBy = @sortCol + ' '+@orderBy
	else
		set @orderBy = 'SEQNO asc'
		--set @sortCol = 'SEQNO'
	--if @sortCol = 'DefaultSort'
	--	set @sortCol = 'SEQNO'


	if @whereStr <> ''
		set @whereStr = 'where ' +
		'case when SEQNO is null then '''' else cast(SEQNO as varchar(20)) end +' +
		'case when BILLCODE is null then '''' else BILLCODE end +' +
		'case when PRODCODE is null then '''' else PRODCODE +'' '' end +' +
		'case when BATCHCODE is null then '''' else BATCHCODE +'' '' end +' +		
		'case when NOTES is null then '''' else NOTES end +' +
		'case when REFERENCE is null then '''' else REFERENCE  end +' +
		'case when STAFFNO is null then '''' else cast(STAFFNO as varchar(20)) end +' +
		'case when X_BR_ORDER is null then '''' else cast(X_BR_ORDER as varchar(20)) end +' +
		'case when X_BR_ACCNO is null then '''' else X_BR_ACCNO end +' +
		'case when X_BR_INVNO is null then '''' else X_BR_INVNO end +' +
		'case when X_BR is null then '''' else X_BR end +' +
		'case when X_CATEGORY is null then '''' else X_CATEGORY end +' +
		'case when ORDSTATUS is null then '''' else cast(ORDSTATUS as varchar(20)) end ' +
		' like ''%'+lower(@whereStr)+'%'' '			
		

	  exec dbo.proc_table_paging_new @pageNum,
		 @rowsPerPage,
		 @sortCol,
		 @sortColType,
		 @whereStr, 
		 @orderBy,
		 @table,
		 @selStr		 
END

```

* handle the sortCol in controller
```
            if (string.IsNullOrEmpty(orders.sortCol))
            {
                if ((Request.Form["actReq"] != null) && (Request.Form["actReq"].ToString() == "f"))
                {
                    var rowsCnt = (Session[Request.Form["frmName"].ToString()] != null) ? ((DataTable)Session[Request.Form["frmName"].ToString()]).Rows.Count : 0;
                    if ((Request.Form["rows"] != null) && (Request.Form["rows"].ToString() != ""))
                    {
                        rowsCnt = Convert.ToInt32(Request.Form["rows"]);
                    }

                    fillCurrTable(Request.Form["frmName"].ToString(), rowsCnt);
                }

                orders.sortCol = "DefaultSort";
                orders.sortColType = "Number";
                orders.rowsPerPage = 15;
                orders.pageNum = 1;
                orders.orderBy = "glyphicon glyphicon-arrow-up";
            }
```
* toggle a green arrow to indicate which column is being sorted.
```
                        @if (Model.sortCol == "SEQNO")
                        {
                            <td style="width:30px;font-weight:bold;"><a onclick="orderToggle('SEQNO','Number')">Sequence No<span id="SEQNO_ord" style="float:right;color:green;" class="@Model.orderBy"></span></a></td>
                        }
                        else
                        {
                            <td style="width:30px;font-weight:bold;"><a onclick="orderToggle('SEQNO','Number')">Sequence No<span id="SEQNO_ord" style="float:right;color:green;display:none;"></span></a></td>
                        }
```

### html DataList tag
* Allow you to type part of the options to narrow the results, very useful when there is a huge dropdown list.
```
                        @Html.TextBoxFor(o => o.workOrder_HDRs[0].X_CATEGORY, new { style = "width:200px;", list = "categoryList"})
                        <datalist id="categoryList" size="3">
                            @if (Model.CategoryList != null)
                            {
                                foreach (var category in Model.CategoryList)
                                {
                                    <option value="@category" />
                                }
                            }
                        </datalist>
``` 
[Back Home](https://github.com/hellcy/Scanner/wiki)