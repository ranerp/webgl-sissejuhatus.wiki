Seob defineeritud tekstuuri WebGL kontekstiga. Sidudes tekstuuri kontekstiga on meil võimalik muuta tekstuuri parameeterid ehk kuidas tekstuur käituma peaks. Kui me tahame mingit pilti sellessetekstuuri laadida peame selle kindlasti enne siduma.

```
void bindTexture(target texture object);
```

## Näide
```
//Loome tekstuuri, mis mingisugust pilti hoidma hakkab
var texture = gl.createTexture();

//Seome tekstuuri kontekstiga
gl.bindTexture(gl.TEXTURE_2D, texture);

//Laeme pildi tekstuuri.
gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGB, gl.RGB, gl.UNSIGNED_BYTE, imageObject);

//Seadistame pildi parameetrid 
gl.texParameterf(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.REPEAT);
gl.texParameterf(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.REPEAT);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.NEAREST);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.NEAREST);
```

## Lisamaterjal
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glBindTexture.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302368(v=vs.85).aspx
* https://msdn.microsoft.com/en-us/library/ie/dn302436(v=vs.85).aspx 

