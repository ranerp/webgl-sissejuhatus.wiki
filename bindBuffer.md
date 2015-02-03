Seob defineeritud puhvri WebGL kontekstiga. Eelmine puhver, mis oli kontekstiga seotud, seotakse lahti. Puhver sisaldab arvväärtuseid näiteks kolmnurga tippe või värve.
```
void bindBuffer(target, buffer);
```

## Näide
```
//Loome uue puhvri kuhu andmeid salvestada
var myBuffer = gl.createBuffer()

var myVerticesData = [
   0.0,  1.0, 0.0
  -1.0, -1.0, 0.0,
   1.0, -1.0, 0.0
];

//Seome kontekstiga puhvri, mis sisaldab tippe, mida ekraanile joonistada
gl.bindBuffer(gl.ARRAY_BUFFER. myBuffer);

//Täidame eelpool seotud puhvri andmetega, mis tulevad üleval defineeritud massiivist
gl.bufferData(gl.ARRAY_BUFFEr, new Float32Array(myVerticesData), gl.STATIC_DRAW);

...

//Renderdame antud tipud. Viimane parameeter 3 näitab mitu kolmnurka tahame renderdada. 
gl.drawArrays(gl.TRIANGLES, 0, 3)
```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302365(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glBindBuffer.xml