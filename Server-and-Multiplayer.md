# Server and Multiplayer

## Installation

| Setup | Install SignIt Modern on |
|---|---|
| Dedicated server | the server (`mods/`) – that is enough |
| Singleplayer | your game |
| LAN world | the game of the player who opens the world |
| Players' clients | optional: only needed to see the texts in the player's own language |

Requirements: Minecraft 26.3, Java 25, and either Fabric Loader ≥ 0.20.1 with Fabric API ≥ 0.166.2+26.3 or
NeoForge ≥ 26.3.0.109.

## Players without the mod

SignIt Modern adds no items, blocks or network channels. Signatures use only normal item data and the texts are sent
with an English fallback, so:

| Player's client | Can join | Sees |
|---|---|---|
| with SignIt Modern | yes | tooltip and messages in English or German |
| same loader, without SignIt Modern | yes | English texts |
| unmodified vanilla client | yes | English texts |

All three combinations were tested for 1.0.0 on Fabric and NeoForge servers (see [Supported Versions](Supported-Versions)).

## Languages

English and German. The language follows the **player's** game language (when the mod is installed on that
player's client), not the server's, so players with different languages see the same item in their own language.

## Permissions

Vanilla operator levels: signing is open to everyone by default (`signing.permission_level = 0`), the operator
commands need level 2. See [Commands](Commands).

## Performance

Signing happens only when a player right-clicks with an emerald in the off hand; there is no work per tick. Ledger
writes run on their own thread. No benchmark numbers are published.

## Fair-play notes for server owners

* A signature is a collector feature, not a proof of authenticity: operators, players in creative mode (who can
  create any item) and anyone with access to the server files can create or edit item data.
* `/signit info` tells you whether **your** server recorded a signature; use it before trading valuable "signed"
  items.
* For trading servers consider `cost.free_in_creative = false` and keeping players out of creative mode.
