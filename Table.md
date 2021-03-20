# Table

* [Change Table row color onclick](#RowColorOnClick)
* [Get Table row and Column index](#Index)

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

# RowColorOnClick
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







