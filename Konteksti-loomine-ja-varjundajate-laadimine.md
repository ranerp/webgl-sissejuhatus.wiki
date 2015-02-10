##Informatsioon
**Avada:** _lesson00/main.js_ ja _utils/shaderprogramloader.js_.

##Konteksti loomine
Enne kui saame WebGL'i kasutada on vaja luua kontekst, mis võimaldab meil seda kasutada. Konteksti küsime HTML5 **Canvas** elemendilt [**getContext()**](getContext) meetodi abil. Juhul kui veebilehitseja toetab WebGL'i on meil võimalik nüüd kasutada antud API't.

Kui kontekst luuakse on mõistlik koheselt seadistada meetodiga [**viewport()**](viewport) vaateakna suurus. Kui vaateakna mõõtmed muutuvad on vaja antud meetod uuesti välja kutsuda.     

##Varjundajate laadimine
Kuna renderdamise järjekorras (vt [Renderdamise järjekord](Renderdamise järjekord)) on meil võimalik defineerida programmid (vt [Varjundajad](Varjundajad)), mis GPU's jooksevad on meil vaja need kuidagi defineerida ja kontekstiga siduda. Sellejaoks luuakse _WebGLProgram_ objekt, millega on võimalik siduda tipu- ja pikslivarjundaja. Varjundajad on vaja aga kirjutada inimesele mõistlikumas keeles kui seda on binaarkood ja seega on need vaja enne GPU'sse saatmist kompileerida. Varjundajate lähtekoodi on mõistlik hoida serveris, kuskil eraldi kaustas ja eraldi failides. Ennekõike seetõttu, et lõpuks võib varjundajaid olla päris palju ja lihtsalt _HTML_'i kirjutada ei ole mõistlik.  

Varjundajaid laeme asünkroonselt (vaata failist shaderprogramloader.js). Antud materjalis kasutame laadimiseks **jQuery.ajax()** meetodit ja _callback_ funktsiooni, mis kutsutakse välja siis, kui programmis olevad varjundajad on kompileeritud ja programmiga seotud. Renderdamise järjekorras on tähtis, et enne joonistamist oleks kontekstiga seotud töötav _WebGLProgram_.

Kuna laadimiseks kasutatav kood võib jääda suhteliselt segaseks seletame, mis meetodit on vaja kutsuda, et programm saaks laetud:

1. Esiteks loome programmi  [**createProgram()**](createProgram) meetodi abil.
1. Kui lähtekood on laetud on vaja luua uus varjundaja meetodi [**createShader()**](createShader) abil.
1. Järgmiseks on vaja antud varjundajas määrata lähtekood [**shaderSource()**](shaderSource) meetodiga.
1. Kui lähtekood on määratud, tuleb kood ka kompileerida kasutades meetodit  [**compileShader()**](compileShader).
1. Kompileeritud varjundajad seome programmiga [**attachShader()**](attachShader) meetodi abil.
1. Kui kõik sammud on tehtud on võimalik renderdamisel antud programmi kasutada sidudes selle kontekstiga [**useProgram()**](useProgram)