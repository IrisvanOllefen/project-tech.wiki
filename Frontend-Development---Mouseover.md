# Frontend Development exercise: Mouseover

Here is how I solved the mouseover exercise from the Eloquent JavaScript book:

``` html
<style>
  .trail { 
    position: absolute;
    height: 6px; width: 6px;
    border-radius: 3px;
    background: teal;
  }
  body {
    height: 300px;
  }
</style>

<div class="trail"> </div>
<div class="trail"> </div>
<div class="trail"> </div>
<div class="trail"> </div>
<div class="trail"> </div>
<div class="trail"> </div>
<div class="trail"> </div>
<div class="trail"> </div>

<script>

var elements = document.querySelectorAll(".trail");
  
  let i = 0
  document.querySelector("body").addEventListener("mousemove", (event) => {
    if (i >= elements.length) {
      i = 0;
      
    }
    var element = elements[i];
console.log(i);
    console.log(element);
    element.style.top = event.offsetY + "px"    
    element.style.left = event.offsetX + "px"

    // console.log(event.offsetX, event.offsetY
    
    i++    
  });
  
  
</script>
```