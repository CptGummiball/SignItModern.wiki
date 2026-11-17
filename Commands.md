# Commands

All commands start with `/signit`. Operator commands need permission level 2 (the vanilla level for game masters).

| Command | Who | What it does |
|---|---|---|
| `/signit` | everyone | short help: how to sign, current emerald cost |
| `/signit info` | everyone | full signature of the item in your main hand, plus a check against the server's ledger |
| `/signit history` | everyone | your last 10 signatures from the ledger (date, item, rarity, short id) |
| `/signit history <player>` | operators | last 10 signatures of an online player |
| `/signit reload` | operators | reload `config/signit_modern.properties` |
| `/signit config` | operators | list every setting with its current value and a short description |

## `/signit info`

```
Signature of Excalibur
Signer: Alex (00000000-0000-4000-8000-0000000000aa)
Signed: 2026-11-17T14:03:00Z
Rarity: Rare
Signature ID: a8f3c2d1-0000-4000-8000-000000000001
World: minecraft:overworld
Ledger: matches the entry recorded by this server
```

The last line compares the item with the server's [ledger](Signature-Ledger):

| Ledger line | Meaning |
|---|---|
| matches the entry recorded by this server | this server signed the item and the data on the item is unchanged |
| no entry for this signature on this server | signed on another server or world, signed while the ledger was off, or the item data was created by hand |
| the item data differs from the recorded entry | an entry with this id exists, but signer, time or rarity on the item were changed |
| disabled on this server | the server owner switched the ledger off |

"The signature data of this item is damaged or invalid" means the item carries SignIt data that cannot be read
(edited by hand). Such an item counts as signed and cannot be signed again.

## `/signit reload`

Reads the config file again and writes it back with all keys and comments. Invalid values are replaced by their
defaults; the reply says how many problems were found, the server log lists them. Ledger settings
(`ledger.enabled`, `ledger.backend`) take effect after a server restart.

## Permissions

SignIt Modern uses the vanilla operator levels. Signing itself is open to everyone by default; the server owner can
require a level with `signing.permission_level` (see [Configuration](Configuration)).
