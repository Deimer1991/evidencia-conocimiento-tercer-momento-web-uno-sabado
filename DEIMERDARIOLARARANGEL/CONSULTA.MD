### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.

R//1.1 Es una estructura de datos que registra el orden en que las funciones son llamadas y ejecutadas. Lo que significa que solo puede ejecutar una cosa a la vez, y el Call Stack es el mecanismo que gestiona ese flujo de ejecución

La anologia para explicar esta estructura de datos: 

CEPILLADO DE DIENTES

Tienes un funcion principal
cepillarseLosDientes() entra al Call Stack.

Lo primero que haces dentro es ponerPasta().
Esta nueva función se apila encima del stack.

No puedes continuar con el cepillado hasta terminar de poner la pasta.

Cuando ponerPasta() termina, se quita del stack.
Ahora el control vuelve a cepillarseLosDientes().

Luego viene cepillar(), que se apila.
Dentro de esa función podrías tener subpasos:

function cepillar() {
  mojarCepillo();
  moverCepillo();
}

Cada subpaso se apila y desapila en orden.

Después de cepillar, se hace enjuagar().
Entra al stack, se ejecuta, termina, y se quita.

Cuando todas las funciones han terminado, el Call Stack queda vacío.



* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

R//1.2 El error Maximum call stack size exceeded en JavaScript significa que la pila de llamadas (Call Stack) se llenó porque una función fue llamada demasiadas veces sin terminar, haciendo que el motor de JavaScript ya no tenga espacio para seguir apilando funciones.

FRAGMENTO DE CODIGO

function contar(n) {
  console.log(n);
  contar(n + 1); // la función se llama a sí misma sin detenerse
}

contar(1);

Esto en otras palabras lo que crea es un bucle infinito
