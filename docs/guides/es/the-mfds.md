---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Los MFD
order: 3
summary: Qué muestran las pantallas cuadradas de un avión de combate, cómo organizarlas, dar a una su propia ventana o pulsarlas con un marco USB.
translated-from: dba1391e5248eea4d1cdfb4957b8afade954fb03
---

Los MFD son las pantallas cuadradas con botones alrededor que conoces de los aviones de combate. Para verlos, elige **MFD** en la parte superior del panel, en tu ordenador, teléfono o tableta. Para volver, elige **Panel de vidrio** o **A medida**. También puedes poner MFD sobre esas dos vistas: consulta [Cambiar el Panel de vidrio](change-the-glass-panel.md).

## Cómo funciona un MFD

Cada MFD es una pantalla cuadrada con cinco botones en cada lado.

- **La fila de abajo elige la página.** El último botón es **MENU**, que muestra todas las páginas.
- **Los botones de los otros lados accionan controles.** Junto a cada botón está su nombre, como **GEAR** (tren de aterrizaje), y debajo el estado del control en el juego, como **BAJADO**. Verde significa activado, rojo desactivado, y azul claro que se está moviendo. **---** en gris significa que tu nave no tiene ese control o que el juego no lo envía.
- **Un recuadro alrededor de un nombre** significa que ese control está activado, o que se está mostrando esa página.
- **Los dos pulsadores de las esquinas** hacen la pantalla más oscura o más clara (**BRT**) y los rótulos más tenues o más vivos (**SYM**).

Los botones solo accionan controles mientras los botones están activados: haz clic en **Activar los botones**, en la parte superior del panel.

Las páginas:

| Página | Qué muestra | Sus botones |
|---|---|---|
| **FLT** | Rumbo, velocidad, altitud, altitud de radar, velocidad vertical, fuerza G, el ángulo de ascenso y la velocidad de giro. | GEAR (tren de aterrizaje), VTOL, CPLD (vuelo acoplado), CRZ (crucero), LIM (limitador de velocidad) |
| **SYS** | Energía: generadores, refrigeradores, soporte vital, sensores, gravedad, emisores de escudo. Combustible de hidrógeno, combustible cuántico y boost. | ENG, WPN, SHLD (energía de motores, armas y escudos), SHIP (energía general), LITE (luces), DOOR (puertas), LOCK (cerraduras), LAMP (amplificación de luz) |
| **SHLD** | Cada cara del escudo y el casco. | PWR (energía de los escudos) |
| **WPN** | Ajuste de armas, modo principal, armas listas, señuelos y ruido. | GMBL (bloqueo del gimbal), STAG (fuego escalonado), PREC (líneas de precisión), PIP (punto de mira único), PWR (energía de las armas) |
| **QT** | Viaje cuántico: su estado, carga, calibración, destino, tiempo restante, distancia y combustible. | ninguno |
| **IFCS** | Todas las ayudas de vuelo, activadas o desactivadas. | CPLD, ESP, GSAFE, GCMP (compensación de gravedad), CRZ, LIM, PROX, STAB, CORE, WIND |
| **BIO** | Tu salud, oxígeno, hambre, sed, pulso, temperaturas, gravedad, presión del aire y si puedes respirar el aire. | ninguno |
| **CHK** | Las comprobaciones de configuración de StealthDeck. Solo en el ordenador: el teléfono y la tableta no tienen esta página. | ninguno |

El juego no envía ni cabeceo ni alabeo. Por eso la página FLT muestra el **ángulo de ascenso** (FPA), calculado a partir de tu velocidad y tu velocidad vertical, y la **velocidad de giro**, calculada a partir de lo rápido que cambia tu rumbo.

La velocidad se muestra en la unidad que elegiste en **Ajustes › Unidades**: m/s, salvo que hayas elegido km/h o mph. A partir de 100.000 m/s aparece en km/s, o en millas por segundo (mi/s) si elegiste mph.

**Dos aspectos**: abre **Temas** y busca **MFD en este ordenador**, debajo de la lista. **Stealth** es gris y tranquilo, **Verde** es como las pantallas de un caza más antiguo.

## Las luces de precaución

Encima de los MFD hay diez luces de aviso, los avisos del propio juego: energía, armas, propulsores, escudos, refrigeración, motor cuántico, radar, proximidad, impacto y misil. Una luz está apagada mientras todo va bien. Se pone ámbar con un problema leve y roja con uno grave. StealthDeck también puede decirlos en voz alta: consulta [Avisos por voz](voice-warnings.md).

## Organizar los MFD

- **Mover uno**: arrastra la barra que tiene encima. Un contorno muestra dónde quedará. Suéltalo sobre otro MFD y los dos cambian de sitio. O haz clic en la barra y usa las flechas del teclado.
- **Cambiar su tamaño**: haz clic en **−** o **+** en su barra, o arrastra su esquina inferior derecha. Los MFD de al lado le hacen sitio.
- **Añadir uno**: haz clic en **Añadir un MFD**, arriba a la derecha. En el panel caben hasta 8.
- **Quitar uno**: haz clic en la **×** de su barra. Pregunta una vez más.
- **Empezar de nuevo**: haz clic en **Restaurar los MFD**, abajo. Todos vuelven a estar como al principio. También vuelven los que están en ventanas propias. Sus páginas no cambian. El botón aparece cuando has movido un MFD, cambiado su tamaño o le has dado una ventana propia.

