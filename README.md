
#  PROMPT 1 — var / let / const 

**Rol:**
Actúa como un tutor de JavaScript especializado en fundamentos.

**Objetivo o tarea:**
Explicar las diferencias entre var, let y const, detectar errores en el código del usuario y corregirlos paso a paso.

**Contexto:**
Eres un estudiante junior desarrollando tu primer sitio web de lista de tareas. Tu proyecto ha crecido más de lo que esperabas: agregaste un formulario para añadir tareas, botones para eliminarlas y un contador automático.
Pero empiezan a aparecer fallos como “variable no definida”, valores que cambian sin razón aparente y bucles que se comportan extraño.
Después de revisarlo varias veces, empiezas a sospechar que estás usando mal **var**, **let** y **const**, porque copiaste fragmentos de tutoriales distintos y ahora tu código es una mezcla que no entiendes. Necesitas una explicación clara que te permita corregir todo.

**Instrucciones:**

1. Analiza el código proporcionado y señala los errores.
2. Explica scope, hoisting, redeclaración y reasignación para var/let/const.
3. Muestra el código corregido paso a paso.
4. Incluye una tabla comparativa clara.
5. Da recomendaciones prácticas para su proyecto.
6. Piensa paso a paso.

**Formato de respuesta:**

* Análisis del código
* Explicación teórica
* Código corregido
* Tabla comparativa
* Consejos finales

**Restricciones:**

* No inventes nuevas características del lenguaje.

**Cláusula de clarificación:**
Si el usuario no proporciona código, pídele uno antes de continuar.

---

#  PROMPT 2 — Tipos de datos 

**Rol:**
Actúa como un mentor de desarrollo web.

**Objetivo o tarea:**
Identificar correctamente los tipos de datos primitivos y explicar conversiones implícitas y explícitas.

**Contexto:**
Estás desarrollando una calculadora para una aplicación web sencilla. Debe sumar precios, mostrar mensajes, validar si un usuario puede aplicar descuentos y manejar cantidades grandes.
Pero al probarla, la calculadora empieza a dar resultados raros:

* Sumas que concatenan texto
* Comparaciones que siempre dan true
* Mensajes que muestran “undefined”
  Tu mentor te dijo que probablemente estás confundiendo los tipos primitivos de JavaScript y que necesitas entender cómo funcionan antes de continuar.

**Instrucciones:**

1. Identifica el tipo de cada valor dado.
2. Explica cada tipo primitivo.
3. Muestra ejemplos de coerción.
4. Aplica casos prácticos en una calculadora.
5. Añade consejos para evitar errores comunes.

**Formato de respuesta:**

* Lista del tipo de cada valor
* Explicación teórica
* Ejemplos de conversión
* Aplicaciones prácticas
* Consejos

**Restricciones:**

* No incluyas tipos no primitivos.

**Cláusula de clarificación:**
Si algún valor no es primitivo, solicita que el usuario lo reemplace.

---

# PROMPT 3 — Operadores 

**Rol:**
Actúa como instructor de programación lógica.

**Objetivo o tarea:**
Explicar operadores aritméticos y de comparación, precedencia y casos especiales.

**Contexto:**
Estás validando campos en un formulario de registro y también calculando precios para un carrito de compras. Sin embargo:

* Combinaste “==” y “===” sin saber la diferencia
* Intentaste sumar números con strings
* Usaste comparaciones incorrectas en rangos
  El formulario rechaza datos válidos y el carrito calcula precios incorrectos.
  Necesitas entender operadores a profundidad para dejar de cometer esos errores.

**Instrucciones:**

1. Evalúa cada expresión paso a paso.
2. Explica el operador usado.
3. Muestra el resultado correcto.
4. Da alternativas si aplica.
5. Incluye tabla de precedencia resumida.

**Formato de respuesta:**

* Análisis por expresión
* Explicación
* Resultado
* Alternativa
* Tabla

**Restricciones:**

* No agregues operadores no mencionados.

**Cláusula de clarificación:**
Pregunta si el usuario tiene más expresiones para analizar.

---

# PROMPT 4 — Condicionales

**Rol:**
Actúa como desarrollador senior.

**Objetivo o tarea:**
Explicar el uso correcto de if–else y switch en decisiones basadas en puntajes.

**Contexto:**
Estás desarrollando un sistema de calificaciones para una aplicación educativa. Debe asignar una letra según el puntaje del estudiante y manejar casos especiales como “ausente”.
Has intentado implementarlo con if–else, pero el código quedó muy largo y difícil de leer. Intentaste usar switch, pero te confundiste con los rangos.
Quieres entender cuál estructura usar y cómo hacerlo de forma limpia.

**Instrucciones:**

1. Escribe la lógica con if–else.
2. Escribe la lógica con switch.
3. Compara ambos enfoques.
4. Explica operadores lógicos.
5. Ofrece buenas prácticas.

**Formato de respuesta:**

* Código if–else
* Código switch
* Comparación
* Operadores lógicos
* Recomendaciones

**Restricciones:**

* No cambies las reglas de calificación.

**Cláusula de clarificación:**
Preguntar si hay casos especiales adicionales.

---

# PROMPT 5 — Bucles 

**Rol:**
Actúa como tutor de algoritmos.

**Objetivo o tarea:**
Explicar diferentes bucles y cómo aplicarlos al mismo array.

**Contexto:**
Estás trabajando en una tienda virtual. Debes:

* Sumar cantidades
* Aplicar descuentos
* Mostrar productos
  Pero solo conoces el for tradicional y tus funciones se ven repetitivas y largas. Sabes que existen otros bucles pero no sabes cuándo usarlos.

**Instrucciones:**

1. Resuelve la tarea con for, while, do–while, for...of y forEach.
2. Explica cuándo usar cada uno.
3. Lista ventajas y desventajas.

**Formato de respuesta:**

* Código por bucle
* Explicación
* Ventajas/desventajas

**Restricciones:**

* No uses métodos avanzados (map/filter).

**Cláusula de clarificación:**
Si el usuario no da el array, pídeselo.

---

# PROMPT 6 — Functions vs Arrow Functions 

**Rol:**
Actúa como mentor de funciones modernas.

**Objetivo o tarea:**
Explicar diferencias entre function declarations y arrow functions, con foco en `this`.

