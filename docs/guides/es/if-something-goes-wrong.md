---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Si algo va mal
order: 3
summary: Qué hacer cuando StealthDeck no muestra valores, cuando un botón no hace nada o cuando un mensaje dice que algo va mal.
translated-from: 53f4bf16e4f068b8dc0b1fc29f002d5072d02edd
---

Busca abajo lo que ves y qué hacer. Los problemas más frecuentes están al principio.

## StealthDeck no muestra nada del juego

- **Una barra en la parte superior dice que algo va mal.** Indica lo único que hay que hacer y desaparece sola en cuanto funciona. Tus teléfonos y tabletas muestran la misma barra. Consulta [Preparar el juego](set-up-the-game.md).
- **Dice «Conectado», pero no aparecen valores.** Entra en el mundo del juego y siéntate en tu nave: entonces verás tus valores. En el menú del juego y en sus pantallas de carga todavía no hay nada que mostrar.
- **Funcionaba hasta que se actualizó el juego.** Puede que esta versión de StealthDeck no pueda leer la versión nueva del juego. Busca una versión nueva de StealthDeck: en **Ajustes**, haz clic en **Buscar actualizaciones**. Si aún no hay ninguna, vuelve a mirar dentro de unos días.
- **Mis propios mosaicos no están.** Están en **A medida**. Elígelo en la parte superior del panel, o de la app en tu teléfono o tableta.

## Un botón no hace nada

- **En el panel de tu ordenador.** Al principio sus botones están desactivados. Haz clic en **Activar los botones**, en la parte superior del panel. Consulta [El panel en tu ordenador](the-deck.md).
- **En un teléfono o una tableta, los botones muestran un pequeño candado.** Toca uno y te dirá por qué. En un teléfono o una tableta nuevos, los botones están desactivados al principio. En StealthDeck, en tu ordenador, abre **Dispositivos**, haz clic en el teléfono o la tableta y activa **Accionar controles del juego**. Si se conecta directamente con el juego, el interruptor está en los ajustes de la propia app: consulta [Conecta tu teléfono directamente con el juego](connect-without-the-pc.md).
- **Los botones están activados, pero en el juego no pasa nada.** En Star Citizen, abre Options › Comms, FOIP, VR & Head Tracking y pon Game Telemetry Actions en Yes. Hasta que funcione una pulsación, Ajustes › Comprobaciones de configuración dice «Aún sin confirmar» en los botones, y los ajustes del propio teléfono también.
- **El botón dice MANTENER.** Mantenlo pulsado un segundo y medio. Una pulsación corta no hace nada ahí, a propósito.

## Mensajes sobre un archivo de tema

Aparecen cuando añades un tema con **Tema nuevo** › **Añadir desde un archivo** o **Pegar un tema**. Cada uno nombra primero el tema y luego el lugar del archivo. Las flechas `→` muestran el camino hasta ese lugar: por ejemplo, `buttons → on → glow` significa «dentro de buttons, dentro de on, el valor glow».

### Un número es demasiado grande o demasiado pequeño

`En «Arcade 84», buttons → on → glow: 60. Puede ser de 0 a 40.`

**Qué significa:** el número está fuera de lo que StealthDeck puede dibujar. **Qué hacer:** cámbialo por un número dentro del margen que da el mensaje. Los números son enteros, sin comillas.

| Ajuste | Desde | Hasta |
|---|---|---|
| `corners` | 0 (cuadrado) | 40 (redondo del todo) |
| `edge` | 0 | 8 |
| `raised` | 0 (plano) | 10 |
| `shadow` | 0 | 40 |
| `glow` | 0 | 40 |
| `darken` | 0 | 90 |
| `blur` | 0 | 40 |

### Un color que StealthDeck no conoce

`En «Arcade 84», colours → accent: "neon pink". StealthDeck no conoce este color. Escríbelo como #FF3EA5.`

**Qué significa:** los colores se escriben con un código, o con uno de los nombres de color de la web. **Qué hacer:** escribe un `#` y seis números o letras de la A a la F, como `#FF3EA5`. También sirven nombres de color en inglés, como `"hotpink"` o `"black"`. Consulta [Cambiar los colores](change-the-colours.md).

### Una dirección web

`En «Arcade 84», background → file: "https://…". StealthDeck nunca descarga nada: pon la imagen en la carpeta del tema y escribe su nombre, como "pictures/sunset.png".`

**Qué significa:** un tema nunca hace que StealthDeck traiga nada de internet, así que una dirección web no puede funcionar. **Qué hacer:** descarga tú la imagen (si puedes usarla), ponla en la carpeta `pictures` del tema y escribe su nombre: `"pictures/sunset.png"`. Un nombre tampoco puede empezar por `/` ni por `C:`, ni contener `..`.

