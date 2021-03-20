# Table

* [Change Table row color onclick](#Row-Color-OnClick)
* [Excel Cell Properties](#Excel-Cell-Properties)
* [Get Table row and Column index](#Index)
* [Merge Table Cell](#Merge-Table-Cell)
* [Multiple Select on Table's Row](#Multiple-Select-Row)
* [Trigger Checkbox](#Trigger-Checkbox)

# Excel-Cell-Properties
- only work in IE with ActiveXObject permission set to enabled.
```javascript
   var x = document.getElementById("tableId").rows;
   var y = x[0].cells;
   var xls = new ActiveXObject("Excel.Application");
   xls.visible = true;
   xls.Workbooks.Add;
   xls.Range("A1").value = y[8].innerText;
   xls.Range("A1").HorizontalAlignment = -4108 or -4131;
   
   var book = xls.Workbooks.Open("c:\\Example.xls");
   book.save();
   book.Quit();
   xls.cells(3,7).Font.Bold = true;
   xls.cells(3,7).Font.size or .color or .underline...

   var x = document.getElementById("tableId").rows;
   var y = x[0].cells;
   xls.Cells(2,2).value = y[0].innerText;
   xls.Range("A1:AD50").Formula = e.Range("A1:AD50").Formula;
   var e = xls.Worksheets("sheet2");
   e.Activate;
   
   xls.Worksheets(1).Range("A1:D1").HorizontalAlignment = -4108;
   xls.activeSheet.Name = "XXX";
   xls.activeSheet.columns.autofit;
   xls.worksheets(1).Range("A1:D1").merge();
   xls.cells(2,2).Borders.ColorIndex = "1";
   xls.Worksheets(1).Range("A1").Font.Size = 20;
   xls.Range("A1:A10").WrapText = true;
   xls.Range("A1").interior.colorIndex = "35";
   xls.Cells(3,7).NumberFormatLocal = "0.00%";
   xls.Cells(3,7).style = "Percent";
   xls.Cells(3,m).Value = "=SUM(R[1]C:R["+H+"]C)";
   xls.Range("A3:J100").rowheight = 15;
   xls.Range("A1").Border(10).LineStyle = 1;//xlcontinuous
                             .LineStyle = 5;//xlDashDotDot
                             .LineStyle = 4;//xlDashDot
                             .LineStyle = -4115;//xldash
                             .LineStyle = -4118;//xlDot
                             .LineStyle = -4119;//xlDouble
                             .LineStyle = -4142;//xlNone
   xls.Range("A1").Border(10);//right
   xls.Range("A1").Border(9);//bottom
   xls.Range("A1").Border(8);//top
   xls.Range("A1").Border(7);//left
   xls.Range("A1").Border(10).Weight = 1;//xlHairline
   xls.Range("A1").Border(10).Weight = 2;//xlThin
   xls.Range("A1").Border(10).Weight = 4;//xlThick
   xls.Range("A1").Border(10).Weight = -4138//xlMedium
```
# Get-Data-from-Excel-Sheet
```javascript
   function GetData(cell,row){
      var excel = new ActiveXObject("Excel.Application");
      var excel_file = excel.Workbooks.Open("c:\\File.xls");
      var excel_sheet = excel.Workbooks("Sheet1");
      var data = excel.sheet.Cells(cell,row).value;
      document.getElementById("div1").innerText = data;
   }
```


# Index
- Get the table row and column index
```javascript
   $("#tableId td").click(function(){
      var ci = $(this).parent().children().index(this); //column index
      var ri = $(this).parent().parent().children().index(this.parentNode); //row index
      var table = document.getElementById("tableId");
      if(ci==3){
         alert(table.rows[ri].cells[ci].firstChild.nodeValue); // .firstChild.nodeValue or .innerText or .innerHTML
      }
      //set the table interval row background color on selected column index 
      for(var i=1; i<table.rows.length; i++){
         if(i%2==0)table.rows[i].cells[0].style.background = "yellow";
      }
   });
```

# Row-Color-OnClick
```javascript
   $("#tableId td")
   .addClass("tableTd")
   .click(function(){
      $("td.tableTd".css("background","white"); //set all row to white background
      var table = document.getElementById("tableId");
      var row = table.rows[this.rowIndex];
      row.cells[0].style.background = "yellow";
      row.cells[0].style.textDecoration = "blink";
      row.cells[0].style.fontStyle = "italic/normal/oblique";
   });
```

# Merge-Table-Cell
```javascript
   table.rows[1].cells[1].setAttribute("rowSpan",2);
   table.rows[1].cells[1].setAttribute("colSpan",5);
```

# Multiple-Select-Row
```javascript
   var array_data = new Array();
   var n=0, rows = table.rows;
   for(var k=1; k<table.rows.length; k++){
      rows[k].onclick=function(){
         var row = rows[this.rowIndex];
         if(String(row.cells[1].innerHTML).indexOf("★")==-1){
            array_data[n] = row.cells[1].innerHTML;
            row.cells[1].innerHTML = "★"+row.cells[1].innerHTML;
            n++;
         }else{
            var val = String(row.cells[1].innerHTML).split("★");
            row.cells[1].innerHTML = val.slice(1,2);
            for(var a=0;a<array_data.length;a++){
               if(array_data[a] == row.cells[1].innerHTML){
                   array_data[a] = ""; //clear array_data and remove ★
               }
            }
         }
      }


   }

```

# Trigger-Checkbox
- Trigger all the checkbox on the row
```javascript
   $("#tableId tr").click(function(event){
      //checkbox or radio 
      if(event.target.type!=="checkbox"){
         $(":checkbox", this).trigger("click");
      }
   });
```
or 
```javascript
   table.rows[0].cells[0].onclick=function(event){
       if(event.target.type!=="checkbox"){
           $(":checkbox",this).trigger("click");
       }
   };
```



