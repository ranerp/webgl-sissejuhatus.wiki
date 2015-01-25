WebGL pipeline's on kaks varjundajat, mida on võimalik programmeerida: lagivarjundaja ja pikslivarjundaja. Varjundajad on programmid, mis jooksevad otse graafikaprotsessoris. Programmide jooksutamiseks on vaja mõlemat tüüpi varjundajad kompileerida, siduda Programm Objekt'iga ja seejärel antud objekt aktiveerida.

> Uuri, mis etappidel varjundajad käivitatakse [WebGL pipeline](../WebGL-Pipeline) peatükist.

Varjundajates on võimalik ligi pääseda tekstuuridele, ühtsetele muutujatele (_uniforms_), ühtsete muutujate blokkidele (_uniform blocks_). Tuleb meeles pidada, et ressursside kasutamisel on piir ja tavaliselt on kindlalt ära määratud iga tüübi maksimaalne arv.

Varjundajaid kirjutatakse _OpenGL Shading Language_ (GLSL) abil, mis baseerub ANSI C keelel. WebGL pipeline kasutab _OpenGL ES Shading Language 1.0_ versiooni. GLSL on küll sarnane, kuid on mõeldud siiski paralleelselt jooksutamiseks ja teheteks maatriksite ja vektoritega.

> Kindlasti uurida ja kasutada WebGL juhendkaarti. Huvi korral võib põhjalikumalt uurida ka GLSL spetsifikatsiooni.

## Lagivarjundaja

Lagivarjundaja tegeleb iga tipu (punkt/koordinaat) töötlemisega. 

```
precision highp float;
attribute vec3 a_Position;

void main() {
    gl_Position = vec4(a_Position, 1.0);
}
```

## Pikslivarjundaja 

```
precision mediump float;

void main() {
   gl_FragColor = vec4(0.0, 1.0, 0.0, 1.0);
}
```

## Lisamaterjal

* WebGL juhendkaart - https://www.khronos.org/files/webgl/webgl-reference-card-1_0.pdf
* The OpenGL ES Shading Language 1.0 Specification - https://www.khronos.org/files/opengles_shading_language.pdf