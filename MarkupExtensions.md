> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) 


# StringCase

Converts an `Input` with a `StringCase`. This can be used with static values (like LocalizedStrings).

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Converters/ValueConverters/StringCaseConverterPage.xaml)

## Example usage

```xml
<Label Text="{dxui:StringCase Input={x:Static SamplesResources:LocalizedStrings.TestString},StringCase=Upper}" />
```

# DIPSColor

Returns a DIPS [`Color`](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/colors).

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Extensions/Markup/DIPSColorMarkupExtensionsPage.xaml)

## Example usage

```xml
<BoxView BackgroundColor="{dxui:DIPSColor Theme=TealPrimary}" />
```

# InvertedBool

Markup Extension for [InvertedBoolConverter](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Converters#invertedboolconverter)

```xml
<Label IsVisible="{markup:BoolInverter Value={x:Static MyClass.MyStaticBoolProperty}}" />
```