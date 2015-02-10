# Maatriks
1. Antud maatriksi abil on võimalik objekt liigutada/transleerida uutele koordinaatidele. Maatriks liigutab objekti 10 ühiku võrra mööda positiivset x-telge ja 5 ühiku võrra mööda positiivset y-telge.

1. Antud maatriksi abil on võimalik objekti mõõtkava suurendada. Maatriks suurendab objekti kaks korda mööda x- ja y-telge. 

1. Kombineeritud maatriks on järgmine:
  ```
   2  0  0  10
   0  1  0  5
   0  0  2  0
   0  0  0  0
  ```

1. Kui vastasid jah, siis palun loe materjal uuesti üle. Loe ka lisamaterjali!

1. Liigu järgnevates suundades:
  * http://www.arcsynthesis.org/gltut/Positioning/Tutorial%2006.html
  * http://www.in.tum.de/fileadmin/user_upload/Lehrstuehle/Lehrstuhl_XV/Teaching/SS07/Praktikum/MatricesTips.pdf
  * http://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/
  * 3D Math Primer for Graphics and Game Development (2nd Edition)  Chapter 4 - Chapter 6.

# Polaarne ja sfääriline koordinaatsüsteem
1. x = 1.0; y = 1.732
1. (5, 90°)
1. x = 3.535; y = 3.535; z = 0
1. (7.071, 38.659°, 64.895°)

# Valgus ja valgustusmudel
1. Läikefaktor on 0.
1. Hajuvusfaktor on 0, sellepärast et kiired ei lange tasapinnal asuva punkti pinnale.
1. Mõlema läikefaktor on sama. Kiired on 180° pööratud ja langevad erinevast suunast, kuid normaalvektori suhtes langevad nad sama nurga all.

# 00 - Esimene kolmnurk
1. Pikslivarjundaja:
  ```
  precision mediump float;

  void main(void) {
     gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);
  }
  ```
1. Tipuandmed ja renderdamiskäsk:
  ```
    //Tippude andmed, mis moodustavad ühe kolmnurga
    var myVerticesData = [
        -1.0,  -1.0,  0.0, 
        1.0,  -1.0,  0.0,   
        1.0,  1.0,  0.0,   
        -1.0, -1.0, 0.0,
        -1.0,  1.0,  0.0,
        1.0,  1.0,  0.0
    ];
    
    GL.drawArrays(GL.TRIANGLES, 0, 6);

  ```

  Antud vastus on üks võimalikest lahendustest.

# 02 - Indeksite kasutamine
1. Andmed on kompaktsemad.
1. Kaks kolmnurka.

# 03 - Maatriksid
1. mat4.rotateZ(modelMatrix, modelMatrix, Math.PI/4); Math.PI/4 = 45 kraadi.
1.  var cameraAt = [0, 0, -5];