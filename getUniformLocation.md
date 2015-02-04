Antud meetod tagastab WebGLProgram objekti varjundajas oleva ühtse muutuja (_uniform_) asukoha/indeksi.

```
WebGLUniformLocation getUniformLocation(shaderProgram, name);
```

## Näide
```

//Tipuvarjundaja
var vertexShader = "
  uniform float u_Value;

  void main() {
    gl_Position = vec4(1.0, 1.0, 1.0, 1.0);
  }  
";

//Loome WebGLProgram objekti, mida renderdamisel kasutame
var shaderProgram = gl.createProgram();

...

Kompileerime ja lisame varjundajad eelpool defineeritud programmi

...

//Saame tipuvarjundajas defineeritud ühtse muutuja asukoha. 
var u_ValueLocation = gl.getUniformLocation(shaderProgram, "u_Value");

...

//Määrame mingi juhusliku väärtuse
var value = 9000;

//Määrame hetkel aktiveeritud programmi ühtsesse muutujasse u_Value väärtuse 9000
gl.uniform1f(u_ValueLocation, value);

...

//Renderdame mingid andmed. Varjundajates on nüüd ühtses muutujas u_Value väärtus 9000
gl.drawArrays(gl.TRIANGLES, 0, 3);

```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302424(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glGetUniformLocation.xml