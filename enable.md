Meetodi abil on võimalik funktsionaalsust sisse lülitada

```
gl.enable(gl.DEPTH_TEST)
```

Kuna WebGL'i võib vaadelda kui lõplikku automaati on antud meetodi abil võimalik sisse või välja lülitada erinevat funktsionaalsust. Mõningad funktsionaalsuse on järgmised:
* _GL_BLEND_ - Pikslivarjundajas arvutatud värvus segatakse kaadripuhvri värvipuhvris oleva väärtusega.
* _GL_CULL_FACE_ - Olenevalt, mis järjekorras on hulktahukad (_polygon_) keritud, heidetakse nad kaadrist välja.
* _GL_DEPTH_TEST_ - Kontrollitakse fragmendi/piksli sügavusväärtus, et otsustada, kas kirjutada antud väärtus kaadripuhvrisse või mitte.
* 