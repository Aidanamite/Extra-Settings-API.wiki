When the API loads, the method body is completely replaced, so you may choose to add a warning message in the method body to inform the end-user that they are missing the Extra Settings API. The method body is also restored back to its original code when the API unloads.

API calls can have any access modifiers (`public`, `private`, `protected` or `internal`) and can be either static or non-static. The only things that matter is the name (names are case insensitive) and parameter and return types.

The reason it's recommended to include the `NoInlining` option of API calls is to avoid the JIT compiler trying to optimize the function calls, and decides that their code is simple enough to not need to be called at all, resulting in them being unaffected by the API replacing the method body. **TLDR**: it makes the API calls more reliable

Getter/Setter Note: if the setting specified by a getter or setter does not exist, a NullReferenceException will be thrown
# Getters
## bool GetCheckboxState(string)
This function can be used to get the current value of a checkbox setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public bool ExtraSettingsAPI_GetCheckboxState(string settingName) => false;
```

## int GetComboboxSelectedIndex(string)
This function can be used to get the current selected index of a combobox/dropdown setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public int ExtraSettingsAPI_GetComboboxSelectedIndex(string settingName) => -1;
```

## string GetComboboxSelectedItem(string)
This function can be used to get the text of the selected item of a combobox/dropdown setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string ExtraSettingsAPI_GetComboboxSelectedItem(string settingName) => null;
```

## string[] GetComboboxContent(string)
This function can be used to get the current list of items of a combobox/dropdown setting.

Note: changing the contents of the returned array will _NOT_ affect the contents of the combobox

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string[] ExtraSettingsAPI_GetComboboxContent(string settingName) => null;
```

## float GetSliderValue(string)
This function can be used to get the current value of a slider setting.

Note: The value returned by this function has been rounded according to the slider's configuration.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public float ExtraSettingsAPI_GetSliderValue(string settingName) => 0;
```

## float GetSliderRealValue(string)
This function can be used to get the current value of a slider setting.

Note: The value returned by this function has _NOT_ been rounded according to the slider's configuration.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public float ExtraSettingsAPI_GetSliderRealValue(string settingName) => 0;
```

## string GetKeybindName(string)
This function can be used to get the "button name" for the keybind instance created by a keybind setting. You can use this "button name" with the `MyInput.GetButtonDown`, `MyInput.GetButton` and `MyInput.GetButtonUp` functions to check the pressed state of both keys set in the keybind

Note: the value returned for any given setting doesn't change after the Load event so you should only need to use this function once and store the value

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string ExtraSettingsAPI_GetKeybindName(string settingName) => null;
```

## KeyCode GetKeybindMain(string)
This function can be used to get the main key of a keybind setting.

Note: you should only use this value for display purposes. It's recommended to use `GetKeybindName` for checking if the keybind has been pressed

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public KeyCode ExtraSettingsAPI_GetKeybindMain(string settingName) => KeyCode.None;
```
Aliases: `GetKeybind_main`

## KeyCode GetKeybindAlt(string)
This function can be used to get the secondary key of a keybind setting.

Note: you should only use this value for display purposes. It's recommended to use `GetKeybindName` for checking if the keybind has been pressed

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public KeyCode ExtraSettingsAPI_GetKeybindAlt(string settingName) => KeyCode.None;
```
Aliases: `GetKeybind_alt`

## Keybind GetKeybind(string)
This function can be used to get the keybind instance of a keybind setting. This contains the keybind name, main key and alt key

Note: changing the main and alt key of the keybind by setting them on the instance may have unexpected effects. It's highly recommended to use the appropriate API calls to set them instead

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public Keybind ExtraSettingsAPI_GetKeybind(string settingName) => null;
```

## string GetInputValue(string)
This function can be used to get the current entered text of a input setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string ExtraSettingsAPI_GetInputValue(string settingName) => null;
```

## string[] GetButtons(string)
This function can be used to get the current set of buttons of a multibutton setting.

Note: changing the contents of the returned array will _NOT_ affect the buttons

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string[] ExtraSettingsAPI_GetButtons(string settingName) => null;
```

## string[] GetDataNames(string)
This function can be used to get the current set of keys of a data setting.

Note: changing the contents of the returned array will _NOT_ affect the stored data

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string[] ExtraSettingsAPI_GetDataNames(string settingName) => null;
```

## string GetDataValue(string,string)
This function can be used to get the current value stored to a key in a data setting.

Note: if the key does not exist in the data, an empty string is returned

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string ExtraSettingsAPI_GetDataValue(string settingName, string key) => null;
```

## string GetSettingText(string)
This function can be used to get the display text of any setting that has a label.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public string ExtraSettingsAPI_GetSettingText(string settingName) => null;
```
Aliases: `GetSettingsText`, `GetText`

# Setters

## void SetCheckboxState(string,bool)
This function can be used to set the value of a checkbox setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetCheckboxState(string settingName, bool value) { }
```

