Meetodi abil määrame WebGLProgram objekti, mida renderdamisel kasutada.
```
void useProgram(shaderProgram);
```
## Näide
```
var shaderProgram = gl.createProgram();

...

Kompileerime ja seome varjundajad loodud programmiga.

...

Puhvrite loomine ja neile andmete andmine.
...

//Määrame programmi, mida renderdamisel kasutada
gl.useProgram(shaderProgram);

//Renderdame mingit tipud. Renderdamise järjekorras kasutame eelpool defineeritud
//programmi ja temaga seotud varjundajaid
gl.drawArrays(gl.TRIANGLES, 0, 3);

```

Vaata ka [linkProgram näide](linkProgram#näide)

## Lisamaterjal
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glUseProgram.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302459(v=vs.85).aspx