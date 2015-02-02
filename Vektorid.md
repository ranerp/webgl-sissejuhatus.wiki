Vektor on massiiv numbritega. Vektoris olevate numbrite arv tähistab vektori dimensiooni.  Geomeetriliselt võib vektorit vaadata kui suunatud sirglõikku, millel on pikkus ja suund.
* Vektori _pikkus_ näitab antud lõigu pikkust. Pikkus on skalaar.
* Vektori _suund_ näitab, mis suunas vektor ruumis näitab.

> Skalaar on tavaline arv. Näiteks kiirus 1000 km/h või kaal 67 kg on skalaarväärtused.

Vektor tähistab mitut asja ja see on meie enda teha, mida me täpselt mingi vektoriga defineerime (vaata joonist 3). Oletame, et meil on vektor **(0, 1)**. Antud vektorit võime tõlgendada mitut moodi:
* Antud vektor võib olla suunavektor. Näiteks võib osutada, mis suunas tuul puhub. Joonistades vektori näiteks kaardi peale, millel on x- ja y-telg, näeme, et vektor osutab põhja ja seega tuul puhub lõunast põhja ehk tegu on lõunatuulega.
* Sama vektor võib näidata ka nihutamist 1 ühiku võrra mööda y-telge. Olles punktis (2, 2) ja liikudes 1 ühiku võrra mööda y-telge, satume koordinaatidele (2, 3).
* Antud vektor võib olla ka üks baasvektoritest ristkoordinaatide süsteemis.
* Vektor võib tähistada punkti süsteemis. Antud vektorit võib vaadelda ka kui nihutamist ristkoordinaatide süsteemi (0, 0) punktist. Kasutades eelpool antud vektorit (0, 1), liigume kõigepealt 0 ühiku võrra mööda x-telge ja 1 ühiku võrra mööda y-telge, sattudes koordinaatidele (0, 1).    

![2D vektorid](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/vector.png)

**Joonis 3** 2D vektorid

## Tehted vektoritega
* **Korrutamine skalaariga**

  ```
  k = 2
  V = (0, 2)
  kV = (2* 0, 2*2) => (0, 4)
  ```
* **Vastandvektor**

  ```
  V = (1, 2)
  -V = (-1, -1)
  ```
* **Vektorite liitmine**

  Liitmine on kommutatiivne.
  ```
   A = (2, 3)
   B = (5, 7)
   A + B = B + A = (2 + 5, 3 + 7) => (7, 10)
  ```
* **Vektorite lahutamine**

  Lahutamine on antikommutatiivne. vektor A - B osutab vastasuunas vektorile B - A. Antud tehte abil on võimalik leida kaugus või suund kahe vektori vahel.
  ```
  A = (3, 1)
  B = (4, 2)
  A - B = (-1, -1)
  B - A = (1, 1)
  ```

![Tehted vektoritega](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/vectorcalc.png)

**Joonis 4** Tehted vektoritega

* Vektorite skalaarkorrutis

  Skalaarkorrutise abil on võimalik üks vektor projekteerida teisele vektorile (vt joonist 5). Ühikvektorite skalaarkorrutamisel on võimalik leida ka nurk nende vahel. Antud teemast räägime pikemalt [Valgus ja valgustusmudel](Valgus-ja-valgustusmudel) peatükis.
  ```
  A = (2, 1)
  B = (3, 1)
  A · B = 2*3 + 1*1 = 7
  ```

* Vektorite ristkorrutis

  Vektorite ristkorrutise abil on võimalik leida vektor, mis on mõlema vektoriga risti (vt joonist 5).
  ```
  x1     x2     y1z2 - z1y2
  y1  x  y2  =  z1x2 - x1z2
  z1     z2     x1y2 - y1x2

  [2  3  4] x [1  5  -6] = 
  [(3)*(-6) - (4)*(5)
   (4)*(1)  - (2)*(-6)
   (2)*(5)  - (3)*(1)] =
  
  = [-38  16  7]
  ```

![Vektorite skalaar- ja ristkorrutis](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/vectordotcross.png)

**Joonis 5** Vektorite skalaar ja ristkorrutis

## Lisamaterjal
* http://chortle.ccsu.edu/VectorLessons/vectorIndex.html
* http://www.mathsisfun.com/algebra/vectors.html
