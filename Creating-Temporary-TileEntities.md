One of the patches ViciousCore provides is an optimization to the NuclearCraft Underhaul Fission reactor. This override uses both TileEntity overwriting and TileEntity creation (in ways minecraft gets very mad about).

This system is very unstable, its only intended use is for creating Temporary Tile Entities in places where usually they wouldn't exist. These tiles won't be saved to world data so you should only be using them without the intention of storing them.

You can tell ViciousCore to create TileEntities for a block type by doing this:
```java
BlockOverrideHandler.registerTileEntity(BlockInstance, TileClass::new);
```
Be aware you should still register this Tile to the game's tile registry if you haven't already done so.

That's about it for this, DO NOT use this system to [OVERWRITE TILES](https://github.com/Vicious-MCModding/ViciousCore/wiki/Overwriting-Tile-Entities). 