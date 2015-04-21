Mis on valgus? Valgust defineeritakse kui elektromagneetilist radiatsiooni kindlal lainepikkusel, mida inimene suudab tajuda. Olenevalt materjalist võib mingi osa lainest materjalis neelduda. Seetõttu olenevalt, mis lainepikkust valgusallikas kiirgab ja materjal neelab, peegeldub inimsilma tagasi kindel lainepikkus, mida me tajume ja defineerime kui värvust.

Värvusi ei ole mõistlik arvutigraafikas defineerida lainepikkustega, vaid parem on kasutada RGB-mudelit. Seda mudelit kasutavad monitorid, telekad, videokaamerad jne. Mudelis on defineeritud kolm komponenti: R (punane), G (roheline), B (sinine), mida saab varjundajates defineerida järgmiselt:

`vec4(1.0, 1.0, 1.0, 1.0)`

> Neljas komponent defineerib läbipaistmatust.

> Kui tavaliselt inimesed on harjunud, et värvid on vahemikus 0-255, siis varjundajates on see normaliseeritud ehk vahemikus 0-1.

## Valgustusmudel
Reaalses peegeldub valgus mitme objekti pealt, enne kui ta jõuab inimese silma. Kui me arvestaks renderdamisel igat valguskiirt ja tema teekonda, muutuksid kalkulatsioonid väga keerukaks ja ressurssinõudlikuks, mida tänapäeval rahuldava kaadrisagedusega ei ole reaalajas jooksvas rakenduses võimalik saavutada. Aastal 1975 tutvustas Bui Tuong Phong valgustusmudelit, mis on kiire, piisavalt reaalne ja lihtne. Mudelis on neli komponenti: emiteeriv (_emmissive_), peegelduv (_specular_), hajus (_diffuse_) ja küllastunud (_ambient_) (Dunn, Parberry, 2011).
* **Emiteeriv** - Radiatsiooni kogus, mida objekt kiirgab tasapinnast defineeritud suunas. Ei sõltu valguskiire langemise suunast.
* **Peegelduv** - Valgus, mis tuleb otse valgusallikast ja peegeldub tasapinnast nagu täiesti sile peegel vaataja silma. Annab objektile läikiva välimuse.
* **Hajus** - Valgus, mis tuleb allikast mingi nurga all ja hajutub ühtlaselt üle pinna.
* **Küllastunud** - Valgus, mis täidab tervet ruumi. Komponent imiteerib mitteotsest valgust, mis ruumis mitmeid kordi põrkub.

![Valguse komponendid](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lightingcomp.png)

**Joonis 1** Valguse komponendid. Allikas: 3D Math Primer for Graphics and Game Development.

Mudelis omistatakse igale objektile materjal, mis defineerib objekti omadusi. Materjali atribuutideks on eelpool mainitud neli komponenti ja lisaks ka näiteks läige (mida läikivam on materjal, seda suurem on peegelduv punkt). 

## Valguse arvutamine
Mudelis ei võta me arvesse mitteotsest valgust ja arvestame vaid kiirtega, mis peegelduvad objektilt meie silma. Esiteks on meil vaja teada valguse ja materjali värvuseid. Vaja on teada ka:
* valgusallika kiirgamise suunda
* punkti koordinaate
* punkti tasapinna normaalvektorit
* vaataja koordinaate

Arvutuseks kasutatav valem on järgmine: **lõppvalgus = küllastunud + hajus + emiteeriv + peegelduv**

> **·** tähistab vektorite skalaarkorrutist

**küllastunud = (küllastunud<sub>ruum</sub> + küllastunud<sub>material</sub>)max(n·l, 0)**

**hajus = hajus<sub>valgusallikas</sub> + hajus<sub>materjal</sub>**

**emiteeriv = emiteeriv<sub>materjal</sub>**

**peegelduv = (peegelduv<sub>valgusallikas</sub> + peegelduv<sub>materjal</sub>)max(v·r, 0)<sup>m<sub>läige</sub></sup>**

### Kuidas arvutada kiire peegeldus?
Kasutades vektoreid ja nende seaduseid on suhteliselt lihtsalt võimalik välja arvutada objektilt peegeldunud kiir (vaata joonist 2). Varjundajates on võimalik kasutada *reflect* meetodit, kuid see arvutuskäik on vaja endale selgeks teha, sest näitab mitmeid printsiipe, kuidas tehted vektoritega käivad ja miks on meil üldse normaalvektoreid vaja.

![Valguse peegeldus](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lightreflection.png)

