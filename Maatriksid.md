Maatriksid on graafika programmeerimise juures kõige tähtsamad objektid. Nende abil saame teiste objektidega manipuleerida. Objekte liigutada, pöörata, viia 3D ruumist 2D ruumi jne. Lineaaralgebras defineeritakse maatriksid, kui ristkülikukujulist ruudustikku numbritest, millest moodustuvad read ja veerud (Dunn, Parberry, 2011). Kui vektor on ühe-dimensiooniline massiiv, mis sisaldab endas skalaare, siis maatriksit võib geomeetrias kujutada kui massiivi, mis sisaldab endas vektoreid.

Nagu teada on meie maailm kolmemõõtmeline ja seega on mõistlik arvutis kujutada objekte kolmemõõtmelisena, millel on x, y, z kooordinaadid. Tegelikult aga jääb kolmest mõõtmest väheks. Nimelt kui meil on vaja objekti pöörata või tema mõõtkava suurendada/vähendada, piisab meile 3x3 maatriksist, kuid transleerimist ei saa 3x3 maatriksi korrutamisel sooritada. Seetõttu tuleb meil maatriksid ja vektorid viia homogeensesse ruumi (_homogeneous space_), kus on neli mõõdet.

Võib tunduda, et see ruum on väga keeruline, kuid lähemalt vaadates on see tegelikult väga lihtne. Viimast skalaari w saab kasutada selleks, et ladustada sinna translatsioon, mis võimaldab meil defineerida translatsiooni maatriksid. Skalaari w kasutatakse ka selleks, et punkt projekteerida mingisse ruumi jagades komponendid (x/w, y/w, z/w) skalaariga läbi.

> **w = 0.0** | vec4(x, y, z, 0.0) - tegemist on suunavektori, mitte punktiga.

> **w = 1.0** | vec4(x, y, z, 1.0) - tegemist on punktiga, mis asub ruumis.

> Võttes vektori **x = (x<sub>1</sub>; x<sub>2</sub>; x<sub>3</sub>)** ja korrutades selle maatriksi reaga (baasvektorite x koordinaadid) **b = (b<sub>1</sub>; b<sub>2</sub>; b<sub>3</sub>)** saame lineaarkombinatsiooni x<sub>1</sub>b<sub>1</sub> + x<sub>2</sub>b<sub>2</sub> + x<sub>3</sub>b<sub>3</sub>. Olles kolmemõõtmelises ruumis ei ole meil maatriksi teguritesse võimalik salvestada translatsiooni ilma, et see objekti x-telje suhtes ei väänaks ega keeraks. Seetõttu kasutame 4x4 maatriksid, et viimasesse w veergu salvestada translatsioon. 

![Maatriksi ja vektori korrutamine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/matrix.png)

**Joonis 1** Maatriksi ja vektori korrutamine 

OpenGL ja WebGL kasutavad veerumaatrikseid. Kindlasti on koolis õpitud ristkoordinaatide süsteemi, mida kasutatakse ka graafika programmeerimises. Mõistagi on süsteemis kolm telge: x, y ja z. Maatriksis võime veerge interpreteerida telgedena (vt joonist 1). Maatriksi korrutamine mingi vektoriga või teise maatriksiga viib nad selle maatriksi koordinaatsüsteemi (vt joonist 2). Korrutamisel toimub ka objekti skaleerimine ning seetõttu on koordinaatsüsteemide baasvektorid normaliseeritud kujul (ühikvektorid). Mõõtkavaga manipuleerimiseks kirjutame skalaarid maatriksi diagonaali, mida saab ka vajadusel kombineerida teise maatriksiga:

```
[X   0   0   0
 0   Y   0   0
 0   0   Z   0
 0   0   0   1]
```

> Vektor on normaliseeritud, kui tema pikkus on 1. Normaliseerimiseks jagame kõik vektori komponendid läbi tema pikkusega. Pikkuse saame teada tuntud Pythagorase teoreemi abil.

![Maatriksi transformatsioonid](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/matrixtransformation.png)

**Joonis 2** Maatriksi abil transformeerimine

