##Informatsioon

**Apache:** _builds/lesson05_

**Lähtekoodi asukoht**: lessons/lesson05

**Varjundajate asukoht**: shaders/lesson05

**NodeJS käivituskäsk**:
```
npm run lesson05
```

Aeg on meie objekt kaunistada tekstuuri, sest kuidas siis muidu. Selles tunnis käsitleme ka, kuidas luua 3D objekt.

## 3D objekt
Praeguseks peaks juba arusaadav olema, et objektid koosnevad kolmnurkadest, mis koosnevad tippudest. Meil on vaja seega defineerida tipud selliselt, et nad moodustaksid kolmnurgad, mis omavahel moodustaksid mingi objekti.

Eelmisest koodist ei muutu väga palju. Meil on vaja defineerida lihtsalt rohkem tippe ja rohkem indekseid, et nad moodustaksid kuubi. Kindlasti küsite, mis on need kaks viimast koordinaati - iga asi omal ajal.

```
//Tippude andmed. Tipu koordinaadid x, y, z ja tekstuuri koordinaadid u, v
APP.myVerticesData = [
    //Esimene külg
    -1.0, -1.0,  1.0,  0.0, 1.0,            //ALUMINE VASAK NURK
     1.0, -1.0,  1.0,  1.0, 1.0,            //ALUMINE PAREM NURK
     1.0,  1.0,  1.0,  1.0, 0.0,            //ÜLEMINE PAREM NURK
    -1.0,  1.0,  1.0,  0.0, 0.0,            //ÜLEMINE VASAK NURK

...

//Tippude indeksid
APP.myIndicesData = [
    0, 1, 2,      0, 2, 3,    // Esimene külg
    4, 5, 6,      4, 6, 7,    // Tagumine külg
    8, 9, 10,     8, 10, 11,  // Ülemine külg
    12, 13, 14,   12, 14, 15, // Alumine külg
    16, 17, 18,   16, 18, 19, // Parem külg
    20, 21, 22,   20, 22, 23  // Vasak külg
];

//Defineerime indeksite arvu
APP.indexBuffer.numberOfIndexes = 36;

//Joonistame 36 indeksi abil kolmnurgad
GL.drawElements(GL.TRIANGLES, APP.indexBuffer.numberOfIndexes, GL.UNSIGNED_SHORT, 0);
```

> Käsitsi muidugi ei maksa niiviisi objekte ehitama hakata. Väga nüri töö. Sellepärast ongi modelleerimise tarkvara, mis meie eest töö ära teeks. Ainuke asi, mis tuleb teha on kirjutada kood, mis mingi tarkvaraga loodud formaati lugeda oskaks või seal olevad andmed meile vajalikku vormi viiks.

## Tekstuur
Viimased kaks koordinaati meie **myVerticesData** massiivis on tekstuuri koordinaadid, mida saame saata tipuvarjundajasse ja sealt interpoleeritud väärtuse pikslivarjundajasse. Nagu hetkel näha kasutame koordinaate vahemikus [0, 1] ja seega terve tekstuur on näha. Kuna meie tekstuur on ruudukujuline ja pind on ruudukujuline, siis pilt ei ole deformeerunud. Kui me kasutaks samasuguseid koordinaate ristküliku peal, oleks tekstuur venitatud.

> Tekstuurid peavad WebGL's olema 2. astmed: 2, 4, 8, 16, 32, 64, 128, 256...

```
//Loome uue tekstuuri ja koos sellega 1x1 pikslise pildi, mis kuvatakse senikaua, kuni tekstuur saab laetud
 APP.texture = GL.createTexture();
GL.bindTexture(GL.TEXTURE_2D, APP.texture);
GL.texImage2D(GL.TEXTURE_2D, 0, GL.RGBA, 1, 1, 0, GL.RGBA,  GL.UNSIGNED_BYTE, new Uint8Array([1, 1, 1, 1]));
GL.texParameterf(GL.TEXTURE_2D, GL.TEXTURE_WRAP_S, GL.CLAMP_TO_EDGE);
GL.texParameterf(GL.TEXTURE_2D, GL.TEXTURE_WRAP_T, GL.CLAMP_TO_EDGE);
GL.texParameteri(GL.TEXTURE_2D, GL.TEXTURE_MAG_FILTER, GL.NEAREST);
GL.texParameteri(GL.TEXTURE_2D, GL.TEXTURE_MIN_FILTER, GL.NEAREST);

var image = new Image();

image.onload = function() {
    GL.bindTexture(GL.TEXTURE_2D, APP.texture);
    GL.texImage2D(GL.TEXTURE_2D, 0, GL.RGB, GL.RGB,  GL.UNSIGNED_BYTE, image);
    GL.bindTexture(GL.TEXTURE_2D, null);
};
image.src = TEXTURE_PATH;
```

### Laadimine
**Tekstuuri laadimine** toimub meetodis **setupAndLoadTexture()**.

