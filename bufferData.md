Loob mälus puhvri ja saadab sinna andmed, parameetriks defineeritud massiivist. Kui massiivi ei ole defineeritud on puhvris olevad andmed 0.

```
void bufferData(target, size or data, usage);
```

Viimane 3 parameeter defineerib, kuidas antud andmeid hakatakse kasutama (Microsoft):
* _STATIC_DRAW_ - Andmed, ladustatakse ühe korra ja kasutatakse mitmeid kordi renderdamiseks.
* _DYNAMIC_DRAW_ - Andmeid ladustatakse mitmeid kordi ja kasutatakse mitmeid kordi renderdamiseks.
* _STREAM_DRAW_ - Andmeid ladustatakse ühe korra ja kasutatakse aega-ajalt.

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

//Renderdame antud tipud. Viimane parameeter 3 näitab mitu tippu on massiivis. 
gl.drawArrays(gl.TRIANGLES, 0, 3)
```

## Lisamaterjal
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glBufferData.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302373(v=vs.85).aspx