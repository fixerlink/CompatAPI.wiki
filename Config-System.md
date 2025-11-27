Each owner (e.g., compatdelight) receives a map of toggles: 

```
[compatdelight]
    create = true
    farmersdelight = false
```

Access: `compatapi.TOGGLES.get(owner).get(targetMod)
`

Checked automatically by `CompatGate.enabled(...).`