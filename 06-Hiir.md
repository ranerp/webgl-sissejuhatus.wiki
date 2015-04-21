##Informatsioon

**Apache:** _builds/lesson06_

**Lähtekoodi asukoht**: lessons/lesson06

**Varjundajate asukoht**: shaders/lesson06

**NodeJS Käivituskäsk**:
```
npm run lesson06
```

## Kaamera liigutamine hiirega
Järgnevalt paneme kaamera hiire abil liikuma. Meil on võimalik kasutada veebilehitseja kuulareid. Kui kasutaja vajutab hiire klahvi alla ja mingis suunas seda liigutab on tal võimalik kaamerat juhtida. Kaamera pöörleb ka seekord ümber objekti. Me tahaks ka, et tal oleks võimalik objekti vaadata kaugemalt ja lähemalt. Selle jaoks kasutame hiire rullikut, millega saame muuta orbiidi raadiust. Seekord tuleb meil kasutada [sfäärilist koordinaatsüsteemi](Polaarne-ja-sfääriline-koordinaatsüsteem).

> Selles osas on jällegi päris palju matemaatikat. Kaamerat implementeerides me sellest ei pääse. Tähtis on teada, et implementeerimise mooduseid on mitmeid ja igal moodusel on oma head ja vead. Tuleb vastavalt olukorrale kaaluda, mis on parim.

## Kuularite lisamine
Esiteks on meil vaja lisada kuularid, mis kuulavad hiireklahvi vajutust ja selle lahtilaskmist. Peaks salvestama ka _boolean_ väärtuse, et kas hiir on sellel hetkel alla vajutatud või mitte. Niiviisi on meil võimalik kuulari _callback_ meetodiks kasutada samat funktsiooni.
```
//Kas hiireklahv on all või mitte
APP.isMouseDown = false;

//Kui hiir vajutatakse alla
document.addEventListener("mousedown", mouseClickHandler, false);

//Kui hiir lastakse lahti
document.addEventListener("mouseup", mouseClickHandler, false);
```

Järgnevalt on meil vaja see meetod ka luua.

```
function mouseClickHandler() {
    APP.isMouseDown = !APP.isMouseDown;

    if(APP.isMouseDown)
        document.addEventListener("mousemove", mouseMove, false);
    else
        document.removeEventListener("mousemove", mouseMove, false);
}
```

Meetod on lihtne. Iga kord kui hiir vajutatakse alla või lastakse lahti, käivitatakse meetod **mouseClickHandler**. Kui hiir on parasjagu all, siis lisatakse kuular **mouseMove()**, mis kuulab meie hiire liigutusi. Kui hiir lastakse lahti eemaldatakse kuular.

Järgmiseks on meil vaja kuulata hiire liikumist.

```
//Hiire allhoidmisel ja liigutamisel käivitub funktsioon
function mouseMove(e) {
    var x = e.webkitMovementX || e.mozMovementX;
    var y = e.webkitMovementY || e.mozMovementY;

    if(typeof x === "undefined")
        x = 0;
    if(typeof y === "undefined")
        y = 0;


    APP.cameraX += x * 0.002;
    APP.cameraY += y * 0.002;

    restrictCameraY();
    toCanonical();

    updateCamera();
}
```

Meetodi **webkitMovementX** abil on meil võimalik saada informatsioon, palju hiir selle liigutusega oma algsest positsioonist liikus. Hetkel korrutame saadud tulemuse ka juhusliku arvuga läbi, et hiir liiguks mingi soovitud kiirusega.

On vaja kuulata ka kiire rullikut. Kuna erinevates veebilehitsejates on see kuular erineva nime all kuulame neid kõiki.

```
document.addEventListener("mousewheel", mouseScrollHandler, false);
document.addEventListener("DOMMouseScroll", mouseScrollHandler, false);
document.addEventListener("onmousewheel", mouseScrollHandler, false);
```

Meetod, mis kuulab meie hiirerullikut on järgmine.

```
function mouseScrollHandler(e) {
    var delta = 0;

    if(!e)
        e = window.event;

    if(e.wheelDelta)                    /** Internet Explorer/Opera/Google Chrome **/
        delta = e.wheelDelta / 120;

    else if(e.detail)                   /** Mozilla Firefox **/
        delta = -e.detail/3;

    if(delta) {
        if(delta > 0 && APP.radius > APP.MIN_RADIUS)
            APP.radius -= APP.ZOOM_VALUE;
        else if(delta < 0)
            APP.radius += APP.ZOOM_VALUE;
    }

        if(e.preventDefault)
            e.preventDefault();
        e.returnValue = false;

    toCanonical();
    updateCamera();
}
```

