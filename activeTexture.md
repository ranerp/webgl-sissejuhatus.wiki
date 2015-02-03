Aktiveerib defineeritud tekstuuri. Aktiveeritud tekstuuri on võimalik varjundajas kasutada.

WebGL versioonis 1.0 on võimalik spetsifikatsiooni kohaselt aktiveerida 32 erinevat tekstuuri. Loomulikult on see implementeerimise küsimus ja kõik graafikaprotsessorid ei pruugi 32. tekstuuri toetatada. 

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

