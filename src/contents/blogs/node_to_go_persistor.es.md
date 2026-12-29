---
title: 'De Node.js a Go en dos semanas: portar un proceso crítico y dejar de esperar a la base de datos'
createAt: '2026-12-29'
updateAt: '2026-12-29'
author: 'David Alfonso Pereira'
authorPhoto: '/david-portafolio/profile.webp'
authorPhotoAlt: 'David Alfonso'
tags:
  [
    'go',
    'nodejs',
    'btas',
    'migration',
    'performance',
    'mongodb',
    'testing',
    'observability',
    'ai',
  ]
description: 'Cómo portamos a Go el proceso de escritura más crítico de un sistema en tiempo real usando BTAS, por qué después creamos un persistor en memoria, y por qué nada de eso habría sido posible sin contexto: pruebas, métricas y código.'
image: '/david-portafolio/blogs/node_to_go_persistor.webp'
---

# De Node.js a Go en dos semanas: portar un proceso crítico y dejar de esperar a la base de datos

<img src="/david-portafolio/blogs/node_to_go_persistor.webp" alt="De Node.js a Go con un persistor en memoria" class="img-blog" />

Hace unos meses escribí sobre [BTAS](/david-portafolio/es/blogs/btas), una metodología para migrar código entre lenguajes conservando su comportamiento. Lo expliqué con María y su pasarela de pagos, un caso inventado.

Este artículo cuenta un caso real. En dos semanas portamos de Node.js a Go el proceso más crítico de un sistema en tiempo real, y después cambiamos la forma en que guarda sus datos. Fueron dos soluciones distintas para dos problemas distintos, y la segunda solo se hizo evidente cuando la primera ya estaba funcionando.

---

## El proceso que no puede llegar tarde

El sistema recibe actualizaciones continuas de varias fuentes externas. Cada actualización es un lote: decenas o cientos de registros, cada uno con sus propios elementos anidados. Por cada lote, el proceso de escritura tiene que:

1. Leer de la base de datos el estado actual de esos registros.
2. Mezclarlo con lo que acaba de llegar, siguiendo bastantes reglas.
3. Guardar el resultado.
4. Avisar por WebSocket a quien esté mirando.

En un sistema así, un dato correcto que llega tarde se parece mucho a un dato incorrecto.

El proceso estaba en Node.js con NestJS y MongoDB, y funcionaba bien. El problema aparecía al agregar más fuentes.

---

## Primer problema: un solo hilo

Node.js es excelente cuando el trabajo consiste en esperar: una consulta, una petición HTTP, un archivo. Pero mezclar, comparar y convertir miles de objetos es trabajo de CPU, y **un proceso de Node ejecuta tu JavaScript en un solo hilo**.

Si llegan diez lotes a la vez, los diez se reparten el mismo hilo y todos tardan más. Darle más núcleos al contenedor no ayuda, porque el proceso no los usa.

La salida habitual es levantar más instancias, y es lo que hacíamos. Funciona, pero te obliga a multiplicar contenedores según la cantidad de fuentes, cuando lo que debería mandar es la CPU que consumes de verdad.

### ¿Por qué Go y no Rust?

El título de mi artículo sobre BTAS dice "Despliega en Rust", así que la pregunta es justa. Comparamos los dos y elegimos Go por razones prácticas:

- **El trabajo es mixto.** Hay mucha CPU, pero también mucha espera de red y base de datos. Ahí la ventaja de Rust se reduce.
- **Usa todos los núcleos en un solo proceso**, con goroutines y sin ceremonia.
- **Los datos dinámicos son más cómodos** de manejar que en Rust.
- **La curva de aprendizaje desde TypeScript es mucho más baja**, y ese código hay que mantenerlo.

BTAS no depende del destino. Lo que importa es conservar el comportamiento, y el lenguaje se elige según el problema.

---

## El port: BTAS fuera del laboratorio

La regla que pusimos al inicio del plan fue esta:

> Si las pruebas de la migración son iguales a las originales y ambas pasan, la migración fue un éxito.

Para que fuera algo verificable, la especificación se extrajo del sistema que ya funcionaba, de tres maneras.

