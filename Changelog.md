# Changelog

## 1.0.0 – 2026-11-17

First release for Minecraft 26.3 (Fabric and NeoForge).

* Sign any item: item in the main hand, emerald in the off hand, right-click (air, block or mob).
* Signature with signer, UTC timestamp, unique id and rarity; four lore lines, the rest of the item stays untouched.
* Five cosmetic rarity tiers (Common 60 %, Uncommon 25 %, Rare 10 %, Epic 4 %, Legendary 1 %), configurable.
* Exactly one item per signature; stacks are split safely; full inventories abort without changes.
* Already signed items are refused without cost; one click signs once and never also places, eats or opens.
* Server-side ledger (SQLite, text-file fallback); `/signit info | history | reload | config`.
* Server-side only: clients without the mod and vanilla clients can join. English and German.
