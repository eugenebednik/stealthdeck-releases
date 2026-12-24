---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Crear un estilo de los 80, paso a paso
order: 11
summary: Crea una máquina arcade de los 80, con letras de píxeles y botones que se iluminan, solo con clics.
translated-from: f9746ef372353703215ea58419e5d51027f19dee
---

En esta guía haces un tema como «Arcade 84»: botones gruesos en relieve que se iluminan en rosa, letras de píxeles, números de reloj LCD y una puesta de sol neón detrás de todo. Solo haces clic y escribes códigos de color. Se tarda unos 15 minutos.

**¿Tienes prisa?** El tema Arcade 84 terminado viene con StealthDeck. Haz clic en **Temas**, haz clic en **Arcade 84** y ponlo en tu teléfono ahora mismo. Para cambiarlo, haz clic en **Hacer una copia** y cambia la copia.

No necesitas nada más: la imagen de la puesta de sol neón también viene con StealthDeck.

## Parte 1: Empezar un tema nuevo

1. Haz clic en **Temas**, a la izquierda (en el panel, en **Menú**).
2. Haz clic en **Tema nuevo** y luego en **Empezar con Deep Space**. Aparece un tema llamado «Tema nuevo». Se ve como Deep Space.
3. Haz clic en el lápiz que hay junto al nombre «Tema nuevo».
4. Escribe `My Arcade` y pulsa Enter.

![La página Temas con el tema nuevo abierto](../images/themes-page.png)

## Parte 2: Colores

Busca **Colores**. Escribe cada código de la tabla en la casilla que está junto a su color.

| Color | Escribe esto |
|---|---|
| **Destacados** | `#FF3EA5` (rosa intenso) |
| **Lo que está activado** | `#3DF2A0` (menta neón) |
| **Lo que está desactivado** | `#FF7A93` (rojo rosado suave) |
| **Lo que está cambiando** | `#5CD3FF` (celeste neón) |
| **Valores a vigilar** | `#FFD23F` (amarillo sol) |
| **Problemas y peligro** | `#FF5A4E` (rojo) |
| **Texto** | `#FFF4E0` (blanco cálido) |
| **Nombres y unidades** | `#B8A6D9` (lila) |
| **Detrás de todo** | `#140A24` (morado noche) |

La vista previa ya tiene un aire más cálido.

## Parte 3: El fondo

1. Busca **Fondo**.
2. Haz clic en **Imagen**. Ves las imágenes que ya están en StealthDeck.
3. En **Imágenes en StealthDeck**, haz clic en `sunset-grid.png`. La puesta de sol neón aparece detrás de los mosaicos. (Para usar una imagen tuya, haz clic en **Desde este PC…**, o en **Desde este Mac…** en un Mac, y elígela.)
4. Haz clic en **Llenar la pantalla**.
5. Mueve **Oscurecer** hasta 30. La puesta de sol se oscurece un poco, para que las palabras sigan leyéndose bien.

## Parte 4: Fuentes

1. Busca **Fuentes**.
2. Junto a **Palabras**, elige **Press Start 2P**. Las letras se convierten en píxeles cuadrados.
3. Junto a **Números**, elige **DSEG7**. Los valores parecen un reloj LCD.
4. Activa **Escribir los nombres en MAYÚSCULAS**.

## Parte 5: Mosaicos gruesos

Aquí es donde desaparece el vidrio. Busca **Mosaicos** y configura:

1. **Superficie**: haz clic en **Sólida**. Los mosaicos dejan de ser transparentes.
2. **Color**: escribe `#2A1E3F` (morado oscuro).
3. **Esquinas**: 4. Casi cuadradas, como un botón de arcade de verdad.
4. **Borde**: 2.
5. **Color del borde**: escribe `#000000` (negro).
6. **Relieve**: 6. Los mosaicos sobresalen ahora como botones de verdad, con la luz desde arriba a la izquierda.
7. **Sombra**: 0.
8. **Luz de estado**: haz clic en **Todo el mosaico**. Un botón activado se iluminará por completo.
9. **Al pulsar**: haz clic en **Se hunde**. Una pulsación hunde el botón.
10. **Tamaño del texto**: elige pequeño. Las letras de píxeles son anchas.

## Parte 6: Botones que se iluminan

Busca **Botones**. Tiene pestañas para cada estado.

1. Haz clic en la pestaña **Activado**.
2. **Color**: escribe `#FF3EA5` (rosa intenso).
3. **Color del texto**: escribe `#140A24` (morado noche), para que las palabras se lean bien sobre el rosa.
4. **Brillo**: 18. Un botón activado brilla ahora como un letrero de neón.
5. Haz clic en la pestaña **En curso**.
6. **Color**: escribe `#5CD3FF` (celeste neón).
7. **Color del texto**: escribe `#140A24`.

![La parte Botones del editor de temas, con la pestaña Activado abierta](../images/theme-editor-buttons.png)

## Parte 7: Valores

Los valores son los mosaicos que no puedes pulsar, como la velocidad. Haz que parezcan una pantalla en lugar de un botón. Busca **Valores** y configura:

1. **Superficie**: haz clic en **Contorno**. Solo se dibuja el borde del mosaico, sobre un cristal oscuro que deja ver la puesta de sol.
2. **Relieve**: 0.
3. **Color del borde**: escribe `#B8A6D9` (lila).

## Parte 8: Un gran botón rojo (si te apetece)

Un estilo es un aspecto con nombre que puedes darle a botones concretos.

1. Haz clic en **Más: estilos con nombre**.
2. Haz clic en **Añadir un estilo**, escribe `big-red` y pulsa Enter.
3. **Color**: escribe `#C8102E` (rojo).
4. **Esquinas**: 40. El botón se vuelve redondo.
5. Haz clic en la pestaña **Activado** y pon **Color** en `#FF2A44` (rojo vivo).

## Parte 9: Personalizar el botón del tren de aterrizaje

1. Haz clic en **Diseños**, a la izquierda (en el panel: **A medida**, **Añadir o quitar mosaicos** y luego **Todos los diseños**).
2. Haz clic en el diseño **Flight** y luego en **Hacer una copia**.
3. Haz clic en el botón del tren de aterrizaje. Se abre el panel **Personalizar este botón**.
4. En **Palabras**, escribe `DOWN` en **Activado**, `UP` en **Desactivado** y `WAIT` en **En curso**.
5. En **Icono**, haz clic en **Elegir icono** y luego en el tren de aterrizaje.
6. En **Segundo valor**, elige la altitud de radar. El botón muestra ahora también a qué altura estás sobre el suelo.
7. En **Estilo**, elige `big-red`.

## Parte 10: Ponerlo en tu teléfono

1. Haz clic en **Dispositivos**, a la izquierda (en el panel, en **Menú**).
2. Haz clic en tu teléfono.
3. En **Tema**, haz clic en **My Arcade**.
4. En la misma página, añade tu copia del diseño Flight a los diseños del teléfono. En el teléfono, elige **A medida** arriba: ahora parece una consola arcade de los 80.

## Qué has hecho

Tu tema es ahora igual que el ejemplo Arcade 84. Si tienes curiosidad, este es el tema como texto: todo lo que hiciste con clics, por escrito. Nunca hace falta que lo escribas.

```json
{
  "stealthdeck": "theme",
  "name": "My Arcade",
  "colours": {
    "accent": "#FF3EA5", "on": "#3DF2A0", "off": "#FF7A93", "moving": "#5CD3FF",
    "caution": "#FFD23F", "warning": "#FF5A4E", "text": "#FFF4E0", "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset-grid.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid", "colour": "#2A1E3F", "corners": 4, "edge": 2, "edgeColour": "#000000",
    "raised": 6, "shadow": 0, "light": "fill", "press": "sink", "textSize": "small"
  },
  "buttons": {
    "on": { "colour": "#FF3EA5", "textColour": "#140A24", "glow": 18 },
    "moving": { "colour": "#5CD3FF", "textColour": "#140A24" }
  },
  "readings": { "raised": 0, "surface": "outline", "edgeColour": "#B8A6D9" },
  "styles": {
    "big-red": { "colour": "#C8102E", "on": { "colour": "#FF2A44" }, "corners": 40 }
  }
}
```

Para saber qué significa cada línea, consulta [Escribir un tema a mano](write-a-theme-by-hand.md).

## Más estilos que probar

Con los mismos pasos salen aspectos muy distintos. Entre los ejemplos de StealthDeck están:

- **Green Screen**: una vieja terminal de ordenador. Letras VT323, verde fósforo sobre negro, mosaicos que son solo un contorno y finas líneas de barrido detrás.
- **Hangar Switch**: maquinaria militar robusta. Letras Big Shoulders Stencil, oliva y ámbar, interruptores en relieve con una barra de luz.
- **Flat Night**: plano y tranquilo. Tarjetas sencillas sobre un solo color oscuro, sin vidrio ni imagen.

## Si algo va mal

- **Mi cambio no está en My Arcade.** Abriste un tema que viene con StealthDeck, así que tu cambio fue a una copia de ese tema. Haz clic en **Temas** y luego en **My Arcade** en la lista.
- **Los números muestran formas raras.** DSEG7 es solo para **Números**. Comprueba que en **Palabras** está Press Start 2P.
- **Las palabras salen cortadas.** Pon **Tamaño del texto**, en **Mosaicos**, en pequeño, o usa palabras más cortas para tus botones.
- **Los botones no se iluminan al activarse.** Comprueba que **Luz de estado**, en **Mosaicos**, está en **Todo el mosaico**.
- **La puesta de sol se ve poco, o cuesta leer las palabras.** Mueve **Oscurecer**: hacia la izquierda se ve más la puesta de sol, hacia la derecha se leen mejor las palabras.
- **El botón del tren de aterrizaje no es redondo ni rojo.** Comprueba que el teléfono usa **My Arcade** y que el **Estilo** del botón es `big-red`.