### 1. Escenarios que no saben de lenguajes

Cada escenario es un archivo JSON con el estado inicial, el mensaje que llega y todo lo que debe ocurrir después:

```json
{
  "id": "ESC-042",
  "given": { "database": { "items": [{ "_id": "a1", "price": "10.00" }] } },
  "when": { "message": { "id": "a1", "price": "12.50" } },
  "then": {
    "database": { "items": [{ "_id": "a1", "price": "12.50" }] },
    "websocket": [{ "id": "a1", "price": "12.50" }]
  }
}
```

Node y Go ejecutaban **los mismos archivos**. Solo cambiaba el programa que los corría. Terminamos con 109 escenarios de este tipo.

### 2. Respuestas grabadas del código original

Para las funciones puras hicimos algo más directo: ejecutar la función real de Node con muchas entradas, guardar cada resultado y exigir que Go devolviera exactamente lo mismo. Fueron más de 6.000 casos.

Aquí salieron los detalles que nadie recuerda cuando dice "es solo traducir":

- JavaScript y Go no convierten igual a minúsculas ciertos caracteres.
- `new Date()` acepta formatos que Go rechaza.
- `undefined` y `null` son cosas distintas, y a veces esa diferencia llega hasta la base de datos.
- Un entero y un decimal se guardan con tipos diferentes en MongoDB.
- El ORM hacía trabajo invisible: valores por defecto, fechas automáticas, campos descartados.

Cada uno de esos puntos es un bug que habría aparecido en producción semanas después.

### 3. Las pruebas end-to-end que ya existían

También portamos la suite end-to-end, con cerca de 880 casos contra una base de datos real.

### ¿Y los bugs del original?

Encontramos comportamientos raros en el código de Node. La tentación es arreglarlos de paso, pero la regla fue **replicarlos, marcarlos en el código y anotarlos** para decidir más tarde.

Si corriges mientras migras y algo sale distinto, ya no sabes si es una mejora o un error del port.

### Lo que no salió perfecto

En el artículo de BTAS defendía que el código destino debe ser idiomático, no "JavaScript disfrazado". Pues bien, nuestra primera versión en Go se parecía demasiado a JavaScript: los datos viajaban como objetos dinámicos en lugar de structs. Era la forma más rápida de pasar las pruebas, y Go lo pagaba en memoria y en recolección de basura.

La diferencia es que, con las pruebas en verde, pudimos corregirlo sin miedo. Un perfil de CPU y memoria nos mostró dónde se iba el tiempo, y con unas pocas optimizaciones el procesamiento de un lote grande bajó de unos 402 ms a 270 ms, con la mitad de memoria asignada.

**Primero correcto, después rápido.** Ese orden solo funciona si tienes cómo comprobar que sigue siendo correcto.

### Qué ganamos con el port

- **Paralelismo real.** Un solo proceso reparte los lotes entre todos los núcleos y un lote pesado ya no frena a los demás.
- **Orden garantizado.** Los lotes de un mismo canal se procesan en el orden en que llegan, y los de canales distintos, en paralelo.
- **Presión controlada.** Si hay demasiado trabajo, la cola interna tiene un límite. Antes todo se acumulaba en el mismo hilo.

---

## Segundo problema: Go también espera

Con el proceso en Go, las métricas mostraron que algunos lotes seguían llegando tarde. Este era el desglose de uno representativo:

| Tramo                | Parte del tiempo total |
| -------------------- | ---------------------- |
| Esperando en la cola | ~88 %                  |
| Procesándose         | ~12 %                  |

Y dentro de ese 12 %, **el 83 % se iba en leer y escribir los registros en la base de datos**.

La cadena era clara. Como los lotes de un canal van en orden, cada uno espera al anterior. Si procesar un lote tarda un poco más que el intervalo entre lotes, la cola crece sin parar. Y el lote tardaba porque no terminaba hasta que la base de datos confirmaba la escritura.

Go resolvió el problema de CPU, pero **ningún lenguaje hace que la base de datos responda antes**. Hacía falta cambiar el diseño.

---

## El persistor: responder ahora, guardar enseguida

