WebGL pipeline või renderdamise pipeline on rida samme, mis tuleb läbida, et ekraanile mingi objekt renderdada. Siin anname lihtsustatud ülevaate sammudest, mida tuleb teada, et antud materjalis kasutatavast koodist aru saada.

![**Joonis 1** WebGL pipeline](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/webgl-pipeline.png)

**Joonis 1** WebGL pipeline

1. WebGL API abil laetakse tipupuhvrisse (VBO - _Vertex Buffer Object_) tipuandmeid (positsioon, normaalvektor, värv).
1. WebGL API abil defineeritakse ühtsed muutujad, mida on võimalik kasutada kõikides varjundajates. Ühtsed muutujad jäävad kõikide sammude vältel samaks.
1. Lagivarjundajates kasutatavad atribuudid (positsioon, normaalvektor, värv) viitavad tipupuhvris asuvatele andmetele.
1. Lagivarjundajas teostatud arvutusi on võimalik muutlikke muutujate abil pikslivarjundajasse edasi anda.
1. Pikslivarjundajast väljub nt sügavus (depth) ja värvus. Väljuv väärtus kirjutatakse potentsiaalselt kaadripuhvrisse (FBO - _Frame Buffer Object_).

Pipeline algab sellega, et üks või mitu tipupuhvrit täidetakse tipuatribuutidega. Tipuatribuutideks võivad olla positsioon, positsiooni või kolmnurga normaalvektor, antud tipu värvus või värvused. Tipupuhvrid, mis varustavad pipeline'i andmetega nimetatakse tipumassiiviks (_vertex array_). Lisaks tipumassiivile antakse pipeline'le kaasa elementide massiiv (_element array_). Antud massiiv sisaldab endas informatsiooni (indekseid) selle kohta, millised tipumassiivi tipud tuleks töö käigus ette võtta ja millised tipud moodustavad omavahel kolmnurga.

Järgnevalt rakendatakse iga tipu peal lagivarjundaja programmi. Antud programmi on võimalik programmeerijal ise defineerida. Lagivarjundajast väljuvad tipud (muutuja gl_Position) ühendatakse ja nendest moodustuvad kolmnurgad või jooned (kolmnurgad moodustatakse vastavalt elementide massiivis antud järjekorrale). Antud etappi kutsutakse primitiivide montaažiks (_primitive assembly_).

Iga kolmnurk, mis väljub montaažist läbib pügamise (_clipping_). Pügamise käigus kontrollitakse, kas mingi osa kolmnurgast asetseb vaateaknast väljaspool või mitte. Juhul kui mingi osa kolmnurgast asetseb aknast väljaspool, jagatakse kolmnurk väiksemateks tükkideks. Täiesti väljaspool asetsev kolmnurk visatakse ära. 

Aknas asuvad kolmnurgad saadetakse edasi rasteriseerimisele. Rasteriseerimise käigus tehakse kindlaks fragmendid (ühele pikslile võib vastate mitu fragmenti, mille põhjal määratakse lõpuks piksli värvus), mis paiknevad kolmnurga sees. Antud fragmendid saadetakse pikslivarjundajasse.

Pikslivarjundaja programm defineeritakse programmeerija poolt ja tema eesmärk on määrata iga fragmendi värvus, mis saadetakse potentsiaalselt kaadripuhvrisse.
 
## Lisamaterjal

* GLSL Programming/OpenGL ES 2.0 Pipeline - http://en.wikibooks.org/wiki/GLSL_Programming/OpenGL_ES_2.0_Pipeline
* Rendering Pipeline Overview - https://www.opengl.org/wiki/Rendering_Pipeline_Overview
* OpenGL SuperBible Sixth Edition. _Chapter 3 - Following the Pipeline_.

### Märkused

* WebGL pipeline erineb OpenGL'i omast selle poolest, et puudub _Tessellation_ etapp ja geomeetriavarjundaja.
* Fragmenti võib vaadelda, kui andmeid, mida on vaja, et moodustada piksel. Fragment sisaldab endas lisaks muud informatsiooni, mille põhjal on võimalik teha järelduse, kas kirjutada uus piksel kaadripuhvrisse või mitte.

   