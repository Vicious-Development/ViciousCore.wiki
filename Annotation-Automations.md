# Preface
When people say that "Reflection is powerful" they really never touch the full extent of its power. Accessing private Fields is good and all but why would you not talk more about a hidden secret in the java language:

## Annotations
In Java, annotations are usually used to label the purpose of certain Methods, you've likely seen your IDE apply the @Override annotation which denotes an instance of a method being overridden in a child class or have used @FunctionalInterface on one of your lambda interfaces. Ultimately these annotations do nothing but make your code more legible and the highlight the purpose of what you have written.

But using Reflection it is possible to find AnnotatedElements and apply code on them. If you've ever touched Sponge Mixins you should be familiar with the @Mixin annotation. What the annotation allows the Mixin framework to do is figure out what class you'd like to apply your Mixin class to and then use ASM to apply your Mixin class to it. The convenience of the Mixin framework cannot be understated here. It has made ASM a human understandable language using the power of Java's annotation system. So I thought I'd create a framework for annotations. Introducing:

# Aunotamations
(The name is a combination of Automation and Annotation if you're wondering)

The purpose of Aunotamations is simple: provide a framework whereby annotation processors can be created and executed during runtime. It is essential to many of ViciousCore's primary additions. The rest of this page will be dedicated to explaining how to use it.

## Applying Aunotamations

Whenever you create an object with annotated elements that you intend to be processed you need to inform Aunotamations of your intent to process them.
To do so you need to call 
```java
Aunotamation.processObject(Object o).
```
Currently this is the only way to do so.

It is important you understand what can be provided to the processor.
1. Class objects: providing Class<?> objects will process the class itself. Any static elements will have their annotations fully processed.
2. Instance objects: providing instance objects will process the instance's elements. Any non-static elements will have their annotations fully processed.

### When should Aunotamations be applied?
It depends on what the annotation does.
The @Persist annotation is used by the SyncableCompound system to automatically add a SyncableValue to the compound when the compound is initialized. So, Aunotamation.processObject(compound) should only be called after the compound has been initialized.

Meanwhile, the @Register annotation is supposed to be processed before forge registers whatever it be that you are registering. So, Aunotamation.processObject(MyRegistry.class) should be called as quickly as possible, likely in initialization code.

For your convenience, any Aunotamated systems mentioned on this wiki will have a recommended callpoint provided.

Perhaps in the future, I may consider introducing further automations for processing Aunotamations but for now I think that the best way to do it is manually.

# Benefits and Downsides
Of course every system has its benefits for use. For one, while the concept makes coding easier in the long term, creating AnnotationProcessors can take a long time. The @Register processor is one of the greatest examples of a programmer creating something very simple in a very complicated way. It allows us to shorthand registry code to a great extent.

This is an example of one of my mod's BlockEntity Registries
```java

//With Aunotamations
@Registry(Zeroenergy.MODID)
public class ZeroregistryCommon {
    @Register(TileEntityMachine.class)
    public static RegistryObject<BlockEntityType<TileEntityMachine>> tileEntityMachine;
}
//Of course, in the mod initializer, Aunotamations.processObject(ZeroregistryCommon.class) is called

//Without Aunotamations
public class ZeroregistryCommon{
    public static final DeferredRegister<BlockEntityType<?>> TILES = DeferredRegister.create(ForgeRegistries.BLOCK_ENTITY_TYPES, "zeroenergy");

    public static RegistryObject<BlockEntityType<TileEntityElectricFurnace>> tileMachineBlock= gen("tilemachineblock", TileEntityElectricFurnace::new, ZEBlocks.ELECTRICFURNACE);

    private static <T extends VCTE> RegistryObject<BlockEntityType<T>> gen(String name, BlockEntityType.BlockEntitySupplier<T> supplier, RegistryObject<Block>... blocks){
        return TILES.register(name,()->{
            Block[] attachments = new Block[blocks.length];
            for (int i = 0; i < blocks.length; i++) {
                attachments[i]=blocks[i].get();
            }
            return BlockEntityType.Builder.of(supplier, attachments).build(null);
        });
    }
}
```
What once looked bloated is now clean. But the cost to my sanity in creating such a universal system is of course massive. Just look at the RegistryAutomator code and you'll see what I mean.

Ultimately I came to the decision that annotating everything is worth it. As I have already stated, annotations allow programmers to easily read code and understand its intent. Aunotamation allows us to program intent into the annotations.

[If you are interested in creating your own Aunotamation Processors click this](https://github.com/Vicious-MCModding/ViciousLib/wiki/Annotation-Automations#creating-an-annotation-processor)