Los MFD siempre quedan alineados y ninguno tapa a otro. Un MFD en su propia ventana deja un hueco vacío en el panel, que se mueve igual. Mantén pulsada **Mayús** con las flechas para mover o cambiar el tamaño cuatro veces más. StealthDeck deja los MFD donde los pusiste.

## Un MFD en su propia ventana

Haz clic en la **flecha** de la barra de un MFD para pasarlo a una ventana propia. Pon esa ventana donde quieras: en otro monitor o al lado del juego. StealthDeck la deja donde la pusiste y la próxima vez la vuelve a abrir ahí.

Para que el MFD vuelva al sitio del que salió, haz clic en **Devolver a su sitio**, en la parte superior de su ventana. También puedes arrastrar la ventana de vuelta:

- Salió del panel de tu ordenador: arrástrala sobre el hueco que dejó allí.
- Salió de una segunda pantalla, como la XENEON EDGE: arrástrala a cualquier punto de esa pantalla.

El sitio se ilumina. Suéltala y el MFD vuelve a estar ahí. En Linux solo funciona el botón.

Haz clic en **Ventanas y marcos USB**, en la parte inferior del panel. **MFD en ventanas propias** los muestra todos:

- **Siempre encima** mantiene la ventana por encima de las demás, también del juego. Al principio está activado.
- Con **Siempre encima** activado, elige qué hace un clic en ella:
  - **Los botones funcionan, el juego no pierde el foco**: sus botones funcionan mientras juegas. El juego conserva el teclado y el ratón. Con el ratón: mantén pulsada la tecla del juego para el puntero del ratón, haz clic en un botón y suelta la tecla. Entonces ocurre. En una pantalla táctil, solo toca.
  - **Solo mostrar**: los clics la atraviesan y llegan al juego que está detrás. Para volver a mover la ventana, cambia otra vez a **Los botones funcionan**.
- **Traerla de vuelta** devuelve el MFD al sitio del que salió. Cerrar su ventana hace lo mismo.

El juego solo deja ver ventanas por encima cuando va en modo **Borderless** (sin bordes) o **Windowed** (en ventana), en sus ajustes de gráficos. En **Fullscreen** (pantalla completa), el juego tapa todas las ventanas. En un Mac, una ventana así se queda encima de tus otros programas, en todos los escritorios y también sobre los que están a pantalla completa, y hacer clic en sus botones nunca le quita el teclado al programa en el que estás.

En Linux, las ventanas se quedan encima en la mayoría de los escritorios. Si el tuyo no lo permite, StealthDeck lo dice encima de la lista, con lo que hay que instalar. Unos pocos escritorios que colocan ellos mismos todas las ventanas, como Sway, pueden decidir otra cosa.

## Un marco MFD USB

Un marco MFD USB, como el Thrustmaster MFD Cougar, puede pulsar los botones de un MFD del panel: sus veinte botones del borde pulsan los veinte que rodean el MFD.

1. Conecta el marco. En el panel, elige **MFD**, haz clic abajo en **Ventanas y marcos USB** y luego en **Configurar un marco MFD**.
2. Pulsa cualquier botón del marco. StealthDeck averigua qué marco es.
3. Elige el MFD que controla.
4. Pulsa el botón de arriba a la izquierda del marco y luego el de abajo a la derecha, como muestra el dibujo. La mayoría de los marcos numeran sus botones de la forma habitual, y entonces StealthDeck ya conoce los veinte. Si el tuyo no lo hace, StealthDeck ilumina los botones uno a uno: pulsa cada uno, o elige **Aquí no hay botón**.

Un botón junto a un MFD cambia de página o acciona su control, igual que lo haría un clic. Solo acciona controles mientras los botones del panel están activados. El juego conserva el teclado y el ratón: puedes pulsar mientras vuelas. Si los botones del marco también hacen algo en los controles del propio juego, bórralos allí, o una pulsación hará dos cosas. (Si el marco está conectado a un ordenador que no es el del juego, como un Mac, no hay nada que borrar: el juego no lo ve.)

**En Linux**, algunos sistemas no dejan que los programas lean los mandos de juego. El .deb de StealthDeck se encarga de eso. Si no basta, el asistente muestra un comando: cópialo, pégalo en una terminal, pulsa Enter y escribe tu contraseña. A partir de ahí, quien tenga la sesión iniciada en este ordenador puede leer sus mandos de juego. El asistente sigue solo.

Junto a cada marco, **Controla** elige otro MFD, **Enseñar de nuevo** vuelve a aprender sus botones, y **Quitar** lo olvida.

## En tu teléfono o tableta

1. En la app de StealthDeck, toca **MFD** en la parte superior.
2. Elige qué MFD mostrar. Un teléfono muestra uno cada vez; una tableta muestra los tres, uno al lado del otro, si caben, o dos.
3. Toca los botones de la parte inferior de un MFD para cambiar de página. **MENU** las muestra todas.

Los botones de los lados de cada MFD muestran el estado del control que accionan. Solo lo accionan en el juego cuando los botones están activados para ese teléfono o tableta: actívalos en **Dispositivos**, en StealthDeck en tu ordenador. (Si el teléfono está conectado [directamente con el juego](connect-without-the-pc.md), actívalos en los ajustes de la propia app.) Un toque, una pulsación. Si los botones muestran un pequeño candado, toca uno: te dirá por qué.

**MFD en este dispositivo**, en la misma pantalla, cambia su aspecto ahí. Qué MFD se muestran, sus páginas y su aspecto se quedan en ese teléfono o tableta, aparte del panel de tu ordenador.
