Määrab tekstuuri parameetrid ehk kuidas antud tekstuur käitub.

Loe [Tekstuurid ja tekstuuride kasutamine](Tekstuurid-ja-tekstuuride-kasutamine).
```
//Täisarve
void texParameteri(target, parameter name, parameter)

//Ujukoma arvud
void texParameteri(target, parameter name, parameter)
```

## Näide
```
//Loome tekstuuri
var texture = gl.createTexture();

//Loome pildi
var image = new Image();

//Määrame kutsumuse, kui pilt on serverist laetud
image.onload = function() {
  handleLoadedPicture(texture, image);
};

//Määrame pildi relatiivse asukoha serveris
image.src= "./img/picture.png";

//Määrame tekstuurile pildi
function handleLoadedPicture(texture, image) {

  //Aktiveerime tekstuuri sihtmärki TEXTURE_2D
  gl.bindTexture(gl.TEXTURE_2D, texture);

  //Laeme pildi tekstuuri
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGB, gl.RGB, gl.UNSIGNED_BYTE, image);

  //Seadistame tekstuuri parameetrid
  gl.texParameterf(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.REPEAT);
  gl.texParameterf(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.REPEAT);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.NEAREST);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.NEAREST);

  //Seome tekstuuri kontekstist lahti
  gl.bindTexture(gl.TEXTURE_2D, null);
};
```

## Lisamaterjal
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glTexParameter.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302436(v=vs.85).aspx
* https://msdn.microsoft.com/en-us/library/ie/dn302437(v=vs.85).aspx