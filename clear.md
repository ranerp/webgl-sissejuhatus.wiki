Funktsiooni väljakutsumisel puhastatakse puhver

```
gl.clear(gl.DEPTH_BUFFER_BIT | gl.COLOR_BUFFER_BIT))
```

Antud meetod kutsutakse välja tavaliselt pärast meetodit **clearColor()**. Meetodi abil on võimalik defineerida, mis puhvrid kaadripuhvrist puhastatakse.

> Kaadripuhver ise sisaldab endas mitut puhvrit, mis säilitavad erinevaid andmeid: värv, sügavus jne.

* _DEPTH_BUFFER_BIT_ - puhastab sügavuspuhvrist.
* _COLOR_BUFFER_BIT_ - puhastab värvipuhvri.