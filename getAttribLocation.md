Meetodi abil on võimalik WebGLProgram objektist saada tipuatribuudi asukoha/indeksi.
```
Number getAttribLocation(shaderProgram, name);
```

## Näide
```
//Tipuvarjundaja
var vertexShader = "
  attribute vec3 a_Position;

  void main() {
    gl_Position = vec4(a_Position, 1.0);
  }  
";

//Massiiv, mis sisaldab tippe, mida tahame renderdada. 3 tippu ehk 1 kolmnurka (kui kasutame gl.TRIANGLES)
var myVerticesData = [
   0.0,  1.0, 0.0
  -1.0, -1.0, 0.0,
   1.0, -1.0, 0.0
];

//Loome WebGLProgram objekti, mida renderdamisel kasutame
var shaderProgram = gl.createProgram();

...

Loome tipupuhvri ja täidame selle andmetega.
Kompileerime ja lisame varjundajad eelpool defineeritud programmi.

...

//Saame tipuvarjundajas defineeritud atribuudi indeksi/asukoha. 
var a_ValueLocation = gl.getAttribLocation(shaderProgram, "u_Position");

//Määrame, kus antud tipuatribuut meie poolt kontekstiga seotud puhvris asub. 
gl.vertexAttribPointer(a_VertexPositionLocation, 3, gl.FLOAT, false, 0, 0)

//Aktiveerime eelpool küsitud atribuudi, et seda saaks renderdamise järjekorras kasutada
gl.enableVertexAttribArray(a_VertexPositionLocation);

//Renderdame kaadripuhvrisse. Tipuvarjundaja muutujasse a_Position on võimalik nüüd antud andmed kätte saada.
gl.drawArrays(gl.TRIANGLES, 0, 3);
```
## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302408(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glGetAttribLocation.xml