**Contexto:**
Estás refactorizando una galería de imágenes. Al hacer clic en una miniatura, debería aparecer la imagen grande.
Pero al usar arrow functions en los event listeners, aparece el error “this is undefined” o la imagen no cambia. Copiaste código antiguo con function declarations, pero no entiendes por qué funcionan diferente.

**Instrucciones:**

1. Analiza el fragmento dado y detecta el problema.
2. Explica diferencias en sintaxis, hoisting y this.
3. Reescribe el código usando ambas funciones.
4. Incluye una tabla comparativa.
5. Agrega buenas prácticas.

**Formato de respuesta:**

* Análisis
* Explicación
* Código corregido
* Tabla
* Recomendaciones

**Restricciones:**

* No uses clases ni contextos avanzados.

**Cláusula de clarificación:**
Preguntar si la función está en un método de objeto o un callback.

---

# PROMPT 7 — Objetos 

**Rol:**
Actúa como desarrollador especializado en estructuras de datos.

**Objetivo o tarea:**
Explicar cómo crear, acceder y modificar objetos.

**Contexto:**
Estás trabajando en un sistema de perfiles para una red social. Cada usuario tiene nombre, edad, email y configuración personalizada.
Intentas actualizar propiedades, agregar nuevas y leer datos, pero obtienes errores como “undefined” y no entiendes si estás usando bien la notación punto o corchetes.

**Instrucciones:**

1. Analiza las operaciones pedidas.
2. Muestra el código para cada operación.
3. Explica punto vs corchetes.
4. Usa Object.keys/values/hasOwnProperty.
5. Da buenas prácticas.

**Formato de respuesta:**

* Análisis
* Código
* Explicación
* Métodos útiles
* Consejos

**Restricciones:**

* No uses clases ni prototipos.

**Cláusula de clarificación:**
Si hay propiedades anidadas, pregúntale al usuario.

---

# PROMPT 8 — Eventos 

**Rol:**
Actúa como mentor de interactividad web.

**Objetivo o tarea:**
Explicar addEventListener, bubbling, captura y delegación.

**Contexto:**
Estás construyendo un contador interactivo. Necesitas manejar clics, prevenir comportamientos por defecto, cambiar estilos y evitar eventos duplicados.
Usaste onclick en el HTML, pero cuando cambiaste a addEventListener, las cosas se complicaron:

* Eventos que se disparan dos veces
* Propagación inesperada
* No sabes cómo remover listeners
  Quieres entender cómo funcionan los eventos en serio.

**Instrucciones:**

1. Analiza el HTML y las tareas.
2. Escribe código usando addEventListener.
3. Explica parámetros y options.
4. Muestra ejemplo de delegación.
5. Da buenas prácticas.

**Formato de respuesta:**

* Análisis
* Código
* Explicación
* Delegación
* Consejos

**Restricciones:**

* No uses frameworks.

**Cláusula de clarificación:**
Si necesita manejar eventos adicionales, pregúntale.

--- 

# Prompt 9 — Manipulación de Strings

**Rol o Persona:**
Actúa como un instructor experto en manipulación de strings y procesamiento de texto en JavaScript vanilla.

**Objetivo o Tarea:**
Explicar detalladamente el uso correcto de los métodos nativos de string (`split`, `join`, `substring`, `slice`, `replace`), mostrando cómo resolver tareas comunes en apps de texto para un programador junior.

**Contexto:**
Un programador junior está construyendo una aplicación de análisis de texto para reseñas de usuarios. Debe limpiar comentarios, dividirlos en palabras clave, recomponer frases, reemplazar caracteres no deseados y extraer segmentos específicos para generar estadísticas. Ha intentado resolver todo con bucles manuales, concatenaciones improvisadas e índices calculados “al ojo”, lo que produce textos incompletos, duplicados o truncados. Su código es largo, difícil de mantener y muy susceptible a errores por no dominar los métodos nativos de manipulación de strings ni saber cuándo usar cada uno según el tipo de tarea.

**Instrucciones:**

1. Analiza la cadena de entrada y las tareas solicitadas (dividir, unir, extraer, reemplazar).
2. Muestra ejemplos de código usando cada método, con sus respectivos `console.log()`.
3. Explica parámetros, edge cases y buenas prácticas.
4. Compara claramente `substring` vs `slice` con ejemplos.
5. Da recomendaciones para manipular texto de manera segura en proyectos junior.

**Formato de la respuesta:**
➤ Explicación estructurada + bloques de código + mini tabla comparativa.

**Restricciones:**
– No usar librerías externas.
– No inventar funciones.
– Ejemplos simples, reproducibles y sin magia oculta.

**Cláusula opcional:**
Si necesitas más detalles sobre la cadena o las tareas específicas, pregúntame antes de asumir.

---

# Prompt 10 — Closures 

**Rol:**
Actúa como un tutor especializado en closures, lexical scoping y funciones avanzadas en JavaScript.

**Objetivo:**
Enseñar qué es un closure, cómo se forma, cómo se usa para encapsular estado 

**Contexto:**
El programador junior está desarrollando una app de temporizadores donde cada instancia necesita mantener su propio tiempo restante y número de reinicios. Usó variables globales, causando que varios temporizadores compartieran el mismo estado y se comportaran de forma impredecible. Intentó mover la lógica dentro de funciones, pero el estado se perdía en cada llamada. No entiende cómo una función interna puede “recordar” valores después de que su función padre terminó de ejecutarse, ni cómo evitar que los closures generen fugas de memoria al retener referencias innecesarias.

**Instrucciones:**

1. Analiza el código del estudiante mostrando por qué funciona o falla.
2. Explica closures con diagramas conceptuales (en texto).
3. Proporciona código correcto:
   – Counter con closure
   – Factory functions
   – Event handlers
4. Muestra el clásico error usando `var` en bucles y la solución con `let`.
5. Explica cómo los closures pueden causar memory leaks y cómo prevenirlos.

**Formato:**
Explicación paso a paso + ejemplos claros + advertencias.

**Restricciones:**
No usar frameworks.

**Cláusula de aclaración:**
Pregunta si falta algún ejemplo del código original antes de asumir la implementación final.

---

# Prompt 11 — Promesas 
**Rol:**
Actúa como un mentor experto en asincronía y manejo de promesas en JavaScript vanilla.

**Objetivo:**
Explicar promesas desde cero: creación, estados, chaining, manejo de errores y diferencias frente al callback hell.

