---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Personalizar un botón
order: 8
summary: Dale a un botón su propio nombre, palabras, icono y colores, un segundo valor, y elige qué envía.
translated-from: 20af81502884d03df8f7297d5c6a49baf311fac8
---

Cada botón de tus propios mosaicos, en **A medida**, puede tener su propio aspecto. El botón del tren de aterrizaje puede decir DOWN y UP, mostrar un pequeño dibujo del tren, brillar en rojo y mostrar también tu altura sobre el suelo.

El aspecto de un botón pertenece a un **diseño**, no a un tema. Por eso los botones se personalizan en la página Diseños.

## Abrir el aspecto de un botón

1. Haz clic en **Diseños**, a la izquierda (en el panel: **A medida**, **Añadir o quitar mosaicos** y luego **Todos los diseños**).
2. Haz clic en un diseño. Si viene con StealthDeck, tu primer cambio va a tu propia copia, y StealthDeck abre la copia.
3. Haz clic en el botón que quieras personalizar, en la pantalla del centro de la página. Se abre un panel llamado **Personalizar este botón**.

![El panel Personalizar este botón, con el botón del tren de aterrizaje elegido](../images/design-this-button.png)

## Qué puedes cambiar

Cambia solo lo que quieras. Todo lo que no toques se queda como estaba.

### Nombre

**Nombre** es el nombre propio del botón, como «Tren». Puede tener hasta 24 letras. Déjalo vacío para usar el nombre de StealthDeck.

### Palabras

**Palabras** es lo que dice el botón en cada estado:

- **Activado**, como DOWN para el tren de aterrizaje.
- **Desactivado**, como UP.
- **En curso**, mientras cambia, como WAIT.

Cada palabra puede tener hasta 12 letras. Deja una vacía para conservar la palabra propia de StealthDeck.

### Icono

Un icono es una imagen pequeña en el botón.

- Haz clic en **Elegir icono** y luego en uno de los iconos de StealthDeck, como el tren de aterrizaje.
- O haz clic en **Usar mi propia imagen…** y elige una imagen pequeña tuya. Lo que mejor queda es una forma sencilla sobre un fondo transparente, por ejemplo un archivo PNG o SVG.

### Segundo valor

**Segundo valor** añade al botón un segundo valor, más pequeño. Por ejemplo, el botón del tren de aterrizaje también puede mostrar tu altitud de radar: a qué altura estás sobre el suelo. Haz clic ahí y elige un valor de la lista.

### Estilo

**Estilo** le da al botón un aspecto con nombre del tema del teléfono, como el botón redondo «big-red» del tema Arcade 84. Si el tema del teléfono no tiene ningún estilo con ese nombre, el botón se ve simplemente como los demás.

### Colores propios

**Colores propios** le da a ese botón colores solo para él, por ejemplo amarillo cuando las luces están encendidas. Estos colores mandan sobre los del tema.

### Colores por nivel

En un valor que es un número, como la velocidad, el combustible o el casco, **Colores por nivel** dice cuándo el mosaico se pone ámbar y cuándo rojo. Escribe los niveles en la unidad del propio valor, como m/s o %:

- **Muy bajo**: ámbar con un número o menos, rojo con otro más bajo o menos. Para el combustible o el casco.
- **Muy alto**: ámbar con un número o más, rojo con otro más alto o más. Para la velocidad o la temperatura.

Deja una casilla vacía para no poner ningún nivel ahí. El mosaico también dice **BAJO** o **ALTO** junto a su nombre, para que lo sepas sin fijarte en el color.

Algunos valores ya traen niveles: los de CIG para el combustible, la salud y el oxígeno, y los de StealthDeck para el casco y los escudos. Las casillas los muestran. Cámbialos para ese mosaico, o haz clic en **Usar los niveles de StealthDeck** para volver atrás. La velocidad y la altitud no tienen: se quedan en blanco hasta que escribes alguno, porque las naves son demasiado distintas para que un número valga para todas.

StealthDeck comprueba cada casilla mientras escribes. Te avisa si algo no es un número, o si el rojo llegaría antes que el ámbar.

### Qué envía

**Qué envía** es lo que pasa en el juego cuando pulsas el botón.

- **Acción propia** es lo habitual. El botón hace lo que muestra: el del tren de aterrizaje mueve el tren de aterrizaje.
- También puedes elegir en la lista cualquier otra acción del juego, por su nombre. Funciona incluso con acciones que no tienen ningún valor en StealthDeck.
- **Nada (solo muestra)** hace que el botón muestre su valor sin enviar nada.

La lista de acciones viene del juego. Si está vacía, inicia Star Citizen y deja que StealthDeck se conecte a él.

## Tus botones son seguros

- **Una pulsación envía una acción, una sola vez.** StealthDeck nunca pulsa nada por sí solo: ni cada cierto tiempo, ni porque cambie un valor.
- **Los botones están desactivados hasta que tú los activas.** Cada teléfono o tableta nuevo solo puede mostrar valores. Para que pueda pulsar botones, haz clic en **Dispositivos**, haz clic en el teléfono y activa **Accionar controles del juego**.
- **El juego también tiene que permitirlo.** En Star Citizen, abre Options › Comms, FOIP, VR & Head Tracking y pon Game Telemetry Actions en Yes.
- **StealthDeck te avisa cuando un botón envía algo distinto de lo que muestra.** Por ejemplo: «Muestra Tren de aterrizaje, envía Luces exteriores». Lo ves en el botón dentro del editor, y antes de añadir un diseño desde un archivo. Si era lo que querías, está bien. Si no, vuelve a poner **Qué envía** en **Acción propia**.
- **Un tema nunca puede cambiar lo que envía un botón.** Solo puedes tú, aquí.
- **Para los botones que no quieres pulsar por error,** activa **Mantener para enviar**. Así el teléfono envía la acción solo después de que mantengas pulsado el botón un segundo y medio. En un botón nuevo que te eyecta, abandona la nave en una emergencia, la hace explotar o suelta su carga, está activado desde el principio.

## Si algo va mal

- **Mi cambio fue a una copia.** El diseño viene con StealthDeck, así que se queda como está. Tu cambio está en tu propia copia, que StealthDeck abrió.
- **Mis palabras salen cortadas.** Usa palabras más cortas, o haz que el mosaico ocupe dos columnas.
- **El botón muestra un pequeño candado en mi teléfono y no hace nada.** Los botones están desactivados para ese teléfono. Haz clic en **Dispositivos**, haz clic en el teléfono y activa **Accionar controles del juego**.
- **Pulso, pero en el juego no pasa nada.** Mira el ajuste del juego: Options › Comms, FOIP, VR & Head Tracking › Game Telemetry Actions: Yes.
- **No se ve el estilo.** El tema del teléfono no tiene ningún estilo con ese nombre. Elige otro tema para el teléfono, o añade el estilo a su tema.
- **La lista de «Qué envía» está vacía.** StealthDeck no está conectado al juego. Inicia Star Citizen y espera un momento.
- **Un botón muestra un aviso.** Envía algo distinto de lo que muestra. Pon **Qué envía** en **Acción propia** si no era lo que querías.
