# Troubleshooting

### Right-click does nothing

* Is the item in the **main** hand and the emerald in the **off** hand (press `F` to swap)?
* Does the server require sneaking (`signing.require_sneak`)? Hold Shift.
* Did you just sign something? For half a second after an attempt further clicks are ignored.
* Is SignIt Modern installed on the **server** (or in your singleplayer game)? `/signit` must exist.

### "You need N emeralds in your off hand to sign."

The server's cost is higher than the emeralds in your off hand. Emeralds elsewhere in the inventory do not count.

### "No free inventory slot for the signed item."

You tried to sign one item from a stack. Free one inventory slot, or sign a single item.

### "This item cannot be signed." / "You are not allowed to sign items."

The server restricts items (whitelist/blacklist) or needs a permission level. Ask the server owner.

### I wanted to eat / place / open something, but nothing happened

With an emerald in the off hand, every right-click is a signing attempt and the normal use is cancelled. Take the
emerald out of the off hand.

### The tooltip is in English although my game is in German

German texts need SignIt Modern on **your** client as well. Without it, the server's English fallback is shown.

### The signature shows the wrong time

The time is always UTC (the same for every player). Example: 14:03 UTC is 15:03 in Berlin in winter.

### `/signit info` says "no entry for this signature on this server"

The item was signed on another server or world, while the ledger was off, or its data was written by hand.

### Server log: "SQLite ledger unavailable …, falling back to signatures.jsonl"

The SQLite driver could not be loaded on this system. Signing works normally; the history is kept in the text file
`signatures.jsonl`. Please [report it](https://github.com/CptGummiball/SignItModern/issues/new/choose) with your
operating system and the log.

### Reporting a bug

Use the [bug report form](https://github.com/CptGummiball/SignItModern/issues/new/choose) and include the jar name
(it contains the version and loader), the loader version and `logs/latest.log`.
