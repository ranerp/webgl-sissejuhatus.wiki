Aktiveerib defineeritud tekstuuri. Aktiveeritud tekstuuri on võimalik varjundajas kasutada.

WebGL versioonis 1.0 on võimalik spetsifikatsiooni kohaselt aktiveerida 32 erinevat tekstuuri. Loomulikult on see implementeerimise küsimus ja kõik graafikaprotsessorid ei pruugi 32. tekstuuri toetatada.  (Khronos Group, 2012)

```
 void activeTexture(GLenum texture);
```

## Näide
```
//Aktiveerime tekstuuri
gl.activeTexture(gl.TEXTURE0);

//Määrame tekstuuri, mida varjundajas kasutada
gl.uniform1i(u_SamplerLocation, 0);
```

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302363(v=vs.85).aspx
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glActiveTexture.xml
