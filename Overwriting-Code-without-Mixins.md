### This page contains IMPORTANT information about the next pages.
Mixins are a powerful tool that uses ASM to make bytecode modifications to game code during game initialization.
If you have never used Mixins before PLEASE try using them BEFORE using this system as they are safer to use in certain circumstances. I will explain what mixins are capable of here.

1. Mixins can modify code during runtime.
2. Mixins can be used to inject code into specific locations where the code would otherwise not be present. This means that if we have code such as:
```java
int i = 0;
i+=1;
i+=2;
```
We can use mixins to inject i+=3; at any point in the code. So we could get something like this:
```java
int i = 0;
i+=1;
i+=2;
i+=3;
```
This is very oversimplified but it should be enough to understand what mixins are capable of. Mixins can be used to modify Minecraft's code, simple as that.

They have limitations though.
Mixins can't modify overridden methods. And for this reason, its impossible to inject code into TileEntity.tick() in the TileFurnace.tick() method.

This is where ViciousCore comes into play. By accessing the fields which store targeted objects, such as tile entities we can get the target objects and then convert them into our own objects with overridden methods. This is all done using Reflection (as well as some other things).

This of course has side effects and should be used very carefully. Mixins will break when using this system so ironically, this is the one time I think Sponge will tell you to use mixins before using something else.