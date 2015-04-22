Renderdamise järjekorras on kaks varjundajat, mida on võimalik programmeerida: tipuvarjundaja ja pikslivarjundaja. Varjundajad on programmid, mis jooksevad otse graafikaprotsessoris. Programmide jooksutamiseks on vaja mõlemat tüüpi varjundajad kompileerida, siduda Programm Objekt'iga ja seejärel see objekt aktiveerida.

> Uuri, mis etappidel varjundajad käivitatakse [Renderdamise järjekord](Renderdamise-järjekord) peatükist.

Varjundajates on võimalik ligi pääseda tekstuuridele, ühtsetele muutujatele (_uniforms_), ühtsete muutujate blokkidele (_uniform blocks_). Tuleb meeles pidada, et ressursside kasutamisel on piir ja tavaliselt on kindlalt ära määratud iga tüübi maksimaalne arv.

Varjundajaid kirjutatakse _OpenGL Shading Language_ (GLSL) abil, mis baseerub ANSI C keelel. WebGL pipeline kasutab _OpenGL ES Shading Language 1.0_ versiooni. GLSL on küll sarnane, kuid on mõeldud siiski paralleelselt jooksutamiseks ja teheteks maatriksite ja vektoritega. (Khronos Group)

> Kindlasti uurida ja kasutada WebGL juhendkaarti. Huvi korral võib põhjalikumalt uurida ka GLSL spetsifikatsiooni.

## Tipuvarjundaja

Tipuvarjundaja tegeleb iga tipu (punkt/koordinaat) töötlemisega, mis saadakse tipupuhvrist. Tipupuhvrist töödeldakse tippe, millele elementide massiiv viitab. Tipuvarjundaja saab sisendist ühe tipu ja väljastab tipu ka väljundisse (Khronos Group, 2015). Tipuvarjundajasse on võimalik saata ka muid andmeid, mis on seotud tipuga, mida on siis võimalik kasutada programmis tipu töötlemiseks või edasi saatmiseks pikslivarjundajasse.

> Tipuvarjundaja on tavaliselt muutumatu sisendi suhtes. See tähendab, et samad sisendväärtused väljastavad alati samad väljundväärtused. 

```
precision highp float;
attribute vec3 a_Position;

void main() {
    gl_Position = vec4(a_Position, 1.0);
}
```

## Pikslivarjundaja
Pikslivarjundaja e fragmendivarjundaja tegeleb rasteriseerimisest saadud fragmendi töötlemisega (vt joonist 1). Pikslivarjundajasse saadetakse tipuvarjundajast saadud interpoleeritud väärtused (vt joonist 1).

> Üks tipp on punane (1.0, 0.0, 0.0) ja teine tipp on roheline (0.0, 1.0, 0.0). Kui fragment asub täpselt kahe tipu vahel, siis interpoleeritud värvus on kollane (0.5, 0.5, 0.0).

Pikslivarjundajast väljastatakse hulk värve, sügavusväärtus ja ka teisi parameetreid, mida me hetkel ei käsitle. Väljastamise kuju on järgmine:

`gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);`

![Interpoleerimine ja fragmendid](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/fragmentshader.png)

**Joonis 1** Interpoleerimine ja fragmendid

```
precision mediump float;

void main() {
   gl_FragColor = vec4(0.0, 1.0, 0.0, 1.0);
}
```

## Lisamaterjal

* WebGL juhendkaart - https://www.khronos.org/files/webgl/webgl-reference-card-1_0.pdf
* The OpenGL ES Shading Language 1.0 Specification - https://www.khronos.org/files/opengles_shading_language.pdf