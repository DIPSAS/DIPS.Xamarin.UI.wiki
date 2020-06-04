## Tag View

Namespace: `DIPS.Xamarin.UI.Controls.Tag`

A tag appears as a colorful frame that has a label inside of it. A tag can offer assistance on highlighting data in the human interface.

Source Code can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/DIPS.Xamarin.UI/Controls/Tag)

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/Tag/TagPage.xaml)

> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) 

### Example usage


### Example usage

```xml
<dxui:Tag Text="Hello"
          TextColor="White"
          FontSize="Body"
          BackgroundColor="Red"
          CornerRadius="10"
          Padding="8,5" />
```

### Look and feel

On iOS

![On iOS](https://user-images.githubusercontent.com/8718745/74540068-23416180-4f65-11ea-9602-f6f856aa7546.png)

On Android

![On Android](https://user-images.githubusercontent.com/8718745/74540056-1de41700-4f65-11ea-8d64-d9a3609447e8.png)

### Properties

| Property | Explanation | Remarks | default value |
|----------|-------------|---------|---------------|
|`BackgroundColor`| Colour of the Tag view below the text | This is a bindable property | [Color.Default](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.color.default?view=xamarin-forms#Xamarin_Forms_Color_Default) |
|`BorderColor`| Colour of the Tag view border | This is a bindable property | [Color.Default](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.color.default?view=xamarin-forms#Xamarin_Forms_Color_Default) |
|`CharacterSpacing`| Character spacing of the Tag view text | This is a bindable property | 0 |
|`CornerRadius`| Corner radius of the Tag view border | This is a bindable property | -1 |
|`FontAttributes`| Font attributes of the Tag view text | This is a bindable property | [FontAttributes.None](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.fontattributes?view=xamarin-forms) |
|`FontFamily`| Font family of the Tag view text | This is a bindable property | `Null` |
|`FontSize`| Font size of the Tag view text | This is a bindable property | -1 |
|`FormattedText`| Formatted text for the Tag view text | Setting FormattedText to a non-null value will set the Text property to null. This is a bindable property | `Null` |
|`HasShadow`| Show or hide shadow for Tag view | This is a bindable property | `False` |
|`HorizontalTextAlignment`| Horizontal text alignment of the Tag view text | This is a bindable property | [TextAlignment.Center](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.textalignment?view=xamarin-forms) |
|`LineBreakMode`| Line breaking of the Tag view text | This is a bindable property | [LineBreakMode.WordWrap](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.linebreakmode?view=xamarin-forms) |
|`MaxLines`| Maximum lines for the Tag view text | This is a bindable property | -1 |
|`Padding`| Margin between text and Tag view border | This is a bindable property | 5 |
|`Text`| Text displayed inside the Tag view | Setting Text to a non-null value will set the FormattedText property to null. This is a bindable property | `Null` |
|`TextColor`| Colour of the Tag view text | This is a bindable property | [Color.Default](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.color.default?view=xamarin-forms#Xamarin_Forms_Color_Default) |
|`VerticalTextAlignment`| Vertical text alignment of the Tag view text | This is a bindable property | [TextAlignment.Center](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.textalignment?view=xamarin-forms) |