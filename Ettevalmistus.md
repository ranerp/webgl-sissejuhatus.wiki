Enne kui alustame praktikaga, valmistame ette keskkonna, kus on hea WebGL'ga arendada. Lisaks on vaja veenduda, et GPU ja veebilehitseja WebGL'i toetab.

**Veenduge, et teie veebilehitseja toetab WebGL'i** - http://webglreport.com/

Antud materjalis kasutame serverina Node.js'i, kuid võimalik on kasutada ka Apache serverit.

> Näidete jooksutamiseks Apache serveris kopeerida kausta **builds** sisu oma **www** kataloogi.

Kui otsustate Apache kasuks võite järgmise osa juurde liikuda.

Kasutame Node.js'i ja tema järgnevaid mooduleid:
* **Node.js** http://nodejs.org/ - Node.js abil on võimalik luua sündmuspõhist, kerget ja efektiivset serverirakendust. 
* **Browserify** http://browserify.org/ - Võimaldab meil kasutada **require()** meetodit, millega erinevad moodulid sisse laadida.
* **Watchify** https://github.com/substack/watchify - Lähtekoodi muudatuste korral kompileerib koodi uuesti.
* **Nodemon** https://github.com/remy/nodemon - Serveris tehtud muudatuste korral taaskäivitatakse server.

## Node.js installeerimine Windows'is
1. Laadige alla ja installeerige Node.js.
1. Vaja on seadistada teekond, kus Node.js täideviiv programm asub:
    * _Control Panel\System and Security\System\Advanced System Settings\Environment Variables_
    * Leida sealt _System variables\Path_
    * Antud muutujasse lisada Node.js installeerimise asukoht (nt _C:\Program Files (x86)\nodejs\;_)

## Node.js installeerimine Linux'is
Uurige aadressilt https://github.com/joyent/node/wiki/installing-node.js-via-package-manager

## _Command Prompt_ vajalikke käskude teadmine
* _cd_ - Failisüsteemis liikumine. Näited:

  ```
   F: - vahetame ketast
   cd.. - liigume ühe kausta võrra tagasi
   cd "Program Files (x86)/nodejs" - liigume nodejs kausta
  ```

* _dir_ - Kaustasisu vaatamine

## Node.js moodulite installeerimine
Kui on alla tõmmatud lähtekood ja installeeritud Node.js tuleb liikuda kausta, kus antud lähtekood asub.

> cd C:/prog/webglstudy

Meie projektis asub **package.json** fail, mis sisaldab informatsiooni erinevate moodulite kohta, mida antud projekt vajab. Installeerimiseks anname käsurealt järgmise käsu:
```
npm install
```

Teine võimalus on installeerida moodulit ka globaalselt, et neid oleks võimalik kasutada kõikides projektides:

```
npm install -g browserify
npm install -g watchify
npm install -g nodemon
```

> Kui kasutad mooduleid Javascript failis _require('express')_, siis installeerida lokaalselt. Kui plaan on kasutada mooduleid käsurealt, siis installeerida globaalselt.

## Node.js õppetunni käivitamine
Node.js'i kasutame käsurealt. Olles projekti juurkataloogis on meil võimalik lihtsate skriptidega server ja moodulid käivitada.

```
//Käivitab esimese õppetunni.
npm run lesson00

npm run lesson01

...

```

Antud skripte kasutades on võimalik **lessons** kataloogis muudatusi sisse viia ja veebilehitsejat värskendades kohe ka muudatusi märgata.

> Lõpetamiseks kasutada **CTRL** + **C** klahvikombinatsiooni.

> Kui juhtub, et **Watchify** lõpetab töötamise, siis tuleb õppetund taaskäivitada.  



