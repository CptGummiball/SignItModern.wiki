# How Signing Works

## The basic move

| Hand | What you hold |
|---|---|
| Main hand | the item to sign (any item) |
| Off hand | emeralds (default cost: 1) |

**Right-click** – in the air, on a block or on a mob. The server checks the rules below and, if everything is fine,
takes the emeralds and signs the item. You get a short chat message and hear a sound (Epic and Legendary signatures
play an extra level-up sound).

## What the item gets

Four lines are added **below** any lore the item already has:

```
Signed by: Alex
Signed on: 2026-11-17 14:03 UTC
Rarity: Rare
Signature ID: A8F3C2D1
```

* **Signed by** – your name at the moment of signing.
* **Signed on** – date and time in UTC (the same for every player in the world, whatever their time zone).
  German clients with the mod show `Signiert am: 17.11.2026 14:03 UTC`.
* **Rarity** – rolled once, coloured, see [Rarity](Rarity).
* **Signature ID** – the first 8 characters of the unique signature id; `/signit info` shows the full id.

The server owner can hide the time, the rarity line or the id line for new signatures
([Configuration](Configuration)).

**Everything else stays:** enchantments, custom names, damage/durability, existing lore, and data that other mods
store on the item. A signed sword hits exactly like before, a signed pickaxe mines exactly like before.

## Rules

| Situation | What happens | Emeralds |
|---|---|---|
| Off hand holds no emerald | nothing – the click works normally (eat, place, open, …) | – |
| Main hand empty | nothing | – |
| Item already signed | "This item has already been signed." | not taken |
| Not enough emeralds for the configured cost | "You need N emeralds in your off hand to sign." | not taken |
| Stack of several items, a free inventory slot exists | one item is split off, signed and put into the free slot; the rest stays in your hand | taken |
| Stack of several items, **no** free slot | "No free inventory slot for the signed item." – nothing changes | not taken |
| Single item | signed in place, no free slot needed | taken |
| Creative mode | signed for free (default) | not taken |
| Item on the server's blacklist / not on its whitelist | "This item cannot be signed." | not taken |
| Signing needs a permission level you do not have | "You are not allowed to sign items." | not taken |
| Server set "sneak to sign" and you are not sneaking | nothing – the click works normally | – |

Messages about a refusal appear above the hotbar; the success message appears in chat.

## Placeable and usable items

When the click becomes a signing attempt (item in hand + emerald in off hand), the normal use of that click is
**cancelled on the server**:

* a block in your hand is **not placed**,
* food is **not eaten**, a bow is not drawn,
* a chest, door or lever you clicked is **not used**,
* a mob you clicked is **not** interacted with (no name tag applied, no trade opened).

Your game may show the action for a split second (for example a block that vanishes again); the server corrects it
immediately. To use an item normally, take the emerald out of your off hand – or ask the server owner to turn on
`signing.require_sneak`.

## One click, one signature

A single right-click reaches the server as several messages (for the block or mob you aimed at, for the item, for
both hands), and holding the button repeats the click. SignIt Modern handles only the first one: for half a second
(`signing.cooldown_ticks = 10`) further clicks of the same player are ignored. That is why holding the button signs
exactly once, and why a click directly after signing may not do anything.
