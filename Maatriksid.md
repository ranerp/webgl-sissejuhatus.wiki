Maatriksid on graafikaprogrammeerimise juures kõige tähtsamad objektid. Nende abil saame teiste objektidega manipuleerida. Neid liigutada, pöörata, viia 3D ruumist 2D ruumi jne. Lineaaralgebras defineeritakse maatriksid, kui ristkülikukujulist ruudustikku numbritest, millest moodustuvad read ja veerud. Kui vektor on ühe-dimensiooniline massiiv, mis sisaldab endas skalaare, siis maatriksit võib geomeetrias kujutada, kui massiivi, mis sisaldab endas vektoreid.

Nagu teada on meie maailm kolmemõõtmeline ja seega on mõistlik arvutis kujutada objekte kolmemõõtmelisena, millel on x, y, z kooordinaadid. Tegelikult aga jääb kolmest mõõtmest väheks. Nimelt kui meil on vaja objekti pöörata või tema mõõtkava suurendada/vähendada, piisab meile 3x3 maatriksist, kuid transleerimist ei saa 3x3 maatriksi korrutamisel sooritada. Seetõttu tuleb meil maatriksid ja vektorid viia homogeensesse ruumi (_homogeneous space_), kus on neli mõõdet.

Alguses kindlasti tundub, et antud ruum on väga keeruline, kuid lähemalt vaadates on tegelikult väga lihtne. Viimast skalaari w saab kasutada selleks, et ladustada sinna translatsioon, mis võimaldab meil defineerida translatsiooni maatriksid. Skalaari w kasutatakse ka selleks, et punkt projekteerida mingisse ruumi jagades komponendid (x/w, y/w, z/w) antud skalaariga läbi.

> **w = 0.0** | vec4(x, y, z, 0.0) - tegemist on suunavektori, mitte punktiga.

> **w = 1.0** | vec4(x, y, z, 1.0) - tegemist on punktiga, mis asub ruumis. 

![Maatriksi ja vektori korrutamine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/matrix.png)

**Joonis 4** Maatriksi ja vektori korrutamine 

OpenGL ja WebGL kasutavad veerumaatrikseid. Kindlasti on koolis õpitud Cartesian'i koordinaatsüsteemi, mida kasutatakse ka graafikaprogrammeerimises. Mõistagi on süsteemis kolm telge: x, y ja z. Maatriksis võime veerge interpreteerida telgedena (vaata joonist 4). Maatriksi korrutamine mingi vektoriga või teise maatriksiga viib nad antud maatriksi koordinaatsüsteemi (vaata joonist 5). Korrutamisel toimub ka objekti skaleerimine ning seetõttu on koordinaatsüsteemide baasvektorid normaliseeritud kujul (ühikvektorid).

> Vektor on normaliseeritud, kui tema pikkus on 1. Normaliseerimiseks jagame kõik vektori komponendid läbi tema pikkusega. Pikkuse saame teada tuntud Pythagorase teoreemi abil.

![Maatriksi transformatsioonid](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/matrixtransformation.png)

**Joonis 5** Maatriksi abil transformeerimine

> WebGL's kasutatakse veerumaatrikseid. Maatriksite korrutamine on antikommutatiivne ja seega tuleb maatriks korrutada vektoriga ja mitte vastupidi. Kui meil on vaja vektor viia objektiruumist maailmaruumi ja sealt edasi kaameraruumi tuleb see sooritada järgmises järjekorras: kaameramaatrix * maailmamaatrix * vektor (objektiruumis).

 

## Lisamaterjal
* http://www.in.tum.de/fileadmin/user_upload/Lehrstuehle/Lehrstuhl_XV/Teaching/SS07/Praktikum/MatricesTips.pdf
* http://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/
