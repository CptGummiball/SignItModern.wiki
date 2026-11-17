# Supported Versions

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 26.3 | `signit_modern-1.0.0+mc26.3-fabric.jar` | `signit_modern-1.0.0+mc26.3-neoforge.jar` |

Each file declares exactly Minecraft 26.3. There is no file that claims an open range. Other versions: use the
[version request form](https://github.com/CptGummiball/SignItModern/issues/new?template=version_request.yml).

## What "tested" means (1.0.0)

Exactly the published files (same SHA-256 checksum) went through all of this on 2026-11-17:

* **Automated:**
  * started as a dedicated server and as a client; the client also checked the English and German tooltip texts;
  * 13 SignIt Modern game tests on the game-test server (signing, tooltip, save/load, stacks, full inventory,
    duplicate clicks, permissions and filters, block and food interactions, server ledger);
  * network join tests: a dedicated server with the file, joined by a client of the same loader **without**
    SignIt Modern and by an unmodified vanilla client; an item was signed through the normal right-click path, the
    client received it and the English message and stayed connected.
* **Played by hand:** a checklist of 36 tests per loader (signing, tooltip in German, enchanted and named items,
  existing lore, stacks, full inventory, blocks, food, chests, mobs, held button, creative mode, rarity colours,
  every command, cost/blacklist/sneak/permission/announcement/JSONL settings, server restart, passing items on,
  clients without the mod, vanilla client, two players at once, separate worlds) – all passed on Fabric and NeoForge.

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | NeoForge | Java |
|---|---|---|---|---|
| 26.3 | 0.20.1 | 0.166.2+26.3 | 26.3.0.109 | 25 |

## Integrations

SignIt Modern 1.0.0 has no integrations with other mods and needs none. It uses vanilla item data, so other mods see
signed items as ordinary items with extra lore.

## Checksums (SHA-256)

| File | SHA-256 |
|---|---|
| `signit_modern-1.0.0+mc26.3-fabric.jar` | `f5942a121cefa8bd35c336835143afdae4e223dbcc3309a58b43d35981911371` |
| `signit_modern-1.0.0+mc26.3-neoforge.jar` | `0f1d001ecc6003feb5b11d2f15e2edbccefb94949fe2a6bc73422f222de9b667` |
