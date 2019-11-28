# This page is work in progress

# Getting started
1. Include the following in your `App.xaml`:
```xml
...
<ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source="Resources/Styles/Colors.xaml"/>
        <!-- Other dictionaries that you refer -->
    </ResourceDictionary.MergedDictionaries>
...
</ResourceDictonary>
...
```

2. Use them like so:
```xml
<Frame BackgroundColor="{StaticResource Themes.Teal.Primary}" /> 
```

> This library does not have anything built in to support changing between dark / light mode. 

> Stick with `StaticResource` if you are not changing resources run-time as this [will result in a performance hit](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/optimizing-performance-application-resources#use-static-resources-when-possible).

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


### Secondary ![#97C8CD](https://placehold.it/15/97C8CD/000000?text=+)

> Hex : `#97C8CD`

> Resource : `{StaticResource Themes.Teal.SecondaryAir}`

### Secondary Light ![#ECF3F4](https://placehold.it/15/ECF3F4/000000?text=+)

> Hex : `#ECF3F4`

> Resource : `{StaticResource Themes.Teal.SecondaryLight}`

### Secondary Air ![#F0F5F7](https://placehold.it/15/F0F5F7/000000?text=+)

> Hex : `#F0F5F7`

> Resource : `{StaticResource Themes.Teal.SecondaryAir}`

# Color Palette

## Dark

### Dark ![#000000](https://placehold.it/15/000000/000000?text=+)

> Hex : `#000000`

> Resource : `{StaticResource ColorPalette.Dark}`

### Dark Light ![#111111](https://placehold.it/15/111111/000000?text=+)

> Hex : `#111111`

> Resource : `{StaticResource ColorPalette.DarkLight}`

### Dark Air ![#3B3D3D](https://placehold.it/15/3B3D3D/000000?text=+)

> Hex : `#3B3D3D`

> Resource : `{StaticResource ColorPalette.DarkAir}`

## Tertiary

### Tertiary ![#404040](https://placehold.it/15/404040/000000?text=+)

> Hex : `#404040`

> Resource : `{StaticResource ColorPalette.Tertiary}`

### Tertiary Light ![#4A4A4A](https://placehold.it/15/4A4A4A/000000?text=+)

> Hex : `#4A4A4A`

> Resource : `{StaticResource ColorPalette.TertiaryLight}`

### Tertiary Air ![#646464](https://placehold.it/15/646464/000000?text=+)

> Hex : `#4A4A4A`

> Resource : `{StaticResource ColorPalette.TertiaryLight}`

## Quaternary

### Quaternary ![#76797A](https://placehold.it/15/76797A/000000?text=+)

> Hex : `#76797A`

> Resource : `{StaticResource ColorPalette.Quaternary}`

### Quaternary Light ![#7F7F7F](https://placehold.it/15/7F7F7F/000000?text=+)

> Hex : `#7F7F7F`

> Resource : `{StaticResource ColorPalette.QuaternaryLight}`

### Quaternary Air ![#8C8C8C](https://placehold.it/15/8C8C8C/000000?text=+)

> Hex : `#8C8C8C`

> Resource : `{StaticResource ColorPalette.QuaternaryAir}`

## Quinary

### Quinary ![#ACACAC](https://placehold.it/15/ACACAC/000000?text=+)

> Hex : `#ACACAC`

> Resource : `{StaticResource ColorPalette.Quinary}`

### Quinary Light ![#B2B2B2](https://placehold.it/15/B2B2B2/000000?text=+)

> Hex : `#B2B2B2`

> Resource : `{StaticResource ColorPalette.QuinaryLight}`

### Quinary Air ![#D9D9D9](https://placehold.it/15/D9D9D9/000000?text=+)

> Hex : `#D9D9D9`

> Resource : `{StaticResource ColorPalette.QuinaryAir}`

## Light

### Light ![#EBEBEB](https://placehold.it/15/EBEBEB/000000?text=+)

> Hex : `#EBEBEB`

> Resource : `{StaticResource ColorPalette.Light}`

### Light Light ![#F9F9F9](https://placehold.it/15/F9F9F9/000000?text=+)

> Hex : `#F9F9F9`

> Resource : `{StaticResource ColorPalette.LightLight}`

### Light Air ![#FFFFFF](https://placehold.it/15/FFFFFF/000000?text=+)

> Hex : `#FFFFFF`

> Resource : `{StaticResource ColorPalette.LightAir}`

## Accent

### Accent ![#AB69BF](https://placehold.it/15/AB69BF/000000?text=+)

> Hex : `#AB69BF`

> Resource : `{StaticResource ColorPalette.Accent}`

### Accent Light ![#AB69BF](https://placehold.it/15/AB69BF/000000?text=+)

> Hex : `#D297E3`

> Resource : `{StaticResource ColorPalette.AccentLight}`

### Accent Air ![#F4DDFA](https://placehold.it/15/F4DDFA/000000?text=+)

> Hex : `#F4DDFA`

> Resource : `{StaticResource ColorPalette.AccentAir}`

# Status Color Palette

## Danger

### Danger Dark ![#B54F4E](https://placehold.it/15/B54F4E/000000?text=+)

> Hex : `#B54F4E`

> Resource : `{StaticResource StatusColorPalette.DangerDark}`

### Danger ![#F76D6D](https://placehold.it/15/F76D6D/000000?text=+)

> Hex : `#F76D6D`

> Resource : `{StaticResource StatusColorPalette.Danger}`

### Danger Light ![#FFAAAA](https://placehold.it/15/FFAAAA/000000?text=+)

> Hex : `#FFAAAA`

> Resource : `{StaticResource StatusColorPalette.DangerLight}`

### Danger Air ![#FFDEDE](https://placehold.it/15/FFDEDE/000000?text=+)

> Hex : `#FFDEDE`

> Resource : `{StaticResource StatusColorPalette.DangerAir}`

## Warning

### Warning Dark ![#D8AD00](https://placehold.it/15/D8AD00/000000?text=+)

> Hex : `#D8AD00`

> Resource : `{StaticResource StatusColorPalette.WarningDark}`

### Warning ![#FFDC52](https://placehold.it/15/FFDC52/000000?text=+)

> Hex : `#FFDC52`

> Resource : `{StaticResource StatusColorPalette.Warning}`

### Warning Light ![#FCE794](https://placehold.it/15/FCE794/000000?text=+)

> Hex : `#FCE794`

> Resource : `{StaticResource StatusColorPalette.WarningLight}`

### Warning Air ![#F3E9BC](https://placehold.it/15/F3E9BC/000000?text=+)

> Hex : `#F3E9BC`

> Resource : `{StaticResource StatusColorPalette.WarningAir}`

## Success

### Success Dark ![#006700](https://placehold.it/15/006700/000000?text=+)

> Hex : `#006700`

> Resource : `{StaticResource StatusColorPalette.SuccessDark}`

### Success ![#5CB85C](https://placehold.it/15/5CB85C/000000?text=+)

> Hex : `#5CB85C`

> Resource : `{StaticResource StatusColorPalette.Success}`

### Success Light ![#9FD99F](https://placehold.it/15/9FD99F/000000?text=+)

> Hex : `#9FD99F`

> Resource : `{StaticResource StatusColorPalette.SuccessLight}`

### Success Air ![#CCEBCC](https://placehold.it/15/CCEBCC/000000?text=+)

> Hex : `#CCEBCC`

> Resource : `{StaticResource StatusColorPalette.SuccessAir}`

## Info

### Info Dark ![#266B89](https://placehold.it/15/266B89/000000?text=+)

> Hex : `#266B89`

> Resource : `{StaticResource StatusColorPalette.InfoDark}`

### Info ![#337AB7](https://placehold.it/15/337AB7/000000?text=+)

> Hex : `#337AB7`

> Resource : `{StaticResource StatusColorPalette.Info}`

### Info Light ![#7FAFD8](https://placehold.it/15/7FAFD8/000000?text=+)

> Hex : `#7FAFD8`

> Resource : `{StaticResource StatusColorPalette.InfoLight}`

### Info Air ![#C4DBEF](https://placehold.it/15/C4DBEF/000000?text=+)

> Hex : `#C4DBEF`

> Resource : `{StaticResource StatusColorPalette.InfoAir}`