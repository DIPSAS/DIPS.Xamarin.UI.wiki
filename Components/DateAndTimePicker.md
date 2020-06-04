
## DatePicker

Namespace: `DIPS.Xamarin.UI.Controls.DatePicker`

This is an wrapped version of the original `DatePicker` from ``Xamarin.Forms``. It removes its borders and add the possibility to set a `Format` to adjust how the label that the user clicks to open the `DatePicker` will look.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/DatePicker/DatePickerPage.xaml).

> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) 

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
