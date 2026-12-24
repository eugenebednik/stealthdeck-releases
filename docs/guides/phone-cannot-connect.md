---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: If the phone cannot connect
order: 18
summary: Six things to check, in order, when your phone or tablet cannot find or reach StealthDeck on your computer.
---

This guide is for a phone or tablet that connects to StealthDeck on your computer. If you have not
paired it yet, start with [Connect a phone or tablet](connect-a-phone-or-tablet.md). If yours
connects straight to the game, see
[Connect your phone straight to the game](connect-without-the-pc.md).

Go through these in order. After each one, try again on the phone.

1. **The same network.** The phone and the computer must be on the same home network: not a
   guest Wi-Fi, and not mobile data. Some routers keep Wi-Fi devices apart from each other. The
   router calls this "AP isolation" or "client isolation". Switch it off in the router's
   settings. On an iPhone or iPad, also open its own Settings app, find StealthDeck, and check that
   **Local Network** is on.
2. **Sharing is on.** In StealthDeck on the computer, click **Devices**. If it shows **Switch on
   sharing**, click it.
3. **The computer lets the phone in.** What to check depends on the computer StealthDeck runs on:
   - **Windows**: the first time you switch sharing on, Windows asks whether StealthDeck may use
     networks. Allow it on **Private networks**. If you closed that window: open Windows
     Security › Firewall & network protection › Allow an app through firewall, find StealthDeck,
     and tick **Private**. Your network must be private too, because Windows blocks more on a
     public one: open Settings › Network & internet › Wi-Fi (or Ethernet) › your network, and
     set Network profile type to **Private**.
   - **Mac**: open System Settings › Privacy & Security › **Local Network**, and switch
     StealthDeck on. If the Mac's own firewall is on (System Settings › Network › Firewall), let
     StealthDeck receive connections there.
   - **Linux**: nothing asks. If your computer has a firewall, open TCP port 47820 and UDP port
     5353 in it for your home network.
4. **More than one address.** A computer with both Wi-Fi and a cable, a VPN or a virtual
   machine has several addresses. The phone must be on the same network as one of those the
   Devices page shows, under **If a phone or tablet cannot connect**. Switch off any VPN on the
   computer and on the phone while you pair.
5. **Type the address yourself.** If you are pairing: on the phone, at the step **Find your
   computer**, tap **Type the computer's address instead**. Type the address that the Devices page
   shows, under **If a phone or tablet cannot connect**. A phone that is paired already looks for a
   new address by itself. If it does not find one, open Settings in the app. If the **Address**
   there is not one that the Devices page shows, tap **Forget GAMING-PC** (with your computer's
   name) and pair again.
6. **Another program is in the way.** StealthDeck uses port 47820, a numbered door on your
   computer for network traffic. If another program already uses it, StealthDeck cannot start
   sharing, and says so. Close that program. If sharing was on already, it goes on by itself; if
   not, switch it on.

## Still stuck?

Restart the computer and the phone, then try once more. Your router may also need a restart.
