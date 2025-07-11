API events can have any access modifiers (`public`, `private`, `protected` or `internal`) and can be either static or non-static. The only things that matter is the name (names are case sensitive) and parameter types. The declared return types don't matter but some events expect return values and those values to be one of a list of possible types

Note: most of the examples shown have a log message, however it is not recommended to have excessive logging as this will bloat the console and log files making them less useful to users

## Load()
This event occurs just after the API initializes the mod's settings and loads the saved values.

This event will ignore any returned values.

Example:
```cs
void ExtraSettingsAPI_Load()
{
    setting1 = ExtraSettingsAPI_GetCheckboxState("myCheckbox");
    Log("my settings have been loaded!");
}
```
## Unload()
This event occurs just before the API unloads.

This event will ignore any returned values.

Example:
```cs
void ExtraSettingsAPI_Unload()
{
    setting1 = false;
    Log("my settings have been unloaded!");
}
```
## WorldLoad()
This event occurs just after the API loads world specific saved values.

This event will ignore any returned values.

Example:
```cs
void ExtraSettingsAPI_WorldLoad()
{
    worldsetting1 = ExtraSettingsAPI_GetComboboxSelectedIndex("a combobox");
    Log("world settings have been loaded!");
}
```
## WorldUnload()
This event occurs just before the API unloads world specific settings.

This event will ignore any returned values.

Example:
```cs
void ExtraSettingsAPI_WorldUnload()
{
    worldsetting1 = 0;
    Log("world has been unloaded. settings have been cleared :)");
}
```
## SettingsOpen()
This event occurs just after the player opens the settings.

This event will ignore any returned values.

Example:
```cs
void ExtraSettingsAPI_SettingsOpen()
{
    Log("the settings have been opened");
}
```
## SettingsClose()
This event occurs just after the player closes the settings and the API saves the non-world specific settings.

This event will ignore any returned values.

Example:
```cs
void ExtraSettingsAPI_SettingsClose()
{
    setting1 = ExtraSettingsAPI_GetCheckboxState("myCheckbox");
    Log("the settings have been closed");
}
```
## SettingsCreate()
This event occurs just after the API creates the settings controls for your mod.

This event will ignore any returned values.

Example:
```cs
void ExtraSettingsAPI_SettingsCreate()
{
    Log("My settings have been created");
}
```
## CreateDynamicSettings()
This event occurs during the initialization of the mod's settings.

The return value can be null or an `IEnumerable<>` of `JSONObject`s, `JObject`s or json formatted `string`s. this can be in the form of an array, list or other enumerable type

The values returned by this function are appended to the end of your settings. This is currently the only way to programmatically generate settings.

Example:
```cs
List<string> ExtraSettingsAPI_CreateDynamicSettings()
{
    var list = new List<string>();
    list.Add("{\"name\":\"someText\",\"type\":\"text\",\"text\":\"This is some text\"}");
    return list;
}
```
## ButtonPress(string)
This event occurs when the button of a button control (_not_ a multibutton) is clicked.

This event will ignore any returned values.

The first parameter is the name of the setting that was clicked.

Example:
```cs
void ExtraSettingsAPI_ButtonPress(string settingName)
{
    if (settingName == "button1")
        Log("the first button was clicked");
    else if (settingName == "button2")
        Log("the second button was clicked");
}
```
## ButtonPress(string,int)
This event occurs when one of the buttons of a multibutton control is clicked.

This event will ignore any returned values.

The first parameter is the name of the setting that was clicked, the second parameter is the index of the button that was clicked

Example:
```cs
void ExtraSettingsAPI_ButtonPress(string settingName, int index)
{
    if (settingName == "myButtons")
        Log($"the button {index + 1} was clicked");
}
```
## HandleSettingVisible(string[,bool])
This event occurs when the API checks if a "custom visibility" setting should be visible.

This event must return a bool value.

The first parameter is the name of the setting that is being checked. The second parameter is optional and is a bool indicating if the player is current in-world.

Example:
```cs
bool ExtraSettingsAPI_HandleSettingVisible(string settingName, bool isInWorld)
{
    if (settingName == "button1")
        return RAPI.GetLocalPlayer().PlayerScript.IsDead;
    return false;
}
```
## HandleSliderText(string,float)
This event occurs when a "custom" display slider's value is changed.

This event is recommended to return a string value. If a non-string is returned, `ToString` will be used to get a string from the object

The first parameter is the name of the setting that has changed. The second parameter is a float that is the new (not rounded) value of the slider.

Example:
```cs
string ExtraSettingsAPI_HandleSliderText(string settingName, float value)
{
    if (settingName == "exponentialSlider")
        return Math.Pow(10,value).ToString();
    return "uh oh >:(";
}
```