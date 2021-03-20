# Table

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