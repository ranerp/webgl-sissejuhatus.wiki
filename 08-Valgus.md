Selles osas lisame rakendusele valguse. Alustuseks uuri [valgust ja valgustusmudelit](Valgus-ja-valgustusmudel). Mudel, mida kasutame on nö baasmudel. Kuidas me mudelit implementeerime see on meie enda teha. Emiteerivat komponenti me ei kasuta ja olgu tekstuur see, mis värvi "emiteerib".

Kasutame kahte valgust: esimest kasutame stseeni renderdamisel, teist tekstuuri renderdamiseks. Mõlemas renderdamisetapis kasutame sama materjali.

## Valgusallikate ja materjali loomine

Valgusallikad ja materjali loome nagu kord ja kohus meetodis **setup()**.

```
//Valgusallikas, mida kasutame stseeni renderdamisel
APP.directionalLight = {
    "color": new Float32Array([1.0, 1.0, 1.0]),
    "direction": new Float32Array([-1.0, -1.0, 1.0])
};

//Valgusallikas, mida kasutame tekstuuri renderdamisel
APP.textureDirectionalLight = {
    "color": new Float32Array([1.0, 1.0, 0.0]),
    "direction": new Float32Array([1.0, 0.0, 0.0])
};

//Materjal, mida kasutame mõlemas renderdamisetapis
APP.material = {
    "ambientColor": new Float32Array([0.3, 0.3, 0.3]),
    "diffuseColor": new Float32Array([0.5, 0.5, 0.5]),
    "specularColor": new Float32Array([0.7, 0.7, 0.7]),
    "shininess": 128.0
};
```

Valgusallikana kasutame suunatud valgust (_directional light_). Seda valgust on lihtne implementeerida. Samadel põhimõtetel on võimalik pärast implementeerida punktvalgus (_point light_) või rambivalgus (_spotlight_).

### Materjal

Materjali jaoks on meil vaja teada erinevate komponentide värvuseid ja läikefaktorit, millega saame muuta läikeraadiust. Suurendades faktorit läikeraadius väheneb, vähendades suureneb.

### Suunatud valgus

Suunatud valgust kasutades on meil vaja kindlasti teada suunda, kuhu kiired suubuvad. Suunatud valgust on hea ette kujutada päikesena, mis asub meist nii kaugel, et kõiki kiiri võib vaadelda niiviisi, et need langevad objektile paralleelselt. Määrame ka valguse värvuse, mida saame varjundajates kasutada.

## Ühtsed muutujad

Valgusallikas ja materjal on vaja saata ka ühtsete muutujatena varjundajatesse, et seal siis vajalikke arvutusi teha. Seetõttu peame samamoodi küsima nende asukohad varjundajates.

```
//Valgusallika ühtsete muutujate asukohad
APP.u_DirectionalLight = {
    "color": GL.getUniformLocation(shaderProgram, "u_DirectionalLightColor"),
    "direction": GL.getUniformLocation(shaderProgram, "u_DirectionalLightDirection")
};

//Materjali ühtsete muutujate asukohad
APP.u_Material = {
    "ambientColor": GL.getUniformLocation(shaderProgram, "u_MaterialAmbientColor"),
    "diffuseColor": GL.getUniformLocation(shaderProgram, "u_MaterialDiffuseColor"),
    "specularColor": GL.getUniformLocation(shaderProgram, "u_MaterialSpecularColor"),
    "shininess": GL.getUniformLocation(shaderProgram, "u_MaterialShininess")
};
```

## Saatmine programmi

Nii tekstuuri renderdamisel kui ka stseeni renderdamisel kasutame sama materjali. Võime kirjutada eraldi meetodi, mis mõlemas renderdamisetapis annaks programmi sama materjali.