### Una imagen que aún no está

`Aún falta pictures/sunset-grid.png. Sin él, el tema muestra en su lugar el campo de estrellas o el vidrio de StealthDeck.`

**Qué significa:** el tema nombra una imagen, pero la imagen no venía con él. Es normal en un tema pegado desde un chat de IA. **Qué hacer:** elige la imagen cuando StealthDeck te la pida. Si no la tienes, pídesela a quien hizo el tema, o elige una imagen tuya.

### Una palabra que StealthDeck no conoce

**Qué significa:** el archivo tiene un ajuste que no forma parte de un tema, a menudo una falta de ortografía. StealthDeck dice qué palabra es. **Qué hacer:** compara cómo se escribe con [El archivo de tema, al completo](../../themes.md). Lo más habitual: escribe `colours` y `colour`, no `colors` ni `color`. El propio StealthDeck te da esa pista.

### StealthDeck no puede leer el archivo

**Qué significa:** el texto no está escrito como debe estarlo un tema: a menudo falta o sobra una coma, o falta una comilla o una llave. **Qué hacer:** mira cerca del lugar que nombra StealthDeck. Pon una `,` entre dos ajustes, pero no después del último de un grupo. Usa comillas rectas `"`. Consulta [Escribir un tema a mano](write-a-theme-by-hand.md).

### StealthDeck no encontró ningún tema en el texto pegado

**Qué significa:** en el texto pegado no hay ningún tema. **Qué hacer:** copia otra vez la respuesta entera del chat de IA, incluido el recuadro de código. Consulta [Crear un tema con un chat de IA](make-a-theme-with-an-ai-chat.md).

## Imágenes, vídeos y fuentes

| Problema | Qué hacer |
|---|---|
| StealthDeck dice que no puede leer una foto de iPhone (HEIC). | Guarda antes la foto como JPEG. Consulta «Fotos de un iPhone (HEIC)» en [Usar tu propia imagen o vídeo como fondo](background-picture-or-video.md). |
| La imagen es demasiado grande. | Usa una de 40 MB y 8192 × 8192 puntos como mucho. |
| El vídeo es demasiado grande o demasiado largo. | Usa un vídeo MP4 de 100 MB y 60 segundos como mucho. |
| No se acepta el vídeo. | Tiene que ser MP4 (H.264 o HEVC). Muchas aplicaciones de vídeo pueden guardar en MP4. |
| No se acepta la fuente. | Tiene que ser un archivo `.ttf` u `.otf` de 30 MB como mucho. Los archivos `.woff` no sirven. |
| StealthDeck no elimina una imagen, un vídeo o una fuente. | Todavía lo usa un tema o un diseño; StealthDeck dice cuál. Elige antes otra cosa ahí y luego elimínalo. |
| Los números muestran formas raras. | DSEG7 solo tiene dígitos. Úsala para **Números**, no para **Palabras**. |

## Límites

StealthDeck mantiene las cosas en tamaños que un teléfono puede mostrar bien.

| Qué | Límite |
|---|---|
| El nombre de un tema o de un diseño | de 1 a 40 caracteres |
| Quién hizo un tema (`author`) | hasta 60 caracteres |
| La frase de un tema sobre sí mismo (`about`) | hasta 200 caracteres |
| El nombre propio de un botón | hasta 24 caracteres |
| Las palabras propias de un botón (Activado, Desactivado, En curso) | hasta 12 caracteres cada una |
| Estilos con nombre en un tema | hasta 32; un nombre tiene de 1 a 24 letras minúsculas, dígitos y `-` |
| Mosaicos en un diseño | hasta 48 |
| Diseños (pestañas) en un teléfono | de 1 a 5 |
| Diseños (pestañas) en una tableta | de 1 a 6 |
| Teléfonos y tabletas emparejados con un ordenador | hasta 8. Para emparejar otro, quita uno en Dispositivos. |
| Un archivo `.stealthdeck` | hasta 16 temas, 16 diseños, 100 imágenes, vídeos y fuentes, y 200 MB en total |

## Cuando cierras la ventana

En Windows, y en Linux si StealthDeck tiene un icono junto al reloj, sigue abierto para tus teléfonos y tabletas después de que cierres su ventana. Para salir, haz clic derecho en ese icono (en Windows puede estar detrás de la flechita que hay allí) y elige **Salir de StealthDeck**.

