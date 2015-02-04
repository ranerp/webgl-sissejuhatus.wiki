Seob lisatud varjundajad (lisatud _attachShader_ meetodi abil) WebGLProgram objektiga, et edasi saaks neid kasutada renderdamiseks GPU poolt.
```
void linkProgram(shaderProgram);
```

## Näide
```
//String, mis sisaldab endas koodi, mis käivitatakse tipuvarjundajas
var vertexShaderString = "
     precision mediump;
     attribute vec3 a_Position;

     void main() {
         gl_Position = vec4(a_Position, 1.0);
     }
   ";

var fragmentShaderString = "
    precision mediump;

    void main(){
       gl_FragColor = vec(0.0, 1.0, 0.0, 1.0);
    }
  ";

//Loome varjundajad
var fragmentShader = gl.createShader(gl.VERTEX_SHADER);
var vertexShader = gl.createShader(gl.FRAGMENT_SHADER);

//Määrame varjundajate lähtekoodi
gl.shaderSource(fragmentShader, fragmentShaderString);
gl.shaderSource(vertexShader, vertexShaderString);

/Kompileerime varjundajad
gl.compile(fragmentShader);
gl.compile(vertexShader);

//Loome WebGLProgram objekti
var program = gl.createProgram();

//Seome varjundajad loodud programmiga
gl.attachShader(program, vertexShader);
gl.attachShader(program, fragmentShader);

gl.linkProgram(program);

...
//Määrame renderdamiseks kasutatava programmi
gl.useProgram(program);

Kasutame renderdamiseks antud programmi
```

## Lisamaterjal
* https://www.khronos.org/opengles/sdk/docs/man/xhtml/glLinkProgram.xml
* https://msdn.microsoft.com/en-us/library/ie/dn302428(v=vs.85).aspx