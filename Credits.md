# Credits

## Based on / Inspiration

> Based on the gameplay concept of **[Signit – A mod to sign anything!](https://modrinth.com/mod/signit-a-mod-to-sign-anything%21)**
> by **gearsgodmaster**. Independently reimplemented for Minecraft 26.3 Fabric and NeoForge.
> **Not affiliated with or endorsed by the original creator.**

The original mod (Minecraft 1.21.1, Fabric, server-side, All Rights Reserved) introduced the idea: hold an item and an
emerald, right-click, and the item carries your name, a timestamp and a rarity rating as a collectible.

SignIt Modern is a new, independent project written from scratch for Minecraft 26.3 using only that publicly
described gameplay. It contains no code, textures, models, texts or branding of the original and is **not** an
official port, continuation or successor. If you like the idea, please visit and support the original project too.

## Differences to the original idea

| Topic | SignIt Modern |
|---|---|
| Loaders | Fabric and NeoForge, Minecraft 26.3 |
| Signed item | the item itself is signed (no replacement item); its name stays unchanged |
| Rarity | own five tiers with configurable weights |
| Stacks | exactly one item per signature, stacks split safely |
| History | SQLite per world on a background thread, text-file fallback |
| Extras | configuration, `/signit` commands, English and German, works with clients without the mod |

## Libraries

* [SQLite JDBC](https://github.com/xerial/sqlite-jdbc) (Apache License 2.0), bundled unmodified for the ledger.

## Author

SignIt Modern by cptgummiball. Images (seal, stamp, logo) made for this project in Blockbench.
