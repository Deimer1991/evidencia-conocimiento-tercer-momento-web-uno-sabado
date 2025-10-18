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

### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.

R// 2.1 Un callback es una función que se pasa como argumento a otra función, y que se ejecuta después de que esa función termina su tarea.

En el contexto asíncrono, los callbacks se usaban principalmente para ejecutar código después de que una tarea lenta terminara,
permitiendo que JavaScript siguiera funcionando sin detenerse mientras esperaba el resultado.

* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

R// 2.2 El término “callback hell” describe la situación que ocurre cuando tienes muchas funciones callback anidadas unas dentro de otras para manejar operaciones asíncronas, hasta el punto de que el código se vuelve difícil de leer y mantener.
El nombre “pyramid of doom” viene de la forma que adopta el código: cada nivel de anidamiento añade identación, de modo que visualmente parece una pirámide que se ensancha hacia la derecha


Supongamos que queremos simular una secuencia típica:

1. Obtener un usuario,

2. Luego obtener sus pedidos,

3. Luego obtener los detalles del primer pedido.

function obtenerUsuario(id, callback) {
  setTimeout(() => {
    console.log(" Usuario obtenido");
    callback(null, { id: id, nombre: "Deimer" });
  }, 1000);
}

function obtenerPedidos(usuario, callback) {
  setTimeout(() => {
    console.log(" Pedidos obtenidos para", usuario.nombre);
    callback(null, ["pedido1", "pedido2"]);
  }, 1000);
}

function obtenerDetalles(pedido, callback) {
  setTimeout(() => {
    console.log(" Detalles obtenidos de", pedido);
    callback(null, { pedido: pedido, total: 150 });
  }, 1000);
}

obtenerUsuario(1, function (error, usuario) {
  if (error) return console.error(error);

  obtenerPedidos(usuario, function (error, pedidos) {
    if (error) return console.error(error);

    obtenerDetalles(pedidos[0], function (error, detalles) {
      if (error) return console.error(error);

      console.log("Resultado final:", detalles);
    });
  });
});

LEGIBILIDAD

Cada callback está dentro de otro, creando una estructura en forma de pirámide:

└─ obtenerUsuario()
   └─ obtenerPedidos()
      └─ obtenerDetalles()

Esto se llama “Pyramid of Doom”:
cada nivel añade sangría y hace que el flujo sea más difícil de seguir.

MANTENIMIENTO

1. Si mañana necesitas agregar otro paso (por ejemplo, confirmar el pago), tendrías que anidar aún más callbacks.
2. Si quieres cambiar el orden de las operaciones, tendrás que reestructurar gran parte del código.
3. Si una de las funciones cambia su forma de llamar al callback, puedes romper toda la cadena.
