##Informatsioon
**Avada:** _lesson00/main.js_ ja _utils/shaderprogramloader.js_.

##Konteksti loomine
Enne kui saame WebGL'i kasutada on vaja luua kontekst, mis võimaldab meil seda kasutada. Konteksti küsime HTML5 **Canvas** elemendilt [**getContext()**](getContext) meetodi abil. Juhul kui veebilehitseja toetab WebGL'i on meil võimalik nüüd kasutada antud API't.

Kui kontekst luuakse on mõistlik koheselt seadistada meetodiga [**viewport()**](viewport) vaateakna suurus. Kui vaateakna mõõtmed muutuvad on vaja antud meetod uuesti välja kutsuda.     

##Varjundajate laadimine
Varjundajaid laeme asünkroonselt (vaata failist shaderprogramloader.js). Antud materjalis kasutame laadimiseks **jQuery.ajax()** meetodit ja _callback_ funktsiooni, mis kutsutakse välja siis, kui programmis olevad varjundajad on kompileeritud ja programmiga seotud. Renderdamise järjekorras on tähtis, et enne joonistamist oleks kontekstiga seotud töötav _WebGLProgram_.