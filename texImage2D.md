Meetod määrab/laeb aktiveeritud tekstuuri (_bindTexture_) pildi/kujutise.
```
void texImage2D(target, level, internalformat, width, height, border, format, type, pixels);
void texImage2D(target, level internalformat, format, type, pixels/image/canvas/video);

void texImage2D(gl.TEXTURE_2D, 0, gl.RGB, gl.RGB, gl.UNSIGNED_BYTE, image);
```

[Tekstuur](Tekstuur) peatükis seletame pikemalt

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
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glTexImage2D.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302435(v=vs.85).aspx