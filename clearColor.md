Võimaldab määrata puhvri puhastusvärvus. Meetodi abil on võimalik defineerida värv, millega iga kaadri lõpus meetodiga **clear()** puhver täidetakse.

```
void gl.clearColor(0.0, 0.0, 0.0, 1.0);
```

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
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glClearColor.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302377(v=vs.85).aspx