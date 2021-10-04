# Introduction

## When should I use components?

Components in Auto Dark Mode are usually sufficient to implement anything you like. If you find yourself limited by that, please go to the "Adding a new module" section. Components get called on every theme switch and do not get registered to a timer, but instead the component manager. 

## How do they function?

Auto Dark Mode runs modules on a Timer, which in turn call a switch theme instruction. This instruction checks all registered components by calling `ComponentNeedsUpdate`.

To see whether a component needs to run code. Since the timer is called periodically, it is important that this method returns `false` when no change in configuration occured since the last update.

A convention we have adhered to currently is to use a variable (or similar) in each component that tracks if it is currently in Dark Theme or Light Theme mode state.
If a user changes a component setting, this variable needs to either be updated, or set to `Unknown`

**Example for a simple component:**

- User changed a setting in a component, but the theme is still the same. However, the component needs to run to put itself back into a known state: `ComponentNeedsUpdate` returns `true`
- User switched from light to dark mode, and component is currently still in state light: `ComponentNeedsUpdate` returns `true`
- User switched from light to light (timer or maybe different setting was changed), but no changes are made to the component configuration: `ComponentNeedsUpdate` returns `false`
- All other similar cases to the one above: `ComponentNeedsUpdate` returns `false`

# Components
## How do I implement a new component?

Generally, a component consists of two things: A component class, and a settings class.
Each component class inherits from a Base class called `BaseComponent<T>`, where T denominates the Class of the Settings object.

They must be placed in `AutoDarkModeSvc\SwichComponents\Addons`

### Minimum working setup

```C#
 class MyComponentSwitch : BaseComponent<MyComponentSwitchSettings> 
 {
    // if you need a constructor, call it like this
    public MyComponentSwitch() : base() { //your code here }
    public override bool ThemeHandlerCompatibility => false;

    public override bool ComponentNeedsUpdate(Theme newTheme)
    {
        // your code here
    }
    
    protected override void HandleSwitch(Theme newTheme)
    {
        // your code here
    }

 }
```

### Override capabilities 
The three main methods/properties you need to implement to get a component to work are:
| Method or Property | Purpose |
|--------------------|-----------|
| ThemeHandlerCompatibility | true or false depending on whether you want you component to be compatible with full windows theme switching. <br/> I.e, does it add something to the native theme switching, or does it mirror a feature? For the former, set to true, for the latter, set to no. <br/> **Example:** Color filters are compatible, but not setting the apps theme |
| ComponentNeedsUpdate | This is the place to set the component update logic as mentioned before |
| HandleSwitch | The method that is called when a theme switch is invoked automatically or by a user. This is only called if ComponentNeedsUpdate returned true. You **may not** call this method on your own, unless you have a really solid explanation as to why you need this. |


The following properties and methods are availalbe to you in the base class:
| Method or Property | Purpose |
|--------------------|-----------|
| ForceSwitch | Whether the component must update. Note: This property will return back to false once a theme switch was invoked once with it |
| Settings | A settings object containing the component base settings, as well as your custom settings object |
| SettingsBefore | the same settings object, but one revision older. In case you need to detect changes in configuration in the component to set the state |

The following methods and properties are available to you to override in case you need extra functionality
```C#
    // the order in which the component is invoked when switching to light or dark mode
    public override int PriorityToLight => 30;
    public override int PriorityToDark => 30;
    

    // Used If a component needs to change its state when the config file is updated.
    // For example if a setting changes and the component would need to be called,
    // you would change it here, such that ComponentNeedsUpdate returns true next time until the component is up-to-date again.
    // you MUST call the base class method.
    // this method is called whenever the config file is updated, regardless of whether the change affects the component or not
    public override void UpdateSettingsState(object newSettings)
    {
        base.UpdateSettingsState(newSettings);
        // your code here
    }

    // called whenever the component is enabled for the first time (Settings.Enabled changes to true)
    // you MUST call the base class method on override 
    public override void EnableHook()
    {
        // your code here
        base.EnableHook();
    }

    // called whenever the component is disabled (Settings.Enabled changes to false)
    // you MUST call the base class method on override
    public override void DisableHook()
    {
        // your code here
        base.DisableHook();
    }
```

## Settings Object

Each component can either specify a settings object, or if it does not need custom settings, pass `object` into the generic type.
Example: 
- with settings: `internal class MyComponentSwitch : BaseComponent<MyComponentSwitchSettings>`
- without settings: `internal class WallpaperSwitch : BaseComponent<object>`

All settings objects must be placed in `AutoDarkModeConfig\ComponentSettings\Addons` (create directory if doesn't exist).

A settings object inherits from either `BaseSettings` or `BaseSettingsEnabled`, if the component needs to be enabled by default. Please only use the latter in agreement with the maintainers


