Data template selectors can be used by different view elements. We have provided a couple of built in templates that is useful. A very common and well used pattern is to use it with a [ContentControl](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/ContentControl). 

## BooleanDataTemplateSelector

Namespace: `DIPS.Xamarin.UI.Content.DataTemplateSelectors`

This selector lets you select a `DataTemplate` based on an boolean item.

Example:

```xml
<dxui:ContentControl SelectorItem="{Binding BooleanProperty}"
                     TemplateSelector="{dxui:BooleanDataTemplateSelector 
                                        TrueTemplate={StaticResource trueTemplate},
                                        FalseTemplate={StaticResource falseTemplate}}" />
```

This will select select `TrueTemplate` / `FalseTemplate` depending on the boolean value. This will result in the content of the `ContentControl` change according to the `BooleanProperty`.