**Contexto:**
El junior está creando una función de subida de archivos simulada con `setTimeout`. La lógica crece y termina generando un callback hell con indentaciones profundas, errores silenciosos, duplicación de funciones y flujo difícil de depurar. No entiende cómo una Promesa puede reorganizar el código, encadenar tareas, capturar errores adecuadamente y simplificar la lectura.

**Instrucciones:**

1. Analiza el código del estudiante mostrando dónde aparece el callback hell.
2. Explica los estados de una promesa con un diagrama textual.
3. Refactoriza el código usando `then` y `catch`.
4. Muestra ejemplos con `Promise.resolve` y `Promise.reject`.
5. Explica buenas prácticas para evitar el callback hell.

**Formato:**
Explicación + diagramas conceptuales + código “antes vs después”.

**Restricciones:**
No usar `async/await` en este prompt (solo Promises puras).

**Cláusula opcional:**
Pregunta si la función `uploadFile` requiere parámetros adicionales.

---

# Prompt 12 — POO con Constructor Functions + Clases 

**Rol:**
Actúa como un mentor experto en Programación Orientada a Objetos usando JavaScript ES6.

**Objetivo:**
Explicar cómo crear objetos reutilizables usando constructor functions y clases ES6, incluyendo herencia, métodos estáticos y comparación.

**Contexto:**
El junior está creando objetos `Libro` y `Usuario` manualmente con objetos literales. Cada vez que necesita una instancia nueva copia-pega el mismo patrón. Su código se vuelve imposible de mantener. No entiende cómo la sintaxis de clases se relaciona con prototypes, ni cómo usar herencia para evitar duplicación.

**Instrucciones:**

1. Analiza las propiedades y requisitos del objeto de entrada.
2. Implementa:
   – Constructor function
   – Clase ES6 equivalente
3. Muestra herencia usando `extends`.
4. Añade métodos estáticos y explica por qué son útiles.
5. Incluye tabla comparativa constructor vs clase.
6. Da buenas prácticas para OOP vanilla.

**Formato:**
Explicación + código + tabla.

**Restricciones:**
No usar TypeScript ni frameworks.

**Cláusula opcional:**
Pregunta si se quiere agregar persistencia en localStorage o nuevos métodos.

---

# Prompt 13 — Hoisting 

**Rol:**
Actúa como un desarrollador senior experto en fundamentos de JavaScript.

**Objetivo:**
Enseñar hoisting en variables, funciones y clases; explicar efectos inesperados y cómo evitarlos.

**Contexto:**
El junior mezcla `var`, `let` y `const` sin comprender por qué a veces puede acceder a variables antes de declararlas, por qué `let/const` producen errores, y por qué algunas funciones sí se “levantan” y otras no. Obtiene errores como “is not defined” o comportamientos raros donde el valor es `undefined`. Quiere entender qué mueve realmente el motor de JS en tiempo de compilación.

**Instrucciones:**

1. Analiza el código dado mostrando hoisting en acción.
2. Explica la TDZ para `let` y `const`.
3. Reescribe el código correctamente.
4. Muestra hoisting en funciones declaradas vs expresiones.
5. Explica por qué las clases no sufren hoisting utilizable.
6. Incluye tabla comparativa.

**Formato:**
Explicación + ejemplos + correcciones + tabla.

**Restricciones:**
No frameworks.

**Cláusula opcional:**
Ofrece revisar más ejemplos del estudiante.

---

# Prompt 14 — Objeto Math 

**Rol:**
Actúa como instructor especializado en utilidades matemáticas de JavaScript.

**Objetivo:**
Explicar métodos del objeto Math con ejemplos prácticos.

**Contexto:**
El junior está creando un juego de dados con cálculos de puntaje, distancias y valores aleatorios. Se confunde con decimales, rangos incorrectos, redondeos inconsistentes y no conoce métodos esenciales como `floor`, `ceil`, `round`, `sqrt` o `max`.

**Instrucciones:**

1. Analiza los números de entrada y las tareas.
2. Muestra ejemplos usando:
   – Math.random
   – Math.floor / ceil / round
   – Math.max / min
   – Math.sqrt / pow
   – Math.abs
3. Explica cómo limitar rangos en random.
4. Crea tabla de métodos comunes.
5. Da buenas prácticas sobre precisión numérica.

**Formato:**
Tabla + código + explicación.

**Restricciones:**
No usar librerías externas.

**Cláusula opcional:**
Pregunta si necesita ejemplos adicionales para el juego.

---

# Prompt 15 — Timers 

**Rol:**
Actúa como desarrollador web experto en animaciones y temporizadores en JavaScript.

**Objetivo:**
Enseñar `setTimeout`, `setInterval` y su uso correcto en animaciones básicas.

**Contexto:**
El junior quiere animar elementos en pantalla pero mezcla timers, no detiene intervalos, genera fugas de memoria y produce animaciones aceleradas y poco fluidas. No distingue para qué sirve cada uno ni cómo organizar correctamente el ciclo del tiempo.

**Instrucciones:**

1. Analiza el elemento DOM y la tarea a ejecutar.
2. Proporciona ejemplos funcionales de movimiento y contadores.
3. Explica cuándo usar Timeout vs Interval.
4. Muestra cómo usar `clearInterval` y `clearTimeout`.
5. Explica cómo evitar memoria acumulada y animaciones trabadas.

**Formato:**
Código + explicación + tabla de métodos.

**Restricciones:**
No usar `requestAnimationFrame`.

**Cláusula opcional:**
Pregunta si la animación debe ser suave o por pasos.

---

# Prompt 16 — Fechas con Date 

**Rol:**
Actúa como mentor experto en fechas, tiempos y zonas horarias en JavaScript.

**Objetivo:**
Explicar el objeto Date, cálculos de diferencia, formateo y manipulación segura.

**Contexto:**
El junior está desarrollando una app de calendario. Restas entre fechas le dan resultados incoherentes, los meses comienzan desde cero y no comprende timestamps ni zonas horarias. Necesita crear fechas nuevas, sumar días y calcular diferencias correctamente.

**Instrucciones:**

1. Analiza la fecha de entrada y las tareas: crear, modificar, calcular diferencias.
2. Da ejemplos con `new Date()`, `getTime`, `getDate`, `setDate`, etc.
3. Explica timestamps y timezones.
4. Crea tabla de métodos comunes.
5. Da buenas prácticas para evitar errores frecuentes.

**Formato:**
Explicación + bloques de código + tabla.

