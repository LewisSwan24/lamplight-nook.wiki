<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-privacy-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-privacy-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-privacy-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/lamplight-nook/images/top-privacy-light.webp" width="880" alt="Privacy. What stays on your computer and what goes out."></picture>

Lamplight Nook collects none of your data: no analytics, no ads, and no servers of ours. Your settings, keys and work
stay on your computer. The full note is in the app, under Settings → About → Privacy.

## What goes out

- **Commissions** go through Claude Code to the provider you chose (Anthropic unless you changed it), with your own
  key. See [[Getting started]].
- **Your recent works' titles.** When you talk an order over with Wick, the titles and days of your latest twelve works
  go along, so "like last time" makes sense. Nothing else from them does.
- **Connections**: if you tick one on a commission slip, what the staff read in the synced folder and the calendar goes
  with that commission. A connected calendar is fetched from this computer, at the address you gave.
- **A shared work or a postcard** is a file you pass on yourself. A shared work carries the work alone, with folder
  paths and anything like a key wiped. A postcard carries only how your shop looks and the name you go by. See
  [[Sharing and postcards]].
- **The home network** switch is off by default. When it is on, only devices you have paired can connect, every message
  is encrypted, and nothing goes through a server. See [[Phones and other computers]].
- **Update checks** ask GitHub whether there is a new version, when the app opens and every six hours. You can turn
  this off in Settings → About. The Microsoft Store version leaves updates to the Store.
- **"Write to us"** and "Tell us" open a letter in your own mail program. The app sends nothing itself.

## Your keys

API keys are stored encrypted with Windows' own protection for your user account, one per provider. They are used only
to run Claude Code on this computer, and never reach the log, the diagnostics or the ledger. Removing a key in Settings
deletes it.

## Forgetting

"Forget everything" in Settings clears what the shop remembers, and it cannot be brought back. What each month cost
stays, but no longer says which commission it went on. Claude Code's own records, in its `.claude` folder, stay too.
A single project can also be forgotten from its board: the staff forget the conversation, and the timeline and files
stay.
