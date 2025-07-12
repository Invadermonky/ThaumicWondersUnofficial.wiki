# Void Beacon

---

## Crafttweaker
### Importing
```zenscript
import mods.thaumicwonders.VoidBeacon;
```

### Adding Outputs
```zenscript
//mods.thaumicwonders.VoidBeacon.add(IItemStack stack, int weight);
mods.thaumicwonders.VoidBeacon.add(<minecraft:stone>, 15);
```

### Removing Outputs
```zenscript
//mods.thaumicwonders.VoidBeacon.remove(IItemStack stack);
mods.thaumicwonders.VoidBeacon.remove(<minecraft:stone>);
```

### Removing All Outputs
```zenscript
//mods.thaumicwonders.VoidBeacon.removeAll();
mods.thaumicwonders.VoidBeacon.removeAll();
```

---

## GroovyScript
### Importing
```groovy
import mods.thaumicwonders.VoidBeacon
```
### Adding Outputs
```groovy
//mods.thaumicwonders.VoidBeacon.add(ItemStack stack, int weight)
mods.thaumicwonders.VoidBeacon.add(item('minecraft:stone'), 15)
```

### Removing Outputs
```groovy
//mods.thaumicwonders.VoidBeacon.remove(ItemStack stack)
mods.thaumicwonders.VoidBeacon.remove(item('minecraft:stone'))
```

### Removing All Outputs
```groovy
//mods.thaumicwonders.VoidBeacon.removeAll()
mods.thaumicwonders.VoidBeacon.removeAll()
```
