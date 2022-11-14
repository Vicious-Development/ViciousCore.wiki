**THIS WILL BE REWRITTEN SOON**


ViciousCore allows for you to make configs that can be edited on runtime. How nice right?
Well here's how.
1. **Create an implementation of JSONConfig**
```java
public class ExampleConfig extends JSONConfig {
    private static ExampleConfig instance;
    public static ExampleConfig getInstance(){
        if(instance == null){
            instance = new ExampleConfig(YourDirectories.YourConfigPath);
            ViciousConfigManager.register(instance);
        }
        return instance;
    }
    public ExampleConfig(Path f) {
        super(f);
    }
}
```
This is known as a singleton because of the presence of the getInstance() method, you don't have to do things the same way I do but you must implement the constructor. You can get the config directory path by calling ViciousDirectories#createConfigPath.

2. **Create your config variables.**
```
public ConfigurationValue<Boolean> debug = add(new ConfigurationValue<>("DebugSettingsOn", ()->false, this).modifyOnRuntime(true).description("Enable Debug?"));
public ConfigurationValue<Boolean> debugPrintCoolStuff = add(new ConfigurationValue<>("DebugPrint", ()->false, this).modifyOnRuntime(true).description("Enable Debug Cool Stuff Printing?").parent(debug));
```
**You must call add(yourvalue) in order for the config to know it is present!**
**ConfigurationValues have a few settings you should know.**
* modifyOnRuntime: If true sets the value in game while running. If false does not.
* name: The name.
* defaultSetting: The default setting
* setting: The current setting. accessed via value()
* description: The description (Although the writer doesn't write descriptions YET).
* parent: For boolean values specifically. If the parent boolean is false, the child will return false when getBoolean() is called.

Once you instantiate your config the file will be automatically generated if it is not already present. To reload the config while the game is running call /vconfig reload