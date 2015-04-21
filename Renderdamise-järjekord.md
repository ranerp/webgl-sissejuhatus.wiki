_Rendering pipeline_ või renderdamise järjekord on rida samme, mis tuleb läbida, et ekraanile mingi objekt renderdada (Khronos Group, 2015). Siin anname lihtsustatud ülevaate sammudest, mida tuleb teada, et materjalis kasutatavast koodist aru saada.

> Pea meeles! WebGL tegeleb renderdamise järjekorras vaid osaga, mida oleks käsitsi mõttetu teha. Võrreldes vana OpenGL API'iga ei oma ta mingit kontseptsiooni ruumist, valgusest, objektidest, vaid renderdab seda, mis talle ette söödetakse. Seetõttu on meil olemas ka varjundajad, kus me saame vahepeal andmetega manipuleerida.

![**Joonis 1** Renderdamise järjekord](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/webgl-pipeline.png)

**Joonis 1** Renderdamise järjekord

1. WebGL API abil laetakse tipupuhvrisse (VBO - _Vertex Buffer Object_) tipuandmeid (positsioon, normaalvektor, värv).
1. WebGL API abil defineeritakse ühtsed muutujad, mida on võimalik kasutada kõikides varjundajates. Ühtsed muutujad jäävad kõikide sammude vältel samaks.
1. Tipuvarjundajas kasutatavad atribuudid (positsioon, normaalvektor, värv) viitavad tipupuhvris asuvatele andmetele.
1. Tipuvarjundajas teostatud arvutusi on võimalik muutlikke muutujate abil pikslivarjundajasse edasi anda.
1. Pikslivarjundajast väljub nt sügavus (depth) ja värvus. Väljuv väärtus kirjutatakse potentsiaalselt kaadripuhvrisse (FBO - _Frame Buffer Object_).

Järjekord algab sellega, et üks või mitu tipupuhvrit täidetakse tipuatribuutidega. Tipuatribuutideks võivad olla positsioon, positsiooni või kolmnurga normaalvektor, tipu värvus või värvused. Tipupuhvrid, mis varustavad järjekorda andmetega nimetatakse tipumassiiviks (_vertex array_). Lisaks tipumassiivile antakse järjekorda kaasa elementide massiiv (_element array_). See massiiv sisaldab endas informatsiooni (indekseid) selle kohta, millised tipumassiivi tipud tuleks töö käigus ette võtta ja millised tipud moodustavad omavahel kolmnurga.

Järgnevalt rakendatakse iga tipu peal tipuvarjundaja programmi. Programmi on võimalik programmeerijal ise defineerida. Tipuvarjundajast väljuvad tipud (muutuja gl_Position) ühendatakse ja nendest moodustuvad kolmnurgad või jooned (kolmnurgad moodustatakse vastavalt elementide massiivis defineeritud järjekorrale). Seda etappi kutsutakse primitiivide montaažiks (_primitive assembly_).

Iga kolmnurk, mis väljub montaažist läbib pügamise (_clipping_). Pügamise käigus kontrollitakse, kas mingi osa kolmnurgast asetseb vaateaknast väljaspool või mitte. Juhul kui mingi osa kolmnurgast asetseb aknast väljaspool, jagatakse kolmnurk väiksemateks tükkideks. Täiesti väljaspool asetsev kolmnurk visatakse ära. 

Aknas asuvad kolmnurgad saadetakse edasi rasteriseerimisele. Rasteriseerimise käigus tehakse kindlaks fragmendid (ühele pikslile võib vastate mitu fragmenti, mille põhjal määratakse lõpuks piksli värvus), mis paiknevad kolmnurga sees. Fragmendid saadetakse pikslivarjundajasse.

Pikslivarjundaja programm defineeritakse programmeerija poolt ja tema eesmärk on määrata iga fragmendi värvus, mis saadetakse potentsiaalselt kaadripuhvrisse.
 
## Lisamaterjal

* http://en.wikibooks.org/wiki/GLSL_Programming/OpenGL_ES_2.0_Pipeline
* https://www.opengl.org/wiki/Rendering_Pipeline_Overview
* OpenGL SuperBible Sixth Edition. _Chapter 3 - Following the Pipeline_.

### Märkused

* WebGL järjekord erineb OpenGL'i omast selle poolest, et puudub _Tessellation_ etapp ja geomeetriavarjundaja.
* Fragmenti võib vaadelda kui andmeid, mida on vaja, et moodustada piksel. Fragment sisaldab endas lisaks muud informatsiooni, mille põhjal on võimalik teha järelduse, kas kirjutada uus piksel kaadripuhvrisse või mitte.

   