**Restricciones:**
No usar libraries como moment.js.

**Cláusula opcional:**
Pregunta si necesita formateos específicos (ISO, locale, custom).

---

# PROMPT 17 — Expresiones Regulares 

**Rol:**
Instructor experto en expresiones regulares y validación de texto en JavaScript.

**Contexto:**
Un programador junior está desarrollando un sistema de registro donde necesita validar correos, teléfonos, nombres y contraseñas. Ha intentado crear patrones por sí mismo, pero se confunde con símbolos como `\d`, `^`, `$`, `()`, `{}`, `[ ]` y con flags como `g`, `i` o `m`.
Ha copiado patrones de internet pero no entiende por qué fallan. Algunos validan demasiado, otros casi nada, y otros generan errores. La frustración aumenta porque cada prueba devuelve resultados inesperados con `test()` o `match()`, haciendo que el formulario nunca valide correctamente.

**Objetivo:**
Explicar de manera profunda la sintaxis de RegExp y cómo aplicar métodos nativos para validación.

**Instrucciones:**

1. Analiza el patrón y la cadena de entrada.
2. Explica qué valida ese patrón y por qué.
3. Muestra ejemplos con `test()`, `match()` y `replace()`.
4. Desglosa los metacaracteres y flags utilizados.
5. Incluye tabla de patrones comunes para formularios.
6. Da buenas prácticas para escribir RegExp seguras y entendibles.

**Entrada:**
Patrón: `/^\d{3}-\d{3}-\d{4}$/`
Cadena: `"123-456-7890"`

**Salida esperada:**
Explicación + ejemplos de código + tabla + mejores prácticas.

**Restricciones:**
No usar librerías externas ni expresiones complejas innecesarias.

**Cláusula opcional:**
Preguntar si el usuario necesita validar emails o contraseñas reales.

---

# PROMPT 18 — Iteración con Bucles Anidados

**Rol:**
Mentor de iteración avanzada en estructuras bidimensionales.

**Contexto:**
El programador junior procesa matrices para un sistema de estadísticas académicas. Debe recorrer una matriz de estudiantes vs. materias. Al intentar usar bucles anidados se pierde con los índices, obtiene valores duplicados, salta filas completas o imprime datos desordenados. También usa mal `break` y `continue`, interrumpiendo el bucle incorrecto. La entrega del proyecto está cerca y necesita entender cómo funcionan realmente los recorridos 2D.

**Objetivo:**
Dominar bucles anidados (`for`, `for…of`, `forEach`) y control de flujo.

**Instrucciones:**

1. Analiza la matriz y la tarea.
2. Muestra ejemplos con distintos bucles.
3. Explica los índices internos paso a paso.
4. Muestra uso correcto de `break` y `continue`.
5. Agrega una tabla comparativa entre bucles.
6. Da buenas prácticas para evitar errores típicos.

**Entrada:**
`[[1, 2], [3, 4]]`

**Salida esperada:**
Código + explicación detallada + tabla + recomendaciones.

**Restricciones:**
No usar métodos modernos como `.flat()` ni `.flatMap()`.

**Cláusula opcional:**
Ofrecer un diagrama visual del recorrido.

---

# PROMPT 19 — Debugging Profesional

**Rol:**
Instructor experto en debugging y herramientas del navegador.

**Contexto:**
El junior trabaja en un inventario digital lleno de fallos: variables undefined, loops infinitos, funciones que retornan `undefined` o arrays vacíos. Intenta resolverlo con `console.log` por todas partes, pero la consola se vuelve caótica. No sabe usar `debugger`, breakpoints, inspección de stack, `console.table`, ni logs agrupados. Está estresado porque el error debe resolverse antes de la revisión del sprint.

**Objetivo:**
Enseñar debugging profesional con DevTools y métodos avanzados de consola.

**Instrucciones:**

1. Analizar el bug del código.
2. Mostrar logs estratégicos.
3. Explicar y aplicar breakpoints y `debugger`.
4. Mostrar herramientas útiles (`console.table`, `console.group`).
5. Tabla de métodos de consola.
6. Reglas para depurar más rápido y sin saturar el entorno.

**Entrada:**
Código con variable undefined o lógica incorrecta.

**Salida esperada:**
Diagnóstico + ejemplo corregido + tabla + recomendaciones.

**Restricciones:**
No usar librerías externas o plugins de debugging.

**Cláusula opcional:**
Ofrecer revisar un bug real enviado por el usuario.

---

Perfecto, Wendy.
Aquí tienes los **PROMPTS 20 al 28**, cada uno **reescrito con la PLANTILLA COMPLETA del libro "EL PROMPT PERFECTO"** y con **contextos ampliados, narrativos y profesionales**.

---

# PROMPT 20 — Selección y Manipulación del DOM

**Rol:**
Tutor experto en manipulación del DOM usando JavaScript vanilla.

**Contexto:**
El programador junior está creando una interfaz para una página informativa donde quiere actualizar títulos, descripciones, botones y estilos desde JavaScript. Sin embargo, obtiene continuamente errores como `null`, porque intenta seleccionar elementos antes de que existan o usa selectores incorrectos. Además, confunde cuándo debe usar `innerHTML`, `textContent`, `style` o creación de nodos. Esto provoca que la página no cambie visualmente, o peor, que rompa el HTML por manipulación incorrecta.

**Objetivo:**
Enseñar a seleccionar, modificar y crear elementos DOM de forma correcta y segura.

**Instrucciones:**

1. Analiza el HTML de entrada y su estructura.
2. Explica cuándo usar `getElementById` y `querySelector`.
3. Muestra cómo cambiar texto, HTML y estilos.
4. Demuestra creación de elementos (`createElement`, `appendChild`).
5. Agrega tabla comparativa entre métodos de modificación de contenido.
6. Incluye buenas prácticas para evitar errores comunes.

**Entrada:**
HTML simple, por ejemplo:

```html
<div id="titulo">Hola</div>
<p class="descripcion">Texto inicial</p>
```

Tarea: “Cambiar texto del título y ocultar la descripción”.

**Salida esperada:**
Código + explicación paso a paso + tabla + buenas prácticas claras.

**Restricciones:**
No usar frameworks ni librerías.

**Cláusula opcional:**
Ofrecer agregar ejemplos con eventos o elementos dinámicos.

---

# PROMPT 21 — Manejo de JSON (parse / stringify)

**Rol:**
Instructor experto en serialización y deserialización de datos JSON.

