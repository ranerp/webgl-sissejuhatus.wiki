## Mis on tekstuur?
Tekstuur on struktuur, kuhu saab mingit informatsiooni ladustada. Tihti salvestatakse sinna värve, millest moodustub pilt. Nimetus "tekstuur" on suhteliselt eksitav. Tekstuurile mõeldes tuleb kindlasti mõttesse mingi 2-dimensiooniline pilt, kuid tekstuur võib olla ka defineeritud kuubina, millel on kuus külge ja koosneb kuuest erinevast tekstuurist.

Tekstuur on lihtsalt n-dimensiooniline massiiv, mida on võimalik varjundajates kasutada.

## Milleks kasutada?
Kuna tekstuur on lihtsalt ladustamiseks mõeldud struktuur, siis on tekstuuri võimalik salvestada peale RGB või RGBA informatsiooni ka muud kasulikku. Kõike, mida on võimalik arvudesse kodeerida, on võimalik nende ladustamiseks kasutada ka tekstuure. Graafikaprogrammeerimises on mitmeid tehnikaid, mis tekstuuri muul eesmärgil kasutavad: _environment mapping__, specular mapping_, _normal mapping_, _height mapping_, _depth mapping_, _ambient occulsion_ jne.

> Ettevaatlik tuleb olla, mis arvutüüpi tekstuuris kasutada. Näiteks _UNSIGNED_BYTE_ (vahemikus [0, 255]) korral võib osa informatsioonist kaduma minna. Kui värvide salvestamiseks kasutada _FLOAT_ või _UNSIGNED_SHORT_ tüüpi, siis on see lihtsalt ruumi raiskamine ja kannatada saab ka renderdamise kiirus.

## Tekstuuri kaardistamine
Objekt ruumis koosneb tippudest. Tipud moodustavad kolmnurga. Kolmnurgad moodustavad mingi tasapinna. Kui me kasutame ainult tipuatribuudi värvi, siis pikslid, mis kolmnurgas asuvad on interpoleeritud värvusega. Niiviisi ei ole meil võimalik luua objekti, mis meenutaks meile midagi reaalsest maailmast.

Seetõttu kasutame tekstuuri kaardistamist, kus pikslivarjundajas küsime tekstuuri koordinaate ja tekstuurist saadud värvuse võime värvipuhvrisse saata või tavalisemalt väärtust valguse kalkuleerimiseks kasutada.

> Tekstuuri võib kasutada ka muu informatsiooni salvestamiseks kui ainult värv!

Tekstuuri koordinaadid on vahemikus [0, 1]. See aga ei tähenda, et me ei võiks vahemikust välja minna. Kui meil on koordinaadid vahemikust väljas ja kasutame funktsiooni _REPEAT_ võime luua mustri objekti pinnal (vaata joonist 1).

![Tekstuuri kaardistamine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/texmap.PNG)

**Joonist 1** Tekstuuri kaardistamine. Allikas: _3D Math Primer for Graphics and Game Development_

Kui olete lugenud [varjundajate](Varjundajad) osa, siis peaks teadma, et tipuvarjundajast pikslivarjundajasse minevad väärtused interpoleeritakse. Kui meil on üks tipp  tekstuuri koordinaatidega **(0, 0)** ja teine tipp tekstuuri koordinaatidega **(1, 1)**, siis kahe tipu keskel asuva piksli tekstuuri koordinaadid on **(0.5, 0.5)**.

## Tekstuuri filtrid ja funktsioonid
Tekstuuri filtrid saame WebGL's määrata taoliselt:

```
gl.textureParameterf(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S. gl.REPEAT);
```

Filtrite abil on esiteks võimalik määrata, kuidas tekstuur käitub, kui ta asub mingil kaugusel. 

```
GL.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.NEAREST);
GL.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.NEAREST);
```

* **TEXTURE_MAG_FILTER** - Tekstuuri suurendamist nimetatakse _MAG - magnification_. Selle konstandiga on võimalik määrata, mis funktsiooni kasutada, kui tasapind, kus tekstuur asub on suurem, kui tegelikult tekstuur ise.
* **TEXTURE_MIN_FILTER** - Tekstuuri vähendamist nimetatakse _MIN - minification_. Selle konstandiga on võimalik määrata, mis funktsiooni kasutada, kui tasapind on väiksem, kui kasutatud tekstuur.
* **LINEAR** - Kui anname mingid tekstuuri koordinaadid, siis värv saadakse funktsioonist nii, et võetakse kaalutud keskmine kõikide ümbritsevate pikslite vahel (interpoleeritakse).
* **NEAREST** - Kõige kiirem ja kõige halvem kvaliteet. Tekstuurilt võetakse värv, mis on kõige lähemal meie poolt defineeritud koordinaatidele.

Samuti on võimalik määrata, mida teeb tekstuur, kui ta mingi objekti tasapinnale viia.

```
gl.texParameterf(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.REPEAT);
gl.texParameterf(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.REPEAT);
```

* **TEXTURE_WRAP_S** - _S_ või _U_ tähistavad tekstuuri x-koordinaati. Võimalik määrata, mis funktsiooni kasutada tekstuuri x-koordinaatide jaoks, kui nad on ületanud vahemiku [0, 1]. 
* **TEXTURE_WRAP_T** - _T_ või _V_ tähistavad tekstuuri y-koordinaati. Võimalik määrata, mis funktsiooni kasutada tekstuuri y-koordinaatide jaoks, kui nad on ületanud vahemiku [0, 1].
* **REPEAT** - Tekstuur kordub, kui on ületanud vahemiku [0, 1]. Mõistlik kasutada, kui meil on mingi korduva mustriga objekt.
* **CLAMP** - Viimast koordinaati, mis on veel piirides kasutatakse uuesti kõikide järgmiste väärtuste puhul, mis on ületanud vahemiku [0, 1].

![REPEAT ja CLAMP](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/repclamp.png) 

**Joonis 2** REPEAT ja CLAMP. Allikas: _3D Math Primer for Graphics and Game Development_

## _Mipmapping_
Võimalik on kasutada tehnikat _mipmapping_, mis loob meie peamisest tekstuurist väiksemad koopiad. See tehnika parandab renderdamiskiirust ja vigu, mis võib juhtuda, kui objekt on kaugel ja tasapind, kus tekstuur asub, on väike. Kui meil on saadaval väiksemad versioonid tekstuurist, on meil võimalik kasutada järgnevaid filterid:

* **NEAREST_MIPMAP_NEAREST** - Võtab lähima _mip_ taseme ja sellelt lähima naaberpiksli.
* **NEAREST_MIPMAP_LINEAR** - Teostab _mip_ tasemete vahel interpoleerimise ja võtab tulemusest lähima naaberpiksli.
* **LINEAR_MIPMAP_NEAREST** - Võtab lähima _mip_ taseme ja sealt interpoleeritud värvuse.
* **LINEAR_MIPMAP_LINEAR** - Teostab _mip_ tasemete vahel interpoleerimise ja teostab interpoleerimise ka värvi valikul. Kutsutakse _TRILINEAR FILTERING_.

## Lisamaterjal
* https://msdn.microsoft.com/en-us/library/ie/dn302436(v=vs.85).aspx
* http://http.developer.nvidia.com/CgTutorial/cg_tutorial_chapter03.html
* http://www.arcsynthesis.org/gltut/Texturing/Texturing.html