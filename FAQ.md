# FAQ

### Is this the original Signit mod?

No. SignIt Modern is an independent reimplementation of the gameplay idea of *Signit – A mod to sign anything!* by
gearsgodmaster for Minecraft 26.3. It shares no code or assets with the original and is not affiliated with or
endorsed by its creator.

### Do players need the mod on their client?

No. Clients without the mod can join; they see the tooltip and messages in English. With the mod installed the
texts appear in the client's language (English or German).

### Is a signature proof of authenticity?

No. It is a collector feature. Operators, creative players and anyone with access to the world files can create or
edit item data. `/signit info` can tell whether the server that runs the command recorded the signature.

### Does rarity change anything in the game?

No. It is cosmetic only: no attributes, no damage, no other bonus.

### Can I sign an item twice?

Not by default: a signed item is refused without cost. The server owner can allow it with `signing.allow_resign`;
the new signature then replaces the old one.

### Why did my click not place the block / eat the food?

With an emerald in the off hand, the click is a signing attempt and the normal use is cancelled. Take the emerald out
of the off hand. Details: [How Signing Works](How-Signing-Works).

### Does SignIt Modern slow down my server?

It only does something when a player right-clicks with an emerald in the off hand; the history is written on a
background thread. There is no work per tick.

### Which file do I need?

Minecraft 26.3: the Fabric or the NeoForge file. See [Supported Versions](Supported-Versions).

### Can I use SignIt Modern in my modpack?

Yes, as long as the jar files stay exactly as published. See [License and Permissions](License-and-Permissions).

### Where do I download SignIt Modern?

Only on Modrinth and CurseForge. Files from other sources are not official.

### Something else?

See [Troubleshooting](Troubleshooting) or [report a bug](https://github.com/CptGummiball/SignItModern/issues/new/choose).
