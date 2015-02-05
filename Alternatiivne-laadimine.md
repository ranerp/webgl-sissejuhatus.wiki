## Javascript'i laadimine
Node.js'ga kasutame **browserify** moodulit, et veebilehitsejates Javascript faile laadida. Kui kasutada Apache't on Javascript failide laadimiseks kaks võimalust:

* Võimalik on laadida traditsiooniliselt. Kui kasutad sellist lähenemist on vaja jälgida, et fail, mida kasutatakse teises, oleks enne laetud.
  ```
  <script src="<faili asukoht>"></script>
  ```
* Kompileerida või kopeerida kõik failid ühtseks Javascript failiks. 

## Varjundajate laadimine
Juhul kui kasutate Apache serverit on siin välja toodud näited, kuidas saaks varjundajaid programmi laadida.

### **jQuery.ajax()**
```
//Loome varjundaja
var vertexShader = gl.createShader();

//Küsime vastavat varjundajat serverist
jQuery.ajax({
  type: "GET",
  url: <varjundaja relatiivne/absoluutne asukoht nt "assets/vertex.shader">
  async: false,
  success: function(data) {
     //Määrame varjundaja lähtekoodi ja kompileerime selle
     gl.shaderSource(vertexShader, data);
     gl.compileShader(vertexShader);  
  };
});
```

### **HTML'is**

HTML
```
<script id="shader-vs" type="x-shader/x-vertex">
// Tipuvarjundaja kood siia
</script>
<script id="shader-fs" type="x-shader/x-fragment">
//Pikslivarjundaja kood siia
</script>
```

Javascript
````
//Tipuvarjundaja
var vertexShader = document.getElementById("shader-vs");

Lagivarjundaja
var fragmentShader = document.getElementById("shader-fs");

//Loome programmi
var shaderProgram = gl.createProgram();

gl.attachShader(shaderProgram, getShader(vertexShader));
gl.attachShader(shaderProgram, getShader(fragmentShader));

function getShader(shaderScript) {
//Laeb kompileerib ja tagastab varjundaja
};
````