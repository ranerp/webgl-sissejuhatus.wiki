Objektide defineerimiseks ruumis kasutame Cartesian'i koordinaatsüsteemi, mille alternatiiviks oleks polaar või sfäär koordinaatsüsteemid. Antud süsteemidega on võimalik implementeerida näiteks erinevaid kaameraid.

## Polaar koordinaatsüsteem
Polaar koordinaatsüsteemis defineeritakse punkti kahe muutujaga raadius **r** ja nurk **θ**, mis moodustavad paari **(r, θ)**. Antud süsteem on kahemõõtmeline ja süsteemil on üks telg, mida nimetatakse polaarteljeks. Antud telg osutab tavaliselt paremale (vt joonist 6), kuid olenevalt vajadusele võib antud telge defineerida selliselt, et see osutaks objekti vaatamise suunda (3D mängumootorites).

Punkti määramiseks kahemõõtmelises ruumis võib seda ette kujutada järgmiselt:
* Vaata polaartelje osutamise suunas, ise asudes lähtepunktis.
* Pööra ennast defineeritud nurga võrra.
* Liigu edasi raadiuse võrra.
* EUREKA! Oledki kohal.

![Polaar koordinaatsüsteem](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/polar2d.png) 

**Joonis 6** Polaar koordinaatsüsteem

Võrreldes Cartesian'i süsteemiga eksisteerib polaar koordinaatsüsteemis selline fenomen nagu _alias_ ehk igat punkti on võimalik defineerida lõpmatul arvul viisil. Punkt (1, 0) on sama, mis (1, 360) või (-1, 180). Antud fakti tuleb meeles pidada, kui polaarkoordinaadid on vaja viia Cartesian'i süsteemi või vastupidi. Tavaliselt kasutatakse paari defineerimiseks kanoonilist kuju, mis rangete reeglitega polaarkoordinaadi sobivasse kujusse viiks. Lisaks konverteerides polaarkordinaate Cartesian'i süsteemi, tuleb kasutada trigonomeetrilistel arvutustel mitte **atan** funktsiooni, vaid **atan2** meetodid (punkt võib asuda ükskõik, millises veerandis ja arvutuse **y/x** sooritamisel läheb osa informatsioonist kaduma).

## Sfääriline koordinaatsüsteem

