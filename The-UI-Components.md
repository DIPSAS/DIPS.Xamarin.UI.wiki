> :point_right: Please see the [getting started](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) page before using the UI components.

> :point_right: Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/Samples/DIPS.Xamarin.UI.Samples).


# Table of contents
- [Table of contents](#table-of-contents)
- [Converters](#converters)
  - [InvertedBoolConverter](#invertedboolconverter)
    - [Example usage](#example-usage)
  - [IsEmptyConverter](#isemptyconverter)
    - [Example usage](#example-usage-1)
  - [IsEmptyToObjectConverter](#isemptytoobjectconverter)
    - [Example usage](#example-usage-2)
  - [BoolToObjectConverter](#booltoobjectconverter)
    - [Example usage](#example-usage-3)
  - [DateConverter](#dateconverter)
    - [Formats](#formats)
    - [Example usage](#example-usage-4)
  - [TimeConverter](#timeconverter)
    - [Formats](#formats-1)
    - [Example Usage](#example-usage)
  - [DateAndTimeConverter](#dateandtimeconverter)
    - [Formats](#formats-2)
    - [Example usage](#example-usage-5)
- [Controls](#controls)
  - [DatePicker](#datepicker)
    - [Example usage](#example-usage-6)
    - [Look and feel](#look-and-feel)
    - [Properties](#properties)
  - [TimePicker](#timepicker)
    - [Example usage](#example-usage-7)
    - [Look and feel](#look-and-feel-1)
    - [Properties](#properties-1)
  - [RadioButtonGroup](#radiobuttongroup)
    - [Example usage](#example-usage-8)
    - [Look and feel](#look-and-feel-2)
    - [Properties](#properties-2)
  - [Popup](#popup)
    - [Example usage](#example-usage-9)
    - [Look and feel](#look-and-feel-3)
      - [Popup Direction Above](#popup-direction-above)
      - [Popup Direction Below](#popup-direction-below)
      - [Popup with button that close on click](#popup-with-button-that-close-on-click)
    - [PopupBehaviour Properties](#popupbehaviour-properties)
      - [Closing an popup when the user clicks something inside a popup](#closing-an-popup-when-the-user-clicks-something-inside-a-popup)
  - [TrendGraph](#trendgraph)
    - [Example usage](#example-usage-10)
    - [Look and feel](#look-and-feel-4)
    - [Properties](#properties-3)

# Converters

Namespace: `DIPS.Xamarin.UI.Converters`

## InvertedBoolConverter

Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

A converter that can be used with a `Binding` to a boolean value. The converter will return a inverted boolean value.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/InvertedBoolConverterPage.xaml).

### Example usage

```xml
<Label Text="Welcome to Xamarin.
       IsVisible="{Binding SomeLogicalProperty, Converter={dxui:InvertedBoolConverter}}" />
```

## IsEmptyConverter

Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

A converter that can be used with different input values. It will return a boolean value indicating whether or not the input value is empty. It also has the ability to be inverted.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/IsEmptyConverterPage.xaml).

### Example usage

```xml
<Label Text="Is visible if list is empty"
        IsVisible="{Binding EmptyListOfStrings, Converter={dxui:IsEmptyConverter}}" />
```

## IsEmptyToObjectConverter

Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

Converter that takes different input input types and returns a true/false object to indicate if it is empty or not. It also has the ability to be inverted.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/IsEmptyToObjectConverterPage.xaml)

### Example usage

```xml
<Label Opacity="{Binding MyText, Converter=IsEmptyToObjectConverter TrueObject=0, FalseObject=1}" />
```

## BoolToObjectConverter

Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

Converters a boolean input value to its respective `TrueObject`/`FalseObject`. Can be used with any object and has the ability to be inverted.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/BoolToObjectConverterPage.xaml).

### Example usage

```xml
<Label Opacity="{Binding SomeLogicalProperty, Converter={dxui:BoolToObjectConverter TrueObject=0.5, FalseObject=1}}"
       Text="My opacity changes" />
```

## DateConverter

Converts an `DateTime` object with a format and convert it to a readable time string

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/DateConverterPage.xaml)

### Formats

| Format | English | Norwegian | Remarks |
|--------|---------|-----------|---------|
Default / Short | 12 Dec 2019 | 12. des 2019 |
Text | Today | I dag | Will return different texts based on the date based on todays date

### Example usage

```xml
<Label Text="{Binding Date, Converter={dxui:DateConverter Format=Default}}"
```

## TimeConverter

Converts an DateTime or TimeSpan object with a format and convert it to a readable time string

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/TimeConverterPage.xaml)

### Formats

| Format | English | Norwegian | Remarks |
|--------|---------|-----------|---------|
Default | 12:00 PM | 12:00 | |

### Example Usage

```xml
<Label Text="{Binding Time, Converter={dxui:TimeConverter Format=Default}}" />
```

## DateAndTimeConverter

Converters a DateTime object with an format and convert it to a readable string

Samples can be found [here](link)

### Formats

| Format | English | Norwegian | Remarks |
|--------|---------|-----------|---------|
Default / Short | 12 Dec 1990 12:00 PM | 12. des 1990 12:00 | |
Text | Today 12:00 PM | I dag, kl 12:00 | Will return different date texts based on the date based on todays date |

### Example usage

```xml
<Label Text="{Binding Date, Converter={dxui:DateAndTimeConverter Format=Default}}" />
```

# Controls

Namespace: `DIPS.Xamarin.UI.Controls`

## DatePicker

Namespace: `DIPS.Xamarin.UI.Controls.DatePicker`

This is an wrapped version of the original `DatePicker` from ``Xamarin.Forms``. It removes its borders and add the possibility to set a `Format` to adjust how the label that the user clicks to open the `DatePicker` will look.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/DatePicker/DatePickerPage.xaml).

### Example usage

```xml
<dxui:DatePicker Date="{Binding MyDate}" Format=Default />
```
### Look and feel

![datepicker](https://user-images.githubusercontent.com/2527084/71250670-84133b80-2320-11ea-9b9f-964adb187e24.gif)

### Properties
| Property | Explanation | Remarks | default value |
|---------------|---------------|---------------|---------------|
Date | The selected date that the user select from the date picker | | ``DateTime.Today``|
Format | The format to use when displaying the date label. [Supported formats.](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/The-UI-Components#formats) | Non-bindable | Short |
LabelColor | The color of the label that the user clicks to chose a date | | Color.Black |
LabelSize | The size of the label that the user clicks to chose a date | Can be set by using the normal `NamedSize` strings | `NamedSize.Body` |

## TimePicker

Namespace: `DIPS.Xamarin.UI.Controls.TimePicker`

This is an wrapped version of the original `TimePicker` from ``Xamarin.Forms``. It removes its borders and add the possibility to set a `Format` to adjust how the label that the user clicks to open the `TimePicker` will look.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/TimePicker/TimePickerPage.xaml).

### Example usage

```xml
<dxui:TimePicker TimePicker="{Binding MyDate}" Format=Default />
```

### Look and feel

![timepicker](https://user-images.githubusercontent.com/2527084/71250689-90979400-2320-11ea-8dc5-2013ae40100f.gif)

### Properties
| Property | Explanation | Remarks | default value |
|---------------|---------------|---------------|---------------|
Time | The selected time timespan that the user has selected from the time picker | |``DateTime.Now`` hour and minutes |
Format | The format to use when displaying the time label. [Supported formats.](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/The-UI-Components#formats-1) | Non-bindable | Default |
LabelColor | The color of the label that the user can click to open the time picker | | Color.Black |
LabelSize | The label size of the label that the user can click to open the time picker | Can be set by using the normal `NamedSize` strings | `NamedSize.Body` |

## RadioButtonGroup

Namespace: ``DIPS.Xamarin.UI.Controls.RadioButtonGroup``

A group of radio buttons that is presented vertically. This control should be used when the user have multiple choices, but can only pick one of the choices.

### Example usage

In this example we have a list of `ItemViewModel` in our `BindingContext`. Each `ItemViewModel` has a property called `Name`. Our `BindingContext` has a property called `SelectedItem` that we have set initially to `Items[1]` and that gets set each time the user select a new `Item`.

```xml
<dxui:RadioButtonGroup ItemsSource="{Binding Items}"
                       SelectedItem="{Binding SelectedItem}"
                       DisplayMemberPath="Name" />
```

### Look and feel

Same look and feel for both Android and iOS.

![radiobuttongroup_android](https://user-images.githubusercontent.com/2527084/71250902-229f9c80-2321-11ea-9472-aef181f2c0ae.gif)

### Properties
| Property | Explanation | Remarks | default value |
|---------------|---------------|---------------|---------------|
| ``ItemsSource`` | The collection of items that should be used for each radio button, this should have a property that have to be pointed at by the ``DisplayMemberPath``. | | empty list. |
|``DisplayMemberPath``| The member path to use for the label for each radio button. This have to point at a property in object of `ItemsSource`. | | ``object.ToString()`` from `ItemsSource`. |
| ``SelectedItem`` |  The selected item from the `ItemsSource` list that the user clicked. This can be set programatically to set an initial value. | | ``null`` | 
| ``SelectedItemChangedCommand`` |  Command that triggers when the user clicks an radio button group or when the ``SelectedItem`` changes.| Command parameter: `SelectedItem` | ``null`` |
| ``SelectedColor`` | The color for each radio button when it is selected.| | `Color.Black` |
| `DeSelectedColor`| The color for each radio button when it is not selected. | | `Color.Black` |
|`SeparatorColor` | The color of the separator that separates each radio button. | | `Color.Black` |

## Popup

namespace `DIPS.Xamarin.UI.Samples.Controls.Popup`

Possibility to add a `PopupLayout` that can have multiple view elements that has an attached popup behaviour. This behaviour will show an content above or below the view element when the user taps the view element.
The outer `Popuplayout` will be grayed out and non-clickable when a popup is shown on the screen.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/Popup/PopupPage.xaml)

### Example usage

We have introduced an `PopupLayout` that the content that has the target element (`Button`) should be wrapped in. The `PopupLayout` will be grayed out and non-clickable as long as any popup is present. The popup behaviour content is what will be placed inside the popup. 

If you want the user to be able to click something inside of the popup to close it, add an `dxui:Popup.CloseOnClick="True"` to an view element of your choise.

```xml
    <dxui:PopupLayout>
    <!-- Other content -->
    ...
            <Button Text="Opens popup on click">
                <Button.Behaviors>
                    <dxui:PopupBehavior BindingContextFactory="{Binding GetViewModel}"
                                         Direction="Above">
                        <Frame Style="{StaticResource popupContentStyle}">
                            <StackLayout>
                                <Label Text="{Binding MyString}"/>
                                <Button Text="Close" dxui:Popup.CloseOnClick="True"/>
                            </StackLayout>
                        </Frame>
                    </dxui:PopupBehavior>
                </Button.Behaviors>
            </Button>
    ...
    </popup:PopupLayout>
```

> :point_right:  You can add more view elements with popup behaviours inside the same `PopupLayout`.

> :point_right:  For the best user experience, you should place the `PopupLayout` at the root of a page.

### Look and feel

#### Popup Direction Above

![popup_above](https://user-images.githubusercontent.com/2527084/71251027-7316fa00-2321-11ea-9f8e-28ee58b89e19.gif)

#### Popup Direction Below

![popup_below](https://user-images.githubusercontent.com/2527084/71251051-81fdac80-2321-11ea-8073-6e296bf8a58b.gif)

#### Popup with button that close on click

![popup_closeOnClick](https://user-images.githubusercontent.com/2527084/71251057-86c26080-2321-11ea-80bc-c8921ccf1bef.gif)

### PopupBehaviour Properties

| Property | Explanation | Remarks | default value |
|----------|-------------|---------|---------------|
| `BindingContextFactory` | This is a `Func<object>` that can be set to create a new `BindingContext` for the popup content when it opens. | Default is null, and this means that the `BindingContext` of the popup content is the same as the `BindingContext` of the target element. | null |
| `Direction` | Determines the direction from the target element where the popup will show. | `Auto` will chose `Above` or `Below` depending on the position of the target element | `Auto` |
| `IsOpen` | Determines if the popup is open or not. This is a bindable property. | This is another way of controling when to open the popup. Do _not_ use the same property for multiple popups.| false |
| `Animation` | Determines how the popup is becoming visible. Either instantly by using `None`, sliding by using `Slide` and fading by `Fade`.  || None |


#### Closing an popup when the user clicks something inside a popup

We have added an attachable property that can be placed on any view element inside of a popup behaviour content. This will enable closing an popup when the user taps the view element. This can normally be a done-button inside of a popup.

| Property | Explanation | Remarks | default value |
|----------|-------------|---------|---------------|
| `Popup.CloseOnClick` | This property will add a tapped behaviour on the view element that will close an open popup that the view element existing in. | | `false` |

## TrendGraph

Namespace: `DIPS.Xamarin.UI.Controls.TrendGraph`

Enables the user to add trend charts in their views. The trend chart is a simple component that shows the `N` graph point in relationship to the `Max` and `Min` values defined on each chart.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/Popup/PopupPage.xaml)

### Example usage

```xml
<dxui:TrendGraph MaxValue="4"
                 MinValue="2"
                 GraphColor="Red"
                 GraphBackgroundColor="LightGray"
                 ValueMemberPath="Value"
                 ItemsSource="{Binding TrendItems}" />
```

ViewModel can be like:

```csharp
public ObservableCollection<TrendItemViewModel> TrendItems { get; } = new ObservableCollection<TrendItemViewModel>();



    public class TrendItemViewModel : INotifyPropertyChanged
    {
        public TrendItemViewModel(double value)
        {
            Value = value;
        }

        public double Value { get; set; }

        public event PropertyChangedEventHandler? PropertyChanged;
    }
```

### Look and feel
![TrendGraphs](https://user-images.githubusercontent.com/2527084/71250960-4bc02d00-2321-11ea-8ac1-b81ced91e03a.png)

### Properties

| Property | Explanation | Remarks | default value |
|----------|-------------|---------|---------------|
|`MaxValue`| Max value of a point. | No exception will be made if the value of a chart is above this, but the value will be truncated to be at maximum this value. | 100.0|
|`MinValue`| Min value of a point|No exception will be made if the value of a chart is below this, but the value will be truncated to be at minimum this value. | 0.0|
|`GraphColor`|Foreground color of each graph||#edf3f4|
|`GraphBackgroundColor`|Background color of each graph||#a26eba|
|`ValueMemberPath`|Path for where the value is located inside each item in `ItemsSource`. Don't add this if you use a list/array/observableCollection of int, double or float. Or if the .ToString returns a number parsable by double|||
|`ItemsSource`| Items of this chart||Empty collection|