## void SetComboboxSelectedIndex(string,int)
This function can be used to set the selected index of a combobox/dropdown setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetComboboxSelectedIndex(string settingName, int index) { }
```

## void SetComboboxSelectedItem(string,string)
This function can be used to set the selected item of a combobox/dropdown setting. This will search the current set of items in the combobox and set the index to the first matching item it finds, however if the item is not found, this function will do nothing.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetComboboxSelectedItem(string settingName, string value) { }
```

## void SetComboboxContentKeepItem(string,string[])
This function can be used to set the current list of items of a combobox/dropdown setting.

This will search the new list of items for the previously selected item and changed the selected index to the position of the found item. If the item is not found, the first item in the list will be selected.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetComboboxContentKeepItem(string settingName, string[] items) { }
```
Aliases: `SetComboboxContent`

## void SetComboboxContentKeepIndex(string,string[])
This function can be used to set the current list of items of a combobox/dropdown setting.

This attempt to reselect the previously selected index. If the index is outside the range of items, the first item in the list will be selected.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetComboboxContentKeepIndex(string settingName, string[] items) { }
```

## void SetComboboxContentAndItem(string,string[],string)
This function can be used to set the current list of items and selected item of a combobox/dropdown setting.

This will search the new list of items for the item specified and changed the selected index to the position of the found item. If the item is not found, the first item in the list will be selected.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetComboboxContentAndItem(string settingName, string[] items, string value) { }
```

## void SetComboboxContentAndIndex(string,string[],int)
This function can be used to set the current list of items and selected item of a combobox/dropdown setting.

This attempt to select the specified index. If the index is outside the range of items, the first item in the list will be selected.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetComboboxContentAndIndex(string settingName, string[] items, int index) { }
```

## void AddComboboxContent(string,string)
This function can be used to append a single item to a combobox/dropdown setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_AddComboboxContent(string settingName, string item) { }
```

## void ResetComboboxContentKeepItem(string)
This function can be used to reset the list of items of a combobox/dropdown setting back to the initial list of items.

This will search the new list of items for the previously selected item and changed the selected index to the position of the found item. If the item is not found, the first item in the list will be selected.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_ResetComboboxContentKeepItem(string settingName) { }
```
Aliases: `ResetComboboxContent`

## void ResetComboboxContentKeepIndex(string)
This function can be used to reset the list of items of a combobox/dropdown setting back to the initial list of items.

This attempt to reselect the previously selected index. If the index is outside the range of items, the first item in the list will be selected.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_ResetComboboxContentKeepIndex(string settingName) { }
```

## void SetSliderValue(string,float)
This function can be used to set the value of a slider setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetSliderValue(string settingName, float value) { }
```

## void SetKeybindMain(string,KeyCode)
This function can be used to set the main key of a keybind setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetKeybindMain(string settingName, KeyCode value) { }
```
Aliases: `SetKeybind_main`

## void SetKeybindAlt(string,KeyCode)
This function can be used to set the secondary key of a keybind setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetKeybindAlt(string settingName, KeyCode value) { }
```
Aliases: `SetKeybind_alt`

## void SetInputValue(string,string)
This function can be used to set the entered text of a input setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetInputValue(string settingName, string value) { }
```

## void SetButtons(string,string[])
This function can be used to set the set of buttons of a multibutton setting.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetButtons(string settingName, string[] buttonNames) { }
```

## void SetDataValue(string,string,string)
This function can be used to set or add a value to a data setting.

Note: if the key already exists in the data, its value is replaced, if not, a new value is added

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetDataValue(string settingName, string key, string value) { }
```

## void SetDataValues(string,Dictionary<string,string>)
This function can be used to set the values of a data setting.

Note: This will entirely replace the data stored for the setting

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetDataValues(string settingName, Dictionary<string, string> values) { }
```

## void SetSettingText(string,string)
This function can be used to set the display text of any setting that has a label.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_SetSettingText(string settingName, string text) { }
```
Aliases: `SetSettingsText`, `SetText`
# Other
## void ResetAllSettings()
This function will reset the values of all of your mod's settings back to their initial values.

Note: This will only affect _your_ settings, not other mod's

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_ResetAllSettings() { }
```
Aliases: `ResetSettings`

## void ResetSetting(string)
This function will reset the value of any settings back to its initial value(s).

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_ResetSetting(string settingName) { }
```

## void ResetSplitSettings()
This function can be used in world to reset all your "split" settings values to their global values.

Note: This will only affect _your_ settings, not other mod's

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_ResetSplitSettings() { }
```

## void ResetSplitSetting(string)
This function can be used in world to reset a "split" setting's value(s) to its global value(s).

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_ResetSplitSetting(string settingName) { }
```

## void CheckSettingVisibility()
This function rechecks the visibility of all your mod's settings.

Note: Setting visibility is rechecked when the settings are opened so you'll only need to use this if you have settings with "custom" visibility behaviours that can change while the settings menu is open.

Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public void ExtraSettingsAPI_CheckSettingVisibility() { }
```