> WebGL's kasutatakse veerumaatrikseid. Maatriksite korrutamine on antikommutatiivne ja seega tuleb maatriks korrutada vektoriga ja mitte vastupidi. Kui meil on vaja vektor viia objektruumist maailmaruumi ja sealt edasi kaameraruumi tuleb see sooritada järgmises järjekorras: kaameramaatrix * maailmamaatrix * vektor (objektruumis).

Maatriksis olevad baasvektorite koordinaadid ei ole midagi muud, kui tegurid lineaarkombinatsioonis, mille abil iga vektori koordinaat projekteerida vastavale teljele. Kõik projekteeritud koordinaadid kokku moodustavad uue vektori, mis paikneb transformeerimiseks kasutatatud maatriksi koordinaatsüsteemis.

## Arvutusnäide
Arvutamiseks kasutame maatriksit, mille koordinaatsüsteemi teljed on järgmised:
* x = (1; 0; 0; 0)
* y = (0; 1; 0; 0)
* z = (0; 0; 1; 0)

Maatriksi vektorisse **w = (5; 2.5; 3; 1)** on salvestatud ka translatsiooni osa, mis vektorit transleerib. See maatriks liigutab vektorit x-teljel 5 ühikut, y-teljel 2,5 ühikut, z-teljel 3,0 ühikut.

Vektor, mida tahame projekteerida ja transleerida on **v = (2; 3; 4; 1)**. Kuna viimane **w** komponent on 1.0 on tegu punktiga ruumis, mistõttu saab teda ka transleerida.

Arvutuskäik mõttes võib olla järgmine (vaata joonist 3):

1. Kirjutan vektori transponeeritud kujul _[2.0  3.0  4.0  1.0]_ maatriksi ülesse.
1. Maatriksi iga reaga ja vektoriga teostan skalaarkorrutise.
1. Iga skalaarkorrutisest saadud skalaar on uue vektori üks komponent.  

![Maatriksi ja vektori korrutamine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/matrixcalc.png)

**Joonis 3** Maatriksi ja vektori korrutamine

> Uuri kindlasti: http://www.realtimerendering.com/udacity/transforms.html

## Ühikmaatriks (_identity matrix_)
On maatriks, mille peadiagonaalis olevad elemendid on 1 ja ülejäänud 0. Korrutades vektorit ühikmaatriksiga ei muutu vektor.

## Pöördmaatriks (_inverse matrix_)
Kui maatriksil eksisteerib pöördmaatriksit saame seda kasutada, et eelnev transformatsioon nullida. 

## Lisamaterjal
* http://www.realtimerendering.com/udacity/transforms.html
* http://ocw.mit.edu/courses/mathematics/18-06-linear-algebra-spring-2010/video-lectures/
* http://www.arcsynthesis.org/gltut/Positioning/Tutorial%2006.html
* http://www.in.tum.de/fileadmin/user_upload/Lehrstuehle/Lehrstuhl_XV/Teaching/SS07/Praktikum/MatricesTips.pdf
* http://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/
* 3D Math Primer for Graphics and Game Development (2nd Edition)  Chapter 4 - Chapter 6.

## Ülesanded
1. On maatriks:
  ```
   1  0  0  10
   0  1  0  5
   0  0  1  0
   0  0  0  0
  ```
  Mida on võimalik selle maatriksiga teha?

1. Rakendades objektile maatriksit:
  ```
   2  0  0  0
   0  1  0  0
   0  0  2  0
   0  0  0  0
  ```
  Mis juhtub objektiga?

1. Kombineeri ülesannetes 1 ja 2 olevad maatriksid. Milline on kombineeritud maatriks?

1. Kas maatriksis olevad vektorid on normaliseeritud kujul?
  ```
  1.1  0    0    0
  0    1.5  0    0
  0    0    3.0  0
  0    0    0    0
  ```

1. Loe lisamaterjali!

[Vastused](Ülesannete-vastused#maatriks)

## Märkused
* Teekides, mis sooritavad tehteid maatriksiga salvestavad arve järjest. Seega baaskvektorid võib massiivis vaadelda kui ridadena nt x = (m[0], m[1], m[2], m[3]). Siiski arvutamine toimub samamoodi nagu sai seletatud siin materjalis.