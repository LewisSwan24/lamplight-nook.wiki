<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-phones-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-phones-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-phones-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-phones-light.webp" width="880" alt="Phones and other computers. Following the shop from a phone, and letting others hand in work."></picture>

A phone or another computer on your home network can follow what the shop is doing, answer what it asks, and, if you
allow it, hand in commissions. It works only on the same Wi-Fi, and nothing goes through a server.

## Switching it on and pairing

1. Settings → Work → Phones and other computers: tick the switch. It is off until you do. The first time, Windows
   Firewall may ask once: choose Allow.
2. Press "Pair a new device" and scan the QR code with the phone. The code holds that device's own key, so keep it to
   yourself.
3. The phone's browser opens the shop's page and says "Connected to the shop." The device shows up in the list as
   paired.

Each device has a key of its own, and every message is encrypted with it. Removing a device in the list shuts it out at
once.

## What a device may do

Each paired device has a role, chosen in the list:

| Role | It can |
|---|---|
| Watch only | See what goes on in the shop, and what the shop is waiting for. It cannot answer |
| Can answer (the default) | Also answer with a button for each choice. Whichever side answers first counts, and the card on the computer goes away. A serious step only says to answer it at the computer |
| Can commission | Also hand in commissions from its page |

While the page is open, its tab title changes and the phone buzzes once when something is asked. With the page closed,
it cannot tell you.

## Handing in a commission from another device

A device that may commission shows a short slip: what you would like made, and which kind. Only the kinds that need no
file are offered, because the page cannot reach files on the shop's computer. It queues like a commission started at
the desk, and its result card shows on the computer.

You can give each such device a monthly limit of its own: none, $1, $2, $5 or $10. The shop's monthly limit still
applies on top. When a device's limit is used up, its slip says so at once and nothing starts. The ledger in Settings
shows what each device spent. See [[Spending and limits]].

## Known limits

- The page is plain HTTP on your home network. Messages are encrypted, but someone on the same network could change
  the page itself as it travels. Pair devices only on a network you trust.
- Commands and folder paths never reach the phone.
