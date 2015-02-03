Lisab defineeritud varjundaja WebGLProgram objekti külge.
```
void attachShader(program, shader);
```

## Näide
```
//Loome WebGLProgram objekti
var program = gl.createProgram();

//Seome tipuvarjundaja loodud programmiga
gl.attachShader(program, vertexShader);

//Seome pikslivarjundaja loodud programmiga
gl.attachShader(program, fragmentShader);
```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302364(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glAttachShader.xml