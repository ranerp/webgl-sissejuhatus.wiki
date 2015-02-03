Antud meetodi abil luuakse WebGL kontekst.

```
gl = canvas.getContext("webgl") || canvas.getContext("webgl-experimental"); 
```

HTML5's on võimalik **canvas.getContext(contextType, contextAttributes)** meetodi abil võimalik luua objekt, mille abil antud elementi joonistada. Kasutades parameetriks **"webgl"** või **webgl-experimental** luuakse **WebGLRenderingContext**. Antud kontekstile on võimalik ligipääseda ainult veebilehitsejaga, milles on implementeeritud **WebGL versioon 1 (OpenGL ES 2.0)**.

Andes **getContext** meetodisse parameetriks _"webgl2"_ on võimalik luua ka versioon 2. kontekst, kuid hetkel on see toetatud vaid Mozilla Firefox's.