# Common Key Bindings

Using the CommonKeyBinding system, you can register a keybinding that persists on both the client and server either by making your own custom keybinds.

# Understanding the Annotations

Two annotations have been provided to make key registration easier. They are: @Mouse and @Key.
### @Mouse 
Registers a binding whose default binding is a mouse button
### @Key
Registers a binding whose default binding is a keyboard key.

To apply these annotations properly you need to understand the [Aunotamations](https://github.com/Vicious-MCModding/ViciousCore/wiki/Annotation-Automations) system.

This is an example of how a mouse or a keyboard binding can be added.
```java
public class CommonKeyBindings{
    @Mouse
    public static CommonKeyBinding VCSHOOT = new CommonKeyBinding("key.vc.shoot", 0, "key.viciouscore.category");
    @Key
    public static CommonKeyBinding WALK = new CommonKeyBinding("key.vc.walk", InputConstants.KEY_W, "key.viciouscore.category");
}
//In your initialization code:
Aunotamations.processObject(CommonKeyBindings.class)
```

### Press Detection
This key must be instantiated on both the client and the server. Once that's done... You're done! You can now get a player's key state for the binding you've registered by calling 
```java
playerEntityInstance.getCapability(VCCapabilities.KEYPRESS).isDown(commonKeyBindingInstance)
```