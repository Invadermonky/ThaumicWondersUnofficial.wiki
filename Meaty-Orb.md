# Meaty Orb

---

## Crafttweaker
### Importing
```zenscript
import mods.thaumicwonders.MeatyOrb;
```

### Adding Outputs
```zenscript
//mods.thaumicwonders.MeatyOrb.add(IItemStack stack, int weight);
mods.thaumicwonders.MeatyOrb.add(<minecraft:rotten_flesh>, 15);
```

### Removing Outputs
```zenscript
//mods.thaumicwonders.MeatyOrb.remove(IItemStack);
mods.thaumicwonders.MeatyOrb.remove(<minecraft:beef>);
```

### Removing All Outputs
```zenscript
//mods.thaumicwonders.MeatyOrb.removeAll();
mods.thaumicwonders.MeatyOrb.removeAll();
```

---

## GroovyScript
### Importing
```groovy
import mods.thaumicwonders.MeatyOrb
```
### Adding Outputs
```groovy
//mods.thaumicwonders.MeatyOrb.add(ItemStack stack, int weight)
mods.thaumicwonders.MeatyOrb.add(item('minecraft:rotten_flesh'), 15)
```

### Removing Outputs
```groovy
//mods.thaumicwonders.MeatyOrb.remove(ItemStack stack)
mods.thaumicwonders.MeatyOrb.remove(item('minecraft:beef'))
```

### Removing All Outputs
```groovy
//mods.thaumicwonders.MeatyOrb.removeAll()
mods.thaumicwonders.MeatyOrb.removeAll()
```