**Joonis 2** Valguse peegeldumine

**Arvutuskäik**: 
* **(n·l)n**: Teades suunavektorit punktist valgusallikani on meil võimalik see projekteerida punkti normaalvektorile. Vektorite skalaarkorrutise **(n·l)** abil on meil võimalik leida vektori **l** projekteeritud pikkus kõikidele vektoritele, mis on paralleelsed vektoriga n. Korrutades pikkuse normaalvektoriga **n** saame me normaalvektorile projekteeritud vektori **(n·l)n**.
* **-l**: Kuna täiuslikult peegeldunud vektori projekteeritud pikkus normaalvektoriga risti olevale tasapinnale on vastassuunaline vektorile **l**, leiame **-l** vahetades vektori **l** märgid.
* **2(n·l)**: Kui projekteerida **-l** normaalvektorile on näha, et liikusime mööda normaalvektorit **-2(n·l)** pikkust alla, kuid meil oleks vaja liikuda vastasuunas, milleks arvutame 2(n·l)n.
* **r**: Vektorite kolmnurga reeglist teame, et kahe vektori liitmisel tekib vektor, mille alguspunkt asub esimese vektori algspunktis ja lõpp-punkt teise vektori lõpp-punktis. Arvutame **-l + 2(n·l)n => 2(n·l)n - l** 

## Hajus- ja peegeldusfaktorite arvutamine
Kui meil on teada reflekteeritud vektor on meil võimalik arvutada hajus- ja peegeldusfaktorid, mis näitavad, kui suur panus on nendel komponentidel koguvalgusele.

Meil on teada fakt, et tasapind, mida kiired tabavad ristnurga all, saab rohkem valgust, kui tasapind, mida kiired tabavad kaldnurga all (vaata joonist 3). Kui me reaalselt vaatame, kuidas valgus peegeldub mingilt läikivalt materjalilt, siis näeme, et mida väiksem on nurk peegeldunud vektori ja meie silma suunatud vektori vahel, seda läikivam on see punkt.

Vektorite skalaarkorrutisega saame ühe vektori projekteeritud pikkuse teisele vektorile. Kui tegu on ühikvektoritega (mis vastab tavaliselt tõele), siis skalaarkorrutis on vahemikus **-1 < (a·n) < 1**. Suhtelise nurga saab määrata lihtsalt:
* **(a·n) = 0 ehk ϴ = 90º**: vektorid on risti.
* **(a·n) < 1 ehk 90º < ϴ ≤ 180º**: vektorid osutavad laias laastus vastassuunas.
* **(a·n) > 0 ehk 0º ≤ ϴ < 90º**: vektorid osutavad laias laastus samassuunas.  

Läikivuse arvutamiseks arvutame nurga vektorite **v** ja **r** vahel (vaata joonist 3). Saadud tulemuse saame astendada ka materjali läikega või läike eksponendiga, mille abil on võimalik läikeomadusi hästi kontrollida. Seega peegelduskomponenti saame kontrollida korrutades selle läikefaktoriga: **max(v·r, 0)<sup>m<sub>läige</sub></sup>**.

Hajuvuskomponendi kontrollimiseks on meil hajuvusfaktor. Mida väiksem on nurk **n** ja **l** vahel, seda "eredam" on objekt. Hajuvusfaktor on lihtne: **max(n·l, 0)**  

![Peegeldumine](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/reflection.png)

**Joonis 3** Peegeldus 

## Lisamaterjal
* http://http.developer.nvidia.com/CgTutorial/cg_tutorial_chapter05.html
* 3D Math Primer for Graphics and Game Development (2nd Edition) Chapter 10.6 - 10.7.

## Ülesanded
1. Kui reflekteeritud vektori ja vaataja suunalise vektori vaheline nurk on täisnurk, siis mis on läikefaktor?
1. Punkti normaalvektori ja valgusallika suunalise vektori vaheline nurk on nürinurk, siis mis on hajuvusfaktor? 
1. Ruumis on kaks valgusallikat, mis simuleerivad päikest ja mille kiired langevad erinevast suunast. Meil on teada punkti normaalvektor n ja valgusallikate l<sub>1</sub> ja l<sub>2</sub> suunavektorid punktist. Kumma valgusallika läikefaktor on suurem?
  * n = (0.0, 1.0, 0.0)
  * l<sub>1</sub> = (0.707, -0.707, 0.0)
  * l<sub>1</sub> = (-0.707, -0.707, 0.0)

[Vastused](Ülesannete-vastused#valgus-ja-valgustusmudel)