# iULayAcrylic theme for Windows 11 Settings Styler

One dark acrylic material for the Settings app window (AcrylicBrush with HostBackdrop, because WindhawkBlur falls back to a solid color in app windows) and its menus, flyouts and pop-ups.

The same recipe is used in every piece, so the shell looks like a single surface: blur 24, tint `#202020` at 80%, 1 px border `#26FFFFFF` (white at 15%) and corner radius 8. Companion themes with the same recipe exist for the other styler mods (taskbar flyouts, notification center and jump lists, Start menu, File Explorer menus, Settings).

**Author**: [weslleyrufinow](https://github.com/weslleyrufinow)

![Screenshot](screenshot.png)

## Notes

- Designed and tested for dark mode on Windows 11 26H2 (build 26300), Windows 11 Settings Styler version 1.2.1.
- To change the material, replace `TintOpacity="0.8"` (and `TintColor`) in all targets.

## Manual installation

To import the theme manually, follow these steps:

* Open the **Windows 11 Settings Styler** mod in Windhawk.
* Go to the **Settings** tab and select **Textual mode**.
* Copy the content below into the text box and click **Save settings**.

<details>
<summary>Content to import (click to expand)</summary>

```yaml
controlStyles:
  - target: 'SystemSettings.View.RootPage > Grid#RootPageGrid'
    styles:
      - 'Background:=<AcrylicBrush BackgroundSource="HostBackdrop" TintColor="#202020" TintOpacity="0.8" TintLuminosityOpacity="0.8" FallbackColor="#202020"/>'
  - target: 'Frame#PermanentNavRootFrame'
    styles:
      - 'Background:=<SolidColorBrush Color="#00000000"/>'
  - target: 'Microsoft.UI.Xaml.Controls.NavigationView#PermanentNavigationView > Grid#RootGrid'
    styles:
      - 'Background:=<SolidColorBrush Color="#00000000"/>'
  - target: 'Microsoft.UI.Xaml.Controls.NavigationView#PermanentNavigationView > Grid#RootGrid > Grid'
    styles:
      - 'Background:=<SolidColorBrush Color="#00000000"/>'
  - target: 'Grid#ContentRoot'
    styles:
      - 'Background:=<SolidColorBrush Color="#00000000"/>'
  - target: 'Grid#TitleBar'
    styles:
      - 'Background:=<SolidColorBrush Color="#00000000"/>'
  - target: 'Border#TitleBarBackground'
    styles:
      - 'Background:=<SolidColorBrush Color="#00000000"/>'
  - target: 'Windows.UI.Xaml.Controls.MenuFlyoutPresenter > Windows.UI.Xaml.Controls.Border'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush:=<SolidColorBrush Color="#26FFFFFF" />'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Windows.UI.Xaml.Controls.FlyoutPresenter'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush:=<SolidColorBrush Color="#26FFFFFF" />'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Windows.UI.Xaml.Controls.Canvas > Windows.UI.Xaml.Controls.Border#PopupBorder'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush:=<SolidColorBrush Color="#26FFFFFF" />'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
themeResourceVariables:
  - 'WindowCaptionBackground@Dark=#00000000'
  - 'WindowCaptionBackground@Light=#00000000'
  - 'WindowCaptionBackgroundDisabled@Dark=#00000000'
  - 'WindowCaptionBackgroundDisabled@Light=#00000000'
  - 'SolidBackgroundFillColorBase@Dark=#00000000'
  - 'SolidBackgroundFillColorBase@Light=#00000000'
  - 'SolidBackgroundFillColorSecondary@Dark=#00000000'
  - 'SolidBackgroundFillColorSecondary@Light=#00000000'
  - 'ApplicationPageBackgroundThemeBrush@Dark=#00000000'
  - 'ApplicationPageBackgroundThemeBrush@Light=#00000000'
```

</details>
