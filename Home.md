# Adding Materials
To add a new tool material (ex. Carbon), you can use the KubeJS startup event: 

```
GTCEuStartupEvents.registry("gtceu:material", e => {
    GTMaterials.Carbon.setProperty(PropertyKey.TOOL, ToolProperty.Builder.of(0, 1, 64, 1).build()) //harvestSpeed, attackDamage, durability, harvestLevel
})
```

# Modifying Materials
* If you do not want a GT material to have a Tinker's material counterpart, you can add it to the `ignoredGTMaterials` array in the config.
* If you want to change stats/traits for a certain GT material, you need to add the material to either the `ignoredGTMatStats` or `ignoredGTMatTraits` config arrays. Then, following the tinker's construct [wiki](https://slimeknights.github.io/docs/json/materials/), you can add stats or traits via a json.