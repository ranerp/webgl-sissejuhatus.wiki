Meetodi abil renderdatakse tipupuhvris olevad tipud kui geomeetrilised primitiivid(kolmnurgad, jooned või hoopiski kolmnurkade lehvik...).  Renderdamiseks kasutatakse tippe, mis on defineeritud elementide massiivi poolt, mis sisaldab tippude asukoha indekseid tipupuhvris.

```
void drawElements(mode/primitive type, number of indexes/elements in array, type, offset);
```

## Näide
```
//Loome uue puhvri kuhu tipuandmeid salvestada
var myVertexBuffer = gl.createBuffer()

//Tippude andmed. Sisaldavad ainult positsiooni
var myVerticesData = [
   -1.0, -1.0,  1.0,
    1.0, -1.0,  1.0,
    1.0,  1.0,  1.0,
   -1.0,  1.0,  1.0,
];

//Seome kontekstiga puhvri, mis sisaldab tippe, mida ekraanile joonistada
gl.bindBuffer(gl.ARRAY_BUFFER. myVertexBuffer);

//Täidame eelpool seotud puhvri andmetega, mis tulevad üleval defineeritud massiivist
gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(myVerticesData), gl.STATIC_DRAW);

//Loome puhvri, kuhu tippude indekseid salvestada
var myIndexBuffer = gl.createBuffer();

//Tippude indeksid
var myIndicesData = [
   0,  1,  2,
   0,  2,  3
];

//Määrame elementide(indeksite) arvu antud massiivis, mida tuleb teada allpool olevas meetodis drawElements
myIndexBuffer.numItems = 6;

//Seome kontekstiga puhvri, mis sisaldab tippude indekseid
gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, myIndexBuffer);

//Täidame eelpool seotud puhvri andmetega, mis tulevad üleval defineeritud indeksite massiivist
gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, new Uint16Array(myIndicesData), gl.STATIC_DRAW);

...

//Seome kontekstiga tippude puhvri ja määrame veretxAttribPointer abil tipuatribuudi
//(positsiooni) asukoha antud massiivis

...

//Renderdame elementide masiivi abil defineeritud tipud, mis tulevad tipupuhvrist
gl.drawElements(gl.TRIANGLES, myIndexBuffer.numItems, gl.FLOAT, false, 0, 0);
```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302396(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glDrawElements.xml