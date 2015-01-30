Mis on valgus? Tavaliselt kutsuvad inimesed valguseks elektromagneetilist radiatsiooni kindlal lainepikkusel, mida inimene suudab tajuda. Olenevalt materjalist võib mingi osa lainest antud materjalis neelduda. Seetõttu olenevalt, mis lainepikkust valgusallikas kiirgab ja materjal neelab, peegeldub inimsilma tagasi kindel lainepikkus, mida me tajume ja defineerime kui värvust.

Värvusi ei ole mõistlik arvutigraafikas defineerida lainepikkustega, vaid parem on kasutada RGB-mudelit. Antud mudelit kasutavad monitorid, telekad, videokaamerad jne. Mudelis on defineeritud kolm komponenti: R (punane), G (roheline), B (sinine), mida saab varjundajates defineerida järgmiselt:

`vec4(1.0, 1.0, 1.0, 1.0)`

> Neljas komponent defineerib läbipaistmatust.

> Kui tavaliselt inimesed on harjunud, et värvid on vahemikus 0-255, siis varjundajates on see normaliseeritud ehk vahemikus 0-1.

## Valgustusmudel
Reaalses maailmas põrkab valgus valgusallikast mitme objekti pealt enne, kui ta jõuab meie silma. Kui me arvestaks renderdamisel igat valguskiirt ja tema teekonda, muutuksid kalkulatsioonid väga keerukaks, mida tänapäeval ei ole praktiline teha. Aastal 1975 tutvustas Bui Tuong Phong valgustusmudelit, mis on kiire, piisavalt reaalne ja lihtne. Mudelis on neli komponenti: emiteeriv (_emmissive_), peegelduv (_specular_), hajus (_diffuse_) ja küllastunud (_ambient_).
* **Emiteeriv** - Radiatsiooni kogus, mida objekt kiirgab tasapinnast defineeritud suunas. Ei sõltu valguskiire langemise suunast.
* **Peegelduv** - Valgus, mis tuleb otse valgusallikast ja peegeldub tasapinnast nagu täiesti sile peegel vaataja silma. Annab objektile läikiva välimuse.
* **Hajus** - Valgus, mis tuleb allikast mingi nurga all ja hajutub ühtlaselt üle pinna.
* **Küllastunud** - Valgus, mis täidab tervet ruumi. Antud komponent imiteerib mitteotsest valgust, mis ruumis mitmeid kordi põrkub.

Mudelis omistatakse igale objektile materjal, mis defineerib objekti omadusi. Materjali atribuutideks on eelpool mainitud neli komponenti ja lisaks ka näiteks läige (mida läikivam on materjal, seda suurem on peegelduv punkt). 

## Valguse arvutamine
Antud mudelis ei võta me arvesse mitteotsest valgust ja arvestame vaid kiirtega, mis peegelduvad objektilt meie silma. Esiteks on meil vaja teada valguse ja materjali värvuseid. Vaja on teada ka:
* valgusallika kiirgamissuunda
* punkti koordinaate
* punkti tasapinna normaalvektorit
* vaataja koordinaate

Arvutuseks kasutatav valem on järgmine:

**h = v + l/|v + l|**

**lõppvalgus = küllastunud + hajus + emiteeriv + peegelduv**

**küllastunud = (küllastunud<sub>ruum</sub> + küllastunud<sub>material</sub>)max(n·l, 0)**

**hajus** = hajus<sub>valgusallikas</sub> + hajus<sub>materjal</sub>**

**emiteeriv = emiteeriv<sub>materjal</sub>**

**peegelduv = (peegelduv<sub>valgusallikas</sub> + peegelduv<sub>materjal</sub>)max(n·h, 0)<sup>m<sub>läige</sub></sup>**

![Peegeldumine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/phongmodel.png)

## Lisamaterjal
* http://http.developer.nvidia.com/CgTutorial/cg_tutorial_chapter05.html
