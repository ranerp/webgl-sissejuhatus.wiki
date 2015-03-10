##Informatsioon

**Apache:** _builds/lesson01_

**Lähtekoodi asukoht**: lessons/lesson01

**Varjundajate asukoht**: shaders/lesson01

**NodeJS Käivituskäsk**:
```
npm run lesson01
```

##Tipu värv
Selles tunnis lisame tippudele ka värvused. Värvused viime tipuvarjundajasse samamoodi nagu positsiooni ehk tipuatribuudina.

**Tipuvarjundaja**
```
precision mediump float;

attribute vec3 a_Position;
attribute vec3 a_Color;

varying vec3 v_Color;

void main(void) {
  gl_Position = vec4(a_Position, 1.0);

  v_Color = a_Color;
}
```

**Pikslivarjundaja**
```
precision mediump float;

varying vec3 v_Color;

void main(void) {
  gl_FragColor = vec4(v_Color, 1.0);
}
```

Kuna atribuute saab kasutada vaid tipuvarjundaja, siis on meil vaja kasutada muutlikku muutujat (_varying_), mille abil on meil võimalik andmeid pikslivarjundajasse saata. Pikslivarjundajasse tulev väärtus on interpoleeritud (vaata [Varjundajad](Varjundajad)).

Meil oli tipuandmete massiivi ning nüüd on meil vaja vaja luua värvide massiiv. Värvid on RGB kujul.
```
 //Tippude värvid
    var myVerticesColor = [
        1.0,  0.0,  0.0,   // Tipp 1 punane
        0.0,  1.0,  0.0,   // Tipp 2 roheline
        0.0,  0.0,  1.0    // Tipp 3 sinine
    ];
```

Sarnaselt eelmise tunniga on vaja luua uus puhver ja see seadistada ning õige viit määrata. Tuleb mainida, et praktikas hoitakse kõiki tipuandmeid ühes puhvris. Tavaliselt hoitakse mitmete kui mitte kõikide objektide andmeid ühes puhvris.

> Tähtis on aru saada, et renderdamiseks vajalikud puhvrid oleks kontekstiga seotud. Iga kord, kui puhvriga on vaja tegevusi teha on see vaja kontekstiga siduda.

## Tulemus

Käivitades rakenduse ilmub ekraanile kena värviline kolmnurk (vt joonist 1), milles olevad pikslid on interpoleeritud.

![Värviline kolmnurk](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson01.png)

**Joonis 1** Värviline kolmnurk

##Ülesanded
1. Uuri sügavamalt, mida iga meetod teeb. [**WebGL funktsioonid**](WebGL funktsioonid)
1. Vaheta värve ja jälgi muudatusi.
1. Muuda pikslivarjundajas viimast läbipaistvuse parameetrit ja vaata, mis juhtub.
1. Muuda kolmnurk nelinurgaks