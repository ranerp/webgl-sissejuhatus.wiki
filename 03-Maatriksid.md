##Informatsioon

**Apache:** _builds/lesson03_

**Lähtekoodi asukoht**: lessons/lesson03

**Varjundajate asukoht**: shaders/lesson03

**NodeJS käivituskäsk**:
```
npm run lesson03
```

##Maatriksid
_"Unfortunately, no one can be told what the matrix is. You have to see it for yourself."_ - Morpheus (The Matrix, 1999)

Kätte on jõudnud aeg kasutada maatrikseid. Ei tasu muretseda. Maatriksite jaoks kasutame **glMatrix** teeki, mille abil on võimalik kõik kalkulatsioonid kenasti ära teha. Enne kui edasi minna, tasuks kindlasti vaadata [**koordinaatruumide osa**](Koordinaatruumid) ja üritada aru saada [**vektoritest**](Vektorid) ja [**maatriksitest**](Maatriksid). Võin garanteerida, et alguses ei saa te mitte kui midagi aru. Soovitatav on seega rahulikuks jääda ja praktikaga edasi minna. Alguses piisab arusaamisest, mida mingit tüüpi maatriks teeb.

Kui me tahame objektiga manipuleerida, näiteks seda liiguta, on meil vaja maatrikseid, nimelt **mudelmaatriksit**. Meil oleks vaja 2D ekraanil jätta ka mulje, et me vaatame läbi akna 3D ruumi, milleks kasutame **projektsioonimaatriksit**. Me tahame maailma näha ka erinevast vaatevinklist, mistõttu kasutame **kaameramaatriksit**.

Maatrikseid on võimalik korrutamise abil kombineerida, viies tipud ühest ruumist teise. **Mudelmaatriksi** abil saame tipud viia maailmaruumi ehk kohta, kus kõik teised objektid asuvad. Igal objektil on oma mudelmaatriks, mis neid erinevale positsioonile viiks. Mudelmaatriks sisaldab ka objekti pööramist ja mõõtkava suurendamist, kui see on vajalik.

Tahame 3D maailmas ringi liikuda ja stseeni erinevatest külgedest vaadata. Tihti on vajadus, et meil oleks implementeeritud erinevad kaamerad, kus näiteks üks tiirleb ümber objekti ja teine võimaldab meil vabalt liikuda. Seetõttu on vajalik **kaameramaatriks**.

Me tahame jätta mulje, et pilt mida me vaatame on ruumiline, kuigi tegelikult on ta 2D ekraanil, mistõttu vajame perspektiivi projekteerimist ja kasutame **projektsioonimaatriksit**.

> Kasutades projektsioonmaatriksiks ortograafilist projektsiooni ei toimu perspektiivi jagamist. Kui perspektiivi projekteerimiseks kasutame tüvipüramiidi, siis ortograafilise projektsiooni jaoks risttahukat. **mat4.ortho()**.

Asume koodi kallale.

Kuna meil on vaja igale tipule, mis saadetakse tipuvarjundajasse rakendata maatrikseid on meil vaja tipuvarjundajasse sisse viia mõningased muudatused. Esiteks on vaja defineerida ühtsed muutujad (_uniform_). Nendele muutujatele on võimalik ligipääseda nii tipu- kui ka lagivarjundajast.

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

Initsialiseerides maatriksid **mat4.create()** meetodi abil on nad identideedi maatriksid. Maatriksid, millega vektorit (tippu) korrutades selle koordinaadid jäävad samaks.

### Mudelmaatriks
```
//Mudelmaatriks, millega objektiruumist maailmaruumi saada
var modelMatrix = mat4.create();

//Punkt, kus objekt hetkel asub
var objectAt = [0.0, 0.0, -5.0];
//Kasutades translatsiooni, saame mudelmaatriksiga objekti liigutada
mat4.translate(modelMatrix, modelMatrix, objectAt);

```

Mudelmaatriksit defineerides transleerime ta ka (0, 0, 0) koordinaatidelt veidi ekraani sisse. **-z** on paremakäe süsteemis ekraani sisse. Kasutame selleks **mat4.translate()** meetodit.

> Suru parem rusikas kokku. Tõsta nimetisõrm püsti (y-telg). Liiguta põial kõrvale (x-telg). Liiguta keskmine sõrm nii, et see näitaks sinu suunas (z-telg). Nüüd peaks nimetisõrm näitama otse lakke, põial sinust paremale ja keskmine sõrm osutama sinu suunas. Sõrme suund näitab telje positiivset suunda.

