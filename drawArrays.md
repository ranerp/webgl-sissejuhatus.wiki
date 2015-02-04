Meetod, mis renderdab eelpool defineeritud ja seotud WebGLProgram objekti ja tipuandmete põhjal geomeetrilised primitiivid(kolmnurgad, jooned või hoopiski kolmnurkade lehvik...).

```
void drawArrays(mode/primitve type, first element in array, number of primitives to render);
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
gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(myVerticesData), gl.STATIC_DRAW);

...

//Renderdame antud tipud. Viimane parameeter 3 näitab mitu kolmnurka tahame renderdada. 
gl.drawArrays(gl.TRIANGLES, 0, 3)
```

## Lisamaterjal
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glDrawArrays.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302395(v=vs.85).aspx