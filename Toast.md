## Toast Control

Namespace: `DIPS.Xamarin.UI.Controls.Toast`

A Toast view appears over the active page. Commonly used to give feedback to users of certain activities. The user can also interact with the Toast.

Only one Toast will be displayed at a given time in the active page. If a toast is set to display while there is a previous toast on the active Page, the previous toast will be closed immediately allowing way to display the new toast.

The displaying Toast will hide when moving away from the active Page.

Source Code can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/DIPS.Xamarin.UI/Controls/Toast)

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/Toast/ToastPage.xaml)

> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started)

### Example usage

Import the Toast control with the following using statement:

```C#
using DIPS.Xamarin.UI.Controls.Toast;
```

#### Initialize the Toast

First, the Toast control should be `Initialized`. It is ideal to do it in the `App.xaml.cs` file.

```C#
public App()
{
    InitializeComponent();
    // some code
    Toast.Current.Initialize();
    // some code
}
```

> :point_right: `Initialize` will not be needed in most cases, however if the Toast is hiding the underlying content, you have to invoke `Initialize`.

#### Display the Toast

The `DisplayToast` method displays the Toast in the currently Active page. This method has two overloads.

Both methods intake a `string`, which will be the displayed **Text**. [`ToastOptions`](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Toast#toastoptions-properties) is used to set the basic options for the Toast and [`ToastLayout`](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Toast#toastlayout-properties) is used to define the layout of the Toast.

The first overload is,

```C#
var options = new ToastOptions();
var layout = new ToastLayout();

Toast.Current.DisplayToast("Hello World!", options, layout);
```

in here, `options` and `layout` are optional parameters. So the toast can also be displayed via,

```C#
Toast.Current.DisplayToast("Hello World!");
```

This will display the Toast with the given text in default settings.

You can also display the toast using another overloaded method,

```C#
Toast.Current.DisplayToast("Hello World!", options => { }, layout => { });
```

This is a complete example of displaying the Toast,

```C#
var options = new ToastOptions {
    ToastAction = async () =>
    {
        // something
        await Toast.Current.HideToast();
    },
    DisplayAnimation = toast =>
    {
        toast.TranslationY -= 50;
        return toast.TranslateTo(0, toast.TranslationY + 50, 500, Easing.Linear);
    },
    CloseAnimation = toast => toast.TranslateTo(0, -(toast.TranslationY + 50), 500, Easing.Linear),
    Duration = 5000
};

var layout = new ToastLayout {
    BackgroundColor = Color.DodgerBlue,
    CornerRadius = 10,
    FontFamily = "Arial",
    FontSize = 12,
    HasShadow = true,
    HorizontalMargin = 25,
    LineBreakMode = LineBreakMode.TailTruncation,
    MaxLines = 2,
    Padding = new Thickness(20, 10),
    PositionY = 20,
    TextColor = Color.White
};

Toast.Current.DisplayToast("Hello World!", options, layout);
```

#### Hide the Toast

The following method simply hides the Toast displaying on the active Page.

```C#
Toast.Current.HideToast();
```

### Look and feel

#### On iOS

![toast_ios_demo](https://user-images.githubusercontent.com/8718745/89001526-18fb0000-d318-11ea-83d3-1f0fccc7f0bb.gif)

#### On Android

![toast_droid_demo](https://user-images.githubusercontent.com/8718745/89001568-3af48280-d318-11ea-96fc-1c1671c5fea5.gif)

### `Toast` Properties

| Property | Explanation | Remarks | Default value |
|----------|-------------|---------|---------------|
|`Current`| A `static` property holding an active `Toast` instance | This is a `static` property | `new Toast()` |

### `ToastOptions` Properties

| Property | Explanation | Remarks | Default value |
|----------|-------------|---------|---------------|
|`ToastAction`| Performs action on tapping the toast | Will override closing the toast on tapping | Closing the toast action |
|`DisplayAnimation`| Create an animation on displaying the Toast | Value in milliseconds | Fading-In in 250 ms |
|`CloseAnimation`| Create an animation on closing the Toast | Value in milliseconds | Fading-Out in 250 ms |
|`Duration`| Hide the toast automatically after the given milliseconds | If value is 0, toast won't be hidden automatically | 3000 |

### `ToastLayout` Properties

| Property | Explanation | Remarks | Default value |
|----------|-------------|---------|---------------|
|`BackgroundColor`| Gets or sets the color which will fill the background of the Toast |  | [Color.Black](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.color.black?view=xamarin-forms) |
|`CornerRadius`| Gets or sets the corner radius of the Toast |  | 8 |
|`FontFamily`| Gets or sets the font family to which the font for the Toast belongs |  | `Null` |
|`FontSize`| Gets or sets the size of the font for the Toast |  | 11 |
|`LineBreakMode`| Gets or sets the LineBreakMode for the Toast |  | [LineBreakMode.TailTruncation](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.linebreakmode?view=xamarin-forms) |
|`HasShadow`| Gets or sets a flag indicating if the Toast has a shadow displayed |  | `False` |
|`HorizontalMargin`| The left and right margins of the Toast control in device pixels |  | 10 |
|`MaxLines`| Maximum lines for the Toast view text |  | 1 |
|`Padding`| Margin between text and Toast view border |  | 8 |
|`PositionY`| The vertical positioning of the toast from the Navigation Bar in device pixels | Value in device pixels | 10 |
|`TextColor`| Gets or sets the Color for the text of this Toast |  | [Color.White](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.color.white?view=xamarin-forms) |
