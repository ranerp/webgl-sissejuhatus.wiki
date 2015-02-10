Loob tühja WebGLProgram objekti, millega seotakse tipu ja lagivarjundaja. Renderdamist ei toimu, kui pole ühtegi programmi kontekstiga seotud.
```
WebGLProgram createProgram();
```

##Näide
```
var program = gl.createProgram();

...

//Loome ja kompileerime varjundajad

...

//Seome varjundajad antud programmiga
gl.attachShader(program, vertexShader);
gl.attachShader(program, fragmentShader;

//Seome programmi kontekstiga, et seda renderdamisel kasutada
gl.useProgram(program);

```

##Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302384(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glCreateProgram.xml