##Informatsioon

**Apache:** _builds/lesson07_

**Lähtekoodi asukoht**: lessons/lesson07

**Varjundajate asukoht**: shaders/lesson07

**NodeJS käivituskäsk**:
```
npm run lesson07
```

## Renderdamine tekstuurile
> Kasutame _WEBGL_depth_texture_ laiendust. Kui leiad, et veebilehitseja ei toeta seda laiendust, ürita kasutada Chrome veebilehitsejat. Võimalik on sisse lülitada ka kõik eksperimentaalsed WebGL laiendused. Liigu aadressile _chrome://flags/#enable-webgl-draft-extensions_ ja aktiveeri laiendused.

Loome rakenduse, kus kasutame tekstuuri renderdamiseks sama stseeni, kuid erinevaid maatrikseid. Peastseenis on võimalik kaameraga liikuda. Stseenis, mis renderdatakse tekstuurile on kaamera paigal ja liigub objekt ümber oma x-telje.

Järgnevalt räägime, kuidas renderdada tekstuurile. Meil on selge, et pikslivarjundajast kirjutatakse väärtused kaadripuhvrisse. Kaadripuhver sisaldab erinevaid puhvreid, mis hoiavad näiteks piksli värvust ja piksli sügavust. Kui me ise kontekstiga mingit kaadripuhvrit ei seo, siis renderdamise järjekorras kirjutatakse väärtused vaikimisi määratud kaadripuhvrisse. Seda puhvrit kasutades toimubki _Canvas_ elemendile renderdamine.

Valmis rakenduse **tsükkel** toimub järgmiselt:

1. Uuendame mudelmaatriksit, mida kasutame renderdamisel tekstuurile
1. Kui liigutatakse hiirt uuendame kaameramaatriksit, mida kasutatakse stseeni renderdamiseks _canvas_ elemendile.
1. Renderdame tekstuurile.
1. Renderdame stseeni _canvas_ elemendile, kus kasutame objekti tekstuurina eelpool renderdatud tekstuuri.

Meil on võimalus luua ka mingi muu kaadripuhver, kuhu me saaksime renderdada. Esiteks kirjutame kaadripuhvrisse värvuse, mistõttu on meil vaja kaadripuhvriga siduda tekstuur. Ainult tekstuurist ei piisa, sest otsus, kas värvus kirjutatakse puhvrisse või mitte, sõltub sellest, kas piksli sügavus on väiksem kui eelmise piksli oma puhvris. Vaja on luua sügavuspuhver, kuhu värvi sügavus paigutada. Kui värvus- ja sügavuspuhver on kaadripuhvriga seotud on meil võimalik seda renderdamisel kasutada. Enne renderdamist tuleb muidugi kaadripuhver kontekstiga siduda.

### Kaadripuhvri initsialiseerimine
Kaadripuhvri loomine toimub meetodis **setupFrameBuffer()**.

Esiteks tuleb meil kaadripuhver luua. Me määrame ära ka kaadripuhvri suuruse. Enne renderdamist kutsume välja **viewport()** meetodi, et renderdamisel õiged mõõtmed oleks.
```
//Loome kaadripuhvri, kuhu saame renderdamise järjekorras stseeni renderdada.
APP.frameBuffer = GL.createFramebuffer();
GL.bindFramebuffer(GL.FRAMEBUFFER, APP.frameBuffer);
APP.frameBuffer.width = 512;
APP.frameBuffer.height = 512;
```

Järgmiseks loome tekstuuri, kuhu salvestame värvid. Kui me sellele tekstuurile renderdame, on meil pärast võimalik seda kasutada mingi muu objekti peal. Niiviisi on objekti peal liikuv pilt (ekraan). Seekord kasutame tekstuuril _mipmapping tehnikat_, mis parandab kvaliteeti.

```
//Loome värvuspuhvri, mis hoiab piksleid
APP.FBColorTexture = GL.createTexture();
GL.bindTexture(GL.TEXTURE_2D, APP.FBColorTexture);
GL.texImage2D(GL.TEXTURE_2D, 0, GL.RGBA, APP.frameBuffer.width, APP.frameBuffer.height, 0, GL.RGBA, GL.UNSIGNED_BYTE, null);
GL.texParameteri(GL.TEXTURE_2D, GL.TEXTURE_MAG_FILTER, GL.LINEAR);
GL.texParameteri(GL.TEXTURE_2D, GL.TEXTURE_MIN_FILTER, GL.LINEAR_MIPMAP_NEAREST);
GL.generateMipmap(GL.TEXTURE_2D);
```

Vaja on luua ka sügavuspuhver, milleks kasutame renderdamispuhvrit. Seda puhvrit on võimalik siduda vaid kaadripuhvriga. Sinna ei ole võimalik tavalisel moel andmeid saata. Sügavuspuhvris olevad arvud peavad olema võimelised säilitima rohkem informatsiooni, mistõttu kasutame _GL_DEPTH_COMPONENT16_ tüüpi.

```
//Loome sügavuspuhvri, mis hoiab pikslite sügavusi
APP.FBDepthBuffer = GL.createRenderbuffer();
GL.bindRenderbuffer(GL.RENDERBUFFER, APP.FBDepthBuffer);
GL.renderbufferStorage(GL.RENDERBUFFER, GL.DEPTH_COMPONENT16, APP.frameBuffer.width, APP.frameBuffer.height);
```

Lõpetuseks seome loodud hoidlad kaadripuhvriga. Hea tava on ka kõik kasutatud puhvrid kontekstist lahtu siduda, kui nendega on asjatoimetused tehtud.

