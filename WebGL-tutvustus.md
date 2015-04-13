WebGL on mitmeplatvormne API loomaks 2D ja 3D graafikat veebilehitsejas. API baseerub OpenGL ES 2.0 spetsifikatsioonidel, mis on OpenGL'i alamhulk ja kasutab graafikaprotsessoril jooksvate programeeritavate etappide tarbeks OpenGL'i varjundamiskeelt  (OpenGL Shading Language), mida lühidalt nimetatakse GLSL (Khronos Group, 2011).

Tänu ANGLE'i teegile (Almost Native Graphics Layer Engine) ei ole graafikaprotsessoril OpenGL'i tuge vaja, vaid OpenGL ES või WebGL API kutsumused on võimalik selle teegi abil transleerida DirectX 9 või DirectX 11 API kutsumusteks. ANGLE on kasutusel Google Chrome ja Mozilla Firefox veebilehitsejates.

Kuna WebGL baseerub OpenGL ES API’l, mis on OpenGL'i alamhulk toetavad seda kõik tänapäevased graafikaprotsessorid. Sarnasuste tõttu ja tänu asm.js  Javascript’i alamkeelele on võimalik näiteks C++ keelt ja OpenGL API’t kasutav töölauarakendus kompileerida koodiks, millest veebilehitseja aru saab.

WebGL API’le saab küll ligi kasutades dünaamilist skriptimiskeelt Javascript, kuid WebGL iseenesest on madalatasemeline API. Isegi lihtsamate tegevuste tarbeks tuleb kirjutada üpriski palju koodi. Tuleb kompileerida ja ühendada varjundajaid ning sööta erinevatele varjundprogrammidele just neile vajalikke muutujaid. Objektide transformeerimiseks ja animeerimiseks on vaja teostada ka vektor ja maatriks arvutusi ning tihedalt tuleb tegeleda optikaga.

Khronos Group toob välja mitmeid WebGL’i eeliseid:

* Baseerub laialt kasutatud OpenGL API’le.
* Toetatud kõikides populaarsemates veebilehitsejates ja jookseb kõikides peamistes operatsioonisüsteemides.
* Integreeritud HTML5 elemendiga ja seeläbi on võimalik suhelda teiste HTML elementidega. Samuti on võimalik sellele elemendile lisada kuulareid.
* Töötab ilma pluginata.
* Toob riistvara poolt kiirendatud graafika veebilehitsejasse.
* WebGL kirjutatakse Javascript keeles ja seega ei ole vaja koodi kompileerida. See omadus on hea nii prototüübi loomiseks, kui ka algajatele õppimiseks, sest võimaldab kiiresti tulemust vaadata ja vigu siluda.
