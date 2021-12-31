# Modifying Mobs on Spawn
You can access entity objects when they spawn by calling 
MobSpawnListener#registerMobSpawnHandler
Here's an example:
`registerMobSpawnHandler(EntityZombie.class, ViciousCore.MODID,false, (zombie) ->{`
            `zombie.setHeldItem(EnumHand.MAIN_HAND, new ItemStack(Items.DIAMOND_AXE,1));`
        `});`

When a mob spawns for the first time, the lambda code will be ran.