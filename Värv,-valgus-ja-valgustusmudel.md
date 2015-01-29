Mis on valgus? Tavaliselt kutsuvad inimesed valguseks elektromagneetilist radiatsiooni kindlal lainepikkusel, mida inimene suudab tajuda. Olenevalt materjalist võib mingi osa lainest antud materjalis neelduda. Seetõttu olenevalt, mis lainepikkust valgusallikas kiirgab ja materjal neelab, peegeldub inimsilma tagasi kindel lainepikkus, mida me tajume ja defineerime kui värvust.

Värvusi ei ole mõistlik arvutigraafikas defineerida lainepikkustega, vaid parem on kasutada RGB-mudelit. Antud mudelit kasutavad monitorid, telekad, videokaamerad jne. Mudelis on defineeritud neli komponenti: R (punane), G (roheline), B (sinine), A (läbipaistmatus), mida saab varjundajates defineerida järgmiselt:

`vec4(1.0, 1.0, 1.0, 1.0)`

> Kui tavaliselt inimesed on harjunud, et värvid on vahemikus 0-255, siis varjundajates on see normaliseeritud ehk vahemikus 0-1.

## Valgustusmudel
Reaalselt valgus põrkab ruumis ringi ja materjali värvusele lisandub veel teistelt objektidelt põrkav valgus. Kui me arvestaks renderdamisel igat valguskiirt ja tema teekonda, muutuksid kalkulatsioonid väga keerukaks, mida tänapäeval ei ole praktiline teha. Aastal 1975 tutvustas Bui Tuong Phong valgustusmudelit, mis on kiire, piisavalt reaalne ja lihtne. Mudelis on neli komponenti: emiteeriv (_emmissive_), peegelduv (_specular_), hajus (_diffuse_) ja küllastunud (_ambient_).
* **Emiteeriv** - Radiatsiooni kogus, mida objekt kiirgab tasapinnast defineeritud suunas.
* **Peegelduv** - Valgus, mis tuleb otse valgusallikast ja peegeldub tasapinnast nagu täiesti sile peegel.
* **Hajus** - Valgus, mis tuleb allikast mingi nurga all ja hajutub ühtlaselt üle pinna.
* **Küllastunud** - Valgus, mis täidab tervet ruumi. Antud komponent on spetsiaalselt sellepärast, et imiteerida mitteotsest valgust, mis ruumis ringi põrkab.

## Valguse arvutamine
Kui me ei kasuta globaalset illuminatsiooni (_global illuminatsion_), siis me ei võta arvesse mitteotsest valgust. Arvutamisel on meil vaja teada valgusallika kiirgamissuunda, punkti koordinaate, punkti tasapinna normaalvektorit ja vaataja koordinaate. 

![Peegeldumine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/phongmodel.png)

## Lisamaterjal
* http://http.developer.nvidia.com/CgTutorial/cg_tutorial_chapter05.html