Kuidas siis laadimine käib? Kui me oleme puhvri loonud, siis on võimalik kasutada meetodit **texImage2D()**, kuhu saame kaasa anda andmed, mis tekstuuri salvestatakse. Meil on võimalik sinna laadida pildifaile, _canvas_ elementi, _video_ elementi või lihtsalt massiivi, mis sisaldab värve. Saates sinna lihtsalt massiivi on vaja defineerida ka pildi suurus pikslites.

Kui me tahame laadida pilti, mis asub serveris, tuleb luua _Image_ objekt ja määrata tema asukoht (_src_). Laadimine toimub muidugi asünkroonselt ja on vaja määrata **onload** _callback_ meetod, mis käivitatakse, kui objekt on laetud. Seal laeme **texImage2D** abil laetud pildi puhvrisse.

Probleem on selles, et tekstuuride laadimine käib asünkroonselt ja renderdamine võib toimuda enne, kui meil saab pilt laetud ja puhvrisse pandud. Seetõttu määrame alguses tekstuuriks 1x1 pikslit suure pildi.

### Varjundajasse saatmine
Tekstuuri saadame ühtse muutujana. Tekstuuri koordinaadid saadame atribuudina. Enne on vaja kindlasti küsida, kus on muutujate asukohad.

```
//Saame värviatribuudi asukoha
APP.a_TextureCoord = GL.getAttribLocation(shaderProgram, "a_TextureCoord");

APP.u_Texture = GL.getUniformLocation(shaderProgram, "u_Texture");
```

Järgnevalt suundume **render()** meetodisse. Meil on atribuudid nüüd samas puhvris (defineerisime positsioonid ja tekstuuri koordinaadid samas massiivis). Meetodi **vertexAttribPointer** parameetriteks on:

* Atribuudi asukoht
* Mitmest arvust atribuut koosneb
* Mis tüüpi on arv
* Kas arv on normaliseeritud ehk pikkus = 1.0
* Samm järgmise elemendini. Samm on baitides.
* Nihe 0 elemendist sinna, kuhu tahame viidata.

```
//Seome tipupuhvri ja määrame, kus tipuatribuut massiivis asub.
GL.bindBuffer(GL.ARRAY_BUFFER, APP.vertexBuffer);
GL.vertexAttribPointer(APP.a_Position, 3, GL.FLOAT, false, APP.vertexSize * 4, 0);
GL.vertexAttribPointer(APP.a_TextureCoord, 2, GL.FLOAT, false, APP.vertexSize * 4, APP.vertexSize * 4 - 2 * 4);
```

Uus tipuatribuut on vaja ka aktiveerida.

```
 GL.enableVertexAttribArray(APP.a_TextureCoord);
```

Järgenvalt saadame tekstuuri ühtse muutujana. Meil tuleb see ka aktiveerida.

```
//Aktiveerime ja määrame tekstuuri
GL.activeTexture(GL.TEXTURE0);
GL.bindTexture(GL.TEXTURE_2D, APP.texture);
GL.uniform1i(APP.u_Texture, 0);
```

## Varjundajad
**Tipuvarjundajas** on meil vaja atribuut (tekstuuri koordinaat) lisada ja edasi lihtsalt pikslivarjundajasse saata.

```
precision mediump float;

attribute vec3 a_Position;
attribute vec2 a_TextureCoord;

uniform mat4 u_ModelMatrix;
uniform mat4 u_ViewMatrix;
uniform mat4 u_ProjectionMatrix;

varying vec2 v_TextureCoord;

void main(void) {
  gl_Position = u_ProjectionMatrix * u_ViewMatrix * u_ModelMatrix * vec4(a_Position, 1.0);

  v_TextureCoord = a_TextureCoord;
}
```

**Pikslivarjundajas** saame interpoleeritud koordinaadid. Muidugi on meil vaja määrata ka ühtne muutuja, et oleks võimalik meie poolt aktiveeritud tekstuurist mingi värv kätte saada. Tekstuur tuleb meil tüübina **sampler2D**. Värvi kättesaamiseks kasutame **texture2D** meetodit, kuhu anname parameetriks tekstuuri ja koordinaadid, mida tahame saada. Tagastatakse meile värvus.

```
precision mediump float;

varying vec2 v_TextureCoord;

uniform sampler2D u_Texture;

void main(void) {
  vec4 color = texture2D(u_Texture, vec2(v_TextureCoord.s, v_TextureCoord.t));
  gl_FragColor = color;
}
```

## Tulemus

Me defineerisime 3D objekti, mis tekitab illusiooni tahkest objektist, mis tegelikult on aga seest tühi. Objekt koosneb kolmnurkadest, millele on "keebina" peale pandud tekstuur.  

![Tekstuur ja 3D objekt](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson05.PNG)

**Joonis 1** Tekstuur ja 3D objekt

## Ülesanded
1. Muuda tekstuuri koordinaate ja vaata, mis juhtub.
1. Muuda tippude koordinaate ja vaata, mis juhtub.
1. Kasuta endale sobivat tekstuuri.
1. Loo kuubi kõrvale püramiid ja pane see mingis suunas liikuma. Kasuta püramiidi peal teistsugust tekstuuri.
1. Kasuta ühe objekti peal mitut erinevat tekstuuri. 