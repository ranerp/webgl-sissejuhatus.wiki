##Informatsioon

**Apache:** _builds/lesson04_

**Lähtekoodi asukoht**: lessons/lesson04

**Varjundajate asukoht**: shaders/lesson04

**NodeJS käivituskäsk**:
```
npm run lesson04
```

**Avada ka**: utils/looper.js

## Liikumine
Selles tunnis vaatame, kuidas liigutada kaamerat ümber objekti ja ka objekti ümber oma x-telje.

Kui me tahame, et meil toimuks objektide liikumine on meil vaja tsüklit. Seetõttu loome _Looper_ klassi, mis tsüklis meie **render()** meetodit välja kutsuks. Hetkel on aga probleem, nimelt toimub meil **render()** meetodis ka kõike muud, kui ainult renderdamine. Kood vajab korrastamist. Seletame seega lahti, kuidas peaks rakendus välja nägema, kui meil on tegu tsükliga.  

### Looper
Esiteks räägime, mida teeb _Looper_. Veebilehitsejates on meetod **requestAnimationFrame()**. Esimeseks parameetriks tahab funktsioon _callback_ meetodit, mis kutsutakse välja iga tsükli alguses. Kutsudes välja meetodit **looper.loop()** hakatakse meie poolt defineeritud funktsiooni tsüklis jooksutama. Selles funktsioonis peaks toimuma objektide uuendamine ja renderdamine.

Animatsioonide puhul on väga tähtis aeg, mis läheb ühe tsükli läbimiseks. Kui meil on võimas protsessor ja graafikakaart, siis läbitakse üks tsükkel kiiremini, kui nõrgema masina peal. Kui meil toimub tsüklis objektide liigutamine, siis ühes sekundis võib võimsamas masinas objektid liikuda mitmeid kordi rohkem, kui aeglasema arvutiga. Probleemi lahendamiseks on meil vaja **praeguse ja eelmise aja vahet** ehk **deltaaega**. Seetõttu on meil loodud ka meetod **calculateDeltaTime()**:
```
calculateDeltaTime: function() {
     var timeNow = new Date().getTime();

     if(this.lastTime != 0)
         this.deltaTime = (timeNow - this.lastTime) / 16;

     this.lastTime = timeNow;
},
```

> Deltaaeg on võimsamates masinates väiksem ja korrutades selle objekti kiirusega, liigub objekt väiksema vahemaa.

### Meetod __setup()__
Meetod kutsutakse välja, kui varjundajad on laetud. Siin toimub puhvrite loomine ja andmetega täitmine ning maatriksite initsialiseerimine. Ühesõnaga kõik, mis tsüklis ei muutu.

Ühtsete muutujate ja atribuutide asukohad määrame ka just selles funktsioonis. Uued asukohad tuleb küsida ainult juhul, kui me võtame kasutusel uue programmi.

### Meetod _render()_
Meetod kutsutakse välja iga tsükkel. Selleks hetkeks on kõik vajalikud andmed puhvris ja initsialiseeritud. Enne renderdamist on vaja ainult puhvrid kontekstiga siduda, viidata õigetele tipuatribuudi andmetele, määrata ühtsed muutujad ja lõpetuks kogu kompott renderdada.

## Objektide ja kaamera liigutamine

Enne kaadri renderdamist ekraanile, tuleb meil objektide liigutamiseks maatrikseid uuendada.
```
//Kutsutakse välja Looper objektis iga kaader
function loop(deltaTime) {
    update(deltaTime);

    render();
}

//Uuendab andmeid, et oleks võimalik stseen liikuma panna
function update(deltaTime) {
    APP.time += deltaTime / 100;

    updateCamera();
    updateObject();
}
```

### Kaamera liigutamine - meetod _updateCamera()_
Tahame, et kaamera pöörleks ümber objekti. Kaamera liigutamiseks on vaja uuendada ka **kaameramaatriksit**. Tuleb tegeleda matemaatikaga (_Oh noes!_).

