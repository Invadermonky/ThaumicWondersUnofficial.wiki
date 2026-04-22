# Osmotic Enchanter

---

## CraftTweaker

### Importing
```zenscript
import mods.thaumicwonders.OsmoticEnchanter;
```

### Adding Recipes
Adds a recipe for the given enchant. There can only be one recipe per enchantment, additional recipes will overwrite previous entries.
```zenscript
//mods.thaumicwonders.OsmoticEnchanter.addRecipe(IEnchantmentDefinition iEnchantment, CTAspectStack[] aspectStacks, @Optional String resourceLocation);
mods.thaumicwonders.OsmoticEnchanter.addRecipe(<enchantment:minecraft:smite>, [<aspect:aversio> * 30, <aspect:mortuus> * 30]);
mods.thaumicwonders.OsmoticEnchanter.addRecipe(<enchantment:minecraft:smite>, [<aspect:aversio> * 30, <aspect:mortuus> * 30], "thaumicwonders:textures/enchants/smite.png");
```

### Removing Recipes
Removing a recipe by enchantment.
```zenscript
//mods.thaumicwonders.OsmoticEnchanter.removeRecipe(IEnchantmentDefinition iEnchantment);
mods.thaumicwonders.OsmoticEnchanter.removeRecipe(<enchantment:minecraft:smite>);
```

### Removing All Recipes
```zenscript
//mods.thaumicwonders.OsmoticEnchanter.removeAll();
mods.thaumicwonders.OsmoticEnchanter.removeAll();
```

---

## GroovyScript
### Importing
```groovy
import mods.thaumicwonders.OsmoticEnchanter
```

### Adding Recipes
Adds a recipe for the given enchant. There can only be one recipe per enchantment, additional recipes will overwrite previous entries.
```groovy
//mods.thaumicwonders.OsmoticEnchanter.addRecipe(Enchantment enchantment, ResourceLocation texture, AspectStack... aspectStacks)
mods.thaumicwonders.OsmoticEnchanter.addRecipe(enchantment('minecraft:smite'), resource('thaumicwonders', 'textures/enchants/smite.png'), aspect('aversio') * 30, aspect('mortuus') * 30)
```

### Removing Recipes
Removing a recipe by enchantment.
```groovy
//mods.thaumicwonders.OsmoticEnchanter.removeRecipe(Enchantment enchantment)
mods.thaumicwonders.OsmoticEnchanter.removeRecipe(enchantment('minecraft:smite'))
```

### Removing All Recipes
```groovy
//mods.thaumicwonders.OsmoticEnchanter.removeAll()
mods.thaumicwonders.OsmoticEnchanter.removeAll()
```