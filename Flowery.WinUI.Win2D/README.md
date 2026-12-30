# Flowery.WinUI.Win2D

Win2D mask shapes for [Flowery.WinUI](https://www.nuget.org/packages/Flowery.WinUI), the themed control library for WinUI 3 on Windows.

`DaisyMask` clips its content to a shape. The core package draws the squircle, circle and square itself.
The heart, hexagon, diamond and triangle need this package; without it they are clipped to a plain rectangle.

## Requirements

- A WinUI 3 app on .NET 10 for Windows (`net10.0-windows10.0.19041` or later)
- Windows 10 version 2004 (build 19041) or later

## Get started

Set up `Flowery.WinUI` as described in its [readme](https://github.com/tobitege/Flowery.WinUI#use-the-library), then add this package:

```powershell
dotnet add package Flowery.WinUI.Win2D
```

No further setup is needed. The masks find the package by themselves.

```xml
xmlns:daisy="using:Flowery.Controls"

<daisy:DaisyMask Variant="Heart" Width="140" Height="140">
    <Image Source="ms-appx:///Assets/photo.jpg" Stretch="UniformToFill" />
</daisy:DaisyMask>
```

For your own Composition visuals, `Flowery.Win2D.CompositionHelpers.CreateMaskGeometry` returns these four shapes as a `CompositionGeometry`.

## More

- [Mask documentation](https://github.com/tobitege/Flowery.WinUI/blob/main/llms-static/DaisyMask.md)
- [Changelog](https://github.com/tobitege/Flowery.WinUI/blob/main/CHANGELOG.md)
- [Source and issues](https://github.com/tobitege/Flowery.WinUI)

License: [MIT](https://github.com/tobitege/Flowery.WinUI/blob/main/LICENSE)