Kaamera liigutamiseks defineerisime muutuja **time**, mille abil on võimalik [polaarses koordinaatsüsteemis](Polaarne-ja-sfääriline-koordinaatsüsteem) seda liigutada. Aja suurendamiseks kasutame _Looper_'st saadud deltaaega. Mõistlik on see jagata ka mingi arvuga, et see liiga kiiresti ümber objekti ei liiguks.

Me tahame, et kaamera pöörleks ümber objekti mingil kindal kaugusel, milleks on vaja raadiust. Kuna me liigume polaarses koordinaatsüsteemis, ehk 2D ruumis võime võtta kasutusel ka muutuja **cameraHeight**, et kaamerasobivale kõrgusele viia.

Kaameramaatriksi loomiseks kasutame meetodit **mat4.lookAt()**. Meil on vaja teada:
* Kaamera asukohta
* Punkti, mida kaamera vaatab
* Kaamera ülesse suunda näitavat vektorit

Kaamera kauguse objektist saame kasutades lihtsat trigonomeetriat. Toome koordinaadid ristkoordinaatsüsteemi, kus **x = raadius * Math.cos(nurk)** ja **y = raadius * Math.sin(nurk)** (meie puhul z = y).

```
//Leiame kaamera positsiooni, mis ajas liigub polaarses koordinaatsüsteemis ja mille teisendame ristkoordinaatsüsteemi
APP.cameraAt = [APP.objectAt[0] + radius * Math.cos(APP.time),       // X
                 cameraHeight + APP.objectAt[1],                     // Y
                 APP.objectAt[2] + radius * Math.sin(APP.time)];     // Z
```

Kaamera asukoht on leitud. Järgnevalt tuleb leida, mis vektor kaamerast objektini. Selleks kasutame vektorite lahutamist.

```
 //Leiame vektori, kaamerast objektini
var lookDirection = [APP.objectAt[0] - APP.cameraAt[0],               // X
                     APP.objectAt[1] - APP.cameraAt[1],               // Y
                     APP.objectAt[2] - APP.cameraAt[2]];              // Z
```

Kuna meil on vaja punkti, mida kaamera vaatab saame kaks vektorit liita ja asumegi punktis, mida kaamera vaatab.
```
//Leiame punkti, mida kaamera vaatab
vec3.add(APP.lookAt, APP.cameraAt, lookDirection);
```

Lõpuks saame täiesti uue kaameramaatriksi, mis sisaldab uusi koordinaate.
```
//Uuendame kaameramaatriksit
mat4.lookAt(APP.viewMatrix, APP.cameraAt, APP.lookAt, APP.up);
```

### Objekti liigutamine - meetod _updateObject()_
Objekti liigutame lihtsalt ümber oma x-telje mingi juhusliku radiaani võrra.
```
mat4.rotateX(APP.modelMatrix, APP.modelMatrix, 0.005);
```

## Kokkuvõte

Võtame kõik etapid kokku:

1. Programmi laadimine - _getProgram()_

1. Puhvrite, maatriksite sätestamine - _setup()_

1. Tsükkel - _loop()_
  * Objektide uuendamine _update()_
    * Kaamera liigutamine _updateCamera()_
    * Objekti liigutamine _updateObject()_
  * Renderdamine _render()_   

## Tulemus

Rakendust käivitades liigub objekt ümber oma x-telje ja kaamera ümber objekti. Üks kaader liikumist võib olla selline nagu näidatud jooniselt 1.

![Kaader liikumisest](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson04.PNG)

**Joonis 1** Kaader liikumisest

## Ülesanded

1. Muuda kaamera liikumissuunda.
1. Muuda objekti liikumist nii, et iga kaader pööraks objekti umbes 180 kraadi.
1. Renderda eelmises tunnis enda tehtud kolmnurk ja pane ta liikuma nelinurga kõrvale.


 




