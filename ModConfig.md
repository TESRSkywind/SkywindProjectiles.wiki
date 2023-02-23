Besides `"FormIDs"` key, [Root](#root) also may have a key for every plugin where you want to [change projectiles](#new-types). There are 3 optional keys: [Homing](#homing), [Multicast](#multicast) and [Emitters](#emitters).

Example:

```json
"Skyrim.esm": {
    "Homing": { ... },     // (OPT) Configure Homing projectiles
    "Multicast": { ... },  // (OPT) Configure Multicast projectiles
    "Emitters": { ... }    // (OPT) Configure Emitters projectiles
}
```
