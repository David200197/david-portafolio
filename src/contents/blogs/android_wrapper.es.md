---
title: 'Jugar en el móvil un port que no era para móvil: mi adaptador Android con ayuda de la IA'
createAt: '2026-12-28'
updateAt: '2026-12-28'
author: 'David Alfonso Pereira'
authorPhoto: '/david-portafolio/profile.webp'
authorPhotoAlt: 'David Alfonso'
tags: ['programación', 'android', 'inteligencia artificial']
description: 'Cómo construí un adaptador Android para un port web hecho por un fan, qué retos encontré y por qué el contexto lo fue todo al trabajar con IA'
image: '/david-portafolio/blogs/android_wrapper.webp'
---

# Jugar en el móvil un port que no era para móvil: mi adaptador Android con ayuda de la IA

<img src='/david-portafolio/blogs/android_wrapper.webp' alt="Adaptador Android para ffta2.dev" class="img-blog" />

Recientemente encontré un proyecto increíble, pero al abrirlo en el teléfono me di cuenta de que solo funciona en PC.

Este proyecto es [ffta2.dev](https://ffta2.dev), un port web de _Final Fantasy Tactics A2_ hecho por un fan, **floodvalve**. El juego corre en el navegador y tiene hasta multijugador, pero no tenía soporte para móviles: al entrar desde el teléfono, el sitio te recibía con un _"Play on a PC"_.

Así que me propuse construir un [adaptador para Android](https://github.com/David200197/ffta2-android-wrapper) hecho en Kotlin. Quiero dejar algo claro desde el principio: **todo el mérito del port es de floodvalve**. Lo mío es solo el puente para jugarlo desde el móvil.

## ¿Qué es Final Fantasy Tactics A2 y qué es el port?

Antes de hablar del adaptador conviene aclarar las dos piezas que estoy juntando, porque no son lo mismo.

El juego original. Final Fantasy Tactics A2: Grimoire of the Rift es un RPG táctico por turnos de Square Enix lanzado en 2007 para Nintendo DS. Pertenece a la saga Ivalice Alliance y es la continuación de Final Fantasy Tactics Advance (GBA). La premisa: Luso Clemens, un chico normal, acaba atrapado dentro de un libro mágico en el mundo de Ivalice, y para volver a casa tiene que completar el grimorio. La jugabilidad es la clásica del género: combates por turnos sobre una rejilla, con clases, oficios, razas (Hume, Moogle, Nu Mou, Viera, Bangaa, Seeq, Gria…) y una gestión de clan con misiones que se van desbloqueando. Es un juego largo, con mucha personalización y una curva que premia planificar más que reaccionar.

El port. ffta2.dev es un port web hecho por el fan floodvalve que lleva ese juego al navegador. No es un emulador: es una reimplementación que corre en el navegador y que, además, añade algo que el original no tenía: multijugador. El problema es que está pensado para escritorio. Al abrirlo desde el móvil, el sitio te responde con un "Play on a PC" y ahí se acaba la experiencia. Eso es exactamente lo que mi adaptador viene a resolver: no reescribir el juego, sino hacer que el port se comporte como si estuvieras en un PC aunque estés en un teléfono.

En resumen: el original es un RPG táctico de DS de 2007; el port es una versión web con multijugador que solo funciona en escritorio; y lo que yo construí es el puente para jugarlo en Android sin tocar el trabajo de floodvalve.

## ¿Qué hace el adaptador?

En el fondo, la idea es sencilla: un `WebView` que carga el sitio real e inyecta un parche **antes** de que arranque el juego. Como sigue siendo el sitio original, el login y el multijugador funcionan sin trucos.

Encima de eso, la app añade:

- **La versión de escritorio en el móvil**, escalada a la pantalla.
- **Un botón flotante** con un menú de accesos rápidos (ESC, ALT, TAB, clic derecho y más) y un mando virtual con cruceta y teclado numérico.
- **Un teclado propio** dentro del juego, para que el de Android no descuadre la pantalla.
- **Gestos táctiles** que el juego no contemplaba, como arrastrar personajes o hacer zoom con dos dedos.
- **Un Booster Mode** que silencia notificaciones y muestra el estado del dispositivo.

Para usarla necesitas tu propia ROM legal del juego: la app no la incluye.

## Todo empieza por el contexto

En otro artículo hablé de que [todo en la IA funciona con contexto](/david-portafolio/es/blogs/about_context_in_ia). Este proyecto fue la prueba de fuego.

El problema era evidente: el juego no es mío. No tenía el repositorio, ni documentación, ni a quién preguntarle cómo funcionaba por dentro. Y si le preguntas a una IA _"¿por qué mi juego va lento en el móvil?"_, te responderá con una lista genérica de consejos.

La solución fue **fabricar el contexto** con scripts:

- **Una foto del juego en vivo.** El comando `shot-html` guarda el HTML, el CSS y el JavaScript de lo que hay en pantalla, y genera un `context.md` listo para pasárselo a la IA.
- **El front completo.** `fetch_front.py` descarga todos los archivos públicos del sitio siguiendo sus referencias, para poder estudiar cómo está armado.
- **Datos en lugar de sensaciones.** `metrics.js` se inyecta en la página y registra FPS, tirones, memoria y canvas mientras juego.

Con eso, la conversación cambió por completo. Ya no era _"va lento"_, sino _"la memoria gráfica sube durante el combate, aquí están las mediciones y aquí el código"_. A la primera pregunta solo se puede responder adivinando; la segunda se puede investigar.

## Los retos

### Convencer al juego de que estaba en un PC

No bastaba con engañar al JavaScript. El CSS seguía sabiendo que la pantalla era táctil y aplicaba su propio diseño, así que también hubo que reescribir esas reglas.

### El rendimiento

El juego dibujaba a la densidad real de la pantalla: lienzos enormes, muchos más píxeles de los necesarios para un juego de pixel art. Limitar esa resolución fue clave, aunque algunos canvas se escapaban del límite porque obtenían el tamaño por otra vía.

También apareció un problema de memoria gráfica que me obligó a añadir un arreglo propio con un nombre poco amigable: `READ_FREQUENTLY_2D`. Más tarde el bug se corrigió en el juego original y pude desactivarlo (`READ_FREQUENTLY_2D: false`). Borrar o apagar un parche que ya no hace falta también es parte del trabajo.

### Los dedos no son un ratón

Arrastrar un personaje hacía que el navegador interpretara el gesto como _scroll_ y lo soltara. El zoom con dos dedos se cortaba a los pocos píxeles. Cosas que con un ratón simplemente no existen.

### El clic derecho

Mi primera idea fue tocar con dos dedos. Sonaba natural, pero en la práctica no funcionaba bien. La reemplacé por un botón **RClick**: lo pulsas, se cierra el menú y tu siguiente toque es un clic derecho. Menos elegante sobre el papel, mucho mejor en la mano.

## Moraleja

La IA me ayudó muchísimo, pero no hizo magia. **La calidad de sus respuestas dependía de la calidad de lo que yo le daba.** El tiempo invertido en escribir scripts para extraer información no fue un desvío del proyecto: fue lo que lo hizo posible.

Y una segunda lección: que algo compile, o que suene bien, no significa que funcione. El gesto de los dos dedos parecía una buena idea hasta que hubo que usarlo. La última palabra la tiene siempre la prueba en el dispositivo real.

Así que, la próxima vez que la IA te dé una respuesta genérica, antes de cambiar de modelo pregúntate: **¿qué sabe de tu problema?** Probablemente mucho menos de lo que crees.
