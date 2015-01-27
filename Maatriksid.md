Maatriksid on graafikaprogrammeerimise juures kõige tähtsamad objektid. Nende abil saame teiste objektidega manipuleerida. Neid liigutada, pöörata, viia 3D ruumist 2D ruumi jne. Lineaaralgebras defineeritakse maatriksid, kui ristkülikukujulist ruudustikku numbritest, millest moodustuvad read ja veerud. Kui vektor on ühe-dimensiooniline massiiv, mis sisaldab endas skalaare, siis maatriksit võib kujutada, kui massiivi, mis sisaldab endas vektoreid.

Nagu teada on meie maailm kolmemõõtmeline ja seega on mõistlik arvutis kujutada objekte kolmemõõtmelisena, millel on x, y, z kooordinaadid. Tegelikult aga jääb kolmest mõõtmest väheks. Nimelt kui meil on vaja objekti pöörata või tema mõõtkava suurendada/vähendada, piisab meile 3x3 maatriksist, kuid transleerimist ei saa 3x3 maatriksi korrutamisel sooritada. Seetõttu tuleb meil maatriksid ja vektorid viia homogeensesse ruumi (_homogeneous space_), kus on neli mõõdet.

Alguses kindlasti tundub, et antud ruum on väga keeruline, kuid lähemalt vaadates on tegelikult väga lihtne. Viimast skalaari w saab kasutada selleks, et ladustada sinna translatsioon. Skalaari w kasutatakse ka selleks, et punkt projekteerida mingisse ruumi jagades komponendid (x/w, y/w, z/w) antud skalaariga läbi.

> **w = 0.0** | vec4(1.0, 0.0, 0.0, 0.0) - tegemist on suunavektori, mitte punktiga.

> **w = 1.0** | vec4(1.0, 0.0, 0.0, 1.0) - tegemist on punktiga, mis asub ruumis.

![Maatriksi ja vektori korrutamine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/matrix.png)

**Joonis 4** Maatriksi ja vektori korrutamine

  