Tänu Mozilla Firefoxile, mille sündmuses ei kasutata **wheelDelta** muutujat, vaid **detail** on meil vaja käsitleda mõlemat juhtumit. Lisaks tagastab Firefox muutuja ka vastasmärgiliselt. Kui meil on rullikult saadud väärtus viidud vahemikku [-1, 1] saame vastavalt väärtusele raadiust suurendada või vähendada. Seejärel võime **kaameramaatriksit** uuendada.  

## Kaamera liigutamine objekti orbiidil
Kuna me kasutame Euleri nurkasid, siis meil on vaja see viia ka kanoonilisele kujule. Selleks kasutame meetodit **toCanonical()** (algoritm raamatust "3D Math Primer for Graphics and Game Development"). Kanooniline vorm tähendab seda, et koordinaadid sfäärilises süsteemis on ainulaadsed. Meil on täidetud järgnevad tingimused:
```
r ≥ 0
-180 kraadi < cameraX ≤ 180 kraadi
-90 kraadi < cameraY ≤ 90 kraadi
raadius = 0 => cameraX = cameraY = 0
cameraY = ligikaudu 90 kraadi => cameraX = 0 
```

> Kaamera liigutamiseks saab kasutada ka maatrikseid või siis kvaternioone, mis on tegelikult tunduvalt paremad. Kvaternioonide implementeerimine on raskem ja koodi tuleks korralikult juurde kirjutada. Euleri nurgad on meile intuitiivsemad, mistõttu kasutame Euleri nurkasid. Euleri nurkade probleemiks on _Gimbal lock_.

Kaamera arvutamiseks kasutame meetodit **updateCamera()**. Arvutamine toimub järgmiselt:

1. Leiame kaamera asukoha objektist (Kasutame seda [valemit](Polaarne-ja-sfääriline-koordinaatsüsteem#ristkoordinaadistikku-teisendamine) ja vektorite liitmist).
1. Leiame suunavektori kaamerast punkti: **sihtpunkt - asukoht**.
1. Liidame kaamera asukoha ja suunavektori ning saame punkti, mida kaamera vaatab.
1. Leiame x-telje vektori kasutades polaarkoordinaatsüsteemi.
1. Järgnevalt saame vektorite ristkorrutisega leida vektori, mis defineerib kaamera üles vaatamise suuna.

See lahendus sobib hästi FPS (läbi silmade vaadates) kaameraks. Meil on aga probleem. Kui me satume põhja- või lõunapoolusele läheb kaamera katki. Lahendada probleem, kus kaamera ei lähe hulluks on suhteliselt lihtne. Määrame, mis piiridest ei tohi meie vertikaalnurk välja minna. Lahendus sobiks ka kasutajale, sest jääb alles taju, kus asub objekti alumine ja ülemine osa.

```
//Maksimaalne vertikaalnurk
APP.MAX_VERTICAL = APP.PIOVERTWO - APP.PIOVERTWO / 8;

function restrictCameraY() {
    if(Math.abs(APP.cameraY) > APP.MAX_VERTICAL) {
        if(APP.cameraY < 0)
            APP.cameraY = -APP.MAX_VERTICAL;
        else
            APP.cameraY = APP.MAX_VERTICAL;
    }
}
```

Esiteks tuleb määrata piirnurk, millest üle ei saa liikuda. Võtame mingi juhusliku nurga ~80 kraadi. Kui nüüd nurk on läinud üle piirnurga määrame talle meie poolt defineeritud maksimaalse nurga.

_VOILA!_ Kaamerat on võimalik juhtida.

## Tulemus

Kaameraga saame vaadata objekti igast küljest. Kui kasutada rullikut ja objektile lähedale minna, on näha, et osa objektist pügatakse ära, sest kolmnurgad ei asetse tüvipüramiidis.

![Pügatud kolmnurk](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson06.PNG)

**Joonis 1** Pügatud kolmnurk

## Ülesanne
1. Eemalda piirid, milles kaamera võib liikuda ja vaata, mis juhtub.
1. Võimalda kasutajal objekti suurust määrata, vajutades HTML nuppu või mõnda muud elementi.
1. Muuda kaamerat nii, et saaks maailmas vabalt ringi liikuda. 
1. Uuri, mis on _Gimbal lock_ ja mis juhtus Apollo 11'ga! 