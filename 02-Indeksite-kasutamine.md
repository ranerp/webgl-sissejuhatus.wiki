## Informatsioon

**Apache:** _builds/lesson02_

**Lähtekoodi asukoht**: lessons/lesson02

**Varjundajate asukoht**: shaders/lesson02

**NodeJS käivituskäsk**:
```
npm run lesson02
```

## Indeksite kasutamine
Stseen, mis sisaldab kompleksseid objekte koosneb sadadest tuhandetest tippudest. Ühte tippu saab tavaliselt kasutada mitme kolmnurga defineerimiseks. Mõistlikum oleks kasutada indekseid, mis määravad, millised tipud moodustavad kolmnurga (vaata [Tipuandmed](Tipuandmed)). Niiviisi on meil võimalik terves stseenis olevad tipud ladustada ühte puhvrisse ja indeksite abil määrata, millised tipud moodustavad mingi objekti.

Esiteks on meil vaja defineerida elementide massiiv, mis sisaldab endas indekseid, luua ka seekord puhver ja see andmetega täita.

```
//Tippude indeksid
var myIndicesData = [
    0,  1,  2,
    0,  2,  3
];

//Loome puhvri, kuhu indeksid viia. Seome ka puhvri kontekstiga, et temale käske edasi anda
var indexBuffer = GL.createBuffer();
indexBuffer.numberOfIndexes = 6;
GL.bindBuffer(GL.ELEMENT_ARRAY_BUFFER, indexBuffer);

//Anname loodud puhvrile andmed
 GL.bufferData(GL.ELEMENT_ARRAY_BUFFER, new Uint16Array(myIndicesData), GL.STATIC_DRAW);
```

Kui enne kasutasime meetodit [**drawArrays()**](drawArrays), siis seekord kasutame hoopiski meetodit [**drawElements()**](drawElements). Tuleb meeles pidada, et kui tahame puhvrit kasutada peame selle ka kontekstiga siduma.

```
//Renderdame kolmnurgad indeksite järgi
GL.bindBuffer(GL.ELEMENT_ARRAY_BUFFER, indexBuffer);
GL.drawElements(GL.TRIANGLES, indexBuffer.numberOfIndexes, GL.UNSIGNED_SHORT, 0);
```

## Tulemus

Seekord määrame indeksite abil kahest kolmnurgast koosneva nelinurga, mistõttu näeme ekraanil värvilist nelinurka.

![Värviline nelinurk](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson02.png)

**Joonis 1** Värviline nelinurk

##Ülesanded
1. Miks on komplekssete stseenide renderdamisel parem kasutada indekseid ehk kolmnurki defineerida indeksitena, mis osutavad tippudele?
1. Joonista elemendid, mitte _GL.TRIANGLES_ moodust kasutades, vaid _GL.LINE_LOOP_ abil. Mitut kolmnurka näed?
1. Muuda rakendust nii, et joontest tekiks ümbrik.



