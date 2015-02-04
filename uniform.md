Antud meetodite abil on võimalik määrata ühtse muutuja väärtus WebGLProgram objekti varjundajates. Meetodeid on mitmeid, mille lõpus olevad sümbolid **1f**, **1fv**, **1i**, **1iv**...**4f**, **4fv**, **4i**, **4iv** tähistavad ühtsete muutujate andmete tüüpe. Sümbolid tähendavad järgmist:
* numbrid **1 - 4**: mitu arvu kaas anda 
* **f või i** - kas tegu on täisarvu või ujukoma arvuga
* **v** - kas tegu on vektoriga

Maatriksite jaoks on eraldi meetodid: 
* **uniformMatrix2fv(location, 2x2 matrix)**
* **uniformMatrix3fv(location, 3x3 matrix)**
* **uniformMatrix4fv(location, 4x4 matrix)**  

Mõningad meetodid on järgmised:
* void uniform1f(location, number);
* void uniform1fv(location, vector(1.0));
* uniform3f(location, float x, float y, float z);
* uniform4fv(location, vector(1.0, 1.0, 1.0, 1.0));
* uniformMatrix2Fv(location, boolean transpose, 2x2 matrix);
* uniformMatrix4Fv(location, boolean transpose, 4x4 matrix); 

## Näide
Määrame ühe ujukoma arvu.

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
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glUniform.xml