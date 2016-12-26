Universal ID Endpoint
```
getById("items", ...)
```

/items endpoint. Example: find items matching query "Senya's"
```
getItems({
    query: "Senya's"
}, ...) 
```

/craftings endpoint. Example: Find all Crystals you can craft using Artifice.
```
getCraftings({
    query: 'Crystal',
    crafting_profession: 'Artifice'
}, ...) 
```

/abilities endpoint. Example:
```
getAbilities({

}, ...) 
```

/missions endpoint. Example:
```
getMissions({
    query: ""
}, ...)
```

/npcs endpoint. Example: Fetch information on NPC Master Satele Shan.
```
SWTOR.getNPCs({
    query: "Master Satele Shan"
}, ...);
```

/codexes endpoint. Example: Fetch codex on Hoth
```
getCodexes({
    query: "Hoth"
}, ...)
```

/decorations endpoint. Example: Get all statue decorations
```
getDecorations({
    query: "Cantina"
}, ...) 
```

/reputations endpoint. Example: Get reputation for "The Voss"
```
getReputations({
    query: "The Voss"
}, ...) 
```

/strongholds endpoint. Example:
```
getStrongholds({
    query: ""
}, ...) 
```

/achievements endpoint. Example: Get achievement list to do with Warzones.
```
getAchievements({
    query: "Warzone"
}, ...) 
```

/collections endpoint. Example: Get collections which are customization based.
```
getCollections({
    query: "Customization"
}, ...) 
```

/titles endpoint. Example: Get the "Dark Council Elite" title information.
```
getTitles({
    query: "Dark Council Elite"
}, ...) 
```

/legacytitles endpoint. Example: Get legacy titles including the term "Voss".
```
getLegacyTitles({
    query: "Voss"
}, ...) 
```