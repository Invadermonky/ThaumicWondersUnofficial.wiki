# Crafttweaker

```zenscript
import mods.thaumicwonders.MeatyOrb;
```
## Add Recipes
Add a new meat drop.
```zenscript
//mods.thaumicwonders.MeatyOrb.add(IItemStack stack, int weight);
mods.thaumicwonders.MeatyOrb.add(<minecraft:rotten_flesh>, 15);
```

## Remove Recipes
Remove a specific meat drop.
```zenscript
//mods.thaumicwonders.MeatyOrb.remove(IItemStack);
mods.thaumicwonders.MeatyOrb.remove(<minecraft:beef>);
```

Remove all meat drops.
```zenscript
//mods.thaumicwonders.MeatyOrb.removeAll();
mods.thaumicwonders.MeatyOrb.removeAll();
```

# GroovyScript

```zenscript
import mods.thaumicwonders.MeatyOrb;
```
## Add Recipes
Add a new meat drop.
```zenscript
//mods.thaumicwonders.MeatyOrb.add(ItemStack stack, int weight)
mods.thaumicwonders.MeatyOrb.add(item('minecraft:rotten_flesh'), 15)
```

## Remove Recipes
Remove a specific meat drop.
```zenscript
//mods.thaumicwonders.MeatyOrb.remove(ItemStack stack)
mods.thaumicwonders.MeatyOrb.remove(item('minecraft:beef'))
```

Remove all meat drops.
```zenscript
//mods.thaumicwonders.MeatyOrb.removeAll()
mods.thaumicwonders.MeatyOrb.removeAll()
```
