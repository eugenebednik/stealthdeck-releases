---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Preparar el juego
order: 1
summary: Activa en el juego los ajustes que StealthDeck necesita, tanto si se ejecuta en tu PC de juegos como en otro ordenador.
translated-from: 310b4504c904b2d7ca988887b50e032a2bf2a842
---

StealthDeck lee lo que Star Citizen le cuenta sobre tu nave y tu personaje, y acciona controles del juego cuando pulsas un botón. El juego solo hace eso cuando tú lo activas. Todos esos ajustes están en un mismo sitio del juego.

La primera vez que se inicia StealthDeck, un asistente de configuración recorre estos pasos uno a uno y comprueba cada uno. También pregunta si StealthDeck puede avisarte en voz alta: consulta [Avisos por voz](voice-warnings.md). En el asistente, y después en Ajustes, **Probar sin el juego** muestra StealthDeck con valores inventados; no se envía nada a ningún juego. Para volver a recorrer el asistente: **Ajustes › Comprobaciones de configuración › Repetir la configuración**.

## Los ajustes del juego

En el PC de juegos, inicia Star Citizen y abre **Options › Comms, FOIP, VR & Head Tracking** (Opciones › Comunicaciones, FOIP, RV y seguimiento de la cabeza). Desplázate hasta el final de la lista.

1. **Game Telemetry: Yes** (telemetría del juego: sí). StealthDeck lo necesita para todo. El juego crea entonces una frase de acceso, que StealthDeck encuentra por sí solo en el mismo PC.
2. **Game Telemetry Actions: Yes** (acciones por telemetría: sí). Hace falta para los botones que accionan controles, como el tren de aterrizaje o las luces. Al principio está desactivado. Sin esto, StealthDeck sigue mostrando tus valores, pero sus botones no pueden accionar nada.
3. **Local Services Access: External** (acceso a los servicios locales: externo). Solo cuando StealthDeck se ejecuta en otro ordenador, como un Mac o un portátil, o cuando [conectas tu teléfono directamente con el juego](connect-without-the-pc.md). Si no, déjalo en Local Only (solo local).

Después entra en el mundo del juego y siéntate en tu nave: entonces verás tus valores. En el menú del juego y en sus pantallas de carga todavía no hay nada que mostrar.

## StealthDeck los comprueba todo el tiempo

Ajustes › Comprobaciones de configuración muestra cada comprobación, y una barra en la parte superior de la ventana avisa cuando una falla, con lo único que tienes que hacer. Cuando StealthDeck está en segundo plano, te lo dice una vez con una notificación del sistema (se desactiva en Ajustes › Notificaciones). Que el juego esté cerrado no es motivo para enviarla: solo lo muestra la barra.

Tus teléfonos y tabletas muestran el mismo aviso en la parte superior de la pantalla. Desaparece solo en cuanto la comprobación sale bien. Un pequeño candado en sus botones significa que todavía no accionan nada: toca uno y te dirá por qué.

Mientras una comprobación falla, su título lo dice, por ejemplo «El juego no responde».

| Comprobación | Cuándo falla |
|---|---|
| El juego responde | El juego no está en marcha, Game Telemetry está desactivado o (desde otro ordenador) Local Services Access está en Local Only o el firewall lo bloquea. |
| El juego acepta la frase de acceso | La frase de acceso cambió, por ejemplo después de Regenerate (volver a generar) en el juego. En el PC de juegos, StealthDeck recoge la nueva por sí solo; en otro ordenador, escríbela otra vez. |
| Los botones pueden accionar los controles del juego | Muestra «Aún sin confirmar» hasta que pulsas un botón por primera vez: el juego no dice si Game Telemetry Actions está activado. Funciona en cuanto el juego ejecuta una pulsación. |
| Los teléfonos y tabletas pueden conectarse | El uso compartido está desactivado y hay teléfonos o tabletas emparejados: actívalo en Dispositivos. O este ordenador no tiene red doméstica, u otro programa usa el puerto de StealthDeck: consulta [Si el teléfono no puede conectarse](phone-cannot-connect.md). |

