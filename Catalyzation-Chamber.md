# Catalyzation Chamber

---

## Crafttweaker
### Importing
```zenscript
import mods.thaumicwonders.CatalyzationChamber;
```
### Adding Recipes
Adds a default recipe using the Alchemists Stone. Commonly used to convert ores into Native Clusters.
```zenscript
//mods.thaumicwonders.CatalyzationChamber.addAlchemistRecipe(IIngredient input, IItemStack output);
mods.thaumicwonders.CatalyzationChamber.addAlchemistRecipe(<ore:oreIron>, <thaumcraft:cluster:0>);
```

Adds a default recipe using the Transmuter's Stone. Commonly used to convert metals into other types, such as iron to gold.
```zenscript
//mods.thaumicwonders.CatalyzationChamber.addTransmuterRecipe(IIngredient input, IItemStack output);
mods.thaumicwonders.CatalyzationChamber.addTransmuterRecipe(<ore:ingotIron>, <minecraft:gold_ingot>);
```

Adds a default recipe using the Alienist's Stone. Commonly used to convert ores into Eldritch Clusters.
```zenscript
//mods.thaumicwonders.CatalyzationChamber.addAlienistRecipe(IIngredient input, IItemStack output);
mods.thaumicwonders.CatalyzationChamber.addAlienistRecipe(<ore:oreIron>, <thaumicwonders:eldritch_cluster:0>);
```

Adds a custom recipe for the Catalyzation Chamber. Input, catalyst, output and flux chance can all be controlled.
- `catalyst` will either be damaged or consumed when the recipe is processed, whichever is applicable for the item.
- `fluxChance` is determined by 1 / x, where x is the flux chance. The higher the value, the lower the chance of flux pollution. Setting this value to 0 will disable this chance.
```zenscript
//mods.thaumicwonders.CatalyzationChamber.addRecipe(IIngredient input, IIngredient catalyst, IItemStack output, int fluxChance, @Optional Aspect particleColor);
mods.thaumicwonders.CatalyzationChamber.addRecipe(<ore:stone>, <ore:gemDiamond>, <minecraft:diamond_ore>, 100);
```

### Removing Recipes
Removing a recipe by input ingredient.
```zenscript
//mods.thaumicwonders.CatalyzationChamber.removeByInput(IIngredient input, @Optional IIngredient catalyst);
mods.thaumicwonders.CatalyzationChamber.removeByInput(<ore:oreIron>);
mods.thaumicwonders.CatalyzationChamber.removeByInput(<ore:oreIron>, <thaumicwonders:alienists_stone:*>);
```

Removing a recipe by output item.
```zenscript
//mods.thaumicwonders.CatalyzationChamber.removeByOutput(IItemStack output, @Optional IIngredient catalyst);
mods.thaumicwonders.CatalyzationChamber.removeByOutput(<thaumicwonders:eldritch_cluster:0>);
mods.thaumicwonders.CatalyzationChamber.removeByOutput(<thaumicwonders:eldritch_cluster:0>, <thaumicwonders:alienists_stone:*>);
```

### Removing All Recipes
```zenscript
//mods.thaumicwonders.CatalyzationChamber.removeAll();
mods.thaumicwonders.CatalyzationChamber.removeAll();
```

---

## GroovyScript
### Importing
```groovy
import mods.thaumicwonders.CatalyzationChamber
```
### Adding Recipes
Adds a default recipe using the Alchemists Stone. Commonly used to convert ores into Native Clusters.
```groovy
//mods.thaumicwonders.CatalyzationChamber.addAlchemistRecipe(IIngredient input, IItemStack output)
mods.thaumicwonders.CatalyzationChamber.addAlchemistRecipe(ore('oreIron'), item('thaumcraft:cluster:0'))
```

Adds a default recipe using the Transmuter's Stone. Commonly used to convert metals into other types, such as iron to gold.
```groovy
//mods.thaumicwonders.CatalyzationChamber.addTransmuterRecipe(IIngredient input, IItemStack output)
mods.thaumicwonders.CatalyzationChamber.addTransmuterRecipe(ore('ingotIron'), item('minecraft:gold_ingot'))
```

Adds a default recipe using the Alienist's Stone. Commonly used to convert ores into Eldritch Clusters.
```groovy
//mods.thaumicwonders.CatalyzationChamber.addAlienistRecipe(IIngredient input, IItemStack output)
mods.thaumicwonders.CatalyzationChamber.addAlienistRecipe(ore('oreIron'), item('thaumicwonders:eldritch_cluster:0'))
```

Adds a custom recipe for the Catalyzation Chamber. Input, catalyst, output and flux chance can all be controlled.
- `catalyst` will either be damaged or consumed when the recipe is processed, whichever is applicable for the item.
- `fluxChance` is determined by 1 / x, where x is the flux chance. The higher the value, the lower the chance of flux pollution. Setting this value to 0 will disable this chance.
```groovy
//mods.thaumicwonders.CatalyzationChamber.addRecipe(IIngredient input, IIngredient catalyst, IItemStack output, int fluxChance, @Optional Aspect particleColor)
mods.thaumicwonders.CatalyzationChamber.addRecipe(ore('stone'), ore('gemDiamond'), item('minecraft:diamond_ore'), 100)
```

### Removing Recipes
Removing a recipe by input ingredient.
```groovy
//mods.thaumicwonders.CatalyzationChamber.removeByInput(IIngredient input, @Optional IIngredient catalyst);
mods.thaumicwonders.CatalyzationChamber.removeByInput(ore('oreIron'))
mods.thaumicwonders.CatalyzationChamber.removeByInput(ore('oreIron'), item('thaumicwonders:alienists_stone:*'))
```

Removing a recipe by output item.
```groovy
//mods.thaumicwonders.CatalyzationChamber.removeByOutput(IItemStack output, @Optional IIngredient catalyst);
mods.thaumicwonders.CatalyzationChamber.removeByOutput(item('thaumicwonders:eldritch_cluster:0'))
mods.thaumicwonders.CatalyzationChamber.removeByOutput(item('thaumicwonders:eldritch_cluster:0'), item('thaumicwonders:alienists_stone:*'))
```

### Removing All Recipes
```groovy
//mods.thaumicwonders.CatalyzationChamber.removeAll()
mods.thaumicwonders.CatalyzationChamber.removeAll()
```
