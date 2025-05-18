Recommended Declaration:
```cs
[MethodImpl(MethodImplOptions.NoInlining)]
public bool ExtraSettingsAPI_GetCheckboxState(string settingName) => false;
```

This function can be used to get the current value of a checkbox setting.

Note: if the setting specified does not exist, a NullReferenceException will be thrown