```
//Määrame valgusarvutuste jaoks ühtsed muutujad
function setMaterialUniforms() {

    //Objekti materjali muutujad
    GL.uniform3fv(APP.u_Material.ambientColor, APP.material.ambientColor);
    GL.uniform3fv(APP.u_Material.diffuseColor, APP.material.diffuseColor);
    GL.uniform3fv(APP.u_Material.specularColor, APP.material.specularColor);
    GL.uniform1f(APP.u_Material.shininess, APP.material.shininess);
}
```

Meil on defineeritud kaks erinevat valgust. Ühte kasutame tekstuuri renderdamisel ja teist stseeni renderdamisel. Seetõttu on meil vaja vastavates renderdamismeetodites saata programmi erinevad valgused.

### Tekstuuri renderdamisel meetodis **renderToTexture()**

```
//Valgusallika muutujad
GL.uniform3fv(APP.u_DirectionalLight.color, APP.textureDirectionalLight.color);
GL.uniform3fv(APP.u_DirectionalLight.direction, APP.textureDirectionalLight.direction);
```

### Stseenile renderdamisel meetodis **render()**

```
//Valgusallika muutujad
GL.uniform3fv(APP.u_DirectionalLight.color, APP.directionalLight.color);
GL.uniform3fv(APP.u_DirectionalLight.direction, APP.directionalLight.direction);
```

## Valguse arvutamine

Praeguseks hetkeks on meil kõik vajalikud muutujad saadetud. Võime liikuda varjundajate juurde. Valgusarvutusi teostame pikslivarjundajas. Arvutamine toimub kaameraruumis, kus silma asukoht on koordinaatidel **(0, 0, 0)**.

Meie arvutamine toimub kaameraruumis ja seega peame tipuvarjundajas viima tipu, normaalvektori kaameraruumi.

> Valgusarvutusi on võimalik teha ka ükskõik, mis juhuslikus ruumis. Võimalik on edukalt teostada arvutusi ka maailmaruumis. Meeles peab pidama, et arvutused toimuksid samas ruumis.

> Normaalvektorid tuleb viia kaameraruumi tegelikult spetsiaalse maatriksiga, kuid hetkel me seda ei kasuta. Vaata http://www.lighthouse3d.com/tutorials/glsl-tutorial/the-normal-matrix/.

### Tipuvarjundaja

Tipuvarjundajas tuleb meil tipp ja normaalvektor viia õigesse ruumi. Seda teeme samamoodi maatriksitega korrutades.

```
...

varying vec3 v_PositionCameraSpace;
varying vec3 v_NormalCameraSpace;

void main(void){

 ...
 
    //Viime normaalvektor kaameraruumi
    v_NormalCameraSpace = (u_ViewMatrix * u_ModelMatrix * vec4(a_Normal, 0.0)).xyz;

    //Viime positsiooni kaameraruumi
    v_PositionCameraSpace = (u_ViewMatrix * u_ModelMatrix * vec4(a_Position, 1.0)).xyz;    
}
```

### Pikslivarjundaja

Pikslivarjundajas toimub teoorias väljatoodud valgusmudeli implementeerimine. Esiteks on meil vaja leida valguse suund kaameraruumis ja nagu ikka teostame maatriksite korrutamise.

```
//Leiame valguse suuna kaameraruumis, sest meil peavad kõik toimuma samas ruumis.
vec3 lightDirectionCameraSpace = (u_ViewMatrix * vec4(u_DirectionalLightDirection, 0.0)).xyz;
```

**Pea meeles!** Enne kui suunavektorit kasutama hakkame, on see alati vaja normaliseerida.

```
//Suunavektor alati normaliseerida
vec3 lightDirectionNormal = normalize(lightDirectionCameraSpace);
```

### Hajusfaktori leidimine
Hajusfaktori abil saame määrata hajusvärvuse (_diffuseColor_). Seda faktorit kasutades on tasapind, kuhu kiired langevad tervama nurga all eredam.

Hajusfaktori (_diffuseFactor_) leiame järgnevalt:

```
//Leiame nurga kiire ja normaalvektori vahel, et teada palju see punkt valgust saab.
float diffuseFactor = clamp(dot(v_NormalCameraSpace, -lightDirectionNormal), 0.0, 1.0);
```

