WebGL'ga seotud teema on väga suur ja lai ning me ei saa käsitleda absoluutselt kõike, mistõttu on koostatud materjal küllaltki kokkuvõtlik, kuid siiski piisavalt informatiivne. Kindlasti võib ette tulla mitmeid asju, millest aru ei saa või vajaks detailsemat seletust ja julgelt tasub lugeda lisamaterjali, mis teooria osas on välja toodud.

Võid alustada õppimist nii teooria lugemisega kui ka praktika tegemisega. Iga praktika osa alguses on viidatud teooria osale, mida peaks siiski enne lugema. Iga praktilise osaga käib kaasas lähtekood, mida on võimalik uurida ja puurida päikeseloojanguni. Alljärgnevalt leiad ühe võimalikust õpiteest, kuidas materjali kasutada. 

### Lähtekood
Lähtekood on meie põhiline õppevahend. Lähtekood on kommenteeritud detailideni, nii et õppur, kes on oskuslik lähtekoodi lugeja võib saada päris palju informatsiooni, lugedes lihtsalt lähtekoodi.

> Lähtekood asub WIKI'st eelneval URL'il: https://github.com/twtChnz/webgl-sissejuhatus. 

Igal tunnil on oma lähtekood. Apache kasutajatel on see **builds/lesson00/js/bundle.js** ja NodeJS kasutajatel on see **lessons/lesson00/main.js**

Igas tunnis on meil ka erinevad varjundajad, mis asuvad vastava tunni kaustas.
* Tipuvarjundaja: **vertex.shader**
* Pikslivarjundaja: **fragment.shader**

Lähtekoodi struktuur on järgmine:
```
////////////////////////////Osa, mis loob konteksti ja laeb meie varjundajad serverist/////////////

Antud osa tegeleb meile tüütu osaga ehk varjundajate laadimisega ja konteksti loomisega.
Antud osa ei muutu peatükkide vältel. Muutuvad vaid failide asukohtade väärtused.

/////////////////////////// LESSON00 - ESIMENE KOLMNURK ///////////////////////////////////////////

Tegu on põhiosaga, mis peatükkide käigus areneb ja muutub. Siin on võimalik koodi katsetada ja muuta.

////////////////////////////////////////// LÕPP /////////////////////////////////////////////////// 
 
``` 

### Samm 1

Käesoleva materjali omandamiseks on soovitavad alustuseks lugeda teooriast järgnevad peatükid:

* [Renderdamise järjekord](Renderdamise-järjekord)
* [Varjundajad](Varjundajad)

Antud peatükid peaksid andma ettekujutuse, kuidas WebGL töötab. Neid teemasid tasub niikaua uurida, kuni tekib selge ülevaade, kuidas renderdamise järjekord töötab.

### Samm 2

Alustada praktikaga.

Tõmmata või kloonida(olenevalt GitHub kogemusest) lähtekood aadressilt: https://github.com/twtChnz/webgl-sissejuhatus. 

Kasutada võib NodeJS serverit või Apache serverit nagu WAMP(Windows) või LAMP(Linux). Algajatel, kellel ei ole Javascript'is kogemusi on kindlasti parem kasutada Apache serverit.

Kasutades **Apache't** tuleb kopeerida **builds** kaust oma **Apache** serveri kausta.

```
Apache lähtekood -> <peakaust>\builds\

Kopeerida kausta, mida Apache serveerib -> C:\wamp\www\builds\
```

Antud kaustas asuvad vastavate tundide lähtekood.

Kui kasutate NodeJS serverit, siis räägime pikemalt osas [Ettevalmistus](Ettevalmistus). Sel juhul asuvad tundide lähtekoodid järgnevas kohas:
```
<peakaust>\lessons\
```

### Samm 3

Tööta kõik praktika peatükid korralikult läbi. Paralleelselt uuri teooriat ja ära karda asju ka mujalt uurida. Kõike ei pruugi kohe mõista ja mõistmine võib saabuda hilinemisega.

Teooria osas on ära toodud WebGL meetodid ja näitekood, kuidas meetodit kasutada. Kui ei ole täpselt selge, mida antud meetod teeb, siis uuri seda sealt.

Uuri näitekoodi. Muuda näitekoodi. Kui on välja toodud ülesanded, lahenda need. Ürita olla loominguline ja ise midagi teha. Võib selguda, et mingi asi ei ole teostatav või ei ole piisavalt teadmisi. Võib juhtuda, et järsku hakkad mõistma, miks on asju just sellisel viisil lahendatud.

### Samm 4 või 5

Hakka lahendama praktika viimases peatükis välja toodud [lisaülesandeid](09-Lisaülesanded). Kui antud ülesanded ei sobi mõtle ise midagi välja.

### Samm 5 või 4

Loe välja toodud  [alternatiivseid või jätkamiseks mõeldud materjale](Alternatiivne-materjal-ja-õppimise-jätkamine).  





