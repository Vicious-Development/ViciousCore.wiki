## Warning! This page is for a work in progress feature in VCore 1.1.0 and may not function as intended!

One issue I had with Minecraft's key system is that the client wouldn't send keypress information to the server. This ultimately makes keypress detection on the server impossible, good news you can now!

Using the CommonKeyBinding system, you can register a keybinding that persists on both the client and server either by making your own custom keybinds or by using already existing bindings. Here's how you can do it for a custom binding:
### Instantiation
```java
    public static CommonKeyBinding MYCOOLKEY = CommonKeyBindings.add(new CommonKeyBinding("key.x.y.z.l.m.a.o", -99 , "key.modid.category"));
//-99 is the integer code for right mouse button (at least I think don't quote me, point is its the keycode)
```
### Press Detection
This key must be instantiated on both the client and the server. Once that's done... You're done! You can now get a player's key state for the binding you've registered by calling 
```java
ServerButtonPressHandler.isDown(PLAYERENTITY, Instancelocation.MYCOOLKEY)
```

***CURRENTLY VANILLA KEYS AREN'T YET IMPLEMENTED***