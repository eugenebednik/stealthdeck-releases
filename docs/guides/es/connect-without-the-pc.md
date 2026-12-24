---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Conecta tu teléfono directamente con el juego
order: 19
summary: Usa la app en un teléfono o una tableta sin StealthDeck en tu ordenador, paso a paso, y mira qué no se puede hacer así.
translated-from: 746471d90d72f6b21d56268967b7dea6d2f763a0
---

La app para teléfonos y tabletas puede conectarse de dos maneras:

- **A través de StealthDeck en tu ordenador.** Todo funciona, la conexión está cifrada y solo escribes un código de 6 dígitos. Es la manera que recomendamos.
- **Directamente con el juego.** No instalas nada en el PC. Cambias dos ajustes en el juego y escribes su frase de acceso en la app.

Esta guía trata de la segunda manera. Puedes cambiar de una a otra cuando quieras.

## Antes de empezar

Siéntate ante tu PC de juegos con el teléfono en la mano e inicia Star Citizen. El teléfono y el PC tienen que estar en la misma red doméstica.

**El aviso del propio juego.** Esta conexión no está cifrada. Otro dispositivo de tu red podría leer la frase de acceso y tu telemetría y, con Game Telemetry Actions activado, accionar controles en tu juego. Úsala solo en una red de confianza, como el Wi-Fi de tu casa, y nunca en un Wi-Fi público.

**Hay un punto abierto.** Según las condiciones del juego para apps como esta, tu telemetría se queda en tu propio dispositivo y en los «connected local peripherals» (periféricos locales conectados). Ningún documento dice si un teléfono o una tableta de tu red doméstica cuenta como uno. A través de StealthDeck en tu ordenador, el juego solo habla con ese ordenador.

## Configúralo

La app te lleva por estos pasos, uno cada vez.

1. En la app, toca **Conectar directamente con el juego**. Lee el aviso y toca **Lo entiendo, continuar**.
2. En el juego, abre **Options › Comms, FOIP, VR & Head Tracking** (Opciones › Comunicaciones, FOIP, VR y seguimiento de la cabeza) y desplázate hasta el final de la lista. Pon **Game Telemetry** en **Yes** (Sí). Para accionar también controles desde el teléfono, pon además **Game Telemetry Actions** en **Yes**.
3. En la misma lista, pon **Local Services Access** en **External** (externo). Cuando Windows lo pregunte, deja pasar Star Citizen por el firewall en las redes **privadas**.
4. Escribe la dirección del PC de juegos. Para encontrarla en el PC, abre la Configuración de Windows › Red e Internet, haz clic en Propiedades debajo del nombre de tu red y busca Dirección IPv4: cuatro números con puntos, como `192.168.1.20`. Toca **Buscar el juego**. Si el teléfono pregunta si StealthDeck puede buscar dispositivos en tu red, permítelo.
5. En el juego, haz clic en **Game Telemetry Passphrase**. Así se copia. Pégala en el Bloc de notas del PC para leerla y escríbela en la app. El botón del ojo oculta lo que escribiste. Toca **Conectar**.
6. Toca **Mostrar mis pantallas**.

Desde ahora, la app se conecta sola siempre que el juego está en marcha. Entra en el mundo del juego y siéntate en tu nave: entonces verás tus valores. En el menú del juego todavía no hay nada que mostrar.

## Activa los botones

Al principio, la app solo muestra el estado de tu nave, y sus botones tienen un pequeño candado. Para accionar también controles, toca el menú, arriba a la izquierda. Abre los ajustes de la app. Ahí, toca **Activar los botones**. En el juego, **Game Telemetry Actions** también tiene que estar en **Yes**. A partir de ahí, un toque acciona el control una vez en tu juego. StealthDeck nunca acciona nada por su cuenta.

## Lo que solo puede hacer StealthDeck en tu ordenador

Las tres vistas funcionan también directamente con el juego: **Panel de vidrio**, **MFD** y **A medida**. Para esto otro necesitas StealthDeck en tu ordenador:

- Temas. Con la conexión directa al juego, la app siempre tiene el aspecto Matte metal. Tus propios estilos y fondos también necesitan StealthDeck en tu ordenador.
- Pantallas nuevas, y botones con tus propias palabras e iconos. Con la conexión directa también puedes añadir mosaicos a las pantallas de la app, moverlos y cambiar su tamaño.
- Pantallas compartidas entre tus dispositivos. Con la conexión directa, cada dispositivo guarda las suyas.
- El XENEON EDGE y los marcos MFD USB.

## Si no se conecta

| La app dice | Qué hacer |
|---|---|
| Nada responde en esa dirección | Comprueba que el juego está en marcha, que Game Telemetry está en Yes y Local Services Access en External, y que el PC sigue teniendo esa dirección: puede cambiar de un día para otro. El teléfono no puede estar en un Wi-Fi de invitados. Windows tiene que dejar pasar Star Citizen por su firewall en las redes privadas. |
| Algo responde, pero no es el juego | Otro programa usa esa dirección. Comprueba los cuatro números. Si cambiaste el puerto en el juego, añádelo, como en `192.168.1.20:3000`. |
| El juego no aceptó la frase de acceso | Puede que el juego haya creado una nueva. Haz clic otra vez en **Game Telemetry Passphrase** en el juego y escribe la nueva. La app nunca prueba dos veces una frase rechazada. |
| StealthDeck no tiene acceso a tu red local | Toca **Abrir los ajustes del dispositivo**, permítelo para StealthDeck y vuelve a la app. |

## Cámbialo o déjalo

Abre los ajustes de la app y ve a **Cómo se conecta este dispositivo**:

- **Cambiar la dirección**, cuando el PC tiene una nueva.
- **Escribir una frase de acceso nueva**, después de crear una nueva en el juego.
- **Usar StealthDeck en mi ordenador**. El dispositivo olvida entonces la frase de acceso del juego.
- **Desconectar del juego**. El dispositivo olvida la dirección y la frase de acceso. Tus pantallas se quedan. Solo lo ves en un dispositivo que no está emparejado con un ordenador.

StealthDeck guarda la frase de acceso en el almacén seguro del dispositivo y solo se la envía al juego. Una copia de seguridad del teléfono nunca la lleva a otro dispositivo.