La idea cabe en una frase: el lote trabaja sobre una copia en memoria y un proceso aparte, el **persistor**, lleva los cambios a la base de datos.

```text
ANTES
lote ─► leer BD ─► calcular ─► escribir BD ─► avisar ─► siguiente lote

AHORA
lote ─► memoria ─► calcular ─► memoria ─► avisar ─► siguiente lote
                                  │
                                  └─► persistor ─► BD (solo lo que cambió)
```

Es como un restaurante. Antes, el camarero tomaba el pedido, iba al almacén, actualizaba el inventario y solo entonces atendía la siguiente mesa. Ahora anota en su libreta y sigue atendiendo, mientras otra persona pasa las notas al inventario sin detenerse.

Simplificado, el bucle del persistor es este:

```go
func (p *Persistor) Run(ctx context.Context) {
	for ctx.Err() == nil {
		changed := p.store.TakeChanged()
		if len(changed) == 0 {
			p.sleep(ctx, idlePause)
			continue
		}

		// Only the fields that differ from the last saved version.
		diffs := diff(changed)

		if err := p.db.Write(ctx, diffs); err != nil {
			// Nothing is lost: the entries stay pending for the next round.
			p.store.MarkPending(changed)
			p.sleep(ctx, errorPause)
			continue
		}
		p.store.MarkSaved(changed)
	}
}
```

Lo difícil no es el bucle, sino las decisiones que lo rodean.

**Escribe diferencias, no documentos enteros.** Hay otros procesos que modifican los mismos registros: tareas programadas, el panel de administración. Si el persistor guardara el documento completo, borraría esos cambios. Al escribir solo los campos que modificó, conviven.

**Detecta los choques.** Antes de escribir comprueba si alguien más tocó el registro. Si es así, no pisa el cambio ajeno: según el caso, relee el dato y aplica encima lo suyo, o saca el registro de memoria para que el siguiente lote lo lea fresco.

**La memoria no crece para siempre.** Un registro entra cuando llega su primera actualización y sale tras un minuto sin recibir nada.

**Si la base de datos falla, el lote no falla.** Los cambios quedan pendientes y se reintentan.

### Los resultados

Medido con nuestro benchmark, con los registros ya en memoria:

| Lote                         | Antes  | Con persistor |
| ---------------------------- | ------ | ------------- |
| 50 registros × 5 elementos   | 44 ms  | **18 ms**     |
| 200 registros × 10 elementos | 267 ms | **168 ms**    |

Además, la base de datos recibe menos consultas y menos escrituras, porque lo que no cambió no se toca.

### Lo que cuesta

Nada de esto es gratis, y conviene decirlo:

- **La base de datos se entera un poco después**, normalmente entre decenas y cientos de milisegundos. Quien la lea en ese intervalo ve el estado anterior.
- **Un reinicio pierde lo que no se alcanzó a guardar.** Lo aceptamos porque las fuentes vuelven a enviar información. Si tu fuente solo envía cada cambio una vez, piénsalo muy bien.
- **Una sola réplica por partición.** Dos procesos con copias distintas del mismo registro serían un problema.
- **Más CPU en total.** En el peor caso medimos entre un 14 % y un 43 % más. El trabajo no desapareció, se movió fuera del camino que tenía prisa.
- **El primer lote de un registro que no está en memoria es más lento** que antes.

Si estás moviendo dinero de una cuenta a otra, no uses este patrón. Si procesas un flujo constante donde lo último que llega es lo que vale, puede encajarte muy bien.

---

## ¿Por qué no hacer las dos cosas a la vez?

En el artículo de BTAS escribí que la metodología no aplica cuando quieres cambiar la arquitectura de fondo. El persistor es justamente un cambio de arquitectura, y por eso fueron dos pasos separados:

1. **Port:** cambia el lenguaje y el comportamiento queda idéntico.
2. **Persistor:** cambia el diseño, con el lenguaje ya estable.

Lo interesante es que las pruebas del primer paso sirvieron de red para el segundo. De los 109 escenarios, solo 5 cambiaron, y por una decisión consciente que quedó escrita: un registro sin cambios ya no actualiza su fecha de modificación. También retiramos las pruebas que exigían que el lote fallara junto con la base de datos, porque eso era lo que queríamos dejar de hacer.

