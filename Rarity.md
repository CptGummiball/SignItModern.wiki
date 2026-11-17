# Rarity

Every signature gets a rarity tier. It is **rolled once** when the item is signed, stored with the signature and
never re-rolled: logging out, restarting the server, moving the item or changing the config later does not change it.

| Tier | Colour | Default weight | Default chance |
|---|---|---|---|
| Common | white | 600 | 60 % |
| Uncommon | green | 250 | 25 % |
| Rare | aqua | 100 | 10 % |
| Epic | light purple | 40 | 4 % |
| Legendary | gold | 10 | 1 % |

## Cosmetic only

Rarity is a collector value. It gives **no** attributes, no extra damage, no durability, no enchantments and no
other gameplay bonus. The item's own name colour does not change either.

## Changing the chances

The weights are relative numbers in the server config (`rarity.common` … `rarity.legendary`, 0–1,000,000). Chance of a
tier = its weight ÷ sum of all weights. Examples:

| Goal | Setting |
|---|---|
| Everything Common or Legendary, 50/50 | `rarity.common = 1`, `rarity.legendary = 1`, all others `0` |
| Legendary twice as rare (0.5 %) | `rarity.legendary = 5` (rest default) |
| Turn off a tier | set its weight to `0` |

If all weights are `0`, the defaults are used and the server log says so. New weights apply to new signatures only.

## Announcements

With `messages.announce = epic` (or `legendary`) every player sees a chat line when someone signs an item of that
tier or better: `Alex signed Diamond Sword: Legendary`. Default: `none`.

## Where the tiers come from

The original project describes a rarity rating but publishes no tiers or chances. These five tiers and the default
weights are SignIt Modern's own design.
