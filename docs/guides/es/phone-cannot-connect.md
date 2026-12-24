---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Si el teléfono no puede conectarse
order: 18
summary: Seis cosas que comprobar, en orden, cuando tu teléfono o tableta no encuentra StealthDeck en tu ordenador o no llega a él.
translated-from: b551e6f171cc6464b7fd785233aff11753d7927c
---

Esta guía es para un teléfono o una tableta que se conectan con StealthDeck en tu ordenador. Si aún no lo has emparejado, empieza por [Conectar un teléfono o una tableta](connect-a-phone-or-tablet.md). Si el tuyo se conecta directamente con el juego, consulta [Conecta tu teléfono directamente con el juego](connect-without-the-pc.md).

Compruébalas en orden. Después de cada una, vuelve a intentarlo en el teléfono.

1. **La misma red.** El teléfono y el ordenador tienen que estar en la misma red doméstica: ni un Wi-Fi de invitados ni datos móviles. Algunos routers mantienen separados los dispositivos Wi-Fi. El router lo llama «aislamiento de AP» o «aislamiento de clientes». Desactívalo en los ajustes del router. En un iPhone o un iPad, abre también los ajustes del propio dispositivo, busca StealthDeck y comprueba que **Red local** está activado.
2. **El uso compartido está activado.** En StealthDeck, en el ordenador, haz clic en **Dispositivos**. Si aparece **Activar el uso compartido**, haz clic en ese botón.
3. **El ordenador deja entrar al teléfono.** Lo que hay que comprobar depende del ordenador en el que se ejecuta StealthDeck:
   - **Windows**: la primera vez que activas el uso compartido, Windows pregunta si StealthDeck puede usar las redes. Permítelo en las **redes privadas**. Si cerraste esa ventana: abre Seguridad de Windows › Firewall y protección de red › Permitir una aplicación a través del firewall, busca StealthDeck y marca **Privada**. Tu red también tiene que ser privada, porque Windows bloquea más cosas en una pública: abre Configuración › Red e Internet › Wi-Fi (o Ethernet) › tu red, y pon el tipo de perfil de red en **Red privada**.
   - **Mac**: abre Ajustes del Sistema (o Configuración del Sistema) › Privacidad y seguridad › **Red local** y activa StealthDeck. Si el firewall del propio Mac está activado (Ajustes del Sistema o Configuración del Sistema › Red › Firewall), deja ahí que StealthDeck reciba conexiones.
   - **Linux**: aquí no aparece ninguna pregunta. Si tu ordenador tiene un firewall, abre en él el puerto TCP 47820 y el puerto UDP 5353 para tu red doméstica.
4. **Más de una dirección.** Un ordenador con Wi-Fi y cable a la vez, una VPN o una máquina virtual tiene varias direcciones. El teléfono tiene que estar en la misma red que una de las que muestra la página Dispositivos, en **Si un teléfono o una tableta no puede conectarse**. Desactiva cualquier VPN en el ordenador y en el teléfono mientras los emparejas.
5. **Escribe tú la dirección.** Si lo estás emparejando: en el teléfono, en el paso **Busca tu ordenador**, toca **Escribir la dirección del ordenador**. Escribe la dirección que muestra la página Dispositivos, en **Si un teléfono o una tableta no puede conectarse**. Un teléfono que ya está emparejado busca por sí solo una dirección nueva. Si no la encuentra, abre los ajustes de la app. Si la **Dirección** que aparece ahí no es una de las que muestra la página Dispositivos, toca **Olvidar GAMING-PC** (con el nombre de tu ordenador) y empareja el teléfono otra vez.
6. **Otro programa estorba.** StealthDeck usa el puerto 47820, una puerta numerada de tu ordenador para el tráfico de red. Si otro programa ya lo usa, StealthDeck no puede activar el uso compartido, y te lo dice. Cierra ese programa. Si el uso compartido ya estaba activado, sigue por sí solo; si no, actívalo.

## ¿Sigue sin funcionar?

Reinicia el ordenador y el teléfono e inténtalo una vez más. Puede que tu router también necesite reiniciarse.
