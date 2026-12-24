---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Escribir un tema a mano
order: 14
summary: Escribe un tema en un archivo de texto corto, con tus imágenes al lado, y añádelo a StealthDeck.
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

Un tema es un archivo de texto corto. Si te gusta escribir, puedes hacer uno tú en un editor de texto sencillo, como el Bloc de notas de Windows. Esta guía te enseña cómo.

## Palabras que te vas a encontrar

- **Archivo:** una cosa guardada en tu ordenador, como una foto o un texto. Tiene un nombre, como `theme.json`.
- **Carpeta:** un sitio de tu ordenador donde se guardan archivos, como un cajón.
- **JSON:** una forma de escribir ajustes como texto. Los nombres y las palabras van entre "comillas", después de cada nombre va un `:`, entre dos ajustes va una `,`, y las llaves `{ }` mantienen junto un grupo de ajustes.

## Paso 1: Crear una carpeta

1. En tu ordenador, crea una carpeta nueva, por ejemplo en tu escritorio. Llámala `My Theme`.
2. Dentro, crea otra carpeta llamada `pictures`.
3. Pon tu imagen de fondo en la carpeta `pictures`, por ejemplo `sunset.png`.

Tu carpeta queda ahora así (el archivo `theme.json` lo escribes en el paso 2):

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## Paso 2: Escribir el tema

Estos pasos son para Windows. En otro ordenador solo cambia el editor de texto:

- **Mac**: abre **TextEdit** y haz clic primero en **Formato** › **Convertir a texto sin formato**. Escribe el tema que ves abajo y guárdalo como `theme.json` en tu carpeta `My Theme`. Si TextEdit te pregunta qué extensión usar, haz clic en **Usar .json**.
- **Linux**: usa cualquier editor de texto y guarda el archivo como `theme.json` en tu carpeta `My Theme`.

En Windows:

1. Abre el **Bloc de notas**.
2. Escribe o copia el tema más pequeño:

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   Las dos primeras líneas son las únicas que un tema necesita. Todo lo que no pongas se queda como en Deep Space, uno de los temas de StealthDeck. Este tema solo pone los destacados en rosa intenso.
3. Haz clic en **Archivo** › **Guardar como**.
4. Abre tu carpeta `My Theme`.
5. Junto a «Tipo», elige **Todos los archivos**.
6. Escribe `theme.json` como nombre del archivo.
7. Junto a «Codificación», elige **UTF-8** y haz clic en **Guardar**.

## Paso 3: Añadirlo a StealthDeck

1. En StealthDeck, haz clic en **Temas**, a la izquierda (en el panel, en **Menú**).
2. Haz clic en **Tema nuevo** y luego en **Añadir desde un archivo**.
3. Abre tu carpeta `My Theme`, haz clic en `theme.json` y luego en **Abrir**. StealthDeck muestra el paso **Comprobar**: el nombre del tema y todo lo que esté mal. O, en lugar de los pasos 2 y 3, arrastra `theme.json` a la ventana de StealthDeck y suéltalo.
4. Haz clic en **Añadir a StealthDeck**. Tu tema ya está en la lista.

StealthDeck encuentra por sí solo las imágenes en la carpeta que está junto a `theme.json`.

**StealthDeck de la Mac App Store** no puede hacerlo: Apple solo deja que una app de esa tienda abra los archivos que tú eliges. En el paso **Comprobar**, haz clic en **Elegir…** junto a cada imagen y elígela.

## Un tema completo, con una imagen

Aquí tienes un tema con casi todo. Cambia los valores a tu gusto.

