Objektide renderdamiseks on vaja WebGL'le anda andmeid, mida saaks renderdada. Vajalik on defineerida protsess, kuidas andmeid kasutada ja defineerida, kuidas andmeid tõlgendada. WebGL API'it kasutava programmeerija on see, kes defineerib ja omastab andmetele mõtte. Seega tuleb rakendust arendades otsustada, mida täpselt on vaja lahendada ja millist struktuuri kasutada.

> Pea meeles! WebGL tegeleb renderdamise järjekorras vaid osaga, mida oleks käsitsi mõttetu teha. Võrreldes vana OpenGL API'iga ei oma ta mingit kontseptsiooni ruumist, valgusest, objektidest, vaid renderdab vaid seda, mis talle ette söödetakse. Seetõttu on meil olemas ka varjundajad, kus me saame vahepeal andmetega manipuleerida.

## Primitiivid
Massiivis olevaid andmeid on võimalik tõlgendada mitut moodi. Tippude loend võib defineerida järgmiseid primitiive (Sellers _et al._, 2013):
* **Kolmnurkade riba** (_GL_TRIANGLE_STRIP_) - Kolm järjestikku tippu moodustavad kolmnurga. Riba vaatab selles suunas, mis suunas on keeratud esimene kolmnurk.
* **Iseseisvad kolmnurgad** (_GL_TRIANGLES_) - Tipud 0, 1, 2 moodustavad kolmnurga. Tipud 3, 4, 5 moodustavad kolmnurga jne. 
* **Kolmnurkade lehvik** (_GL_TRIANGLE_FAN_) - Esimene tipp on fikseeritud. Järgmised kahe tipu grupid moodustavad kolmnurga. Kolmnurgad on nt. (0, 1, 2), (0, 3, 4) jne.
* **Iseseisvad jooned** (_GL_LINES_) - Tipud 0,1 moodustavad joone. Tipud 2, 3 moodustavad joone jne.
* **Joonte riba** (_GL_LINE_STRIP_) - Järjestikus olevad tipud moodustavad jooned. N tippu moodustavad N - 1 joont.
* **Joonte tsükkel** (_GL_LINE_LOOP_) - Toimub täpselt samamoodi nagu joonte riba, kuid esimene ja viimane joon on ühendatud.

## Andmestruktuur
Oletame, et meil on massiiv tipuandmetega, kus 3 järjestikust tippu moodustavad ühe kolmnurga:

`{ {1, 0, 0}, {1, 1, 0}, {0, 0, 1}, {1, 1, 1} }`

Kui kasutada neid andmeid, võetakse tipud ette vasakult-paremale. Tavaliselt kasutatakse samal koordinaatidel asuvaid punkte mitmete kolmnurkade poolt ja andmed sellisel kujul võivad korduda. Andmemahu vähendamiseks saame kasutusele võtta elementide massiivi, mis viitab tippudele, millest moodustub üks kolmnurk.

`{ 1, 2, 3, 2, 2, 3}`

Võttes kasutusele elementide massiivi liigub mööda _pipeline_'i järgmised andmed:

`{ {1, 1, 0}, {0, 0, 1}, {1, 1, 1}, {0, 0, 1}, {0, 0, 0}, {1, 1, 1} }`

Kui meil on sadu tuhandeid tippe, siis seda massiivi kasutades vähendame andmemahtu tunduvalt. Kui tavaliselt üks tipuatribuut on 32 baiti, siis elementide massiivis olev indeks on 2-4 baiti suur (Khronos Group, 2015). Tavaliselt tipuatribuut koosneb järgnevatest osadest:
```
{ {1, 1, 0}, {1, 0, 0 }, {0.5, 0.5} }
```
1. **Tipu koordinaadid** - Iga koordinaat on 32-bitine arv ehk 4 baiti. Kokku 12 baiti.
1. **Normaalvektor** (vektor, mis on tasapinnaga risti) - Samuti 12 baiti.
1. **Tekstuuri koordinaadid** - 8 baiti.



