Objektide defineerimiseks ruumis kasutame Cartesian'i koordinaatsüsteemi ehk ristkoordinaatide süsteemi, mille alternatiiviks oleks polaarne või sfääriline koordinaatsüsteem. Nende süsteemidega on võimalik implementeerida näiteks erinevaid kaameraid.

## Polaarne koordinaatsüsteem
Polaarses koordinaatsüsteemis defineeritakse punkti kahe muutujaga, raadius **r** ja nurk **θ**, mis moodustavad paari **(r, θ)**. See süsteem on kahemõõtmeline ja süsteemil on üks telg, mida nimetatakse polaarteljeks. Telg osutab tavaliselt paremale (vt joonist 1), kuid olenevalt vajadusele võib telge defineerida selliselt, et see osutaks objekti vaatamise suunda (3D mängumootorites).

Punkti määramiseks kahemõõtmelises ruumis võib seda ette kujutada järgmiselt:
* Vaata polaartelje osutamise suunas, ise asudes lähtepunktis.
* Pööra ennast defineeritud nurga võrra.
* Liigu edasi raadiuse võrra.
* EUREKA! Oled kohal.

![Polaarne koordinaatsüsteem](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/polar2d.png) 

**Joonis 1** Polaarne koordinaatsüsteem

Polaarses koordinaatsüsteemis eksisteerib selline fenomen nagu _alias_ ehk igat punkti on võimalik defineerida lõpmatul arvul viisil. Punkt (1, 0) on sama, mis (1, 360) või (-1, 180). Fakti tuleb meeles pidada, kui polaarkoordinaadid on vaja viia ristkoordinaatide süsteemi või vastupidi. Tavaliselt kasutatakse paari defineerimiseks kanoonilist kuju, mis rangete reeglitega polaarkoordinaadi sobivasse kujusse viiks (praktika osas toome välja, kuidas polaarkoordinaadid kanoonilisse kujusse viia). Lisaks konverteerides polaarkordinaate riskoordinaatide süsteemi, tuleb kasutada trigonomeetrilistel arvutustel mitte **atan** funktsiooni, vaid **atan2** meetodit (punkt võib asuda ükskõik, millises veerandis ja arvutuse **y/x** sooritamisel läheb osa informatsioonist kaduma, kui kasutada **atan** meetodit).

## Sfääriline koordinaatsüsteem
Sfäärilises koordianaatsüsteemis defineerime punkti kolme muutujaga raadius **r**, horisontaalnurk **θ** ja vertikaalnurk **φ**, mis moodustavad kolmiku **(r, θ, φ)**. Selles süsteemis on kaks telge: horisontaalne polaartelg, mis osutab ristkoordinaatide süsteemis positiivse x-telje suunas ja vertikaalne polaartelg, mis osutab positiivse y-telje suunas.

Punkti määramiseks selles ruumis tuleb läbida järgmised sammud:
* Seisa lähtepunktis ja vaata suunas, kuhu näitab horisontaalne polaartelg. Vertikaaltelg osutab jalgadest peani.
* Siruta käsi välja samas suunas, kuhu näitab vertikaaltelg ehk otse ülesse.
* Liigu vastupäeva horisontaalnurga võrra.
* Liiguta kätt alla vertikaalnurga võrra.
* Liigu raadiuse võrra käega osutatud suunas.
* EUREKA! Oled kohal.

Sarnaselt polaarse koordinaatsüsteemiga on vaja ka sfäärilised koordinaadid viia kanoonilisse kujusse (implementeerimist vaata lähtekoodist), sest ka selles süsteemis esineb _alias_. Tuleb kasutada ka **atan2** meetodit.

![Sfääriline koordinaatsüsteem. Allikas: 3D Math Primer for Graphics and Game Development (2nd Edition)](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/3dspherical.png)

**Joonis 2** Sfääriline koordinaatsüsteem. Allikas: 3D Math Primer for Graphics and Game Development (2nd Edition)

### Ristkoordinaadistikku teisendamine

Jooniselt 2.1 näeme, kuidas matemaatikas tavaliselt polaarkoordinaate tähistatakse ja neile vastavad ristkoordinaatide süsteemi koordinaadid leitakse.

Jooniselt 2.2 näeme, kuidas 3d graafikas tavaliselt polaarnurki defineeritakse. Vertikaalnurk tähistab tõusunurka ja horisontaalnurk, mis tähistab nurgamuutust näoga osutatud suunast.

Leiame ristkoordinaadid joonise 2.1 järgi:

```
d = rsin(φ)

x = dcos(θ) = rsin(φ)cos(θ)
y = dsin(θ) = rsin(φ)sin(θ)
z = rcos(φ) 
``` 

Leiame ristkoordinaadid joonise 2.2 järgi:

```
d = rcos(h)

x = dsin(p) = rcos(h)sin(p)
y = sin(p)
z = dcos(p) = rcos(h)cos(p)
```

## Lisamaterjal
* https://www.khanacademy.org/math/precalculus/parametric_equations/polar_coor/v/polar-coordinates-1
* http://www.mathsisfun.com/polar-cartesian-coordinates.html
* http://mathinsight.org/spherical_coordinates

## Ülesanded
1. Polaarses koordinaatsüsteemis on defineeritud paar **(2.0, 60°)**. Arvuta vastavad koordinaadid ristkoordinaatide süsteemis.
1. Ristkoordinaatide süsteemis on defineeritud koordinaadid **(0, 5.0)**. Arvuta vastavad koordinaadid polaarses koordinaatsüsteemis.
1. Sfäärilises koordinaatsüsteemis on defineeritud kolmik **(5.0, 45°, 90°)**. Arvuta vastavad koordinaadid ristkoordinaatide süsteemis.
1. Ristkoordinaatide süsteemis on defineeritud koordinaadid **(5.0, 4.0, 3.0)**. Arvuta vastavad koordinaadid sfäärilises koordinaatsüsteemis.

[Vastused](Ülesannete-vastused#polaarne-ja-sfääriline-koordinaatsüsteem)  