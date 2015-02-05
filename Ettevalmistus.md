Enne kui alustame praktikaga, valmistame ette keskkonna, kus on hea WebGL'ga arendada. Lisaks on vaja veenduda, et GPU ja veebilehitseja WebGL'i toetab.

**Veenduge, et teie veebilehitseja toetab WebGL'i** - http://webglreport.com/

Kindlasti on enamus lugejaid kasutanud Apache serverit nagu Wamp või midagi taolist. Antud materjalis kasutame serverina Node.js'i.

> Kui mingil põhjusel ei soovi Node.js kasutada, siis on täiesti võimalik kasutada ka Apache serverit. Kõik näited töötavad ka ilma Node.js'ta. Kui on soov aga lähtekoodi muuta, siis tuleb _script_ sildiga vajalikud Javascript failid laadida õiges järjekorras:
```
<script src="js/<esimenefail>.js"></script>
<script src=js/<teinefail, mis kasutab esimest></script>
```

Kasutame Node.js'i ja tema järgnevaid mooduleid:
* **Node.js** - http://nodejs.org/
* **Browserify** - http://browserify.org/
* **Watchify** - https://github.com/substack/watchify
* **Nodemon** - https://github.com/remy/nodemon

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

## Node.js kasutamine
Node.js'i kasutame käsurealt.




