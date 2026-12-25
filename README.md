# La sala de control · AlgoritControl

Juego web para practicar lógica de programación antes de codificar en Python. El estudiante controla el tanque de refrigerante de la estación orbital Ágora-1 y recorre cuatro estaciones:

1. **Diagnóstico:** clasifica entradas, proceso y salidas arrastrando tarjetas.
2. **Diagrama de flujo:** arma el algoritmo arrastrando bloques (óvalo, paralelogramo, rectángulo y rombo) a los huecos del diagrama, y lo ejecuta para ver el tanque funcionando.
3. **Caza el error:** simula un algoritmo defectuoso, identifica dos errores (una condición mal planteada y una instrucción que falta) y los corrige.
4. **Prueba de escritorio:** completa la tabla con las lecturas del sensor y abre el candado con la clave que resulta de sus respuestas.

Al terminar, el estudiante escribe su nombre y obtiene una **constancia en PNG** con un **código de verificación**. El docente puede comprobar el código en la página de verificación.

La misión: la bomba solo se enciende cuando el nivel baja de 20 y se apaga al llegar al nivel objetivo (90). Con el nivel normal, no se activa.

## Archivos

- `index.html`: todo el juego en un solo archivo (HTML, CSS y JavaScript). 


## Uso en clase 

- El código se calcula con el nombre y la fecha. Sirve para dar trazabilidad a la evidencia; no es un mecanismo de seguridad, porque el cálculo está en el código del juego.
- El progreso no se guarda: si se recarga la página, el juego vuelve al inicio.

## Compatibilidad

Funciona en las versiones actuales de Chrome, Edge, Firefox y Safari, en computador y celular. Los bloques se pueden arrastrar con el mouse o el dedo; también se puede tocar un bloque y luego su destino, o usar el teclado (Tab y Enter). Para ver el diagrama completo en un celular conviene girarlo en horizontal.

## Créditos

Diseñado por Pablo Andres Vaca para el curso Algoritmos y Programación (UNAD), dentro de la microcertificación Innovación didáctica para el diseño de ambientes de aprendizaje en modelos híbridos. Construido con apoyo de Claude (Anthropic).
