Renderdamise järjekorras konverteeritakse tipud mitme ruumi vahel enne, kui nad jõuavad kaadripuhvrisse.

Kõige parem seletus on tõenäoliselt illustreeriv näide reaalsest maailmast. Oletame, et meil on tool, mis paikneb ruumis. Tooli **objektruum** võib olla näiteks tema tagumine vasak jalg, mille koordinaadid on (0, 0, 0). Kui me liigume mööda jalga üles muutub meie y koordinaat. Jõudes seljatoeni, võime paikneda näitlikult koordinaatidel (0, 40cm, 0).

Tool paikneb muidugi toas ja meie tuba on **maailmaruum**. Oletame, et meie toa alumine vasak nurk põrandal tähistab koordinaate (0, 0, 0). Tool asub nurgast ühe meetri kaugusel paremal ja kuna ühik, mida me kasutame on sentimeeter on tooli koordinaadid maailmaruumis (100cm, 0, 0). Tooli seljatoe koordinaadid maailmaruumis on seega (100cm, 40cm, 0). Tooli enda ruumist maailmaruumi viimiseks kasutame **mudelmaatriksit**.

Järgmiseks tahame viia toa ja seal paikneva tooli vaatesse, mida näeb meie silm ehk **kaameraruumi**. Asume me näiteks  akna taga ja vaatame ruumi. Koordinaadid (0, 0, 0) tähistavad seda, kus paikneb meie silm. Meie silm asub ülevalpool tooli maailmaruumi koordinaatidel (200cm, 100cm, 0) ja meie vaatest on tooli seljatoe koordinaadid (-100cm, -60cm). Maailmaruumist silmavaatesse viimiseks kasutame **kaameramaatriksit**.

Kui me tahaks kõike seda, mida me näeme joonistada on meil vaja kasutada *projektsioonmaatriksit*. 

Järgmiste ruumide ja konverteerimistega tegeleb _API_ ja neid me iseseisvalt muuta ei saa.

### Vaade
Vaade defineerib, mis tipud on kaamerale nähtavad. Vaade, kus arvestatakse ka perspektiivi on kujult ära lõigatud tipuga püramiid ehk tüvipüramiid (vt joonist 1).
> Ilma perspektiivita vaade on ortograafiline vaade, mis on kujult risttahukas. Vaate tippude koordinaat **w** ei muutu. Perspektiivi ei arvestata ja seega objekti kaugusest ei olene objekti mõõtmed. Kasutatakse 2D maailma loomiseks.

Tüvipüramiidil on 6 tasandit, mida nimetatakse ka pügamistasanditeks:
* Lähem (_near_) - Kaamerale lähim tasand z-teljelt vaadatuna.
* Kaugem (_far_) - Kaamerale kaugeim tasand z-teljelt vaadatuna.
* Vasak (_left_) - Kaamerast vasakule jääv tasand x-teljelt vaadatuna.
* Parem (_right_) - Kaamerast paremale jääv tasand x-teljelt vaadatuna.
* Ülemine (_up_) - Kaamerast ülesse jääv tasand y-teljelt vaadatuna.
* Alumine (_down_) - Kaamerast alla jääv tasand y_teljelt vaadatuna.

![Vaade](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/viewfrustum.png)

**Joonis 1** Perspektiivi projekteerimiseks kasutatav tüvipüramiid 

Tüvipüramiidi tasandid defineeritakse lähema ja kaugema tasandi koordinaatidega z-teljel ja kaamera vertikaalse vaatenurgaga.  

### Objektiruum
Objekti kohalik ruum. Valmistades CAD- või 3D modelleerimistarkvaras mõne objekti, asub ta objektiruumis.

### Maailmaruum
Ruum või stseen, kus kõik objektid paiknevad. Tipu koordinaadid asuvad maailmas.
> Objektiruumist maailmaruumi saame me mudelmaatriksiga.

### Kaameraruum
Kaameraruum on vaade maailmale läbi kaamerasilma. Tipud paiknevad koordinaatidel vaadates neid läbi kaamerasilma.
> Maailmaruumist kaameraruumi saame kaameramaatriksiga.

### Pügamisruum
Pügamisruumi konverteeritakse tipud joonisel 1 näidatud tüvipüramiidi abil (ortograafilise projektsiooni korral risttahukas), mis defineeritakse projektsioonmaatriksi abil. Kõik tipud, mis ei asu püramiidis pügatakse ja nad ei jõua pikslivarjundajasse. Tipuvarjundaja väljastab tippe pügamisruumi. 

Enne pügamisruumi oli tipu **w** koordinaat 1.0. Pügamisruumis paikenvates tippudes on **w** koordinaadis vajalik info, et tipp 2D ruumi projekteerida. Pügamisruumis olevatele tippudele on teostatud kaamera suum (_field of view_). Pügamisruumis on tippud viidud ülilihtsale kujule, mille abil on võimalik triviaalselt määrata, kas tipud paiknevad defineeritud maailmas või mitte.

> Vajalik info tipu koordinaati **w** saadakse projektsioonmaatriksi korrutamisel, kus toimub tehe **w** = **z**.

Tipp on nähtaval, kui täidetud on järgmised tingimused:
```
(vasak tasand) -w  ≤  x  ≤  w (parem tasand)
(alumine tasand) -w  ≤  y  ≤  w (ülemine tasand)
(lähem tasand) -w  ≤  z  ≤  w (kaugem tasand)
```

Kui kõik tipu koordinaadid rahuldavad eelpool toodud tingimused, paikneb tipp ruumis ja pügamist ei toimu.

> Kaameraruumist pügamisruumi saame projektsioonmaatriksiga.

### Normaliseeritud seadme koordinaadid (_NDC_)
3D ruumist on tipud viidud 2D ruumi. _NDC_ ruumi viiakse tipud teostades nende peal homogeenne jagamine ehk x/w, y/w/ ja z/w.

> Homogeenne jagamine on 2D ruumi projekteerimine.   

### Vaateakna ruum
Kui pügamisruumis olevad tipud on pügatud (vaatest väljas olevad tipud on ära visatud), siis kaardistatakse tipud vaateakna ruumi koordinaatidele, mis vastavad pikslile kaadripuhvris.

Selle ruumi koordinaadid on ekraanil olevate pikslite koordinaadid.  

Ruumis on koordinaat (0, 0) vasak ülemine äär. Kui siiamaani on y-telje positiivne suund olnud ülesse, siis aknaruumis on alla.

![Tippude konverteerimine renderdamise järjekorras](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/coordinatespaces.png)

**Joonis 2** Tippude konverteerimine renderdamise järjekorras

> Uuri kindlasti: http://www.realtimerendering.com/udacity/transforms.html

## Lisamaterjal
* http://www.realtimerendering.com/udacity/transforms.html
* http://www.arcsynthesis.org/gltut/Positioning/Tut04%20Perspective%20Projection.html
* http://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/
* http://http.developer.nvidia.com/CgTutorial/cg_tutorial_chapter04.html
* http://www.arcsynthesis.org/gltut/Positioning/Tutorial%2006.html#d0e5963
* http://www.arcsynthesis.org/gltut/Positioning/Tutorial%2007.html#d0e6879
* 3D Math Primer for Graphics and Game Development Chapter 10.2 - 10.3