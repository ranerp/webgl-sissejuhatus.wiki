##Informatsioon

**Lähtekoodi asukoht**: lessons/lesson03

**Varjundajate asukoht**: shaders/lesson03

**Käivituskäsk**:
```
npm run lesson03
```

##Maatriksid
_"Unfortunately, no one can be told what the matrix is. You have to see it for yourself."_ - Morpheus (The Matrix, 1999)

Kätte on jõudnud aeg kasutada maatrikseid. Ei tasu muretseda. Maatriksite jaoks kasutame **glMatrix** teeki, mille abil on võimalik kõik kalkulatsioonid kenasti ära teha. Enne kui edasi minna, tasuks kindlasti vaadata [**koordinaatruumide osa**](Koordinaatruumid) ja üritada aru saada [**vektoritest**](Vektorid) ja [**maatriksitest**](Maatriksid). Võin garanteerida, et alguses ei saa te mitte kui midagi aru. Soovitatav on seega rahulikuks jääda ja praktikaga edasi minna. Alguses piisab arusaamisest, mida mingit tüüpi maatriks teeb.

Kui me tahame objektiga manipuleerida, näiteks seda liiguta, on meil vaja maatrikseid, nimelt **mudelmaatriksit**. Meil oleks vaja 2D ekraanil jätta ka mulje, et me vaatame läbi akna 3D ruumi, milleks kasutame **projektsioonimaatriksit**. Me tahame maailma näha ka erinevast vaatevinklist, mistõttu kasutame **kaameramaatriksit**.

Maatrikseid on võimalik korrutamise abil kombineerida, viies tipud ühest ruumist teise. **Mudelmaatriksi** abil saame tipud viia maailmaruumi ehk kohta, kus kõik teised objektid asuvad. Igal objektil on oma mudelmaatriks, mis neid erinevale positsioonile viiks. Mudelmaatriks sisaldab ka objekti pööramist ja mõõtkava suurendamist, kui see on vajalik.

Loomulik on ka, et tahame 3D maailmas ringi liikuda ja stseeni erinevatest külgedest vaadata. Tihti on vajadus ka, et meil oleks implementeeritud erinevad kaamerad, kus näiteks üks tiirleb ümber objekti ja teine võimaldab meil vabalt liikuda. Seetõttu on vajalik **kaameramaatriks**.

Me tahame jätta ka mulje, et pilt mida me vaatame on ruumiline, kuigi tegelikult on ta 2D ekraanil, mistõttu vajame perspektiivi projekteerimist ja kasutame **projektsioonimaatriksit**.

Asume koodi kallale.

Kuna meil on vaja igale tipule, mis saadetakse tipuvarjundajasse rakendata antud maatrikseid on meil vaja tipuvarjundajsse sisse viia mõningased muudatused. Esiteks on vaja defineerida ühtsed muutujad (_uniform_). Antud muutujatele on võimalik ligipääseda nii tipu- kui ka lagivarjundajast.

```
uniform mat4 u_ModelMatrix;
uniform mat4 u_ViewMatrix;
uniform mat4 u_ProjectionMatrix;
```

Hetkel on meil vaja neid ainult tipuvarjundajas, kus rakendame neid sissetulnud tipu peal.

```
void main(void) {
  gl_Position = u_ProjectionMatrix * u_ViewMatrix * u_ModelMatrix * vec4(a_Position, 1.0);

  v_Color = a_Color;
}
```

> Maatriksite korrutamine WebGL toimub tagurpidi vastavalt selle, kuidas meie mõtleme!

Järgnevalt on vaja defineerida meie maatriksid.

```
//Mudelmaatriks, millega objektiruumist maailmaruumi saada
var modelMatrix = mat4.create();

//Punkt, kus objekt hetkel asub
var objectAt = [0.0, 0.0, -5.0];

//Kasutades translatsiooni, saame mudelmaatriksiga objekti liigutada
mat4.translate(modelMatrix, modelMatrix, objectAt);

//Kaameramaatriks, millega maailmaruumist kaameraruumi saada
var viewMatrix = mat4.create();

//Defineerime vektorid, mille abil on võimalik kaameraruumi baasvektorid arvutada
var cameraAt = [0, 0, 5];            //Asub maailmaruumis nendel koordinaatidel
var lookAt = [0, 0, -1];             //Mis suunas kaamera vaatab. Paremakäe koordinaatsüsteemis on -z ekraani sisse
var up = [0, 1, 0];                  //Vektor, mis näitab, kus on kaamera ülesse suunda näitav vektor

//Kalkuleerime antud koordinaatide järgi kaameramaatriksi
mat4.lookAt(viewMatrix, cameraAt, lookAt, up);

//Projektsioonimaatriks, et pügamisruumi saada. Kasutades glMatrix teeki genereerime ka püramiidi, kuhu sisse objektid lähevad.
var projectionMatrix = mat4.create();
 mat4.perspective(projectionMatrix, 45.0, GL.viewportWidth / GL.viewportHeight, 1.0, 1000.0);
```

Initsialiseerides maatriksid **mat4.create()** meetodi abil on nad identideedi maatriksid. Maatriksid, millega vektorit (tippu) korrutades selle koordinaadid jäävad samaks.

Mudelmaatriksit defineerides transleerime ta ka (0, 0, 0) koordinaatidelt veidi ekraani sisse. **-z** on paremakäe süsteemis ekraani sisse. Kasutame selleks **mat4.translate()** meetodit.

> Suru parem rusikas kokku. Tõsta nimetisõrm püsti (y-telg). Liiguta põial kõrvale (x-telg). Liiguta keskmine sõrm nii, et see näitaks monitori suunas (z-telg). Nüüd peaks nimetisõrm näitama otse lakke, põial sinust vasakule ja keskmine sõrm ekraani. Sõrme suund näitab telgede positiivset suunda.


