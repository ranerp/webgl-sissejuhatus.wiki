Määrab varjundajas kasutatava lähtekoodi
```
void shaderSource(shader, sourceCode);
```

##Näide
```
//Loome tipuvarjundaja
var vertexShader = gl.createShader(gl.vertexShader);

//Määrame varjundaja lähtekoodi
gl.shaderSource(vertexShader, vertexShaderSource);

//Kompileerime varjundaja
gl.compileShader(vertexShader);

...

//Lisame varjundaja programmi ja nüüd saame seda kasutada renderdamise järjekorras
```

##Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302434(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glShaderSource.xml