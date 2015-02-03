Renderdamise järjekorras konverteeritakse tipud mitme ruumi vahel enne, kui nad jõuavad kaadripuhvrisse.

Kõige parem seletus on tõenäoliselt illustreeriv näide reaalsest maailmast. Oletame, et meil on tool, mis paikneb ruumis. Tooli **objektruum** võib olla näiteks tema tagumine vasak jalg, mille koordinaadid on (0, 0, 0). Kui me liigume mööda antud jalga üles muutub meie y koordinaat. Jõudes Seljatoeni võime paikneda näitlikult koordinaatidel (0, 40cm, 0).

Tool paikneb muidugi toas ja meie tuba on **maailmaruum**. Oletame, et meie toa alumine vasak nurk põrandal tähistab koordinaate (0, 0, 0). Tool asub nurgast ühe meetri kaugusel paremal ja kuna ühik, mida me kasutame on sentimeeter on tooli koordinaadid maailmaruumis (100cm, 0, 0). Tooli seljatoe koordinaadid maailmaruumis on seega (100cm, 40cm, 0). Tooli enda ruumist maailmaruumi viimiseks kasutame **mudelmaatriksit**.

Järgmiseks tahame viia antud toa ja seal paikneva tooli vaatesse, mida näeb meie silm ehk **kaameraruumi**. Asume me näiteks  akna taga ja vaatame antud ruumi. Koordinaadid (0, 0, 0) tähistavad seda, kus paikneb meie silm. Meie silm asub ülevalpool tooli maailmaruumi koordinaatidel (200cm, 100cm, 0) ja meie vaatest on tooli seljatoe koordinaadid (-100cm, -60cm). Maailmaruumist silmavaatesse viimiseks kasutame **kaameramaatriksit**.

Kui me tahaks kõike seda, mida me näeme joonistada ehk projekteerida antud 3D vaade 2D ruumi on meil vaja kasutada *projektsioonmaatriksit*. 

Järgmiste ruumide ja konverteerimistega tegeleb _API_ ja neid me iseseisvalt muuta ei saa. 

### Objektiruum
Objekti kohalik ruum. Valmistades CAD- või 3D modeleerimistarkvaras mõne objekti, asub ta objektiruumis.

### Maailmaruum
Ruum või stseen, kus kõik objektid paiknevad. Tipud paiknevad koordinaatidel vastavalt selle, kus nad maailmas paiknevad.
> Objektiruumist maailmaruumi saame me mudelmaatriksiga.

### Kaameraruum
Kaameraruum on vaade maailmale läbi kaamerasilma. Tipud paiknevad koordinaatidel vaadates neid läbi kaamerasilma.
> Maailmaruumist kaameraruumi saame kaameramaatriksiga.

### Pügamisruum
Enne pügamisruumi oli tipu **w** koordinaat 1.0. Pügamisruumis paikenvates tippudes on **w** koordinaadis vajalik info, et antud tipp 2D ruumi projekteerida. Pügamisruumis olevatele tippudele on teostatud kaamera suum (_field of view_). Pügamisruumis on tippud viidud ülilihtsale kujule, mille abil on võimalik määrata, kas tipud paiknevad defineeritud maailmas või mitte.

> Vajalik info koordinaati **w** saadakse projektsioonmaatriksi korrutamisel, kus toimub tehe **w** = **z**.

Tipp on nähtaval, kui täidetud on järgmised tingimused:
```
(vasak tasand) -w  ≤  x  ≤  w (parem tasand)
(alumine tasand) -w  ≤  y  ≤  w (ülemine tasand)
(lähem tasand) -w  ≤  z  ≤  w (kaugem tasand)
```

Kui kõik tipu koordinaadid rahuldavad antud tingimusi paikneb tipp ruumis ja pügamist ei toimu.

> Projektsioonmaatriksiga viime Kaameraruumist pügamisruumi saame projektsioonmaatriksiga.

### Normaliseeritud seadme koordinaadid (_NDC_)
3D ruumist on tipud viidud 2D ruumi. _NDC_ ruumi viiakse tipud teostades nende peal homogeenne jagamine ehk x/w, y/w/ ja z/w.

> Homogeenne jagamine on projekteerimine.   

### Vaateakna ruum
Kui pügamisruumis olevad tipud on pügatud (vaatest väljas olevad tipud on ära visatud), siis kaardistatakse tipud vaateakna ruumi koordinaatidele, mis vastab pikslile kaadripuhvris.

Antud ruumi koordinaadid on ekraanil olevate pikslite koordinaadid.  

Antud ruumis on koordinaat (0, 0) vasak ülemine äär. Kui siiamaani on y-telje positiivne suund olnud ülesse, siis aknaruumis on alla.

![Tippude konverteerimine renderdamise järjekorras](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/coordinatespaces.png)

**Joonis 1** Tippude konverteerimine renderdamise järjekorras

## Lisamaterjal
* http://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/
* http://http.developer.nvidia.com/CgTutorial/cg_tutorial_chapter04.html
* http://www.arcsynthesis.org/gltut/Positioning/Tutorial%2006.html#d0e5963
* http://www.arcsynthesis.org/gltut/Positioning/Tutorial%2007.html#d0e6879