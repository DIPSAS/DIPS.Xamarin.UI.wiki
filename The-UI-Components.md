> Please see the [getting started](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) page before using the UI components.

> Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/Samples/DIPS.Xamarin.UI.Samples).

Our components includes the following:

# Converters
Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

## InvertedBoolConverter
Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

A converter that can be used with a `Binding` to a boolean value. The converter will return a inverted boolean value.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/InvertedBoolConverterPage.xaml).

### Example usage:
```xml
<Label Text="Welcome to Xamarin.
       IsVisible="{Binding SomeLogicalProperty, Converter={dxui:InvertedBoolConverter}}" />
```

## IsEmptyConverter
Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

A converter that can be used with different input values. It will return a boolean value indicating whether or not the input value is empty. It also has the ability to be inverted.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/IsEmptyConverterPage.xaml).

### Example usage:
```xml
<Label Text="Is visible if list is empty"
        IsVisible="{Binding EmptyListOfStrings, Converter={dxui:IsEmptyConverter}}" />
```

## BoolToObjectConverter
Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

Converters a boolean input value to its respective `TrueObject`/`FalseObject`. Can be used with any object and has the ability to be inverted.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/BoolToObjectConverterPage.xaml).

### Example usage:
```xml
<Label Opacity="{Binding SomeLogicalProperty, Converter={dxui:BoolToObjectConverter TrueObject=0.5, FalseObject=1}}"
       Text="My opacity changes" />
```

# Controls
Namespace: `DIPS.Xamarin.UI.Controls`

## DatePicker
Namespace: `DIPS.Xamarin.UI.Controls.DatePicker`
This is an expanded version of the original `DatePicker` from Xamarin.Forms. 

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/DatePicker/DatePickerPage.xaml).

### Example usage:
```xml
<dxui:DatePicker Date="{Binding MyDate}" />
```

### Properties:

 We have added the following properties:
#### `bool` HasBorder 
Used to add or remove the native borders of the control.

[[images/Controls/DatePicker/datepicker_hasborder_ios.gif]]
[[images/Controls/DatePicker/datepicker_hasborder_android.gif]]