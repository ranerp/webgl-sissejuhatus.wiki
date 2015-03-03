## Informatsioon

**Apache:** _builds/lesson00_

**Lähtekoodi asukoht**: _lessons/lesson00_

**Varjundajate asukoht**: _shaders/lesson00_

**Käivituskäsk**:
```
npm run lesson00
```

# Esimene kolmnurk
Selles tunnis joonistame ekraanile lihtsa ühevärvilise kolmnurga. Alguses on vaja kirjutada päris palju koodi ja kõik tundub suht mõttetu, kuid see annab väga suure vabaduse luua meile spetsiifiline rakendus. Paljud tegevuses saab korraliku rakenduse loomise käigus abstraheerida (nt Three.js).

Nagu igas järgmises tunnis, tuleb esiteks luua WebGL kontekst, laadida varjundajate lähtekood, luua programm ja kompileeritud varjundajad siduda programmiga. Ühes rakenduses võib kasutada niipalju programme, kui just parasjagu vaja on. 

Vajaliku programmi laeme meetodiga:
```
var shaderProgram = shaderProgramLoader.getProgram(<tipuvarjundaja asukoht>, <lagivarjundaja asukoht>, <meetod, mis kutsutakse välja, kui programm on laetud>);
```

Selle meetodi viimane parameeter on _callback_ funktsioon, mis käivitatakse siis, kui programm on täielikult laetud ja kasutuskõlblik. Kutsutakse välja meetod **render()**.

> Tuleks kindlasti uurida [renderdamise järjekorda](Renderdamise-järjekord).

Kui tahame midagi ekraanile joonistada on meil vaja andmeid, mida üldse joonistada. Andmed on tavaliselt lihtsalt koordinaadid objektiruumis. Meie defineerime kolm tippu, mis moodustavad kolmnurga. Kõik kompleksed objektid, mis 3D modelleerimise tarkvaraga luuakse, koosnevad kolnmnurkadest.
```
//Tippude andmed, mis moodustavad ühe kolmnurga
var myVerticesData = [
    0.0,   1.0,  0.0,   // Tipp 1
   -1.0,  -1.0,  0.0,   // Tipp 2
   1.0,  -1.0,  0.0    // Tipp 3
];
```

Ei ole ka eriti mõistlik, et võimas GPU, peaks koguaeg andmeid CPU käest küsima, mistõttu tuleb luua puhver GPU's, kuhu kõik need andmed salvestada. GPU's toimub paralleelne arvutamine ja seega on võimalik tohutu kiirusega sajad tuhanded tipud läbi töödelda ja kaadripuhvrisse saata.

```
//Loome puhvri, kuhu tipuandmed viia. Seome ka puhvri kontekstiga, et temale käske edasi anda
var vertexBuffer = GL.createBuffer();
GL.bindBuffer(GL.ARRAY_BUFFER, vertexBuffer);

//Anname loodud puhvrile andmed
GL.bufferData(GL.ARRAY_BUFFER, new Float32Array(myVerticesData), GL.STATIC_DRAW);
``` 

Kui tipud on puhvris olemas valmistume renderdamiseks. Selleks seome kontekstiga programmi, mida kasutada. Kui kontekstiga pole seotud ühtegi programmi ei ole meil ka varjundajaid ja renderdamise järjekord on katki.

```
//Määrame programmi, mida me renderdamisel kasutada tahame
GL.useProgram(shaderProgram);
```

Meie tipuvarjundaja näeb välja järgmine:
```
precision mediump float;

attribute vec3 a_Position;

void main(void) {
  gl_Position = vec4(a_Position, 1.0);
}
```

Tal on üks tipuatribuut, mida kasutame selleks, et määrata koordinaat pügamisruumis. Esiteks peame me teadma tema asukohta varjundajas, et positsioonile muutujat saata.

```
//Saame indeksi, mis näitab kus asub meie programmis kasutatavas tipuvarjundajas
//olev tipuatribuut nimega a_VertexPosition
var a_Position = GL.getAttribLocation(shaderProgram, "a_Position");
```

Kui oleme positsiooni saanud on meil võimalik määrata viit, mis viitab meie tipupuhvri olevatele andmetele.

```
//Määrame, kus tipuatribuut meie poolt kontekstiga seotud puhvris asub.
GL.vertexAttribPointer(a_Position, 3, GL.FLOAT, false, 0, 0);
```

Kuna meie atribuut ei pruugi olla kasutusel, siis on vaja see ka aktiveerida.

```
//Aktiveerime eelpool küsitud atribuudi
GL.enableVertexAttribArray(a_Position);
```

Lõpuks pärast suurt higi ja pisaraid oleme niikaugel, et kutsuda välja meetod, mis lõpuks kaadripuhvrisse ja meie Canvas elemendile pildi renderdaks. Meie tipud võetakse järjest ette ja saadetakse tipuvarjundajasse ning lõpuks kirjutatakse nad kaadripuhvrisse.

```
//Renderdame Kolmnurgad
GL.drawArrays(GL.TRIANGLES, 0, 3);
```

***
Kui käivitada ja vaadata, mis ekraanile ilmub, siis on näha, et kolmnurk täidab praktiliselt terve elemendi. Põhjus tuleneb sellest, et meil ei ole maatrikseid. Ei toimu homogeenset jagamist, mistõttu puudu perspektiiv. Tipuandmed on lihtsalt normaliseeritud seadme koordinaadid:
```
 -1 < x < 1
 -1 < y < 1

 Alumine vasak nurk: (-1, -1)
 Ülemine vasak nurk: (-1, 1)
 Alumine parem nurk: (1, -1)
 Ülemine parem nurk: (1, 1)
```

***
Käivitades näeme staatilist rohelist kolmnurka, mis täidab terve elemendi.

![Roheline kolmnurk](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson00.PNG)

**Joonis 1** Roheline kolmnurk

##Ülesanded
1. Muuda pikslivarjundajas (_fragment.shader_) kolmnurga värvus punaseks.
1. Muuda tipuandmeid nii, et tekiks nelinurk. Nelinurk koosneb kuuest tipust, kus kolmnurkade kaks tippu on samadel koordinaatidel.
1. Uuri, mis on _Normalized device coordinates_.

  