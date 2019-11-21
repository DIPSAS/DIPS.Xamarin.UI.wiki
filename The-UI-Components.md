
> Please see the [getting started](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) page before using the UI components.

> Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/Samples/DIPS.Xamarin.UI.Samples).

Our components includes the following:

# Converters

Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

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

## BoolToObjectConverter

Namespace: `DIPS.Xamarin.UI.Converters.ValueConverters`

Converters a boolean input value to its respective `TrueObject`/`FalseObject`. Can be used with any object and has the ability to be inverted.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/BoolToObjectConverterPage.xaml).

### Example usage

```xml
<Label Opacity="{Binding SomeLogicalProperty, Converter={dxui:BoolToObjectConverter TrueObject=0.5, FalseObject=1}}"
       Text="My opacity changes" />
```

# Controls

Namespace: `DIPS.Xamarin.UI.Controls`

## DatePicker

Namespace: `DIPS.Xamarin.UI.Controls.DatePicker`

This is an expanded version of the original `DatePicker` from ``Xamarin.Forms``.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/DatePicker/DatePickerPage.xaml).

### Example usage

```xml
<dxui:DatePicker Date="{Binding MyDate}" />
```

### Look and feel

In this examples we are programatically turning on and off the borders to show the difference.

[[images/Controls/DatePicker/datepicker_hasborder_ios.gif]]
[[images/Controls/DatePicker/datepicker_hasborder_android.gif]]

### Properties

| Property | Explanation | Remarks | default value |
|---------------|---------------|---------------|---------------|
| `HasBorder` | Gets or sets a value that determines whether the datepicker should have it's native borders. | | false |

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

[[images/Controls/RadioButtonGroup/radiobuttongroup_android.gif]]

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

A possibility to attach popups to view elemnts, making it appear on touch.

### Example usage
```
    <popup:PopupLayout>
            <Button Text="Opens popup on click">
                <Button.Behaviors>
                    <popup:PopupBehavior BindingContextFactory="{Binding GetViewModel}"
                                         Direction="Above">
                        <Frame Style="{StaticResource popupContentStyle}">
                            <Label Text="{Binding MyString}"/>
                        </Frame>
                    </popup:PopupBehavior>
                </Button.Behaviors>
            </Button>
    </popup:PopupLayout>
```
To be able to show any popup, the Behavior needs to be wrapped in a `PopupLayout`.

- `BindingContextFactory` can be set to create a new custom `BindingContext` for the popup content, when it opens.  
- `Direction` Can be set to `Above`, `Below` or the default `Auto`. To set where the popup should show.
- `popup:PopupBehavior` can be set on any type of element and will add a `TapGesture` to open the popup when the control is tapped.
- `popup:PopupLayout` is there for the framework to place the popups correctly.