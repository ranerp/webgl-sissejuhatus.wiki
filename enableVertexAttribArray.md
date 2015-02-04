Lülitab sisse tipuatribuudi(positsioon, normaalvektor, värv) massiivi tipupuhvris (vaat [Renderdamise järjekord](Renderdamise-järjekord)).

```
void enableVertexAttribArray(index);
```

## Näide
```
//Loome WebGLProgram objekti, kuhu saab kompileeritud varjundajad külge pookida
var shaderProgram = gl.createProgram();

... 

//Määrame programmi, mida hetkel kasutada renderdamiseks
gl.useProgram(shaderProgram);

//Saame indeksi, mis näitab kus asub meie programmis kasutatavas tipuvarjundajas
//olev tipuatribuut nimega a_VertexPosition. 
var a_VertexPositionLocation = gl.getAttribLocation(shaderProgram, "a_VertexPosition")

...

//Massiiv, mis sisaldab tippe, mida tahame renderdada. 3 tippu ehk 1 kolmnurka (kui kasutame gl.TRIANGLES)
var myVerticesData = [
   0.0,  1.0, 0.0
  -1.0, -1.0, 0.0,
   1.0, -1.0, 0.0
];

//Loome puhvri, kuhu salvestada tipuandmed
var vertexBuffer = gl.createBuffer();

//Seome antud puhvri kontekstiga, et sellega operatsioone teha
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);

//Saadame andmed puhvrisse
gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(myVerticesData), gl.STATIC_DRAW);

//Määrame, kus antud tipuatribuut meie poolt kontekstiga seotud puhvris asub. 
gl.vertexAttribPointer(a_VertexPositionLocation, 3, gl.FLOAT, false, 0, 0)

//Aktiveerime eelpool küsitud atribuudi
gl.enableVertexAttribArray(a_VertexPositionLocation);

//Renderdame tipud
gl.drawArrays(gl.TRIANGLES, 0, 3)
```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302400(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glEnableVertexAttribArray.xml