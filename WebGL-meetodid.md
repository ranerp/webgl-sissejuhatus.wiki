Antud peatükis seletame lahti erinevad WebGL meetodid, mida hakkame praktilises osas kasutama.

## **activeTexture()** - Määrab, mis tekstuur aktiveerida

## **attachShader()**

## **bindBuffer** - Seob antud puhvri WebGL kontekstiga

## ****

## **bindTexture()** - Seob antud tekstuuri WebGL kontekstiga


## **clearColor()** - Puhvri puhastusvärvus
```
gl.clearColor(0.0, 0.0, 0.0, 1.0);
```

Meetodi abil on võimalik defineerida värv, millega iga kaadri lõpus meetodiga **clear()** puhver täidetakse.

## **clear()** - Puhvri puhastamine
```
gl.clear(gl.DEPTH_BUFFER_BIT | gl.COLOR_BUFFER_BIT))
```

Antud meetod kutsutakse välja tavaliselt pärast meetodit **clearColor()**. Meetodi abil on võimalik defineerida, mis puhvrid kaadripuhvrist puhastatakse.

> Kaadripuhver ise sisaldab endas mitut puhvrit, mis säilitavad erinevaid andmeid: värv, sügavus jne.

* _DEPTH_BUFFER_BIT_ - puhastab sügavuspuhvrist.
* _COLOR_BUFFER_BIT_ - puhastab värvipuhvri.


## **colorMask()** - Saab määrata, mis värvid kirjutatakse kaadripuhvrisse

## **enableVertexAttribArray()**

## **enable()** - Funktsionaalsuse sisselülitamine 
```
gl.enable(gl.DEPTH_TEST)
```

Kuna WebGL'i võib vaadelda kui lõplikku automaati on antud meetodi abil võimalik sisse või välja lülitada erinevat funktsionaalsust. Mõningad funktsionaalsuse on järgmised:
* _GL_BLEND_ - Pikslivarjundajas arvutatud värvus segatakse kaadripuhvri värvipuhvris oleva väärtusega.
* _GL_CULL_FACE_ - Olenevalt, mis järjekorras on hulktahukad (_polygon_) keritud, heidetakse nad kaadrist välja.
* _GL_DEPTH_TEST_ - Kontrollitakse fragmendi/piksli sügavusväärtus, et otsustada, kas kirjutada antud väärtus kaadripuhvrisse või mitte.
* 

## **disable** - Funktsionaalsuse väljalülitamine
```
gl.disable(gl.DEPTH_TEST)
```

## **getContext()** - WebGL konteksti loomine
```
gl = canvas.getContext("webgl") || canvas.getContext("webgl-experimental"); 
```

HTML5's on võimalik **canvas.getContext(contextType, contextAttributes)** meetodi abil võimalik luua objekt, mille abil antud elementi joonistada. Kasutades parameetriks **"webgl"** või **webgl-experimental** luuakse **WebGLRenderingContext**. Antud kontekstile on võimalik ligipääseda ainult veebilehitsejaga, milles on implementeeritud **WebGL versioon 1 (OpenGL ES 2.0)**.

Andes **getContext** meetodisse parameetriks _"webgl2"_ on võimalik luua ka versioon 2. kontekst, kuid hetkel on see toetatud vaid Mozilla Firefox's.

## **viewport()** - WebGL konteksti resolutsiooni muutmine
```
viewport(int x, int y, long width, long height)
``` 

Antud meetodi abil spetsifitseeritakse vaateakna suuruse. Antud meetod tuleb välja kutsuda enne mõnda joonistamiskutsumust (_drawArrays_, _drawElements_). Joonistuspuhvri/kaadripuhvri suurus oleneb vaateakna suurusest.

## **texParameter*()**

## **uniform*()**
