Enne kui alustame praktikaga, valmistame ette keskkonna, kus on hea WebGL'ga arendada. Lisaks on vaja veenduda, et GPU ja veebilehitseja WebGL'i toetab.

**Veenduge, et teie veebilehitseja toetab WebGL'i** - http://webglreport.com/

Kindlasti on enamus lugejaid kasutanud Apache serverit nagu Wamp või midagi taolist. Antud materjalis kasutame serverina Node.js'i, mis võimaldab meil kasutada **glslify-live** moodulit, et reaalajas muuta varjundajaid ja kohe ka tulemusi näha.

> Kui mingil põhjusel ei soovi Node.js kasutada, siis on täiesti võimalik kasutada ka Apache serverit. Kõik näited töötavad ka ilma Node.js'ta, kuid siis on vaja lähtekoodi modifitseerida. Vaata [Alternatiivne laadimine](Alternatiivne-laadimine).  

Vaja on isntalleerida:
* **Node.js** - http://nodejs.org/
* **glslify-live** - 