En un Mac también sigue abierto. Para volver a ver la ventana, haz clic en StealthDeck en el Dock. Para salir, haz clic en su icono de la barra de menús, en la parte superior de la pantalla, y elige **Salir de StealthDeck**.

En Linux sin ese icono, StealthDeck pregunta cada vez que cierras la ventana: **Seguir funcionando** o **Salir**. Para volver a ver la ventana si sigue funcionando, inicia StealthDeck otra vez.

## En el editor de temas

- **Mi cambio fue a una copia.** El tema viene con StealthDeck, así que se queda como está. Tu cambio está en tu propia copia, que StealthDeck abrió.
- **StealthDeck dice que «activado» y «cambiando» se parecen demasiado.** Elige para lo que cambia un color más distinto del color de lo activado.
- **Cuesta leer las palabras.** Haz las palabras más claras sobre una pantalla oscura, o más oscuras sobre una clara. Si hay una imagen detrás, mueve **Oscurecer** hacia la derecha.
- **Un tema que añadí se llama «Arcade 84 2».** Ya había un tema con ese nombre. No se reemplazó nada. Cambia el nombre de uno de ellos, o elimina el que no quieras.
- **Un tema no queda como quieres.** Vuelve a empezar desde un tema que funcione. Haz clic en un tema que venga con StealthDeck, haz clic en **Hacer una copia** y cambia una sola cosa cada vez. Así ves enseguida qué cambio causa el problema.

## En la página Diseños

- **Un botón tiene un aviso.** Envía algo distinto de lo que muestra. Si no era tu intención, abre **Personalizar este botón** y pon **Qué envía** en **Acción propia**.

## En el teléfono

Esta parte es para un teléfono o una tableta emparejados con StealthDeck en tu ordenador. Si el tuyo se conecta directamente con el juego, consulta [Conecta tu teléfono directamente con el juego](connect-without-the-pc.md).

- **El teléfono sigue mostrando el aspecto antiguo.** Abre **Dispositivos**, haz clic en el teléfono y mira su **Tema**. Comprueba que el teléfono está conectado.
- **El fondo no se mueve.** En StealthDeck, en tu ordenador, abre **Temas**, haz clic en el tema que usa el teléfono y activa **Fondo en movimiento** en **Fondo**. Si el tema viene con StealthDeck, el cambio va a tu propia copia: abre **Dispositivos**, haz clic en el teléfono y elige la copia como **Tema**. Un teléfono configurado para reducir el movimiento deja el fondo quieto.
- **La batería se gasta rápido.** Desactiva **Fondo en movimiento** en el mismo sitio.
- **Un botón muestra un pequeño candado o no hace nada.** Consulta «Un botón no hace nada» al principio de esta página.
- **La app habla otro idioma que no es el que quiero.** Habla el idioma de StealthDeck en tu ordenador. Para elegir otro solo en este teléfono, toca el menú, arriba a la izquierda. Abre los ajustes. Ahí, toca **Cambiar el idioma** en **Idioma**.
- **No se ve el estilo de un botón.** El tema del teléfono no tiene ningún estilo con ese nombre. El botón se ve entonces como los demás.
- **El teléfono no puede conectarse de ninguna manera.** Consulta [Si el teléfono no puede conectarse](phone-cannot-connect.md).

## Avisos por voz

- **No oigo nada.** Consulta «¿No oyes nada?» en [Avisos por voz](voice-warnings.md).
- **Habla en otro idioma.** Los estilos F/A-18 y F-16 hablan siempre en inglés: elige otro en **Cómo habla**. Los demás hablan el idioma que elegiste para StealthDeck.
- **Oigo cada aviso dos veces.** Tu ordenador y un teléfono hablan a la vez. Desactívalo en uno de los dos, en **Ajustes › Avisos por voz** de ese dispositivo.

## El archivo de problemas

Cuando algo falla dentro de StealthDeck, lo anota en una línea de un pequeño archivo de texto, `stealthdeck-problems.txt`. Para ver el archivo, abre esta página en StealthDeck, en **Ayuda**, y haz clic al final en **Mostrar el archivo de problemas**. Se abre la carpeta que contiene el archivo.

- **Qué dice.** Cuándo falló algo y en qué parte de StealthDeck. No entra nada del juego, nada que hayas escrito, ni la frase de acceso, ni nombres, ni direcciones.
- **Quién lo ve.** Solo tú. El archivo se queda en tu ordenador y StealthDeck nunca lo envía. Si alguien te ayuda con un problema, puedes enseñárselo si quieres.
- **Cuánto ocupa.** Siempre es pequeño: las líneas más antiguas se borran solas. También puedes borrar el archivo cuando quieras.
