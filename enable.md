Meetodi abil on võimalik funktsionaalsust sisse lülitada

```
void gl.enable(gl.DEPTH_TEST);
```

Kuna WebGL'i võib vaadelda kui lõplikku automaati on antud meetodi abil võimalik sisse või välja lülitada erinevat funktsionaalsust. Mõningad funktsionaalsuse on järgmised:
* _GL_BLEND_ - Pikslivarjundajas arvutatud värvus segatakse kaadripuhvri värvipuhvris oleva väärtusega.
* _GL_CULL_FACE_ - Olenevalt, mis järjekorras on hulktahukad (_polygon_) keritud, heidetakse nad kaadrist välja.
* _GL_DEPTH_TEST_ - Kontrollitakse fragmendi/piksli sügavusväärtus, et otsustada, kas kirjutada antud väärtus kaadripuhvrisse või mitte.

## Näide
```
...

//Lülitab sisse pikslite sügavuse võrdlemise, mistõttu sügavusväärtuseid kirjutatakse kaadripuhvri sügavuspuhvrisse.
gl.enable(gl.DEPTH_TEST);

//Määrab sügavustesti funktsiooniks vähima ehk uus sügavusväärtus kirjutatakse juhul, kui seal olev väärtus on suurem. 
gl.depthFunc(gl.LESS);

...

//Toimub renderdamine, kus renderdamise järjekorras täidetakse kaadripuhvri värvi- ja sügavuspuhvrid.

```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302399(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glEnable.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302390(v=vs.85).aspx