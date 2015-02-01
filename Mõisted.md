__API__ – Hulk toimetusi, protokolle ja töövahendeid, mille abil arendatakse tarkvara.

__OpenGL (Open Graphics Library)__ - Madalatasemeline API, mille abil suhelda graafikaprotsessoriga. OpenGL on kõige rohkem kasutatud 2D ja 3D graafika API antud tööstusharus.

__OpenGL ES (OpenGL for Embedded Systems)__ – Alamhulk OpenGL API’st. Leiab kasutust mobiilsetes seadmetes.

__WebGL (Web Graphics Library)__ – Baseerub OpenGL ES API’l. Jooksutatakse HTML5 Canvas elemendis. On toetatud kõikides suuremates veebilehitsejates (Internet Explorer alates versioonist 11).

__Graafika pipeline__ – Renderdamisprotsessi erinevad etapid graafikaprotsessoris. Tavalised etapid on näiteks: värvi ja valguse kalkuleerimine GLSL/HLSL programmide abil, perspektiivi projekteerimine, akna pügamine (aknast väljas olevate objektide või nende osade eemaldamine) ja renderdamine.

__GLSL (OpenGL Shading Language)__ – Baseerub ANSI C keelel. Keelt on laiendatud vektor ja maatriks tüüpidega ning kohendatud paralleelselt jooksmiseks. GLSL’i kasutatakse graafika pipeline’i varjundprogrammides.

__Varjundaja (Shader)__ – Programm, mis jookseb graafika pipeline’i kindlal etapil. OpenGL’il baseeruvates API’des kirjutatakse programm GLSL keeles, Direct3D puhul HLSL keeles.

__Lagivarjundaja (Vertex Shader)__ – Käsitleb tippude töötlemist. Tavaliselt toimub antud etapis tippude transformeerimine objektruumist projektsiooniruumi e. kolmemõõtmeline tipp projekteeritakse kahemõõtmelisse ruumi (olenevalt tehnikast, mida kasutatakse, ei pruugi see muidugi alati nii olla). Lagivarjundajas toimub ka muude atribuutide eelsätestamine järgmiste etappide jaoks. 

__Pikslivarjundaja (Fragment Shader)__ – Käsitleb piksli/fragmendi töötlemist. Antud etapp on viimane programeeritav etapp. Lihtsamal juhul toimub antud varjundajas vaid fragmendi värvi määramine, mis siis ekraanile kuvatakse. Tavaliselt toimub antud etapis ka valgusarvutused, varjude lisamine jms. 
