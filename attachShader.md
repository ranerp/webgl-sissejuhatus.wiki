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
