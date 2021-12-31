# Modifying Mobs on Spawn
You can access entity objects when they spawn by calling 
MobSpawnListener#registerMobSpawnHandler
Here's an example:
```java
MobSpawnListener.registerMobSpawnHandler(EntityZombie.class, ViciousCore.MODID, false, (zombie)->{
            zombie.setHeldItem(EnumHand.MAIN_HAND, new ItemStack(Items.DIAMOND_AXE,1));
});
```
In this case, when a zombie spawns for the first time, the lambda code will be ran, replacing the mainhand item with a diamond axe. However, if another zombie handler is registered, and it is required, the example code will not run.