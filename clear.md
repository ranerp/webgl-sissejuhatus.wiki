Funktsiooni väljakutsumisel puhastatakse puhver

```
gl.clear(gl.DEPTH_BUFFER_BIT | gl.COLOR_BUFFER_BIT))
```

Antud meetod kutsutakse välja tavaliselt pärast meetodit **clearColor()**. Meetodi abil on võimalik defineerida, mis puhvrid kaadripuhvrist puhastatakse.

> Kaadripuhver ise sisaldab endas mitut puhvrit, mis säilitavad erinevaid andmeid: värv, sügavus jne.

* _DEPTH_BUFFER_BIT_ - puhastab sügavuspuhvrist.
* _COLOR_BUFFER_BIT_ - puhastab värvipuhvri.

## Näide
## Näide
```

//Määran puhastusvärvuseks musta 
gl.clearColor(0.0, 0.0, 0.0, 1.0);

//Puhastan sügavus- ja värvipuhvri
gl.clear(gl.DEPTH_BUFFER_BIT | gl.COLOR_BUFFER_BIT);

...
//Renderdame antud tipud. Viimane parameeter 3 näitab mitu kolmnurka tahame renderdada. 
gl.drawArrays(gl.TRIANGLES, 0, 3)
```

## Lisamaterjal
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glClear.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302376(v=vs.85).aspx