* **dot** - skalaarkorrutis, et leida nurk normaalvektori ja valguse suuna vahel
* **clamp()** - võimaldab skalaarkorrutisest saadud tulemuse viia vahemikku [0, 1]

### Läikefaktori leidmine

Läikefaktori leidmiseks on vaja aru saada, kus ruumis me paikneme. Me oleme kaameraruumis. Läikefaktori leidmiseks on meil vaja suunavektorit silma. Kaameraruumis asudes on silma koordinaadid (0, 0, 0), seega on meie vektor järgmine:

```
//Leiame suunavektori silma. Kuna kõik punktid on kaameraruumis, siis on see lihtsalt vastasuunaline punkti vektorile
vec3 vertexToEye = normalize(-v_PositionCameraSpace);
```

Järgnevalt on meil vaja arvutada kiire peegeldus. Selleks kasutame juba olemasolevat meetodit **reflect()**.

```
//Leiame peegelduse
vec3 lightReflection = normalize(reflect(lightDirectionNormal, v_NormalCameraSpace));
```

Läikefaktori arvutamiseks on meil vaja järgnevalt leida nurk peegeldunud kiire ja silma suunavektori vahel. Tulemus on vaja materjali läikivusega astendada.

```
//Aeg on arvutada nurk kiire peegelduse ja meie silma vektori vahel. Clamp meetodiga viime ta piiridesse.
float clampedVertexDotReflection = clamp(dot(vertexToEye, lightReflection), 0.0, 1.0);

//Leiame peegeldusfaktori astendades selle läikega
float specularFactor = pow(clampedVertexDotReflection, u_MaterialShininess);
```

### Lõppvärvus ja komponentide arvutamine

Pärast faktorite arvutamist on väga lihtne arvutada erinevad komponendid ja need kombineerides saada piksli värvus.

```
//Meie küllastunud valgus. Tekstuurist saadud värv koos materjali omadusega
vec4 ambientColor = color * vec4(u_MaterialAmbientColor, 1.0);

//Määrame hajusvalguse. Lisame juurde ka valguse värvuse, et ägedam oleks.
diffuseColor = vec4(u_DirectionalLightColor, 0.0) * vec4(u_MaterialDiffuseColor, 0.0) * diffuseFactor;

//Arvutame peegeldusvärvuse. Lisame ka valguse värvi, et ägedam oleks.
specularColor =  vec4(u_DirectionalLightColor, 0.0) * vec4(u_MaterialSpecularColor, 0.0) * specularFactor;

//Värv, mis kirjutatakse kaadripuhvrisse.
gl_FragColor = ambientColor + diffuseColor + specularColor;
```

## Tulemus

Valguse simuleerimiseks teostame arvutusi varjundajates. Arvutused tipuvarundajas on mõistagi jõudlust kokkuhoidvad. Kui me renderdaks selle stseeni tekstuurile, oleks meil võimalik samale tekstuurile veel lisaks igasuguseid efekte lisada (_post processing_).

Kui meil on teada, et stseenis on liikumatud objektid ja valgusallikad, on võimalik jõudlust kokku hoida sellega, et arvutused tekstuurile salvestada (_light baking_).

![Valgus](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson08.PNG)

**Joonis 1** Valgus  

## Ülesanded
1. Vaheta valguse värve ja materjali omadusi ning jälgi muudatusi.
1. Lisa kasutajal võimalus materjali omadusi muuta.
1. Lisa kasutajal võimalus mõlema valguse omadusi muuta.
1. Mis ruumis toimub valguse arvutamine meie lähtekoodis?
1. Kui on teada, et arvutil ei ole jõudlust palju, siis mis varjundajas oleks parem arvutusi teostada?
1. Implementeeri punktvalgus (_point light_). Punktvalgust võib vaaldeda lambina, mis kiirgab igas suunas. 
1. Muuda valgusarvutust nii, et objekti kaugenedes valguse tugevus nõrgeneb.
 



