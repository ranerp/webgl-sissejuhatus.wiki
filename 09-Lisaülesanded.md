WebGL'i ja graafikaprogrammeerimise õppimiseks ei ole paremat moodust, kui iseseisvalt rakendust arendada. Antud hetkeks peaks olema arusaam, kuidas WebGL ja renderdamise järjekord töötab ning kuidas seda interaktiivseks muuta. Järgnevalt pakume ülesandeid, mida oleks hea lahendada, et saadud teadmised kindlustada ja uusi teadmisi selle käigus omandada.

Ülesannete lahendamisel võib alustada täiesti nullist või täiustada eelmiste praktikate käigus loodud koodi. Ei tasu meelte heita, kui midagi tööle ei saa. Kõik on selle läbi teinud. Ülesanded võivad olla ka väga aeganõudvad.

> Arendada tasub väga väikeste iteratsioonide kaupa.

1. Võimalda kasutajal muuta suunatud valguse (_directional light_) suunda, värvust, läikefaktorit.
1. Implementeeri _FPS_ kaamera. _Vihje: meie orbitaalkaamera on praktiliselt FPS kaamera_.
1. Võimalda rakendusel sisse laadida modelleerimistarkvaraga tehtud objekt või objekte. Soovitav kasutada näiteks [fbx-conv](https://github.com/libgdx/fbx-conv) konverterit, mis võimaldab meil andmed _JSON_ formaati viia, mida oleks võimalik uurida. _Vihje: fbx-conv-win32.exe -f mudel.fbx konverteeritud_mudel.g3dj_.
1. Implementeerida üks kahest valgusallikas: _pointlight_, _spotlight_. _Vihje: http://www.lighthouse3d.com/tutorials/glsl-core-tutorial/point-lights/_ 
1. Võimalda kasutajal kuubikuid stseeni lisada ja neid liigutada. _Vihje: tipuandmed jäävad täpselt samaks nagu praktikas tehtud kuubil. Igal kuubikul on oma mudelmaatriks, mida saab liigutada. Tehnika raypicking kasutamine on eriti hea_.
1. Loo rakendus, kus kasutajal on võimalik saata pilt rakendusse.Pilti näidatakse ekraanil läbi mingisuguse filtri. _Vihje: loo filter pikslivarjundajas. Implementeeri näiteks [Gaussian Blur Filter Shader](http://www.gamerendering.com/2008/10/11/gaussian-blur-filter-shader/)_