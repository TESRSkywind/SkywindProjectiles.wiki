## Root

It has single [FormIDs map](#formids) and [ModConfig](#modconfig) item for every mod you want to change.

Example:

```json
{
    "FormIDs": { ... },      // (OPT) Define FormIDs map
    "Skyrim.esm": { ... },   // Configure projectiles in Skyrim.esm
    "FenixMod.esp": { ... }  // Configure projectiles in FenixMod.esp
}
```

### FormIDs

A map: string -> [Plugin formID](#plugin-formid) for more convenience.  
Keys must start with `key_`. It is useful to store and use everywhere `"key_fireballSpell"` instead of `"Skyrim.esm|0x1C789"`.

Example:

```json
"FormIDs": {
    // remember fireball spell and projectile IDs for further using
    "key_spellFireball": "Skyrim.esm|0x1C789",
    "key_projFireball": "Skyrim.esm|0x10FBED"
}
```