Después corrimos los mismos escenarios de dos formas: con la memoria vacía y con los registros ya cargados. Las expectativas eran las mismas en ambos casos.

Las pruebas que escribes para migrar no se tiran al terminar. Se convierten en la especificación del sistema nuevo.

---

## Lo que lo hizo posible: contexto

Hicimos este trabajo con IA, y hace un año escribí que [todo en la IA funciona con contexto](/david-portafolio/es/blogs/about_context_in_ia). Entonces hablaba de adjuntar archivos y aprovechar los reportes de tus herramientas. Aquí la idea es la misma, solo que a otra escala.

"Pásame este servicio a Go" habría dado un código que compila y que falla en cien detalles. Lo que marcó la diferencia fue lo que la IA tenía delante:

| Contexto                       | Qué respondió                                                  |
| ------------------------------ | -------------------------------------------------------------- |
| **El código original**         | Qué hace el sistema de verdad, no lo que dicen sus comentarios |
| **Las pruebas**                | Qué es correcto y cuándo se ha terminado                       |
| **Los esquemas de la base**    | Tipos, valores por defecto y reglas invisibles                 |
| **Las métricas en Grafana**    | Dónde está el problema realmente                               |
| **Los perfiles y benchmarks**  | Si un cambio mejoró algo o solo lo parecía                     |
| **Las decisiones por escrito** | Por qué algo es así, para no volver a discutirlo               |

### Las métricas también son contexto

En aquel artículo contaba cómo un reporte de Lighthouse convertía consejos genéricos en recomendaciones concretas. Las métricas de Grafana hicieron lo mismo aquí.

El proceso escribe una línea de JSON por lote con la duración de cada fase, y con eso armamos los paneles. "Va lento" no le sirve a nadie, ni a una persona ni a una IA. En cambio, "el 88 % del tiempo es cola, y del resto, el 83 % es base de datos" casi te dicta la solución. **El persistor salió de leer esas métricas.**

Hay otro ejemplo que me gusta más. El proceso se quedaba sin memoria cada cierto tiempo y el sospechoso evidente era el persistor, porque guarda cosas en memoria. Añadimos métricas de memoria y seguimos el rastro hasta otro sitio: una regla de mezcla que concatenaba listas en lugar de reemplazarlas. Cada lote agregaba una copia completa, y algunos documentos habían llegado a decenas de miles de elementos repetidos.

Con esa pista corregimos la causa. Y al reproducir cargas reales vimos cuánto pesaban todavía los objetos dinámicos heredados del port, así que pasamos los datos más voluminosos a structs compartidos. En esa carga, la CPU por lote bajó de 6,7 a 1,5 segundos y la memoria viva, de 1,3 GB a 0,34 GB.

Sin métricas, habríamos culpado al persistor.

---

## Lo que me llevo

1. **Mide antes de elegir la solución.** Teníamos un problema de CPU y otro de espera. Cambiar de lenguaje solo arreglaba el primero.
2. **Porta primero y rediseña después.** Si haces las dos cosas a la vez, no sabrás cuál rompió qué.
3. **Las pruebas son la especificación.** Sirvieron para portar, para optimizar y para cambiar la arquitectura.
4. **Replica los bugs y anótalos.** Corregirlos es otra tarea.
5. **Escribe lo que pierdes.** Una solución sin costos es una solución que todavía no has entendido.
6. **Invierte en contexto.** Pruebas, métricas y decisiones escritas ayudan a tu equipo hoy y a la IA con la que trabajes mañana.

BTAS puso el método y el contexto puso la información. La IA aceleró el trabajo, pero lo que nos permitió confiar en el resultado ya estaba ahí antes de escribir la primera línea de Go: un sistema bien probado y bien medido.

Si estás pensando en migrar algo crítico, no empieces por elegir el lenguaje. Empieza por preguntarte: **¿cómo sabría que el sistema nuevo hace lo mismo que el viejo?** Cuando puedas responder eso, lo demás se vuelve mucho más fácil.