### Kaameramaatriks
```
//Kaameramaatriks, millega maailmaruumist kaameraruumi saada
var viewMatrix = mat4.create();

//Defineerime vektorid, mille abil on võimalik kaameraruumi baasvektorid arvutada
var cameraAt = [0, 0, 5];            //Asub maailmaruumis nendel koordinaatidel
var lookAt = [0, 0, -1];             //Mis punkti kaamera vaatab. Paremakäe koordinaatsüsteemis on -z ekraani sisse
var up = [0, 1, 0];                  //Vektor, mis näitab, kus on kaamera ülesse suunda näitav vektor

//Kalkuleerime koordinaatide järgi kaameramaatriksi
mat4.lookAt(viewMatrix, cameraAt, lookAt, up);
```

Järgnevalt defineerime koordinaadid, millega saame **mat4.lookAt()** meetodi abil **kaameramaatriksi** kalkuleerida:
* **cameraAt** - Kaamera asukoht maailmas. 5 ühikut meie suunas. 
* **lookAt** - Punkt, mida kaamera vaatab. Vaatab ekraani sisse punkti -1.
* **up** - Kus asub kaamera ülesvektor. Meil on see suunatud otse taevasse.

### Projektsioonmaatriks
```
//Projektsioonmaatriks, et pügamisruumi saada. Kasutades glMatrix teeki genereerime ka püramiidi, kuhu sisse objektid lähevad.
var projectionMatrix = mat4.create();
 mat4.perspective(projectionMatrix, 45.0, GL.viewportWidth / GL.viewportHeight, 1.0, 1000.0);
```

Projektsioonmaatriksi abil on võimalik meil tipud ette valmistada projekteerimiseks 2D ruumi. See maatriks iselooomustab meie tüvipüramiidi, mis defineerib meie ruumi, mida me näeme. Hetkel on vaatevälja nurk 45 kraadi, mis näeb suhteliselt sobilik välja. Maatriksi loomiseks on vaja määrata ka tüvipüramiidi lähim ja kaugem tasand, mis meil on **1.0** ja **1000.0**.

> Tasub olla ettevaatlik liiga suurte suhetega lähima ja kaugema tasandi vahel. Liiga suure suhte korral võib sügavusväärtuse asuda väga väga väikeses vahemikus - 0.999999 < z < 1.0.

### Täiesti uued meetodid
Seekord nagu kord ja kohus kutsume välja meetodid, mida tuleb kutsuda igakord, kui läheb uue kaadri renderdamiseks.

```
GL.clearColor(0.0, 0.0, 0.0, 1.0);
GL.clear(GL.COLOR_BUFFER_BIT | GL.DEPTH_BUFFER_BIT);
```

Esimene meetod määrab puhastusvärvuse ja teine puhastab meie värvus- ja sügavuspuhvri. Hetkel see väga tähtis ei ole, sest me renderdame vaid ühe korra. Meil ei ole mingit tsüklit, kuid tsüklis renderdamisel on vaja puhvrid alati puhastada.

### Ühtsed muutujad
Esiteks on meil vaja nagu ikka saada muutujate asukohad meie poolt aktiveeritud programmis.

```
//Saame ühtsete muutujate asukohad
var u_ModelMatrix = GL.getUniformLocation(shaderProgram, "u_ModelMatrix");
var u_ViewMatrix = GL.getUniformLocation(shaderProgram, "u_ViewMatrix");
var u_ProjectionMatrix = GL.getUniformLocation(shaderProgram, "u_ProjectionMatrix");
```

Järgnevalt on vaja meie maatriksid programmi ka saata.

```
//Saadame meie maatriksid ka varjundajasse
GL.uniformMatrix4fv(u_ModelMatrix, false, modelMatrix);
GL.uniformMatrix4fv(u_ViewMatrix, false, viewMatrix);
GL.uniformMatrix4fv(u_ProjectionMatrix, false, projectionMatrix);
```

## Tulemus

Maatriksite abil määrasime objektile uue asukoha maailmas. Määrasime ka asukoha, kust me objekti vaatama. Perspektiivi ja vaatenurga tõttu on objekt justkui kaugemal ja ei täida enam tervet ekraani.

![Maatriksite kasutamise lõpptulemus](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson03.PNG)

**Joonis 1** Maatriksite kasutamise lõpptulemus

## Ülesanded
1. Enne meetodit **mat4.translate()** kutsumist mudelmaatriksi peal, kasuta ka **mat4.rotateZ()** ja pööra objekti 45 kraadi. Ei kasutata kraade, vaid radiaane. Pi ehk ~3.141 on 180 kraadi. 
1. Muuda objekti või kaamera asukohta ja täida terve ekraan objektiga.
1. Renderda nelinurga kõrvale kolmnurk.

## Lisamaterjal
* **glMatrix** dokumentatsioon - http://glmatrix.net/docs/2.2.0/
