API events can have any access modifiers (`public`, `private`, `protected` or `internal`) and can be either static or non-static. The only things that matter is the name (names are case sensitive) and parameter types. The declared return types don't matter but some events expect return values and those values to be one of a list of possible types

## ExtraSettingsAPI_Load()
This event occurs just after the API initializes the mod's settings and loads the saved values.

This event will ignore any returned values.

## ExtraSettingsAPI_Unload()
This event occurs just before the API unloads.

This event will ignore any returned values.

## ExtraSettingsAPI_WorldLoad()
This event occurs just after the API loads world specific saved values.

This event will ignore any returned values.

## ExtraSettingsAPI_WorldUnload()
This event occurs just before the API unloads world specific settings.

This event will ignore any returned values.

## ExtraSettingsAPI_SettingsOpen()
This event occurs just after the player opens the settings.

This event will ignore any returned values.

## ExtraSettingsAPI_SettingsClose()
This event occurs just after the player closes the settings and the API saves the non-world specific settings.

This event will ignore any returned values.

## ExtraSettingsAPI_SettingsCreate()
This event occurs just after the API creates the settings controls for your mod.

This event will ignore any returned values.

## ExtraSettingsAPI_SettingsCreate()
This event occurs just after the API creates the settings controls for your mod.

This event will ignore any returned values.

## ExtraSettingsAPI_CreateDynamicSettings()
This event occurs during the initialization of the mod's settings.

The return value should be an list/array of `JSONObject` or json formatted `string`.

The values returned by this function are appended to the end of your settings. This is currently the only way to programmatically generate settings.

## ExtraSettingsAPI_ButtonPress(string)
This event occurs when the button of a button control (_not_ a multibutton) is clicked.

This event will ignore any returned values.

The first parameter is the name of the setting that was clicked.

## ExtraSettingsAPI_ButtonPress(string,int)
This event occurs when one of the buttons of a multibutton control is clicked.

This event will ignore any returned values.

The first parameter is the name of the setting that was clicked, the second parameter is the index of the button that was clicked

## ExtraSettingsAPI_HandleSettingVisible(string[,bool])
This event occurs when the API checks if a "custom visibility" setting should be visible.

This event must return a bool value.

The first parameter is the name of the setting that is being checked. The second parameter is optional and is a bool indicating if the player is current in-world.

## ExtraSettingsAPI_HandleSliderText(string,float)
This event occurs when a "custom" display slider's value is changed.

This event is recommended to return a string value. If a non-string is returned, `ToString` will be used to get a string from the object

The first parameter is the name of the setting that has changed. The second parameter is a float that is the new (not rounded) value of the slider.