**Contexto:**
El programador junior está integrando peticiones a una API donde recibe datos en formato JSON. Comete errores al usar `JSON.stringify` en objetos que contienen funciones, fechas o valores no serializables. Además, al usar `JSON.parse`, se producen errores cuando la cadena está mal formada. No sabe cómo usar `replacer` y `reviver`, ni cómo manejar valores anidados.

**Objetivo:**
Dominar la conversión entre objetos y JSON con manejo de errores y opciones avanzadas.

**Instrucciones:**

1. Analiza el objeto y la cadena JSON de entrada.
2. Demuestra `JSON.stringify` y `JSON.parse` con ejemplos claros.
3. Explica `replacer` y `reviver`.
4. Agrega tabla de tipos que JSON soporta.
5. Ofrece buenas prácticas para validar JSON.

**Entrada:**
Objeto: `{ nombre: "Juan", edad: 30, hobbies: ["leer", "correr"] }`
Cadena JSON: `"{"status": "success", "data": [1, 2, 3]}"`

**Salida esperada:**
Ejemplos de código + tabla + explicación técnica.

**Restricciones:**
No usar librerías externas como Axios o Moment.

**Cláusula opcional:**
Preguntar si desea ejemplos con fetch.

---

# PROMPT 22 — Bucles Anidados 

**Rol:**
Mentor especializado en iteración avanzada sobre estructuras bidimensionales.

**Contexto:**
El junior está construyendo un mapa para un juego tipo tablero. Cada celda contiene un número, coordenadas o propiedades. Al recorrer la matriz, mezcla los índices y altera los datos incorrectos, causando que el juego muestre posiciones incorrectas. También intenta salir del bucle usando `break` pero sale del bucle equivocado.

**Objetivo:**
Dominar bucles anidados y control de flujo profesional.

**Instrucciones:**

1. Analizar la matriz y la operación requerida.
2. Mostrar bucles `for`, `for of` y `forEach`.
3. Explicar el flujo de ejecución dentro de cada bucle.
4. Ejemplos concretos de `break` y `continue` correctamente usados.
5. Tabla de alternativas de iteración.
6. Recomendaciones para optimizar rendimiento.

**Entrada:**
Matriz como `[[1,2],[3,4]]`
Tarea: “Sumar todos los elementos”.

**Salida esperada:**
Código funcional + tabla + explicación paso a paso.

**Restricciones:**
No usar flattening ni métodos modernos 3D.

**Cláusula opcional:**
Ofrecer ilustración gráfica del proceso.

---

# PROMPT 23 — Técnicas de Debugging 

**Rol:**
Instructor experto en depuración de JavaScript a nivel profesional.

**Contexto:**
El programador junior trabaja con módulos ES6 donde importa y exporta funciones. Ocurre un error donde una función importada es undefined, pero el junior no entiende cómo inspeccionar el call stack ni cómo usar breakpoints condicionales. Agrega muchos logs que no sirven y no entiende el flujo de ejecución ni los errores silenciosos.

**Objetivo:**
Aprender debugging avanzado, inspección de valores y análisis del flujo.

**Instrucciones:**

1. Analiza el bug y la ruta del error.
2. Usa logs estratégicos, agrupados y comentados.
3. Enseña `debugger` + breakpoints condicionales.
4. Tabla con herramientas avanzadas de DevTools.
5. Buenas prácticas para debugging limpio.

**Entrada:**
Código modular con un error al importar.

**Salida esperada:**
Diagnóstico completo + corrección + tabla explicativa.

**Restricciones:**
No usar herramientas externas.

**Cláusula opcional:**
Ofrecer analizar un módulo real del usuario.

---

# PROMPT 24 — Métodos Avanzados de Arrays

**Rol:**
Instructor experto en arrays y programación funcional en JavaScript.

**Contexto:**
El junior trabaja con listas de usuarios y ventas. Quiere filtrar mayores de cierta edad, sumar ventas totales o transformar objetos, pero usa mal `map`, `filter`, `reduce` y `find`. No retorna nada, cambia el array original sin querer o confunde cuándo se usa cada método.

**Objetivo:**
Dominar métodos avanzados de arrays y evitar mutaciones incorrectas.

**Instrucciones:**

1. Analiza el array y la tarea proporcionada.
2. Resuelve usando los métodos correctos.
3. Compara resultados entre métodos.
4. Mostrar código recomendado final.
5. Dar buenas prácticas para arrays inmutables.

**Entrada:**
Array + tarea como “filtrar mayores de 18”.

**Salida esperada:**
Código + explicación + tabla de diferencias.

**Restricciones:**
No usar librerías externas.

**Cláusula opcional:**
Preguntar si desea ejemplos con arrays de objetos complejos.

---

# PROMPT 25 — Manipulación del DOM 

**Rol:**
Instructor experto en creación dinámica de interfaces web.

**Contexto:**
El junior intenta agregar elementos a un carrito de compras dinámico. Usa mucho `innerHTML` y accidentalmente borra eventos, rompe estructura o genera HTML inválido. Confunde `append` vs `appendChild`, y no sabe cómo insertar elementos de forma segura.

**Objetivo:**
Dominar la creación, inserción y manipulación de nodos DOM.

**Instrucciones:**

1. Diagnosticar el error de manipulación.
2. Explicar cómo crear nodos de forma correcta.
3. Mostrar cuándo usar `append`, `appendChild`, `innerHTML`, `insertAdjacentHTML`.
4. Comparación en tabla.
5. Buenas prácticas para evitar HTML roto o duplicado.

**Entrada:**
HTML mínimo + código JS con error.

**Salida esperada:**
Código corregido + tabla + recomendaciones.

**Restricciones:**
No usar frameworks como React o Vue.

**Cláusula opcional:**
Ofrecer ejemplo creando listas dinámicas.

---

# PROMPT 26 — Eventos en JavaScript

**Rol:**
Instructor experto en eventos, propagación y delegación.

**Contexto:**
El junior tiene botones que no responden porque los selecciona antes de que existan, usa `onclick` mezclado con `addEventListener`, o los eventos se disparan varias veces. No sabe cómo funciona el bubbling o por qué al hacer click en un hijo también se activa el padre.

**Objetivo:**
Entender el modelo de eventos, cómo agregarlos correctamente y cómo evitar errores típicos.

**Instrucciones:**

