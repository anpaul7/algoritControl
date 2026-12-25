# La sala de control · AlgoritControl

Juego web para practicar lógica de programación antes de codificar en Python. El estudiante controla el tanque de refrigerante de la estación orbital Ágora-1 y recorre cuatro estaciones:

1. **Diagnóstico:** clasifica entradas, proceso y salidas arrastrando tarjetas.
2. **Diagrama de flujo:** arma el algoritmo arrastrando bloques (óvalo, paralelogramo, rectángulo y rombo) a los huecos del diagrama, y lo ejecuta para ver el tanque funcionando.
3. **Caza el error:** simula un algoritmo defectuoso, identifica dos errores (una condición mal planteada y una instrucción que falta) y los corrige.
4. **Prueba de escritorio:** completa la tabla con las lecturas del sensor y abre el candado con la clave que resulta de sus respuestas.

Al terminar, el estudiante escribe su nombre y obtiene una **constancia en PNG** con un **código de verificación**. El docente puede comprobar el código en la página de verificación.

La misión: la bomba solo se enciende cuando el nivel baja de 20 y se apaga al llegar al nivel objetivo (90). Con el nivel normal, no se activa.

## Archivos

- `index.html`: todo el juego en un solo archivo (HTML, CSS y JavaScript). No usa librerías ni internet, y no recoge ni envía datos.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `sala-de-control`), público.
2. Sube `index.html` y este `README.md` (botón **Add file → Upload files**).
3. Ve a **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. Espera uno o dos minutos. El enlace queda como `https://TU-USUARIO.github.io/sala-de-control/`.
5. Pega ese enlace en el AVA y en la hoja de ruta.

## Uso en clase y en el video

- Para saltar directo a una estación, agrega `?estacion=2` (1 a 4; 5 es la constancia) al final del enlace.
- Página de verificación para el docente: agrega `#verificar` al enlace. Se escribe el nombre tal como aparece en la constancia, la fecha y el código.
- El código se calcula con el nombre y la fecha. Sirve para dar trazabilidad a la evidencia; no es un mecanismo de seguridad, porque el cálculo está en el código del juego.
- El progreso no se guarda: si se recarga la página, el juego vuelve al inicio.

## Personalizar

Al comienzo del bloque `<script>` de `index.html` hay dos constantes:

```js
const MIN = 20;   // nivel por debajo del cual se activa la bomba
const OBJ = 90;   // nivel objetivo (recomendado entre 80 y 95)
```

Si cambias `OBJ`, las lecturas de la prueba de escritorio y la clave del candado se ajustan solas (con 80, la clave pasa a ser 380).

## Compatibilidad

Funciona en las versiones actuales de Chrome, Edge, Firefox y Safari, en computador y celular. Los bloques se pueden arrastrar con el mouse o el dedo; también se puede tocar un bloque y luego su destino, o usar el teclado (Tab y Enter). Para ver el diagrama completo en un celular conviene girarlo en horizontal.

## Créditos

Diseñado por Pablo Andres Vaca para el curso Algoritmos y Programación (UNAD), dentro de la microcertificación Innovación didáctica para el diseño de ambientes de aprendizaje en modelos híbridos. Construido con apoyo de Claude (Anthropic).