```
//Seome värvi- ja sügavuspuhvri kaadripuhvriga
GL.framebufferTexture2D(GL.FRAMEBUFFER, GL.COLOR_ATTACHMENT0, GL.TEXTURE_2D, APP.FBColorTexture, 0);
GL.framebufferRenderbuffer(GL.FRAMEBUFFER, GL.DEPTH_ATTACHMENT, GL.RENDERBUFFER, APP.FBDepthBuffer);

GL.bindTexture(GL.TEXTURE_2D, null);
GL.bindRenderbuffer(GL.RENDERBUFFER, null);
GL.bindFramebuffer(GL.FRAMEBUFFER, null);
```

### Uued maatriksid
Tekstuuri renderdamiseks kasutame uusi maatrikseid. Vaja on samamoodi defineerida kolm maatriksit. **Mudelmaatriksit** transformeerime igal tsükli sammul. **Kaameramaatriks** ja **projektsioonmaatriks** ei muutu ja nad jäävad staatiliseks.

```
//Mudelmaatriks, mida kasutame tekstuurile renderdamiseks
APP.textureModelMatrix = mat4.create();

//Kaameramaatriks, mida kasutame tekstuurile renderdamiseks
APP.textureViewMatrix = mat4.create();
mat4.lookAt(APP.textureViewMatrix, [0, 0, 0], [0, 0, -5], [0, 1, 0]);

//Projektsioonimaatriks, mida kasutame tekstuurile renderdamiseks
APP.textureProjectionMatrix = mat4.create();
 mat4.perspective(APP.textureProjectionMatrix, 45.0, 1, 0.1, 100.0);
```

### Kuidas näeb välja tsükkel?
Tsükkel toimub nagu ikka **loop()** meetodis. Alguses renderdame tekstuurile ja seejärel _canvas_ elemendile.

```
//Kutsutakse välja Looper objektis iga kaader
function loop(deltaTime) {
    update(deltaTime);

    //Määrame kaadripuhvriks meie enda loodud kaadripuhvri
    GL.bindFramebuffer(GL.FRAMEBUFFER, APP.frameBuffer);

    //Renderdame stseeni tekstuurile
    renderToTexture();

    //Seome lahti eelmise kaadripuhvri. Pärast seda on kasutusel tavaline puhver, mida kasutatakse canvas elemendi jaoks.
    GL.bindFramebuffer(GL.FRAMEBUFFER, null);

    render();
}
```

## Tekstuuril kasutatava mudelmaatriksi uuendamine
Tahame, et igal tsükli sammul keerleks meie objekt tekstuuril ning seetõttu on meil vaja muuta **updateObject()** meetodit.

```
//uuendame objekti
function updateObject() {
    mat4.rotateX(APP.textureModelMatrix, APP.textureModelMatrix, 0.005);
}
```

## Tekstuuri renderdamine
Tekstuuri renderdame meetodis **renderToTexture()**.  See meetod on väga sarnane eelmise tunni omale. Esiteks on meil vaja igakord enne renderdamist määrata õige vaateakna suurus.

```
//Määrame õige vaateakna suuruse
GL.viewport(0, 0, APP.frameBuffer.width, APP.frameBuffer.height);
```

Tekstuurile renderdamiseks kasutame teisi maatrikseid, mis tuleb ühtsete muutujatena varjundajatesse saata.

```
//Saadame meie tekstuuri maatriksid ka varjundajasse
GL.uniformMatrix4fv(APP.u_ModelMatrix, false, APP.textureModelMatrix);
GL.uniformMatrix4fv(APP.u_ViewMatrix, false, APP.textureViewMatrix);
GL.uniformMatrix4fv(APP.u_ProjectionMatrix, false, APP.textureProjectionMatrix);
```

Kõige suurem muutus on kindlasti see, et pärast renderdamist seome tekstuuri, kuhu renderdasime, kontekstiga ja loome sellest tekstuurist väiksemad versioonid.

```
GL.bindTexture(GL.TEXTURE_2D, APP.FBColorTexture);
GL.generateMipmap(GL.TEXTURE_2D);
GL.bindTexture(GL.TEXTURE_2D, null);
```

## Stseeni renderdamine
Stseeni renderdamine toimub loomulikult **render()** meetodis. Ainuke asi, mis on muutunud eelmise tunniga on see, et objekti peal ei kasuta pilti, vaid tekstuuri, mille eelpool renderdasime. Seega tuleb vahetada vaid muutuja.

```
//Aktiveerime ja määrame tekstuuri
GL.activeTexture(GL.TEXTURE0);
GL.bindTexture(GL.TEXTURE_2D, APP.FBColorTexture);
GL.uniform1i(APP.u_Texture, 0);
```

## Tulemus

Renderdades ühe stseeni tekstuurile saame antud tekstuuri kasutada teise objekti peal. Me kasutasime tekstuuri, et sinna stseen renderdada, kuid tekstuuri võib kasutada ükskõik, mis andmete salvestamiseks.

![Renderdamine tekstuurile](https://github.com/twtChnz/webgl-sissejuhatus/blob/master/img/lesson07.PNG)

**Joonis 1** Renderdamine tekstuurile

## Ülesanded
1. Kasuta tekstuuri renderdamisel enda loodud püramiidi.
1. Renderda tekstuurile hoopis kuup ja peastseenis kasutada püramiidi.
1. Loo uued objektid ja uus stseen. Renderda antud stseen tunnis olevale kuubile.