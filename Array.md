1. Create an Array
```javascript
//Example 1: create an array to set the css property in an object this.e
var x = {"width":"110px", "height":"100px"};
for(var i in x)
   if(x["width"])
      this.e.style.width = x["width"];

//Example 2: set value to array member and check the its maximum value with max() method
var myArry = new Array();
myArry[0] = 1;
myArry[1] = 2;
alert(myArry.max());
```
2. Create max() and min() function for the array
```javascript
Array.prototype.max = function(){
   var max = this[0];
   var len = this.length;
   for(var i=1; i<len; i++)
      if(this[i]>max)max=this[i];
   return max;
}

Array.prototype.min = function(){
   var min = this[0];
   var len = this.length;
   for(var i=1; i<len; i++)
      if(this[i]<min)min=this[i];
   return min;
}
```
3. Sort Array Data in order:
```javascript
var g,g1,g2 = new Array();
var j=0;
var arry1 = [5,2,6,7,100,0.1,3,6];
var arry2 = [200,300,2,4,1,67,100];

for(var k=0;k<arry1.length;k++){
   g1[k]=arry2[k]+1;
   g[k] = arry2[k]+"_"+arry1[k]+"_"+g1[k];
   j+=0.001;
}
g1.sort(function(a,b){return b-a});
for(var k=0;k<g1.length;k++){
   for(var t=0; t<g.length; t++){
      var r=String(g[t]).split("_");
      if(r.slice(2,3)==g1[k]){
         g2[k] = g[t];
      }
   }
}
```

4. Clearing Array: arry = [];

5. Filter Array item: 
```javascript
var arry1 = [a,b,c,d,e,f,g];
var arry2 = [c,g];
var c = 0;
for(var n=0; n<arry2.length; n++){
   var m=0;
   for(var i=0;i<arry1.length;i++){
      if(arry1[i] == arry2[n])m=1;
   }   
   if(m==0){
      arry1[c]=arry2[n];
      c++;
   }
}
```

6. Array `push()` and `splice()` and `indexOf()` Methods

   6.1 `push()`   -> adds new items to the end of an array and returns the new length.

   6.2 `splice()` -> adds/removes items to/from an array, and returns the removed item(s).

   6.3 `indexOf()`-> searches the array for the specified item, and returns its position.
                     Returns **-1** if the item is not found.

```javascript
if($(this).text().indexOf("★")!=-1){
   var a = $(this).text().split("★");
   $(this).text(a.slice(1,2));
   var index = Array.indexOf($(this).text());
   Array.splice(index,1);
}else{
   Array.push($(this).text());
   $(this).text("★"+$(this).text());
}
```
