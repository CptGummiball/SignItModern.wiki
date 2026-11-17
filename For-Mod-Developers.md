# For Mod Developers

SignIt Modern 1.0 has no Java API to call – and you do not need one: signatures live in vanilla item components and
can be read from any `ItemStack` without depending on SignIt Modern. The format is described in
[Item Data Format](Item-Data-Format); the details for developers are in the
[API README](https://github.com/CptGummiball/SignItModern/blob/main/api/README.md).

Guidelines:

* **Read** the `signit_modern.signature` compound in `minecraft:custom_data`; treat unknown keys and newer `v` values
  as forward-compatible.
* **Do not write** these keys: signatures are created only by the server that runs SignIt Modern.
* Keep the `minecraft:custom_data` keys of other mods when you modify items (SignIt Modern does the same for yours).
* If your mod copies or transforms items, copying all components keeps the signature intact.

Questions or wishes for a real API: open a [feature request](https://github.com/CptGummiball/SignItModern/issues/new/choose).
