Meetodi abil renderdatakse tipupuhvris olevad tipud kui geomeetrilised primitiivid(kolmnurgad, jooned või hoopiski kolmnurkade lehvik...).  Renderdamiseks kasutatakse tippe, mis on defineeritud elementide massiivi poolt, mis sisaldab tippude asukoha indekseid tipupuhvris.

```
void drawElements(mode/primitive type, number of indexes in array, type, offset);
```

## Näide
```
//Loome uue puhvri kuhu andmeid salvestada
var myVertexBuffer = gl.createBuffer()

//Tippude andmed
var myVerticesData = [
   -1.0, -1.0,  1.0,
    1.0, -1.0,  1.0,
    1.0,  1.0,  1.0,
   -1.0,  1.0,  1.0,
];



//Tippude indeksid
var myIndicesData = [
   0,  1,  2,
   0,  2,  3
];

//Seome kontekstiga puhvri, mis sisaldab tippe, mida ekraanile joonistada
gl.bindBuffer(gl.ARRAY_BUFFER. myBuffer);

//Täidame eelpool seotud puhvri andmetega, mis tulevad üleval defineeritud massiivist
gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(myVerticesData), gl.STATIC_DRAW);

...


```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302396(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glDrawElements.xml