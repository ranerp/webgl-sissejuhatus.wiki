Kompileerib _string_'i kujul oleva varjundaja binaarsesse vormi, mida saab WebGLProgram objekt kasutada.

```
void compileShader(shader);
```

## Näide
```
//String, mis sisaldab endas koodi, mis käivitatakse tipuvarjundajas
var vertexShaderString = "
     precision mediump;
     attribute vec3 a_Position;
     
     void main() {
         gl_Position = vec4(a_Position, 1.0);
     }
   ";

//Loon tipuvarjundaja 
var vertexShader = gl.createShader(gl.VERTEX_SHADER);

//Annan varjundajale andmed
gl.shaderSource(shader, vertexShaderString);

//Kompileerin varjundaja binaarsesse vormi
gl.compileShader(shader);

...

//Edasi seotakse binaarsesse vormi viidud varjundaja WebGLProgram objektiga 

```

Vaata ka [linkProgram näide](linkProgram#näide)

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302379(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glCompileShader.xml