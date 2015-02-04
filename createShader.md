Loob WebGLShader objekti, mis on tühi. Pärast antud meetodi kasutamist tuleb välja kutsuda meetodid, mis täidavad ja kompileerivad antud varjundaja lähetkoodi.
```
WebGLShader createShader(type);
```

# Näide
```
//String, mis sisaldab endas koodi, mis käivitatakse tipuvarjundajas
var vertexShaderString = "
     precision mediump;
     attribute vec3 a_Position;

     void main() {
         gl_Position = vec4(a_Position, 1.0);
     }
   ";

//Loome WebGLShader objekti
var shader = gl.createShader(gl.VERTEX_SHADER);

//Määrame antud varjundaja lähtekoodi
gl.shaderSource(shader, vertexShaderString);

//Kompileerime lähtekoodi binaarsesse vormi
gl.compileShader(shader);

...

//Varjundaja lisatakse WebGLProgram objekti, mida saab renderdamise järjekorras kasutada.
```

Vaata ka [linkProgram näide](linkProgram#näide)

# Lisamaterjal 
* https://msdn.microsoft.com/en-us/library/ie/dn302386(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glShaderSource.xml