Objektide renderdamiseks on vaja WebGL'le anda andmeid, mida saaks renderdada. Vajalik on defineerida ka protsess, kuidas antud andmeid kasutada.

Oletame, et meil on massiiv tipuandmetega, kus 3 järjestikust tippu moodustavad ühe kolmnurga:

`{ {1, 0, 0}, {1, 1, 0}, {0, 0, 1}, {1, 1, 1} }`

Kui me ei kasuta elementide massiivi, võetakse lagivarjundajas antud tipud ette vasakult-paremale. Tavaliselt kasutavad ühte tippu ka mitu kolmnurka.

Andmete kokkusurumiseks kasutatakse 