StealthDeck nunca pulsa nada para averiguarlo: solo mira lo que el juego ya dice.

## StealthDeck en otro ordenador

StealthDeck puede ejecutarse en otro ordenador de tu red doméstica, como un Mac, un PC con Linux o un portátil, y leer el juego del PC de juegos.

1. En el PC de juegos, configura los tres ajustes de arriba, con **Local Services Access: External**.
2. Cuando Windows lo pregunte, deja pasar Star Citizen por el firewall en las redes **privadas**. Si se te escapó la pregunta: Seguridad de Windows › Firewall y protección de red › Permitir una aplicación a través del firewall › Star Citizen › Privada.
3. En StealthDeck, en el otro ordenador, abre **Ajustes › Dónde se ejecuta el juego**. Si te lo pregunta, elige **En otro ordenador de mi red doméstica** (un Mac no lo pregunta: el juego no puede ejecutarse ahí). Escribe el nombre o la dirección del PC de juegos (como `GAMING-PC` o `192.168.1.20`) y haz clic en **Usar esta dirección**. Para encontrar la dirección en el PC de juegos, abre la Configuración de Windows › Red e Internet, haz clic en Propiedades debajo del nombre de tu red y busca Dirección IPv4: cuatro números con puntos. El puerto es 2942, salvo que lo hayas cambiado en el juego; en ese caso añádelo, como en `192.168.1.20:3000`. StealthDeck comprueba al momento si el PC de juegos responde ahí.
4. Escribe la frase de acceso del juego una vez: en el juego, el botón **Game Telemetry Passphrase** la copia, pero solo en el PC de juegos. Para leerla, pégala allí en el Bloc de notas (no hace falta guardar) y luego escríbela en StealthDeck. El botón del ojo, junto al campo, muestra lo que escribiste. StealthDeck la guarda en el almacén de claves de ese ordenador (en un Mac, el Llavero).

**En un Mac**, macOS pregunta una vez si StealthDeck puede buscar dispositivos en las redes locales. Haz clic en **Permitir**: así llega al PC de juegos, y a tus teléfonos y tabletas. Si hiciste clic en «No permitir», abre **Ajustes del Sistema** (o **Configuración del Sistema**) › **Privacidad y seguridad › Red local** y activa StealthDeck.

StealthDeck solo lee un juego de tu propia red: una dirección de internet se rechaza.

**El aviso del propio juego.** La conexión entre los dos ordenadores no está cifrada. Otro dispositivo de tu red podría leer la frase de acceso y tu telemetría y, con Game Telemetry Actions activado, accionar controles en tu juego. Úsalo solo en una red de confianza, como el Wi-Fi de tu casa, y nunca en un Wi-Fi público.

## En Linux

Star Citizen está hecho para Windows. Algunos jugadores lo usan en Linux con Wine o Proton. El creador del juego no dice nada de ninguno de los dos, así que una versión nueva del juego puede cambiar lo bien que funciona.

**El juego se ejecuta en este ordenador con Linux.** Elige **En este ordenador** y deja **Local Services Access** en Local Only. Inicia el juego: StealthDeck lo encuentra mientras está en marcha y lee la frase de acceso en los ajustes del propio juego.

**El juego se ejecuta en otro ordenador.** Sigue «StealthDeck en otro ordenador», más arriba. Si el ordenador del juego también usa Linux y tiene un firewall, abre en él el puerto TCP 2942 para tu red doméstica.

**Dónde se guarda la frase de acceso.** Cuando escribes la frase de acceso, StealthDeck la guarda en el llavero de tu sistema, como GNOME Keyring o KWallet. Si no hay ninguno, o si sigue bloqueado, StealthDeck lo dice y pide la frase de acceso en cada inicio. Nunca la escribe en un archivo.
