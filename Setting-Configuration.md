Setting configurations must be declared in the mod's `modinfo.json` file.

The declarations should be contained within a "modSettings" array at the top level of the json. Like so:
```json
{
  "name": "Mod Name",
  "author": "Author Name",
  "description": "Mod Description",
  "version": "1.2.3",
  "modSettings": [
    Put your settings declarations here!
  ]
}
```
Each individual mod setting must have a "type" and "name". There may be other required values depending on the type of setting it is.

Here's a very simple example of some setting declarations:
```json
  "modSettings": [
    {
      "name": "My Checkbox",
      "type": "checkbox",
      "default": false
    },
    {
      "name": "My Input",
      "type": "input",
      "default": "some text here"
    }
  ]
```

## Common Fields
These are the fields shared by every (or almost every) setting type

Required fields:
* `name` (string): This should be treated as a unique id for the setting. you're _allowed_ to have multiple settings with the same name but it's recommended for every setting to have a unique name
* `type` (string): This is the type of the setting. Type names are case-insensitive

Optional fields:
* `text` (string): This is the name/text shown to the player in the settings. If not specified, will use the value of `name` for the display.
* `access` (string): This controls the visibility and save behaviour of the setting. Access mode is case-insensitive. If not specified, will default to `both`. The available options are:
  * `both`: Visible at all times. Saved globally
  * `mainmenu`: Only visible on the main menu (not in world). Saved globally
  * `world`: Only visible in world. Saved per-world
  * `globalworld`: Only visible in world. Saved globally
  * `worldcustom`: Only visible when in world _and_ approved by the [`HandleSettingVisibility`](https://github.com/Aidanamite/Extra-Settings-API/wiki/API-Events#handlesettingvisiblestringbool) event. Saved per-world
  * `globalcustom`: Only visible when approved by the [`HandleSettingVisibility`](https://github.com/Aidanamite/Extra-Settings-API/wiki/API-Events#handlesettingvisiblestringbool) event. Saved globally
  * `split`: Visible at all times. Saved globally _and_ per-world (only saved per-world if the value has been changed from the global value)
  * `splitcustom`: Only visible when approved by the [`HandleSettingVisibility`](https://github.com/Aidanamite/Extra-Settings-API/wiki/API-Events#handlesettingvisiblestringbool) event. Saved globally _and_ per-world (only saved per-world if the value has been changed from the global value)
  * `splitstrong`: Visible at all times. Saved globally _and_ per-world
  * `splitstrongcustom`: Only visible when approved by the [`HandleSettingVisibility`](https://github.com/Aidanamite/Extra-Settings-API/wiki/API-Events#handlesettingvisiblestringbool) event. Saved globally _and_ per-world
* `section` (string): This can be used to make a setting a child of a Section setting meaning it can only be visible if the section specified is visible and expanded. This should be set to the name of the target section. If not specified the setting will not be parented to any section.
* `member` (string): This is the name of the field or property of your mod's settings class that the setting's value should be automatically stored to. This means that any time the setting's value is changed by the player, the member will be given the new value. For most purposes, this removes the need to "get" the values manually. If the specified member is a property, it _must_ have a setter. The member can have any access modifiers (`private`, `protected`, `internal`, `public` and/or `static`). The acceptable types for the member differ between setting types, you should check the specific setting information for allowed member types.
* `memberRealtime` (bool): This controls if the setting should regularly check for changes to the member's value and update the setting's value accordingly. If enabled, this should effectively keep the member and the setting "in sync" without you needing to run any code yourself to get or set the value in the settings.
* `memberFallback` (any): This is a "parse fallback" value. In cases where a setting's value needs to be parsed to the member's type, the member is set to this value if the parse fails. If not specified, member is not changed on parse fail.
* `dontSave` (bool): If this is set to `true` the setting will not save its value. If not specified or set to any other value, setting will be saved as normal.
* `resetButton` (bool): If this is set to `true` the setting will have an additional dedicated "reset button" on it. This button will change the setting back to its default value.
* `resetSplitButton` (bool): If this is set to `true` the setting will have an additional dedicated "revert button" on it. This option is only available is you're using one of the `split` or `splitstrong` options. This button will change the setting back to its global value. This button will only be visible in-world.
* `tooltip` (string or array of strings): This can be used to add some tooltip text to the setting, like a description of how the setting works or what it does, that will appear when the user hovers the mouse over the setting's name label. If this value is specified as an array, each item of the array will be on a new line. Tooltips can use [Rich Text](https://docs.unity3d.com/2019.1/Documentation/Manual/StyledText.html)

# Setting Types
## Checkbox
This is a simple checkbox setting that the player can toggle on or off.

Optional Fields:
* `default` (bool): The default value for the checkbox. If not specified, will default to the member's value, if there isn't a member, will default to false.

Acceptable Member Types:
* Any `IConvertible` type. `bool` is recommended

Example:
```json
{
  "name": "myCheckbox1",
  "type": "checkbox",
  "text": "This is a checkbox",
  "default": false
}
```
## Slider
This is a slider setting.

Optional Fields:
* `range` (object): This contains several optional values describing the allowed values and display of said values for the slider. The available options for this field are:
  * `min` (number): This is the minimum value for the slider. If not specified, will default to 0.
  * `max` (number): This is the maximum value for the slider. If not specified, will default to 100.
  * `decimals` (number): This is the number of decimals the display for the number should be rounded to. If not specified, will default to 0.
  * `type` (string): This is the "display format" for the slider's value. If not specified, will default to `number`. Can be one of the following (case insensitive):
    * `number`: Displays the value as is.
    * `percent`: Diplays the value in the form of a percentage (1 = 100%, 0.5 = 50%). Note: if `percent` is used, the decimal rounding is increased by 2 (rounding of 0 will round to the nearest 1% (0.01), 1 will round to the nearest 0.1% (0.001)) and the default `max` is 1 instead of 100
    * `custom`: Display is controlled by the [`HandleSliderText`](https://github.com/Aidanamite/Extra-Settings-API/wiki/API-Events#handleslidertextstringfloat) event
  * `roundMode` (string): This is how the slider's value should handle rounding. If not specified, will default to `nearest`. Can be one of the following (case insensitive):
    * `lowest` or `floor`: Always round down.
    * `nearest` or `round`: Round up or down to the nearest rounded value.
    * `highest` or `ceiling`: Always round up.
  * `format` (string): This can be used to specify a custom format string (see [Custom Numeric Format Strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-numeric-format-strings) for details) to use instead of the default slider value formatting. If not specified, the value format will be determined by the other `range` properties. If you're using `custom` display type, this value is ignored.
* `default` (number): The default value for the slider. If not specified, will default to the member's value, if there isn't a member, will default to `0`. Default value will be clamped within the range of the slider
* `memberRound` (bool): This controls if the value stored to the member should have the display rounding applied. If not specified, will default to false

Acceptable Member Types:
* Any number type

Example:
```json
{
  "name": "mySlider1",
  "type": "slider",
  "text": "Some random slider",
  "default": 0.5,
  "range": {
    "type": "percent",
    "min": -1,
    "max": 2,
    "decimals": -1
  }
}
```
## Combobox
This is a simple combobox/dropdown setting.

Required Fields:
* `values` (string array): The default set of options for the combobox. Options must be strings.
Optional Fields:
* `default` (string or number): The default selected option for the combobox. Can be either the string value or index number of the option. If not specified, will default to the member's value, if there isn't a member, will default to index 0.

Acceptable Member Types:
* Any enum type. If using an enum, value will be the enum's equivilent value of the index number
* Any number type except `float` and `double`. If using a number type, value will be the index number
* `string`. If using a string, value will be the selected option's text

Note: If the combobox's content has been changed by one of the API calls, the modified content will be be saved along with the selected option. This can be cleared by using one of the "reset combobox content" API calls

Example:
```json
{
  "name": "myDropdown1",
  "type": "combobox",
  "text": "Combobox thingy",
  "values": [ "first", "second", "third" ]
  "default": "second",
  "tooltip": "feel free to pick an option. They each do... <i>something</i>"
}
```
## Keybind
This is a keybind setting that the player can set both a main and alt key for.

Optional Fields:
* `mainDefault` (string): The default main key for the keybind. This value must be a `KeyCode`. If not specified, will default to None. Docs Reference: [Unity - Scripting API: KeyCode](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/KeyCode.html)
* `altDefault` (string): The default alt key for the keybind. This value must be a `KeyCode`. If not specified, will default to None. Docs Reference: [Unity - Scripting API: KeyCode](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/KeyCode.html)

Acceptable Member Types:
* `string`. Value will be the keybind's identifier that can be used with any of the `MyInput` class functions

Note: Because the identifier for the keybind never changes, the member's value is only once during setting initialization and set back to `null` if the API is unloaded. For the same reason, enabling "memberRealtime" will have no effect

Example:
```json
{
  "name": "aKeybind",
  "type": "keybind",
  "text": "Do a thing",
  "mainDefault": "L",
  "altDefault": "Keypad0"
}
```
## Input
This is a text input setting that the player can type into.

Optional Fields:
* `mode` (string): The input mode of the input. This limits what characters are allowed in the input. If not specified, will default to `standard`. Can be any of the options listed in the unity docs (case insensitive). Docs Reference: [Unity - Scripting API: InputField.ContentType](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/UI.InputField.ContentType.html)
* `default` (string): The default value for the input. If not specified, will default to the member's value, if there isn't a member, will default to an empty string.
* `max` (number): The maximum number of characters that can be entered in the input. If less than 1 or not specified, input length will not be limited

Acceptable Member Types:
* Any number type except `float` and `double`: Only if input mode is `IntegerNumber`, `Pin` or `Alphanumeric`
* `float` or `double`: Only if input mode is `IntegerNumber`, `Pin` or `DecimalNumber`
* `string`

Example:
```json
{
  "name": "hexiInput",
  "type": "input",
  "text": "Something hexidecimal",
  "default": "0ab15F",
  "mode": "Alphanumeric",
  "max": 8,
  "tooltip": [
    "this setting is nonsense. lol.",
    "this is the second line of the tip.",
    "",
    "this is the forth line 'cause why not."
  ]
}
```
## Data
This is setting type will never show up to the user. Instead it's intended to be used as a way for mods to make use of the API's save system for custom data they may want to save.

Optional Fields:
* `default` (object): The default data for the data. Fields in the object must all be strings. If not specified, will default to the member's value, if there isn't a member, will default to an empty object.

Acceptable Member Types:
* Any `IDictionary<string, string>` type. `Dictionary<string, string>` is recommended

Note: Because this setting is never visible, the "text" field and the visibility specifics of the setting's "access" are completely ignored

Example:
```json
{
  "name": "hiddenData",
  "type": "data",
  "default": {
    "you": "can put",
    "any data": "you",
    "want": "in",
    "": "here"
  }
}
```
## Button
This is a simple button that the player can click. When the button is clicked, the [`ButtonPress(string)`](https://github.com/Aidanamite/Extra-Settings-API/wiki/API-Events#buttonpressstring) event is triggered

Notes:
* This setting type has no save data
* The "text" for the setting is displayed on the button itself
* This setting cannot have a member target

Example:
```json
{
  "name": "simpleButton",
  "type": "button",
  "text": "Pointless Button"
}
```
## MultiButton
This is a set of buttons that the player can click. When one of the buttons are clicked, the [`ButtonPress(string,int)`](https://github.com/Aidanamite/Extra-Settings-API/wiki/API-Events#buttonpressstringint) event is triggered

Optional Fields:
* `buttons` (string array): This is the initial list of button names that are on the control. If not specified, will default to an empty list

Notes:
* This setting type has no save data
* This setting cannot have a member target

Example:
```json
{
  "name": "button list",
  "type": "multibutton",
  "buttons": ["Button a", "button II", "button 3"]
}
```
## Section
This is a simple expandable section header that can be used to better organize settings

Notes:
* This setting type has no save data
* This setting cannot have a member target

Example:
```json
{
  "name": "mysection",
  "type": "section",
  "text": "Sub Section"
}
```
## Text
This is a simple text display. Use for displaying text without an interactable control of any sort

Notes:
* This setting type has no save data
* This setting cannot have a member target
```json
{
  "name": "randomLabel",
  "type": "text",
  "text": "This text does nothing",
  "section": "mysection"
}
```
## Seperator
This is literally just a thin line that you can put between settings

Notes:
* This setting type has no "text" display
* This setting type has no save data
* This setting cannot have a member target
```json
{
  "type": "seperator",
  "section": "mysection-2"
}
```