WebGL pipeline või renderdamise pipeline on rida samme, mis tuleb läbida, et ekraanile mingi objekt renderdada. Siin anname lihtsustatud ülevaate sammudest, mida tuleb teada, et antud materjalis kasutatavast koodist aru saada.

![**Joonis 1** WebGL pipeline](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/webgl-pipeline.png)

**Joonis 1** WebGL pipeline

1. WebGL API abil laetakse tipupuhvrisse (VBO - Vertex Buffer Object) tipuandmeid (positsioon, normaalvektor, värv).
1. WebGL API abil defineeritakse ühtsed muutujad, mida on võimalik kasutada kõikides varjundajates. Ühtsed muutujad jäävad kõikide sammude vältel samaks.
1. Lagivarjundajates kasutatavad atribuudid (positsioon, normaalvektor, värv) viitavad tipupuhvris asuvatele andmetele.
1. Lagivarjundajas teostatud arvutusi on võimalik muutlikke muutujate abil pikslivarjundajasse edasi anda.
1. Pikslivarjundajast väljub nt sügavusväärtus (depth) ja värvus. Väljuv väärtus kirjutatakse potentsiaalselt kaadripuhvrisse (FBO - Frame Buffer Object). 

