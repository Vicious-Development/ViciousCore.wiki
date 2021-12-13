# Overriding other mod's content: Overrides (Probably should rename this tbh)
Every modder knows the pain of finding something broken in other people's work. This is why ViciousCore grants the ability to modify it.
On certain event calls, VCore can execute overrides if asked to. The following events are included:
preInit, Init, postInit, ...
Ultimately using Overrides will slow down the game wherever they're run so use them wisely!
Anyways, if this system wasn't stable and at least O(n) I wouldn't have included it so with that in mind lets get started.

First, find the class that contains the field that stores the object you intend to overwrite. 
In this example, we'll be using TechReborn's centrifuge RecipeHandler because that thing is broken (no offence TR devs).

The centrifuge RecipeHandler is stored in a static field : "public static RecipeHandler centrifuge" in the Recipes class. Since this field is static, we only need to include it in our FieldRetrievalRoute.
First I'll create the field override. To do this, we need to know 1 thing: When is the target field: "centrifuge" initialized?
In this case, the field is initialized during the game Preinitialization event.
So, we have two options: 1. call the method during the init() event or 2. call it during preInitialization after TR has completed its initialization.
I like option 1 so, here's the result.
```java
public class VCoreOverrides {
   public static void init(){ //init is called on VCore preInit.
      Overrider.registerInitInjector(new FieldRetrievalRoute(
         new String[]{"techreborn.api.recipe.Recipes"}, new String[]{"centrifuge"}
      ), OverrideCentrifugeRecipeHandler::new);
   }
}
```
Now when VCore receives the game Init event, the RecipeHandler will converted into an OverrideCentrifugeRecipeHandler.
But what is the Overridden handler?
```java
public class OverrideCentrifugeRecipeHandler extends RecipeHandler implements IFieldCloner {
    public OverrideCentrifugeRecipeHandler(Object in) {
        super("");
        clone(in);
    }
```
The Overridden variant just extends the original and implements IFieldCloner. The constructor must always take in an Object and call clone() passing in the object as clone's parameter.
If you do this, your overridden variant will contain the same data as the original.
HOWEVER...
The methods don't have to be the same. Here's where you actually override.
Just override the methods from the original and fix them yourself!
That's about it. Just one thing to note, not every override will be as simple as this. If the field you intend to override is not static, you will have to access it somehow.
The only thing VCore supports is going down a class rabbit hole, here's an example of that:
```java
package bob.bam
class Klo{
    private Cat cat;
}
class Cla{
    private Klo klim;
}
class Klam{
    private static Cla cla;
}
```
In this case if we want to override the cat field in Klo, we'd need to do this:
```java
public class VCoreOverrides {
   public static void init(){ //init is called on VCore preInit.
      Overrider.registerInitInjector(new FieldRetrievalRoute(
         new String[]{"bob.bam.Klam","bob.bam.Cla","bob.bam.Klo"}, new String[]{"cla","klim,"cat"}
      ), OverrideCat::new);
   }
}
```
By doing this, we access the static cla field in Klam and get its Cla object.
We then access the Cla's klim field and get its Klo object.
We then access the Klo's cat field and get its cat object.
We then overwrite the cat field with our OverrideCat.
