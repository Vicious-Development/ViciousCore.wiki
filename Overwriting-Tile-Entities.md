Once again, I will be using TechReborn as a test dummy for this system.
This bug is with the TileFusionControlComputer. The tile is intended to take 2 inputs, a left and right input. Unfortunately, the TR devs, in their unlimited wisdom don't actually check WHICH SLOT the inputs are in. So if the recipe consumes 2 diamonds and 1 coal and you put in 2 diamonds and 1 coal in, except the left slot has the coal, all the coal will be consumed and only one diamond will be consumed. This is a crime against programming.

Unfortunately for us, this isn't a problem with the recipe handler (unlike the centrifuge) but rather a problem with the tile itself and so, in order to solve the problem we need to Override the tile itself. Let's get started.

First, we need to create the overridden variant:
```java
public class OverrideTileFusionControlComputer extends TileFusionControlComputer {
    public OverrideTileFusionControlComputer(Object og){
        IFieldCloner.clone(this,og);
        lastTick = -1;
    }
    public OverrideTileFusionControlComputer() {
        super();
        lastTick = -1;
    }
    ...
}
```
Unlike before, we need two constructors to for the tile, the default constructor is what MC will call to reconstruct the TE on world load. "lastTick" is just a local variable, its not necessary you know what it does. We also need the Cloner constructor, you may notice IFieldCloner isn't implemented but is actually just called, this does the exact thing as implementing the interface as shown in the previous page. Whether or not you choose to do so or not is your choice.

We also need to patch the problem, I'm not going to show that here BUT you can see the override in the viciouscore.overrides.techreborn package if you are interested.

The next step is to register the override. Care needs to be taken here.
```java
                GameRegistry.registerTileEntity(OverrideTileFusionControlComputer.class, new ResourceLocation("techreborn", "fusion_control_computer"));
                //Doing this prevents the game from getting unnecessarily angry.
                GameRegistry.registerTileEntity(TileFusionControlComputer.class, new ResourceLocation("techreborn", "fusion_control_computer_old"));
                TileEntityOverrideHandler.registerOverrider("techreborn.tiles.fusionReactor.TileFusionControlComputer", new TileEntityOverrider(OverrideTileFusionControlComputer::new, modid, targetModid, priority));

```
First we need to register our overridden variant to the game, THEN, and this is important, we need to register the ORIGINAL variant as its own type (it doesn't have to be "<original>_old" but its good naming practice).
Then, register the overrider using
TileEntityOverrideHandler#registerOverrider providing the canonical class name, a TileEntity overrider, etc...

I'm going to explain what each value you provide does.
"techreborn.tiles.fusionReactor.TileFusionControlComputer": The canonical class name, if the class is not present no error will be thrown.
OverrideTileFusionControlComputer::new : The Function object that creates the overridden tile.
modid: your mod's id
targetModid: the target mod's id
priority: the priority of this object (irrelevant if required is true).
required (not used in this one, false by default): whether this override MUST be used.

Once you've done this, your code changes will be implemented.