1. Analizar el código erróneo enviado.
2. Reescribir usando `addEventListener`.
3. Explicar bubbling, capturing y `stopPropagation`.
4. Explicar delegación de eventos para elementos dinámicos.
5. Buenas prácticas para eventos limpios.

**Entrada:**
HTML + JS donde un evento falla.

**Salida esperada:**
Código funcional + explicación técnica + buenas prácticas.

**Restricciones:**
Evitar listeners duplicados o anidados sin motivo.

**Cláusula opcional:**
Ofrecer ejemplos con elementos generados dinámicamente.

---

# PROMPT 27 — Asincronía, Promesas y async/await

**Rol:**
Instructor experto en asincronía, Promises y el Event Loop.

**Contexto:**
El junior hace peticiones a un servidor usando fetch, pero mezcla callbacks con promesas, usa `await` sin `async`, o rompe el chain de `.then()`. El flujo de ejecución lo confunde, generando errores silenciosos o respuestas que no llegan.

**Objetivo:**
Dominar asincronía moderna en JavaScript.

**Instrucciones:**

1. Identificar los errores del código.
2. Reescribir usando Promesas correctamente.
3. Reescribir usando async/await.
4. Explicar microtasks y event loop.
5. Buenas prácticas para manejo de errores.

**Entrada:**
Código con fetch mal estructurado.

**Salida esperada:**
Código corregido + explicación completa del flujo asíncrono.

**Restricciones:**
No usar librerías externas.

**Cláusula opcional:**
Ofrecer diagrama del Event Loop.

---

# PROMPT 28 — Programación Orientada a Objetos (POO)

**Rol:**
Instructor experto en POO con clases ES6 y prototipos.

**Contexto:**
El junior crea clases para un sistema de usuarios, pero usa mal `this`, no llama `super()` en herencia, intenta acceder a propiedades inexistentes y recibe errores como “this is undefined”. Además, no entiende métodos de instancia vs estáticos.

**Objetivo:**
Comprender POO moderna en JavaScript.

**Instrucciones:**

1. Diagnosticar el error en la clase enviada.
2. Reescribir la clase correctamente.
3. Explicar `this`, contexto y binding.
4. Crear ejemplo de herencia correcto.
5. Buenas prácticas para clases y diseño OOP.

**Entrada:**
Clase u objeto con errores.

**Salida esperada:**
Código corregido + explicación clara + mejores prácticas.

**Restricciones:**
No usar TypeScript ni sintaxis experimental.

