# THIS PAGE IS WORK IN PROGRESS!! No API is available yet.

# Getting started
1. Include the following in your `App.xaml`:
```
...
<ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="Resources/Styles/Colors.xaml"/>
...
</ResourceDictonary>
...
```
2. Use the our colors as resources:

```
<Frame BackgroundColor="{StaticResource Themes.Teal.Primary}" />
```
# Themes
## Teal
### Primary ![#047F89](https://placehold.it/15/047F89/000000?text=+)

> Hex : `#047F89` 

> Resource : `{StaticResource Themes.Teal.Primary}`

### Primary Light ![#65868F](https://placehold.it/15/65868F/000000?text=+)

> Hex : `#65868F` 

> Resource : `{StaticResource Themes.Teal.PrimaryLight}`

### Primary Air ![#98B2AE](https://placehold.it/15/98B2AE/000000?text=+)

> Hex : `#98B2AE`

> Resource : `{StaticResource Themes.Teal.PrimaryAir}`


### Secondary ![#97CBCD](https://placehold.it/15/97CBCD/000000?text=+)

> Hex : `#97CBCD`

> Resource : `{StaticResource Themes.Teal.SecondaryAir}`

### Secondary Light ![#ECF3F4](https://placehold.it/15/ECF3F4/000000?text=+)

> Hex : `#ECF3F4`

> Resource : `{StaticResource Themes.Teal.SecondaryLight}`

### Secondary Air ![#F0F5F7](https://placehold.it/15/F0F5F7/000000?text=+)

> Hex : `#F0F5F7`

> Resource : `{StaticResource Themes.Teal.SecondaryAir}`

