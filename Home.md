## Using Camellia

## Dependency

```java
repositories {
    maven {
        url = "https://repo.rosewooddev.io/repository/public/"
    }
}

dependencies {
    implementation "me.lilac:camellia-fabric:${project.camellia_version}"
}
```

## Usage
Example files are provided in the repo, but further explanation is below.<br>


### Settings
Firstly, a [class implementing `SettingHolder`](https://github.com/Vekhove/Camellia/blob/fabric-26.1/src/main/java/me/lilac/camellia/SettingsExample.java) is used to hold each setting and is created on the common side like so:

```java
public final class SettingsExample implements SettingHolder {

    public static final SettingHolder INSTANCE = new SettingsExample();
    private static final List<Setting<?>> SETTINGS = new ArrayList<>();

    @Override
    public List<Setting<?>> get() {
        return Collections.unmodifiableList(SETTINGS);
    }

    private static <T> Setting<T> create(Setting.Builder<T> builder) {
        Setting<T> setting = builder.build(CamelliaExample.getInstance()); // Replace with your mod instance.
        SETTINGS.add(setting);
        return setting;
    }

    @Override
    public void save() {
        CamelliaExample.getInstance().getOrCreateConfig().save(); // Replace with your main class.
    }

    @Override
    public void reload() {
        CamelliaExample.getInstance().getOrCreateConfig().reload(); // Replace with your main class.
    }
}
```
<br>
Settings can be added to this class:

```java
public static final Setting<Integer> INTEGER_EXAMPLE =
    create(SettingBuilder.of("integer_example", Codec.INT, 5) // A unique ID for the setting, the codec to serialize, and the default value.
        .tab("primitives") // The tab this setting will be placed under. Required to display the setting in a GUI.
        .section("numbers") // The section that this setting will be placed under. Not required.
        .input(new NumberInput<>(-10, 10, 1))); // An input is required to display the setting in the GUI. 
```
<br>

A [lang file](https://github.com/Vekhove/Camellia/blob/fabric-26.1/src/main/resources/assets/camellia/lang/en_us.json) is required to translate the GUI.<br>
`setting.MOD_ID.setting_id` represents the name.
`setting.MOD_ID.setting_id.comment` represents a comment displayed when the setting is hovered.
`tab.MOD_ID.tab_id` represents the tab that settings are displayed under.
`section.MOD_ID.section_id` represents the section that settings are displayed under.
<br>


This setting can be accessed from anywhere with `YourSettingsClass.INTEGER_EXAMPLE.get()` and `YourSettingClass.INTEGER_EXAMPLE.set()` to update the value if required.<br>
Settings have other properties too:
`.hidden(true)` will hide the setting from the GUI.
`.comment(String)` allows you to define a translation key for a comment.
<br>

Your [ModInitializer](https://github.com/Vekhove/Camellia/blob/fabric-26.1/src/main/java/me/lilac/camellia/CamelliaExample.java) must implement `ConfigHolder` to create and manage the config.

```java
public class Example implements ModInitializer, ConfigHolder {

    public static final String MOD_ID = "camellia";
    private static Example instance;
    private Config config;

    @Override
    public void onInitialize() {
        instance = this;

        this.config = this.getOrCreateConfig();
        ConfigSync.init(SettingsExample.INSTANCE); // Required to sync the config.
    }

    @Override
    public Config getOrCreateConfig() {
        if (this.config != null)
            return this.config;

        File folder = FabricLoader.getInstance().getConfigDir().resolve(MOD_ID).toFile();
        folder.mkdirs();

        File file = new File(folder, "server.json"); // The name of the config file
        if (!file.exists()) {
            try {
                file.createNewFile();
            } catch (IOException e) {
                LOGGER.error(e.getMessage());
            }
        }

        return Config.builder(file).settings(SettingsExample.INSTANCE).build();
    }

    public static CamelliaExample getInstance() {
        return instance;
    }

}
```
<br>

### Client Side
Displaying your GUI requires [extending ConfigScreen](https://github.com/Vekhove/Camellia/blob/fabric-26.1/src/client/java/me/lilac/camellia/CamelliaConfigScreenExample.java)

```java
@Environment(EnvType.CLIENT)
public class ConfigScreenExample extends ConfigScreen {

    public ConfigScreenExample(Screen parent) {
        super(parent, Example.MOD_ID);
    }

    @Override
    public SettingHolder getClientSettings() {
        return ClientSettingsExample.INSTANCE;
    }

    @Override
    public SettingHolder getServerSettings() {
        return SettingsExample.INSTANCE;
    }

}
```
<br>
This can then be displayed like any other screen, or by using ModMenu:

```java
@Environment(EnvType.CLIENT)
public class ModMenuIntegrationExample implements ModMenuApi {

    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return ConfigScreenExample::new;
    }

}
```
<br>

Creating client-side settings is done the same way as before:<br>
A [class that `implements SettingHolder`](https://github.com/Vekhove/Camellia/blob/fabric-26.1/src/client/java/me/lilac/camellia/ClientSettingsExample.java), using an instance of the [ClientModInitializer](https://github.com/Vekhove/Camellia/blob/fabric-26.1/src/client/java/me/lilac/camellia/CamelliaClientExample.java).

```java
@Environment(EnvType.CLIENT)
public final class ClientSettingsExample implements SettingHolder {

    public static final SettingHolder INSTANCE = new ClientSettingsExample();
    private static final List<Setting<?>> SETTINGS = new ArrayList<>();

    public static final Setting<Color> COLOR_EXAMPLE =
            create(SettingBuilder.of("color_example", Util.HEX_COLOR_CODEC, Color.CYAN)
                    .tab("client")
                    .input(new ColorInput<>()));

    @Override
    public List<Setting<?>> get() {
        return Collections.unmodifiableList(SETTINGS);
    }

    private static <T> Setting<T> create(Setting.Builder<T> builder) {
        Setting<T> setting = builder.build(ClientExample.getInstance());
        SETTINGS.add(setting);
        return setting;
    }

    @Override
    public void save() {
        ClientExample.getInstance().getOrCreateConfig().save();
    }

    @Override
    public void reload() {
        ClientExample.getInstance().getOrCreateConfig().reload();
    }

}
```

```java
@Environment(EnvType.CLIENT)
public class CamelliaClientExample implements ClientModInitializer, ConfigHolder {

    private static CamelliaClientExample instance;
    private Config config;

    @Override
    public void onInitializeClient() {
        instance = this;

        this.config = this.getOrCreateConfig();
        ClientConfigSync.init(SettingsExample.INSTANCE); // Required for syncing.
    }

    @Override
    public Config getOrCreateConfig() {
        if (this.config != null)
            return this.config;

        File folder = FabricLoader.getInstance().getConfigDir().resolve(Example.MOD_ID).toFile();
        folder.mkdirs();

        File file = new File(folder, "client.json"); // The file name of the client settings.
        if (!file.exists()) {
            try {
                file.createNewFile();
            } catch (IOException e) {
                CamelliaExample.LOGGER.error(e.getMessage());
            }
        }

        return Config.builder(file).settings(ClientSettingsExample.INSTANCE).build();
    }

    public static CamelliaClientExample getInstance() {
        return instance;
    }

}
```

## Input Types
Input types can be used to convert an object to something that can be displayed on the screen.<br>
There are several built-in input types that automatically convert standard values.<br>
All parameters are visual only and can be bypassed when editing the files directly, this is intended to allow usability while also supporting configurability.<br>

### Check Box
A box that can be toggled.<br>
Usage: `.input(new CheckBoxInput<>())` - No parameters.<br>
List: `.input(new CheckboxInput.CheckBoxList<>(int maxEntries))` - The maximum entries allowed in the list.<br>

### Color
A detailed color picker.<br>
Usage: `.input(new ColorInput<>(boolean alpha))` - Whether this input supports alpha.<br>
List: `.input(new ColorInput.ColorList(boolean alpha, int maxEntries)`<br>

### Number
An editable text box with buttons for increasing and decreasing.<br>
Usage: `.input(new NumberInput<>(Number minValue, Number maxValue, Number step))` - The minimum value, and maximum value for this input. The step is the increase when pressing the increase/decrease button.<br>
List: `.input(new NumberInput.NumberList(Number minValue, Number maxValue, Number step, int maxEntries)`<br>
The Number value needs to be the same object type as the provided codec.<br>

### Slider
A slider to smoothly select a number.<br>
Usage: `.input(new SliderInput<>(Number minValue, Number maxValue, Number step))` - The minimum value, and maximum value for this input. The step is the increase when pressing the increase/decrease button.<br>
List: `.input(new SliderInput.SliderList(Number minValue, Number maxValue, Number step, int maxEntries)`<br>
The Number value needs to be the same object type as the provided codec.<br>

### Text Field
An editable text field.<br>
Usage: `.input(new TextFieldInput<>(int maxLength))` - The maximum length of the string.<br>
List: `.input(new TextFieldInput.TextFieldList(int maxValueLength, int maxEntries))`<br>

### Combo Box
Allows selecting between a list of values.<br>
Usage: `.input(new ComboBoxInput(List<String> entries))` - A list of entries to select from.<br>
Usage: `.input(new ComboBoxInput(StringRepresentable[] entries))` - An array of StringRepresentable values, typically found in enums.<br>
Usage: `.input(new ComboBoxInput(Identifier registryKey))` - A registry key to grab the entries from.<br>
List: `.input(new ComboBoxInput.ComboBoxList(List<String> entries, int maxEntries))` - The max entries represent the values in the list, not in the combo box.<br>
List: `.input(new ComboBoxInput.ComboBoxList(StringRepresentable[] entries, int maxEntries))` - The max entries represent the values in the list, not in the combo box.<br>
List: `.input(new ComboBoxInput.ComboBoxList(Identifier registryKey, int maxEntries))` - The max entries represent the values in the list, not in the combo box.<br>

The generic value in angled brackets is used for converting between the values, this is best seen using the ComboBox.<br>
```java
public static final Setting<EntityType<?>> REGISTRY_EXAMPLE =
    create(SettingBuilder.of("registry_example", EntityType.CODEC, EntityType.COD)
        .tab("other")
        .input(new ComboBoxInput<EntityType<?>>(Registries.ENTITY_TYPE.identifier())
            .serializer(e -> e.builtInRegistryHolder().key().identifier().toString())
            .deserializer((registry, str) -> {
                Optional<Holder.Reference<EntityType<?>>> ref = registry.lookupOrThrow(Registries.ENTITY_TYPE).get(Identifier.parse(str));
                return ref.map(Holder.Reference::value).orElse(null);
             })));
```
<br>

This setting uses the `serializer` and `deserializer` methods to convert an EntityType to a string that can be seen on the GUI.<br>
These can be used in other input types too.