```json
{
  "stealthdeck": "theme",
  "version": 1,
  "name": "Sunset Console",
  "author": "Your name",
  "about": "Raised buttons that glow pink, on my own sunset photo.",
  "colours": {
    "accent": "#FF3EA5",
    "on": "#3DF2A0",
    "off": "#FF7A93",
    "moving": "#5CD3FF",
    "caution": "#FFD23F",
    "warning": "#FF5A4E",
    "text": "#FFF4E0",
    "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid",
    "colour": "#2A1E3F",
    "corners": 4,
    "edge": 2,
    "edgeColour": "#000000",
    "raised": 6,
    "shadow": 0,
    "light": "fill",
    "press": "sink",
    "textSize": "small"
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

Qué significan las partes:

- **`colours`**: los nueve colores. Consulta [Cambiar los colores](change-the-colours.md).
- **`background`**: lo que hay detrás de los mosaicos. `"file"` es el nombre de la imagen dentro de la carpeta de tu tema: `pictures/sunset.png`. `"darken": 30` la hace un 30 % más oscura.
- **`fonts`**: las letras. Escribe el nombre de una fuente exactamente como en [Elegir fuentes](choose-fonts.md).
- **`tiles`**: el aspecto de todos los mosaicos. `"surface": "solid"` quita el vidrio. `"raised": 6` hace que los mosaicos sobresalgan como botones de verdad.
- **`buttons`**: cambios para los mosaicos que puedes pulsar. Lo que va dentro de `"on"` solo vale mientras un botón está activado.
- **`readings`**: cambios para los mosaicos que solo muestran un valor.
- **`styles`**: aspectos con nombre, que puedes darle a botones concretos en **Estilo**.

Todas las claves, todos los valores y todos los márgenes están en [El archivo de tema, al completo](../../themes.md).

## Reglas que se olvidan con facilidad

- Escribe `colours` y `colour`, no `colors` ni `color`.
- Pon una `,` entre dos ajustes, pero no después del último de un grupo.
- Usa comillas rectas `"`, no tipográficas `“ ”`. El Bloc de notas usa comillas rectas; algunos procesadores de texto no, así que no escribas un tema en Word.
- Escribe las imágenes con `/` entre las carpetas: `pictures/sunset.png`. Nunca una dirección web, y nunca una ruta que empiece por `C:` o `/`.
- Los números van sin comillas: `"darken": 30`, no `"darken": "30"`.

## Hacer cambios

Para cambiar tu tema, cambia `theme.json` en tu editor de texto, guárdalo y añádelo otra vez con **Añadir desde un archivo**. StealthDeck lo añade como un tema nuevo y pone « 2» detrás del nombre. Elimina el antiguo con **Eliminar tema**.

O cambia el resto con clics en StealthDeck: ya es un tema normal.

## Una ayuda para quien disfruta con las herramientas

Los editores gratuitos como Visual Studio Code pueden comprobar un tema mientras escribes. Usan el archivo [theme.schema.json](../../theme.schema.json) de la documentación de StealthDeck. En Visual Studio Code, abre los ajustes, busca «json schemas» y vincula `theme.json` con ese archivo. Entonces el editor subraya los errores y explica cada ajuste cuando lo señalas.

## Si algo va mal

- **StealthDeck dice que algo está mal.** Nombra el tema, el lugar y qué hacer, como `En «Sunset Console», buttons → on → glow: 60. Puede ser de 0 a 40.` Corrige ese lugar en el archivo, guarda y añade el archivo otra vez.
- **StealthDeck dice que el archivo no es un tema, o no puede leerlo.** Mira las comas, las comillas y las llaves. Una `,` que falta o una `,` de más antes de `}` es el error más común.
- **StealthDeck dice que falta una imagen, o que no pudo leerla.** Comprueba que la imagen está en la carpeta `pictures` y que su nombre en `theme.json` es exactamente igual, también en las mayúsculas. O haz clic en **Elegir…** junto a la imagen y elígela: en StealthDeck de la Mac App Store solo se puede así.
- **No encuentro theme.json en la ventana de archivos.** Puede que el Bloc de notas lo haya guardado como `theme.json.txt`. Guárdalo otra vez con «Tipo» en **Todos los archivos**. En un Mac, puede que el nombre termine en `.txt`: guárdalo otra vez y haz clic en **Usar .json**.
- **Otra cosa.** Consulta [Si algo va mal](if-something-goes-wrong.md).
