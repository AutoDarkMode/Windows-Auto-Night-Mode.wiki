Here you can find a list of limitations for the latest ADM Version **10.3.1.9**, as well as issues we are aware of that may or may not be fixed in the future:

## Behavior that is normal and not a bug
- Changing the offset of night light right after it activated may cause the theme to switch back as the switch time is moved to the past.<br/>
  We are only able to detect if night light turns on or off and the time when it changes state at the moment.
- When switching to or from daylight savings time, it may take up to 24 hours to update geopos-based suntimes, as that is the internal update rate of the location module

## Known limitations with chance of fixing in the future
- Wallpapers may not update correctly for single monitor systems that use virtual desktops

## Known limitations of things that have little chance of fixing

#### Related to Windows

##### General
- **Taskbar, Tray, Explorer and the Start menu are occasionally not updating their theme properly. This may include text and window elements / background color.** Close and open the window or press the windows key to fix it.
- Spotlight wallpaper will only work when using classic mode, not with the "pick a theme" option. There are no settings in the theme files yet for spotlight. As a result, spotlight may sometimes randomly deactivate and show a wrong or a solid black wallpaper.
- Roamed themes may cause wallpapers and Windows/Apps system theme switch to malfunction.
- The loading splash-screen color of UWP/native Windows Apps is not updating correctly.
- Negative offsets for the Windows Night Light mode are not permitted.

##### Windows 11 22H2
- Builds 22621.674 and earlier might encounter more theme switching glitches. Install **[KB5019509](https://support.microsoft.com/en-us/topic/october-18-2022-kb5019509-os-build-22621-675-out-of-band-4fdf3458-148a-46bd-b163-ecb93c282726)** or newer to improve theme switching reliability.
- Changes made to "enable accent color for titlebars and window borders" will only show up after a full theme switch instead of right away

##### Windows 10 21H1 and older
- The ignore feature on the "Pick a theme" page will not work.

#### Related to Auto Dark Mode

- Mica in the app only works when titlebar colors are disabled and only on Windows 11 22H2 and up.
- When you don't use Auto Dark Mode to switch your apps theme while having the auto switch notifications enabled, the following limitation applies: Starting the service and choosing to postpone the theme immediately will cause theme changes via our GUI to instantly trigger a full theme switch, disregarding postpone status. After this switch has been performed, all future occasions of this scenario will function as expected.