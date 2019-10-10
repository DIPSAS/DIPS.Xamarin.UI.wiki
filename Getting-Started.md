## Installation

### By using DotNet:

`dotnet add package DIPS.Xamarin.UI`

### or NuGet

`Install-Package DIPS.Xamarin.UI`

## UI Components Usage

### Initializing
To use our UI components, you need to initialize the library to make sure the library is not removed my the linker.

#### iOS
 In the `AppDelegate.FinishedLaunching()`, add: `DIPS.Xamarin.UI.iOS.Library.Initialize();`
- [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples.iOS/AppDelegate.cs)

### Android
 In the `MainActivity.OnCreate()`, add: `DIPS.Xamarin.UI.Android.Library.Initialize();`
- [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples.Android/MainActivity.cs)

> This will include everything in the library. If you want to include only what you are using, you need to `Initialize` only the components custom renderer. Example: If you only want the `DatePicker`, call `DatePickerImplementation.Initialize();` in `AppDelegate.FinishedLaunching()` and `MainActivity.OnCreate()`.


### Custom Namespaces
> We recommend using custom namespacing to refer our UI components in XAML. This usage section will show you have to use our custom namespace. If you prefer to refer each component through its namespace, then you are free to do that. You can find the namespace for each component in its [documentation](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/The-UI-Components).

1. In your `App.xaml.cs` add `DIPS.Xamarin.UI.Library.Initialize()` in the constructor. 
  - [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/App.xaml.cs#)

2. In the desired XAML component add the namespace with a prefix in your namespaces section:
    ```xml
    xmlns:dxui="http://dips.xamarin.ui.com"
    ```
  - [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/App.xaml)

3. You can now refer the library by doing this in your XAML:
```xml
<dxui:"component">
```

Each component is documented [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/The-UI-Components).

## API Usage

No special prerequisite before using the different APIs. Each API is documented [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/The-API).