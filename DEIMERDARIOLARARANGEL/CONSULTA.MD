### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.

R//1.1 Es una estructura de datos que registra el orden en que las funciones son llamadas y ejecutadas. Lo que significa que solo puede ejecutar una cosa a la vez, y el Call Stack es el mecanismo que gestiona ese flujo de ejecución

La anologia para explicar esta estructura de datos: 

**CEPILLADO DE DIENTES**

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

*#*********************************************************************************************************************************************

### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.

**R//** 2.1 Un callback es una función que se pasa como argumento a otra función, y que se ejecuta después de que esa función termina su tarea.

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

**LEGIBILIDAD**

Cada callback está dentro de otro, creando una estructura en forma de pirámide:

└─ obtenerUsuario()
   └─ obtenerPedidos()
      └─ obtenerDetalles()

Esto se llama “Pyramid of Doom”:
cada nivel añade sangría y hace que el flujo sea más difícil de seguir.

**MANTENIMIENTO**

1. Si mañana necesitas agregar otro paso (por ejemplo, confirmar el pago), tendrías que anidar aún más callbacks.
2. Si quieres cambiar el orden de las operaciones, tendrás que reestructurar gran parte del código.
3. Si una de las funciones cambia su forma de llamar al callback, puedes romper toda la cadena.



#************************************************************************************************************************

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.

R// 3.1 Una API es una intermediaria que permite que dos programas diferentes se comuniquen entre sí.
Tú no necesitas saber cómo funciona el sistema interno.
Solo necesitas pedir algo usando la API, y ella te da el resultado.


* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.

R// 3.2 Una API REST es como una API normal, pero con un conjunto de buenas prácticas que hacen que sea más fácil de entender, usar y mantener.
Una API REST es una forma ordenada y estándar de construir APIs que usan HTTP para permitir que distintos sistemas intercambien datos de manera sencilla, clara y eficiente.

**CARACTERISTICAS**

1. Basada en HTTP

Usa los mismos métodos del protocolo web que usamos al navegar:

GET → para obtener datos
POST → para crear datos
PUT → para actualizar datos
DELETE → para eliminar datos

2. Usa recursos (resources)
Todo en una API REST es un recurso

3. Usa formatos estándar de datos
Normalmente las respuestas se envían en formato JSON, que es fácil de leer tanto para humanos como para máquinas.

4. Sin estado (Stateless)
Cada petición al servidor no depende de ninguna anterior.
Es decir, el servidor no recuerda quién eres entre una solicitud y otra.
Si necesitas autenticación, se envía en cada petición

5. Usa URLs claras y estructuradas
Se diseña con rutas lógicas y organizadas, por ejemplo:

6. Separación entre cliente y servidor
El cliente (por ejemplo, una app o página web) y el servidor (donde están los datos) trabajan por separado.
Esto permite cambiar uno sin afectar el otro.

* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?

**R//** 3.3 Un endpoint es una URL dentro de una API que representa un recurso o acción específica a la que puedes acceder mediante una solicitud HTTP.

**ENDPOINT**

/api/character/2

**DEVUELVE** 

Los datos completos del personaje con ID 2

  "id": 2,
  "name": "Morty Smith",
  "status": "Alive",
  "species": "Human",
  "type": "",
  "gender": "Male",
  "origin": {
    "name": "Earth (C-137)",
    "url": "https://rickandmortyapi.com/api/location/1"
  },
  "location": {
    "name": "Earth (Replacement Dimension)",
    "url": "https://rickandmortyapi.com/api/location/20"
  },
  "image": "https://rickandmortyapi.com/api/character/avatar/2.jpeg",
  "episode": [
    "https://rickandmortyapi.com/api/episode/1",
    "https://rickandmortyapi.com/api/episode/2",
    ...
    "https://rickandmortyapi.com/api/episode/51",
  ],
  "url": "https://rickandmortyapi.com/api/character/2",
  "created"



* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.

**R//** son utilidades diseñadas para probar y trabajar con APIs de una forma visual, rápida y sencilla, sin necesidad de escribir todo el código desde cero.
Postman y Thunder Client sirven para enviar peticiones y probar APIs sin necesidad de programar, ayudándote a entender cómo funcionan, verificar respuestas y detectar errores de manera visual.

**En el desarrollo de software, su función principal es:**

1. Probar endpoints de una API
Antes de integrar una API en una aplicación, el desarrollador la prueba en Postman o Thunder Client para asegurarse de que los datos y respuestas sean correctos.
2. Depurar y diagnosticar errores
Si algo falla (por ejemplo, no se reciben datos o hay un error 404), la herramienta permite analizar qué parte de la petición está mal (la URL, los encabezados, el cuerpo, etc.).
3. Diseñar y documentar APIs
En proyectos grandes, se usa para organizar, guardar y compartir colecciones de endpoints entre el equipo de desarrollo.
4. Ahorrar tiempo
No es necesario escribir un programa completo solo para hacer una prueba; basta con configurar la solicitud y presionar “Send”.

* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕

    * **Codigos (100-199):** 

    ¿Cuál es su propósito general?
    Indican que el servidor recibió la solicitud y aún está procesándola.
    
    ¿Qué indican este tipo de respuestas?
    Que el cliente puede continuar con la solicitud o esperar más información.

    100 Continue: El servidor recibió correctamente una parte de la solicitud, y el cliente puede seguir enviando el resto

    * **Codigos (200-299):**
    
     ¿Cuál es su propósito general?
     Indican que la solicitud fue recibida, comprendida y procesada correctamente.
     
    ¿Qué indican este tipo de respuestas?
    Todo salió bien

    200 OK: La solicitud fue exitosa y el servidor devolvió los datos esperados.
    201 Created: Se creó un nuevo recurso (por ejemplo, al registrar un nuevo usuario).

    * **Codigos (300-399):** 

    ¿Cuál es su propósito general?
    Indican que el recurso solicitado ha cambiado de ubicación y el cliente debe seguir otra dirección (URL)
    
    ¿Qué indican este tipo de respuestas?
    El cliente necesita realizar otra solicitud a una nueva URL

    301 Moved Permanently: El recurso fue movido de forma permanente a otra dirección   
    302 Found: Redirección temporal; el recurso está momentáneamente en otra URL

    * **Codigos (400-499):**

    ¿Cuál es su propósito general?
    Indican que hubo un problema en la solicitud enviada por el cliente  
    
    ¿Qué indican este tipo de respuestas?
    El servidor no puede procesar la solicitud porque hay un error del lado del cliente.

    400 Bad Request: La solicitud tiene un formato incorrecto o incompleto.
    401 Unauthorized: Se necesita autenticación (no hay token o credenciales).
    404 Not Found: El recurso solicitado no existe (por ejemplo, una URL incorrecta).

    * **Codigos (500-599):**

     ¿Cuál es su propósito general?
     Indican que la solicitud del cliente era válida, pero el servidor falló al intentar procesarla.

     ¿Qué indican este tipo de respuestas?
     Un error interno o problema del lado del servidor.

     500 Internal Server Error: Error general del servidor (por ejemplo, fallo en el código o la base de datos).
     503 Service Unavailable: El servidor no está disponible temporalmente (por mantenimiento o sobrecarga).


#******************************************************************************************************************************************

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.

R// Una Promesa en JavaScript es un objeto especial que representa el resultado eventual (éxito o fallo) de una operación asíncrona, es decir, una tarea que toma tiempo, como pedir datos a un servidor o leer un archivo.

**ESTADOS**

1. pending (Pendiente)
La promesa está en proceso, aún no se sabe si se cumplirá o fallará.

2. fulfilled (cumplida / resuelta)
La promesa se resolvió con éxito y devolvió un resultado.

3. rejected (rechazada)
La promesa falló, ocurrió un error o no pudo completarse.

* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

R// Las Promesas permiten encadenar las operaciones de forma más limpia y legible, evitando la anidación excesiva.
Las promesas simplifican el manejo del código asíncrono, reemplazando la anidación compleja de callbacks con una cadena ordenada de métodos (then(), catch(), finally()), haciendo el código más legible, limpio y fácil de depurar.

**METODOS**

1. then()
Se ejecuta cuando la promesa se cumple (fulfilled).
Recibe el valor resuelto y permite encadenar otra acción.

2️.catch()
Se ejecuta si la promesa es rechazada (rejected).
Sirve para capturar y manejar errores en cualquier parte de la cadena.

3. finally()
Se ejecuta siempre, sin importar si la promesa fue exitosa o falló.
Ideal para acciones finales como limpiar recursos, cerrar conexiones o mostrar mensajes de fin.


#*********************************************************************************************************************************************

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?

R// Las palabras clave **async** y *await* en JavaScript son una evolución natural de las Promesas, diseñadas para hacer que el código asíncrono se vea y se lea como si fuera código síncrono, más limpio y fácil de entender.

La introducción **async** y *await* en JavaScript vino a solucionar un problema de *legibilidad*, *control* y *mantenimiento* en el manejo del código asíncrono, especialmente cuando se trabaja con Promesas encadenadas o procesos dependientes entre sí.


* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.

R// Esta afirmación indica que es una forma más simple y elegante de escribir algo que ya se podía hacer antes, pero de manera más compleja o menos legible.

* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

R//

**CODIGO REESTRUCTURADO**

function obtenerUsuario(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log(" Usuario obtenido");
      resolve({ id: id, nombre: "Deimer" });
    }, 1000);
  });
}

function obtenerPedidos(usuario) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log(" Pedidos obtenidos para", usuario.nombre);
      resolve(["pedido1", "pedido2"]);
    }, 1000);
  });
}

function obtenerDetalles(pedido) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log(" Detalles obtenidos de", pedido);
      resolve({ pedido: pedido, total: 150 });
    }, 1000);
  });
}

async function procesarPedido() {
  try {
    const usuario = await obtenerUsuario(1);
    const pedidos = await obtenerPedidos(usuario);
    const detalles = await obtenerDetalles(pedidos[0]);
    console.log("✅ Resultado final:", detalles);
  } catch (error) {
    console.error(" Ocurrió un error:", error);
  } finally {
    console.log(" Proceso finalizado ");
  }
}

procesarPedido();

