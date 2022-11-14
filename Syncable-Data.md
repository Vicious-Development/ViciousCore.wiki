# Preface
Anyone who has touched modding before has likely encountered the INBTSerializable interface. This is a critical part of the game's data persistence system, without it chests could not store items without losing them.
Of course though, like a lot of things in vanilla data storage is one of those things that becomes tedious for modders with complicated objectives. 

The SyncableData system has three goals:
1. Provide a data structure that automatically saves to and loads from NBT tags.
2. Put a sort of "firewall" on the server side that prevents clients from illegally modifying data.
3. Make writing data storage easy.

# Getting started

The first major component of the data storage system is the SyncableValue<?> class and the IVCNBTSerializable<?> interface.
SyncableValues must implement the methods
```java
    public void serializeNBT(CompoundTag tag, DataAccessor destination);
    public void deserializeNBT(CompoundTag tag, DataAccessor sender);
```
These are very different from vanilla serialization methods in that:
1. The 'tag' provided is the parent tag of the SyncableValue's tag, which means you are in control of what is added to/read from the parent tag.
2. A DataAccessor is also passed into the method, modification may be blocked or permitted depending on the value type. Only one SyncableValue has security implemented, the SyncableCompound will permit or block modification of its children values. For this reason the only value you should be directly modifying via packets is a SyncableCompound.

# DataAccessors
As already stated, only the SyncableCompound class takes the DataAccessor into consideration when modifying values.
4 types of accessors exist and their intended usages are listed here.

1. DataAccessor.REMOTE - The remote accessor is only used on the server when a player attempts to modify a value. You should use DataAccessor.of(player) on the server anytime a player tries to modify data via a packet.
2. DataAccessor.WORLD - This is used when the server loads or saves data to the world.
3. DataAccessor.LOCAL - This is used on the client side when a modification is made.
4. DataAccessor.FORCEREMOTE - This accessor bypasses all restrictions.

Currently the only real effect they have in ViciousCore by default is in the SyncableCompound class.

# SyncableCompound
In vanilla, multiple tags can be add to a CompoundTag. The SyncableCompound is the SyncableValue equivalent of it.

There are a lot of differences in functionality though, specifically with how it responds to DataAccessors.

### Serialization Security
When serializeNBT is called, a security check is ran and the following logic is used:
If the accessor is WORLD, then the value will be written to the tag regardless of whether it was dirty or not.
If the accessor is REMOTE, then the value will only be written to the tag if it has changed and if the value has sendRemote set to true.
In all other cases the value will be written to the tag if it has changed.

When deserializeNBT is called, a security check is ran and the following logic is used:
If the accessor is NOT REMOTE, then the value will be set from the tag.
If the accessor is REMOTE, then the value will be modified only if readRemote is true.

# Annotations
These annotations are essential to storing data. They can only be used in classes implementing ISyncableCompoundHolder.

They all extend:
```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@AllowedIn(ISyncableCompoundHolder.class)
@RequiredType(SyncableValue.class)
@ModifiedWith({Modifier.PUBLIC})
@NotModifiedWith({Modifier.STATIC,Modifier.FINAL})
public @interface SyncableAnnotation {
}
```
So they must be public, non-static, and not final, and extend SyncableValue.
An unlisted augmentation is that they must be initialized.

### @Persist extends SyncableAnnotation
Adds the value to the getData() SyncableCompound.

### @Obscured extends Persist
After addition, it sets sendRemote and readRemote to false.

### @ReadOnly extends Persist
After addition, it sets sendRemote to true

### @Controlled extends ReadOnly
Does the same thing as @ReadOnly but is intended to mark Fields which are modifiable by the client via custom packets.

### @Editable extends Persist
After addition, it sets sendRemote and readRemote to true.

### @Exposed extends SyncableAnnotation
This feature is still unstable, it creates an ExposableSyncableCompound, adds the field's value to said compound, and then adds the compound to the getData() SyncableCompound. It is going to be used to automate capability exposure to an extent...

## Recommended Point of Aunotamation processing
Aunotamation.processObject(syncablecompoundholder)

Should be called the instance getData() will return a non-null value.
(Generally this is usually once the object has been initialized)