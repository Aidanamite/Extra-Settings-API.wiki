All of these fields can have any access modifiers (`private`, `protected`, `internal`, `public` and/or `static`)
## ExtraSettingsAPI_Settings
If this field is declared in you mod class, all the other API implementations are directed to the provided type or object. This includes API calls, API events, settings' member references and the other misc fields. The type used for the settings class can be any type.

There are 2 main ways to use this feature:
1. Have the field as a type that contains the target settings type. If you're using this method, all API event declarations and member references **must** be static.
```cs
Type ExtraSettingsAPI_Settings = typeof(MySettingsClass);
```
2. Have the field contain the instance you wish to use. You should not change the instance stored in the field while the API is loaded. This may have unexpected side-effects. Note: If the field is `null`, the API will _attempt_ to create a new instance of the type.
```cs
MySettingsClass ExtraSettingsAPI_Settings = new MySettingsClass();
```

## ExtraSettingsAPI_Loaded
This value it set to true when the API loads, then set to false if the API is unloaded
```cs
bool ExtraSettingsAPI_Loaded;
```

## ExtraSettingsAPI_Traverse
This value it set to a `Traverse` instance of the api when the API loads, then set to `null` when the API is unloaded

This was originally the way mods implemented calls to the API's methods. It's no longer needed but is still available
```cs
Traverse ExtraSettingsAPI_Traverse;
```