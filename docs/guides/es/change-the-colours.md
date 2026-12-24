---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Cambiar los colores
order: 4
summary: Elige tus propios colores para los botones activados, para las palabras y para la pantalla de detrás.
translated-from: ece5cb6e599dcd94bbdfb96649e153beef6d2898
---

Un tema tiene nueve colores. Cada uno tiene su tarea, como «los botones activados» o «las palabras». Esta guía te enseña a cambiarlos.

Un tema cambia tus propios mosaicos: elige **A medida** en la parte superior del panel, o de la app, para verlos. El Panel de vidrio y los MFD conservan su propio aspecto.

## Cambiar un color

1. Haz clic en **Temas**, a la izquierda (en el panel, en **Menú**).
2. Haz clic en tu tema en la lista. Si dice **Viene con StealthDeck**, tu primer cambio va a tu propia copia, y StealthDeck abre la copia.
3. Busca **Colores**. Es la primera parte del editor de temas. Ves los nueve colores. Cada uno dice para qué sirve.
4. Haz clic en el color que quieras cambiar. Se abre un selector de color.
5. Elige un color nuevo. O, sin el selector, escribe un código de color como `#FF3EA5` en la casilla que está junto al color. La vista previa del teléfono en la página cambia al momento.
6. Cambia cualquier otro color de la misma manera. StealthDeck guarda cada cambio según lo haces.

![La parte Colores del editor de temas, con nueve colores y para qué sirve cada uno](../images/theme-editor-colours.png)

## Los nueve colores

| En StealthDeck | Qué colorea | En un archivo de tema | En Deep Space |
|---|---|---|---|
| **Destacados** | La pestaña elegida, el holograma y la barra de un valor sin niveles | `accent` | `#62E3FF` cian |
| **Lo que está activado** | Los botones activados, y los valores dentro de sus niveles (sobre metal tienen el color **Texto**) | `on` | `#5BD98F` verde |
| **Lo que está desactivado** | La palabra y la luz de algo que está desactivado | `off` | `#EE7480` rojo suave |
| **Lo que está cambiando** | Algo en curso, como el tren de aterrizaje bajando o el viaje cuántico | `moving` | `#7CC4FF` azul claro |
| **Valores a vigilar** | Un valor que pasó su nivel de aviso, como el combustible por debajo de la mitad | `caution` | `#FFC15A` ámbar |
| **Problemas y peligro** | Un valor que pasó su nivel de peligro, y problemas como «sin conexión» | `warning` | `#FF5C6C` rojo |
| **Texto** | Las palabras principales, y los valores sin niveles | `text` | `#EEF3FF` blanco |
| **Nombres y unidades** | Nombres de mosaicos, unidades y textos de ayuda | `dim` | `#9AA6C0` gris azulado |
| **Detrás de todo** | El color que hay detrás de todo | `ground` | `#03050C` casi negro |

Los nombres de la tercera columna solo los necesitas si escribes un tema como texto. Cuando usas los clics, StealthDeck muestra palabras normales.

## Qué te dicen los colores

En Deep Space, y en cualquier tema que mantenga estos colores:

- **Verde**: activado, o todo bien.
- **Rojo**: desactivado, o en peligro. Actúa ya.
- **Ámbar**: conviene vigilarlo, como el combustible por debajo de la mitad.
- **Azul claro**: algo está en curso, como el tren de aterrizaje bajando o un salto cuántico.
- **Blanco**: un valor sin más, como tu velocidad. Sobre metal, también un número dentro de sus niveles.

Un valor se pone ámbar en su nivel de aviso y rojo en su nivel de peligro. Entonces aparece junto a su nombre la palabra **BAJO** o **ALTO**, para que lo sepas incluso sin el color. Los niveles vienen del juego de CIG (combustible: ámbar al 50 %, rojo al 20 %), de StealthDeck para el casco y los escudos (ámbar al 50 %, rojo al 25 %), o de ti: consulta [Personalizar un botón](design-a-button.md) para poner niveles a un solo mosaico, como una velocidad que no quieras pasar.

Mientras la energía de tu nave está apagada, StealthDeck no avisa de un combustible o unos escudos al 0 %, y tampoco avisa de los escudos que apagaste en el modo NAV.

## ¿Qué es un código de color?

Un código de color es un `#` y seis números y letras, como `#FF3EA5` (rosa intenso).

- Los dos primeros dicen cuánto rojo hay, los dos siguientes cuánto verde y los dos últimos cuánto azul.
- `00` significa nada y `FF` significa lo máximo. Así, `#000000` es negro y `#FFFFFF` es blanco.

No tienes que calcularlos. Elige un color en el selector de StealthDeck, o busca «selector de color» en la web y copia el código que muestra.

## Consejos para colores que funcionan

- **Las palabras tienen que leerse bien.** Usa palabras claras sobre una pantalla oscura, o palabras oscuras sobre una clara. Sostén el teléfono con el brazo estirado: ¿aún lees las palabras más pequeñas?
- **«Activado», «desactivado» y «cambiando» tienen que verse distintos, y también «vigilar» y «peligro».** Si dos de ellos se parecen, no podrás distinguirlos de un vistazo. StealthDeck te avisa cuando dos se parecen demasiado.
- **Compruébalo también a oscuras.** Mucha gente juega en una habitación oscura. Los colores muy brillantes pueden deslumbrar.
- **¿Tienes una imagen?** StealthDeck puede elegir por ti colores de tu imagen de fondo. Deja el verde, el rojo, el ámbar y el azul claro como están, para que sigan significando lo mismo. Consulta [Usar tu propia imagen o vídeo como fondo](background-picture-or-video.md).

## Colores para un solo botón

Un botón concreto puede tener sus propios colores, como un gran botón rojo para el tren de aterrizaje. Consulta [Personalizar un botón](design-a-button.md).

## Si algo va mal

- **Mi cambio fue a una copia.** El tema viene con StealthDeck, así que se queda como está. Tu cambio está en tu propia copia, que StealthDeck abrió. Para ponerle un nombre, haz clic en el lápiz que hay junto a su nombre.
- **StealthDeck no acepta mi código de color.** Escribe `#` y luego seis números o letras de la A a la F, como `#62E3FF`. Sin espacios.
- **Cuesta leer las palabras.** Haz el color `text` más claro en una pantalla oscura, o más oscuro en una clara. Si tienes una imagen detrás de los mosaicos, mueve **Oscurecer** hacia la derecha.
- **Mi teléfono sigue mostrando los colores antiguos.** Abre **Dispositivos**, haz clic en tu teléfono y comprueba que este tema es el elegido en **Tema**. En el teléfono, elige **A medida** arriba.
