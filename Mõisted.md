_API_ – Hulk toimetusi, protokolle ja töövahendeid, mille abil arendatakse tarkvara.

_OpenGL (Open Graphics Library)_ - Madalatasemeline API, mille abil suhelda graafikaprotsessoriga. OpenGL on kõige rohkem kasutatud 2D ja 3D graafika API antud tööstusharus.

_OpenGL ES (OpenGL for Embedded Systems)_ – Alamhulk OpenGL API’st. Leiab kasutust mobiilsetes seadmetes.

_WebGL (Web Graphics Library)_ – Baseerub OpenGL ES API’l. Jooksutatakse HTML5 Canvas elemendis. On toetatud kõikides suuremates veebilehitsejates (Internet Explorer alates versioonist 11).

_Graafika järjekord_ – Renderdamisprotsessi erinevad etapid graafikaprotsessoris. Tavalised etapid on näiteks: värvi ja valguse kalkuleerimine GLSL/HLSL programmide abil, perspektiivi projekteerimine, akna pügamine (aknast väljas olevate objektide või nende osade eemaldamine) ja renderdamine.

_GLSL (OpenGL Shading Language)_ – Baseerub ANSI C keelel. Keelt on laiendatud vektor ja maatriks tüüpidega ning kohendatud paralleelselt jooksmiseks. GLSL’i kasutatakse graafika järjekorras varjundprogrammides.

_Varjundaja (Shader)_ – Programm, mis jookseb graafika järjekorras kindlal etapil. OpenGL’il baseeruvates API’des kirjutatakse programm GLSL keeles, Direct3D puhul HLSL keeles.

_Lagivarjundaja (Vertex Shader)_ – Käsitleb tippude töötlemist. Tavaliselt toimub antud etapis tippude transformeerimine objektruumist projektsiooniruumi e. kolmemõõtmeline tipp projekteeritakse kahemõõtmelisse ruumi (olenevalt tehnikast, mida kasutatakse, ei pruugi see muidugi alati nii olla). Lagivarjundajas toimub ka muude atribuutide eelsätestamine järgmiste etappide jaoks. 

_Pikslivarjundaja (Fragment Shader)_ – Käsitleb piksli/fragmendi töötlemist. Antud etapp on viimane programeeritav etapp. Lihtsamal juhul toimub antud varjundajas vaid fragmendi värvi määramine, mis siis ekraanile kuvatakse. Tavaliselt toimub antud etapis ka valgusarvutused, varjude lisamine jms. 