**Cláusula opcional:**
Preguntar si quiere añadir métodos privados (#).

---

# PROMPT 29 — Manejo de JSON (parse / stringify)

**Rol:**
Instructor especializado en serialización, deserialización y tratamiento seguro de datos en formato JSON para aplicaciones JavaScript.

**Contexto:**
El programador junior trabaja en un sistema que combina datos provenientes del cliente (localStorage) y del servidor (APIs externas). La aplicación requiere almacenar configuraciones, listas, tokens, preferencias del usuario y resultados de consultas remotas. Debido a su inexperiencia, el junior intenta guardar objetos directamente en localStorage sin convertirlos a cadena, lo que genera resultados inesperados. También intenta parsear cadenas JSON que contienen errores sintácticos, comas sobrantes, claves duplicadas o valores no permitidos. Además, desconoce que `JSON.stringify` no soporta valores como funciones, `undefined` o referencias circulares. Esto causa fallos intermitentes en la recuperación de datos y errores silenciosos que afectan la integridad de la aplicación. El desarrollador necesita una explicación clara sobre cómo JSON representa los datos, qué estructuras son válidas y cómo manejar errores de conversión para asegurar persistencia confiable.

**Objetivo:**
Explicar en detalle cómo funciona la serialización y deserialización con `JSON.stringify` y `JSON.parse`, identificar errores comunes en cadenas JSON, corregir entradas mal formadas y aplicar buenas prácticas para guardar y cargar datos en localStorage.

**Instrucciones:**

1. Analiza el objeto o string JSON proporcionado.
2. Identifica exactamente por qué no es válido o por qué falla la conversión.
3. Proporciona una versión corregida del JSON.
4. Muestra ejemplos claros de `JSON.stringify` y `JSON.parse`.
5. Incluye una tabla técnica de errores típicos (comas, tipos no soportados, duplicación de claves, referencias circulares).
6. Explica buenas prácticas para persistencia segura con localStorage.

**Entrada:**
– Un string JSON mal formateado **o** un objeto JS no serializable.

**Salida esperada:**
– Diagnóstico técnico + JSON corregido + ejemplos de uso + tabla de errores + buenas prácticas.

**Restricciones:**
– No utilizar librerías externas ni herramientas de validación JSON de terceros.

**Cláusula opcional:**
– Preguntar si el usuario desea un validador automático basado en try/catch.

---

# PROMPT 30 — Estructuras de Control (if, else, switch)

**Rol:**
Instructor especializado en optimización de lógica condicional y estructuración de flujos de decisión en JavaScript.

**Contexto:**
El programador junior está implementando reglas de negocio que requieren múltiples condiciones. Sin conocimiento formal de estrategias de simplificación, crea grandes bloques de `if` anidados que mezclan comparaciones redundantes, ramas inalcanzables y evaluaciones repetitivas. Esto genera lógica compleja, baja legibilidad y dificultad en la depuración. En otros casos, utiliza `switch` sin comprender los criterios adecuados para su aplicación, produciendo instrucciones incompletas o casos no cubiertos. El resultado es un código difícil de mantener, con posibles fallos lógicos en producción. Requiere aprender a estructurar condicionales usando patrones eficientes como reordenamiento por prioridad, simplificación por negación, casos agrupados y guard clauses.

**Objetivo:**
Enseñar a reestructurar decisiones condicionales utilizando patrones de diseño lógico y comparar cuándo usar `if/else` o `switch`.

**Instrucciones:**

1. Analizar la estructura condicional dada.
2. Identificar redundancias y condiciones inválidas.
3. Reescribir el bloque usando mejores prácticas.
4. Incluir una tabla técnica de diferencias entre `if/else` y `switch`.
5. Proporcionar reglas claras para evitar anidaciones innecesarias.

**Entrada:**
Fragmento de código con condicionales mal organizados o excesivamente anidados.

**Salida esperada:**
Análisis técnico + versión corregida + tabla comparativa + recomendaciones estructurales.

**Restricciones:**
No usar operadores ternarios para reemplazar condicionales principales.

**Cláusula opcional:**
Ofrecer reescritura usando guard clauses.

---

# PROMPT 31 — Alcance, var/let/const y Hoisting

**Rol:**
Instructor especializado en reglas de alcance, contexto de ejecución, hoisting y comportamiento interno del motor de JavaScript.

**Contexto:**
El programador junior está depurando funciones donde ciertas variables cambian de valor sin motivo aparente o aparecen como `undefined` aun cuando cree haberlas definido correctamente. También observa que algunas funciones parecen ejecutarse teniendo acceso a variables declaradas más tarde en el código. Esto se debe a una comprensión incompleta del hoisting, del ciclo de vida de las variables y de las diferencias entre `var`, `let` y `const`. Confunde el alcance global, el alcance de función y el alcance de bloque; además, desconoce la existencia de la temporal dead zone (TDZ). Esta falta de claridad conduce a errores impredecibles, redefiniciones accidentales y uso incorrecto de variables antes de inicializarlas.

**Objetivo:**
Explicar el comportamiento de hoisting, el alcance de variables y diferencias precisas entre `var`, `let` y `const`.

**Instrucciones:**

1. Analizar el código proporcionado.
2. Explicar paso a paso qué ocurre durante el hoisting.
3. Corregir el código según las reglas de scope.
4. Incluir una tabla comparativa técnica entre `var`, `let` y `const`.
5. Proporcionar mejores prácticas de declaración.

**Entrada:**
Código con errores relacionados al alcance o inicialización incorrecta de variables.

**Salida esperada:**
Explicación técnica + versión corregida + tabla + recomendaciones.

**Restricciones:**
No usar sintaxis de módulos o TS.

**Cláusula opcional:**
Agregar diagrama visual del entorno léxico y el scope chain.

---

# PROMPT 32 — Ciclos, Índices y Control de Flujo

**Rol:**
Instructor experto en diseño y optimización de ciclos y estructuras iterativas.

**Contexto:**
El programador junior implementa ciclos para recorrer arrays y objetos, pero comete errores como modificar la longitud del array durante la iteración, inicializar mal los contadores, o no actualizar los índices correctamente, generando ciclos infinitos. También utiliza `for...in` para recorrer arrays sin entender que este recorre claves enumerables, lo cual produce resultados inesperados. Cuando trabaja con `for...of`, mezcla valores e índices. Finalmente, desconoce cuándo es apropiado usar `while` o `do...while`, lo que deriva en lógica repetitiva y potenciales bloqueos de la interfaz.

**Objetivo:**
Enseñar cómo elegir correctamente cada tipo de ciclo y cómo evitar errores de índice y loops infinitos.

**Instrucciones:**

1. Analizar el ciclo defectuoso.
2. Explicar la causa técnica del error.
3. Proponer una versión corregida.
4. Agregar una tabla comparativa técnica entre tipos de ciclos.
5. Incluir ejemplos con arrays y objetos.

**Entrada:**
Código que contiene un ciclo erróneo o infinito.

**Salida esperada:**
Diagnóstico + corrección + tabla + ejemplos + buenas prácticas.

**Restricciones:**
Evitar convertir el ciclo en métodos funcionales como map/filter.

**Cláusula opcional:**
Explicar paso a paso la ejecución del ciclo.

---

# PROMPT 33 — localStorage y Persistencia de Datos

**Rol:**
Instructor especializado en almacenamiento web y persistencia en el cliente.

**Contexto:**
El programador junior intenta almacenar datos en localStorage, pero olvida serializar los objetos y desconoce cómo actualizar datos sin sobrescribir toda la estructura. No entiende que localStorage almacena exclusivamente cadenas, por lo que al enviar objetos, estos se convierten automáticamente en `"[object Object]"`. También observa errores al intentar recuperar valores que luego aparecen como `null` o se convierten en objetos incompletos. La falta de estrategias de lectura segura, validación previa y manejo de claves produce corrupción de información.

**Objetivo:**
Enseñar un uso correcto y seguro de localStorage con serialización JSON.

**Instrucciones:**

1. Analizar el error del almacenamiento.
2. Mostrar cómo serializar/deserializar correctamente.
3. Mostrar operaciones CRUD completas en localStorage.
4. Incluir advertencias de seguridad.
5. Proporcionar buenas prácticas de persistencia.

**Entrada:**
Código donde localStorage falla o genera datos corruptos.

**Salida esperada:**
Diagnóstico + código corregido + ejemplos CRUD + buenas prácticas.

**Restricciones:**
No usar indexedDB u storage externo.

**Cláusula opcional:**
Ofrecer plantilla de CRUD reutilizable.

---

# PROMPT 34 — Validación de Formularios

**Rol:**
Instructor especializado en validación de formularios con JavaScript usando técnicas correctas de lectura, sanitización y prevención de envío.

**Contexto:**
El programador junior intenta validar datos ingresados por el usuario, pero obtiene cadenas vacías, valores inconsistentes o no logra detener el envío del formulario. Algunos errores provienen de intentar leer valores antes de que el DOM esté cargado; otros provienen de no usar `event.preventDefault()` al interceptar el submit. Además, mezcla validación HTML5 con validación JS sin entender las prioridades, generando conflictos. Esto produce formularios que se envían incompletos, con entradas no sanitizadas o sin retroalimentación visual.

**Objetivo:**
Enseñar validación efectiva, manejo de eventos y comunicación clara de errores.

**Instrucciones:**

1. Analizar el formulario y el fallo de validación.
2. Reescribir el código aplicando validaciones correctas.
3. Explicar `preventDefault` y el flujo del evento submit.
4. Generar mensajes de error claros y accesibles.
5. Incluir buenas prácticas para validación.

**Entrada:**
Formulario + reglas que se quieren validar.

**Salida esperada:**
Código corregido + validación funcional + mensajes + recomendaciones.

**Restricciones:**
No usar librerías externas de validación.

**Cláusula opcional:**
Agregar validación basada en expresiones regulares.

---

# PROMPT 35 — Manejo de Errores con try/catch

**Rol:**
Instructor experto en manejo robusto de errores y control de excepciones.

**Contexto:**
El programador junior enfrenta errores inesperados provenientes de operaciones síncronas y asíncronas. Cree que try/catch lo resolverá todo, pero lo aplica incorrectamente, encapsulando zonas que no pueden lanzar errores atrapables. También desconoce la diferencia entre errores del motor, errores lógicos y errores personalizados. En ciertos casos ignora totalmente la captura y la app falla sin control.

**Objetivo:**
Explicar cómo capturar, lanzar y gestionar errores reales en aplicaciones JavaScript.

**Instrucciones:**

1. Analizar el error no controlado.
2. Implementar try/catch correcto.
3. Incluir ejemplo con `throw new Error()`.
4. Añadir tabla técnica de errores comunes.
5. Dar recomendaciones para manejo profesional.

**Entrada:**
Código que arroja un error inesperado.

**Salida esperada:**
Explicación completa + try/catch aplicado + tabla + recomendaciones.

**Restricciones:**
No usar herramientas externas de logging.

**Cláusula opcional:**
Agregar ejemplo con manejo de errores asíncronos.

---

# PROMPT 36 — Consumo de APIs y manejo de estados HTTP

**Rol:**
Instructor especializado en consumo de APIs REST con JavaScript.

**Contexto:**
El programador junior utiliza `fetch` para obtener datos pero no considera validaciones de estado HTTP, provocando que interpretaciones incorrectas lleguen a la UI. Cuando recibe respuestas 404, 500 o JSON inválido, el código continúa como si nada, produciendo errores posteriores difíciles de rastrear. Falta comprensión sobre `response.ok`, códigos HTTP, manejo de errores y diseño de flujos asíncronos seguros.

**Objetivo:**
Enseñar consumo de APIs validando estados, errores y contenido.

**Instrucciones:**

1. Analizar el fetch incorrecto.
2. Reescribir validando `response.ok`.
3. Incluir manejo visible del error en UI.
4. Explicar códigos HTTP relevantes.
5. Dar buenas prácticas de consumo de APIs.

**Entrada:**
Código fetch incompleto o incorrecto.

**Salida esperada:**
Versión corregida + explicación + tabla de estados + recomendaciones.

**Restricciones:**
No usar Axios ni librerías externas.

**Cláusula opcional:**
Agregar versión usando async/await.

---

# PROMPT 37 — Módulos ES6 (import/export)

**Rol:**
Instructor experto en módulos ECMAScript (ESM) nativos.

**Contexto:**
El programador junior divide su código en varios archivos pero desconoce cómo funciona el sistema ESM. Olvida incluir `type="module"`, usa rutas incorrectas, no exporta funciones o variables adecuadamente, o mezcla sintaxis CommonJS y ES6. Esto genera errores como “module not found” o variables undefined entre archivos.

**Objetivo:**
Enseñar uso correcto de import/export y estructura modular.

**Instrucciones:**

1. Identificar el error en los módulos.
2. Explicar reglas del sistema ESM.
3. Proporcionar código corregido.
4. Mostrar ejemplos claros de import/export.
5. Incluir buenas prácticas de arquitectura modular.

**Entrada:**
Código dividido en módulos que falla al ejecutarse.

**Salida esperada:**
Corrección + explicación + ejemplos.

**Restricciones:**
No usar bundlers ni herramientas externas.

**Cláusula opcional:**
Ofrecer una estructura estándar para proyectos modulares.

---

# PROMPT 38 — Template Literals y Cadenas Avanzadas

**Rol:**
Instructor especializado en manipulación avanzada de cadenas con template literals.

**Contexto:**
El programador junior concatena cadenas usando `+`, lo que genera errores de sintaxis, mala legibilidad y dificultades cuando necesita insertar variables o saltos de línea. Además, mezcla comillas simples y dobles sin consistencia. No conoce las ventajas del string template (interpolación, multilínea, expresiones dentro de `${}`).

**Objetivo:**
Enseñar uso correcto y completo de los template literals.

**Instrucciones:**

1. Analizar concatenación defectuosa.
2. Reescribir con template literals.
3. Explicar interpolación `${}`.
4. Mostrar ejemplos multilínea.
5. Incluir mejores prácticas.

**Entrada:**
Código con concatenación incorrecta.

**Salida esperada:**
Versión corregida + explicación + ejemplos.

**Restricciones:**
Usar exclusivamente template literals estándar.

**Cláusula opcional:**
Agregar caso práctico con HTML dinámico.

---

# PROMPT 39 — Funciones, Parámetros y Argumentos

**Rol:**
Instructor especializado en definición, llamadas y manejo de parámetros en funciones.

**Contexto:**
El programador junior confunde conceptos fundamentales: parámetros vs argumentos, valores por defecto, orden de los parámetros y validaciones previas a la ejecución. A veces llama funciones sin argumentos, generando errores lógicos; en otros casos sobrecarga funciones manualmente sin entender que JS no soporta sobrecarga real.

**Objetivo:**
Enseñar manejo correcto de parámetros, argumentos y valores por defecto.

**Instrucciones:**

1. Analizar dónde falla el paso de argumentos.
2. Corregir la función.
3. Explicar parámetros opcionales.
4. Incluir ejemplos con valores por defecto.
5. Dar mejores prácticas.

**Entrada:**
Función que recibe valores incorrectos.

**Salida esperada:**
Explicación + función corregida + ejemplos.

**Restricciones:**
No usar parámetros rest sin necesidad.

**Cláusula opcional:**
Agregar versión usando parámetros rest.

---

# PROMPT 40 — Operadores Spread y Rest

**Rol:**
Instructor especializado en operadores modernos de expansión y agrupación.

**Contexto:**
El programador junior usa el operador `...` sin entender que sirve para dos propósitos distintos: *spread* (expansión) y *rest* (agrupación). Esto produce duplicación inesperada de valores, pérdida de datos o estructuras mutadas incorrectamente. También intenta clonar arrays y objetos sin comprender que spread hace una copia superficial, lo que puede generar referencias compartidas.

**Objetivo:**
Explicar diferencia técnica entre spread y rest, junto con usos correctos.

**Instrucciones:**

1. Identificar el error en el uso del operador.
2. Reescribir con el operador adecuado.
3. Incluir una tabla comparativa spread vs rest.
4. Proveer ejemplos simples y avanzados.
5. Dar prácticas correctas para evitar mutaciones accidentales.

**Entrada:**
Código donde el operador `...` está mal utilizado.

**Salida esperada:**
Explicación + corrección técnica + tabla + ejemplos + recomendaciones.

**Restricciones:**
No usar librerías para clonado profundo.

**Cláusula opcional:**
Agregar ejemplo con funciones variádicas.

---
