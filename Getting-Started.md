## Installation

### By using DotNet:

`dotnet add package DIPS.Xamarin.UI`

### or NuGet

`Install-Package DIPS.Xamarin.UI`

## API and UI Components Usage

### Initializing

#### Shared code (PCL):
> :point_right:  We recommend using custom namespacing to refer our UI components in XAML. This usage section will show you have to use our custom namespace. If you prefer to refer each component through its namespace, then you are free to do that.

1. In your `App.xaml.cs` add `DIPS.Xamarin.UI.Library.Initialize()` in the constructor. 
  - [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/c888bbebe71c3cb35debcc793da82de1dcacfcbc/src/Samples/DIPS.Xamarin.UI.Samples/App.xaml.cs#L11)

2. In the desired XAML component add the namespace with a prefix in your namespaces section:
    ```xml
    xmlns:dxui="http://dips.xamarin.ui.com"
    ```
  - [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/c888bbebe71c3cb35debcc793da82de1dcacfcbc/src/Samples/DIPS.Xamarin.UI.Samples/App.xaml#L6)

3. You can now refer the library by doing this in your XAML:
```xml
<dxui:"desired-component">
```
#### iOS
 In the `AppDelegate.FinishedLaunching()`, add: `DIPS.Xamarin.UI.iOS.Library.Initialize();`
- [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/c888bbebe71c3cb35debcc793da82de1dcacfcbc/src/Samples/DIPS.Xamarin.UI.Samples.iOS/AppDelegate.cs#L26)

#### Android
 In the `MainActivity.OnCreate()`, add: `DIPS.Xamarin.UI.Android.Library.Initialize(this);`
- [Example](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/3ab68725752dfd5c37fb0cd7e7becc9e36dcff46/src/Samples/DIPS.Xamarin.UI.Samples.Android/MainActivity.cs#L31)

### Preview Features

Features that are in preview or are experimental can be enabled by either setting the relevant property to `true` *or* calling the `EnableFeature(string previewFeature)` in the `DIPS.Xamarin.UI.Library.PreviewFeatures` namespace. 

Available preview features are displayed in each component's page.
