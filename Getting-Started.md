# Getting Started

## Install

1. Minecraft **26.3** with **Fabric** (Fabric Loader ≥ 0.20.1 and Fabric API ≥ 0.166.2+26.3) or **NeoForge**
   (≥ 26.3.0.109), Java 25.
2. Put the matching SignIt Modern jar into the `mods` folder – on a server only the server needs it
   ([Server and Multiplayer](Server-and-Multiplayer)).

| Loader | File |
|---|---|
| Fabric | `signit_modern-1.0.0+mc26.3-fabric.jar` |
| NeoForge | `signit_modern-1.0.0+mc26.3-neoforge.jar` |

## Your first signature

1. Hold the item you want to sign in your **main hand**.
2. Hold an **emerald** in your **off hand** (press `F` to swap hands).
3. **Right-click.**

One emerald is used. The item gets the lines *Signed by*, *Signed on* (UTC), *Rarity* and *Signature ID*, a chat
message confirms it. Everything else on the item stays as it was.

## Tips

* From a stack, one item is signed and put into a free slot – keep one slot free.
* While an emerald is in your off hand, a right-click always tries to sign. Move the emerald away to eat, build or
  open chests normally (or ask the server owner to turn on "sneak to sign").
* `/signit info` shows the full signature of the held item and whether this server recorded it;
  `/signit history` lists your last signatures.
* Rarity is purely cosmetic: Common 60 %, Uncommon 25 %, Rare 10 %, Epic 4 %, Legendary 1 % (server defaults) –
  see [Rarity](Rarity).
* All rules in detail: [How Signing Works](How-Signing-Works).
