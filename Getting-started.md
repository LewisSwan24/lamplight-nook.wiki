## What you need

- Windows 10 or 11.
- **Claude Code** installed on the computer. The shop looks for it when it opens and walks you through installing it
  if it is missing.
- **Your own Anthropic API key.** Paste it in the app; it is stored encrypted on this computer. Usage is billed to your
  key, and Lamplight Nook charges nothing on top.
- On Claude Max, Ultra or Team? The monthly Claude API credits that come with your plan work here too. Link them to a
  Claude Console organization in your claude.ai billing settings, then use an API key from that organization.

## Installing

Download `Lamplight-Nook-Setup-<version>.exe` from
[Releases](https://github.com/LewisSwan24/lamplight-nook/releases) and run it. The installer is not code-signed yet, so
Windows SmartScreen asks first: choose "More info", then "Run anyway".

The installed app looks for new versions when it opens and every six hours. When there is one, the postman brings a
letter. Nothing downloads until you press "Update", and your data is copied to a backup folder before the new version
installs.

## The first commission

1. A newcomer is shown round the shop the first time.
2. Click the counter to open the commission slip.
3. Pick a kind of work, or just write what you want. The sample, "expense tracker", is a quick way to see a whole round.
4. Set the most this round may spend, and hand it in.

While the staff work, the card for work under way shows how long it has taken, the limit for this round, every step
of the plan and who is doing what. You can add a word or call it off from there. When something is yours to decide,
a card comes to you. See [[Commissions]].

## Where things are kept

- Commissions are made in `Documents\小灯屋\委托` (or the folder you chose in Settings → Work).
- The shop's own data (settings, the works shelf, the ledger, the encrypted key) is in `%APPDATA%\Lamplight Nook`.
- The Microsoft Store version keeps its data in `%APPDATA%\Lamplight Nook Store` and offers to copy the installer
  version's shop over the first time it opens.
