# Getting started

1. Include the `DIPS.Xamarin.UI` namespace in to the top of your `XAML`:
```xml
<ContentPage ...
             xmlns:dxui="http://dips.xamarin.ui.com"
             ...
             >
```
2. Use Colors like so:
```xml
<Frame BackgroundColor="{x:Static dxui:Theme.TealPrimary}" /> 
```

> :point_right: `DIPS.Xamarin.UI` library does not have anything built in to support changing between dark / light mode. 

> :point_right:  We have not included a `ResourceDictionary` with `Color`s because of the lack of Intellisense from our IDE's. With `Static` properties we minimize the chances of potential errors when you develop your apps.

> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) 

# Theme
## Teal
### Primary ![#047F89](https://placehold.it/15/047F89/000000?text=+)

> Hex : `#047F89` 

> Resource : `{x:Static dxui:Theme.TealPrimary}`

### Primary Light ![#65868F](https://placehold.it/15/65868F/000000?text=+)

> Hex : `#65868F` 

> Resource : `{x:Static dxui:Theme.TealPrimaryLight}`

### Primary Air ![#98B2AE](https://placehold.it/15/98B2AE/000000?text=+)

> Hex : `#98B2AE`

> Resource : `{x:Static dxui:Theme.TealPrimaryAir}`


### Secondary ![#97C8CD](https://placehold.it/15/97C8CD/000000?text=+)

> Hex : `#97C8CD`

> Resource : `{x:Static dxui:Theme.TealSecondary}`

### Secondary Light ![#ECF3F4](https://placehold.it/15/ECF3F4/000000?text=+)

> Hex : `#ECF3F4`

> Resource : `{x:Static dxui:Theme.TealSecondaryLight}`

### Secondary Air ![#F0F5F7](https://placehold.it/15/F0F5F7/000000?text=+)

> Hex : `#F0F5F7`

> Resource : `{x:Static dxui:Theme.TealSecondaryAir}`

# Color Palette

## Dark

### Dark ![#000000](https://placehold.it/15/000000/000000?text=+)

> Hex : `#000000`

> Resource : `{x:Static dxui:ColorPalette.Dark}`

### Dark Light ![#111111](https://placehold.it/15/111111/000000?text=+)

> Hex : `#111111`

> Resource : `{x:Static dxui:ColorPalette.DarkLight}`

### Dark Air ![#3B3D3D](https://placehold.it/15/3B3D3D/000000?text=+)

> Hex : `#3B3D3D`

> Resource : `{x:Static dxui:ColorPalette.DarkAir}`

## Tertiary

### Tertiary ![#404040](https://placehold.it/15/404040/000000?text=+)

> Hex : `#404040`

> Resource : `{x:Static dxui:ColorPalette.Tertiary}`

### Tertiary Light ![#4A4A4A](https://placehold.it/15/4A4A4A/000000?text=+)

> Hex : `#4A4A4A`

> Resource : `{x:Static dxui:ColorPalette.TertiaryLight}`

### Tertiary Air ![#646464](https://placehold.it/15/646464/000000?text=+)

> Hex : `#646464`

> Resource : `{x:Static dxui:ColorPalette.TertiaryAir}`

## Quaternary

### Quaternary ![#76797A](https://placehold.it/15/76797A/000000?text=+)

> Hex : `#76797A`

> Resource : `{x:Static dxui:ColorPalette.Quaternary}`

### Quaternary Light ![#7F7F7F](https://placehold.it/15/7F7F7F/000000?text=+)

> Hex : `#7F7F7F`

> Resource : `{x:Static dxui:ColorPalette.QuaternaryLight}`

### Quaternary Air ![#8C8C8C](https://placehold.it/15/8C8C8C/000000?text=+)

> Hex : `#8C8C8C`

> Resource : `{x:Static dxui:ColorPalette.QuaternaryAir}`

## Quinary

### Quinary ![#ACACAC](https://placehold.it/15/ACACAC/000000?text=+)

> Hex : `#ACACAC`

> Resource : `{x:Static dxui:ColorPalette.Quinary}`

### Quinary Light ![#B2B2B2](https://placehold.it/15/B2B2B2/000000?text=+)

> Hex : `#B2B2B2`

> Resource : `{x:Static dxui:ColorPalette.QuinaryLight}`

### Quinary Air ![#D9D9D9](https://placehold.it/15/D9D9D9/000000?text=+)

> Hex : `#D9D9D9`

> Resource : `{x:Static dxui:ColorPalette.QuinaryAir}`

## Light

### Light ![#EBEBEB](https://placehold.it/15/EBEBEB/000000?text=+)

> Hex : `#EBEBEB`

> Resource : `{x:Static dxui:ColorPalette.Light}`

### Light Light ![#F9F9F9](https://placehold.it/15/F9F9F9/000000?text=+)

> Hex : `#F9F9F9`

> Resource : `{x:Static dxui:ColorPalette.LightLight}`

### Light Air ![#FFFFFF](https://placehold.it/15/FFFFFF/000000?text=+)

> Hex : `#FFFFFF`

> Resource : `{x:Static dxui:ColorPalette.LightAir}`

## Accent

### Accent ![#AB69BF](https://placehold.it/15/AB69BF/000000?text=+)

> Hex : `#AB69BF`

> Resource : `{x:Static dxui:ColorPalette.Accent}`

### Accent Light ![#AB69BF](https://placehold.it/15/AB69BF/000000?text=+)

> Hex : `#D297E3`

> Resource : `{x:Static dxui:ColorPalette.AccentLight}`

### Accent Air ![#F4DDFA](https://placehold.it/15/F4DDFA/000000?text=+)

> Hex : `#F4DDFA`

> Resource : `{x:Static dxui:ColorPalette.AccentAir}`

# Status Color Palette

## Danger

### Danger Dark ![#C9524D](https://placehold.it/15/C9524D/000000?text=+)

> Hex : `#C9524D`

> Resource : `{x:Static dxui:StatusColorPalette.DangerDark}`

### Danger ![#F76D6D](https://placehold.it/15/F76D6D/000000?text=+)

> Hex : `#F76D6D`

> Resource : `{x:Static dxui:StatusColorPalette.Danger}`

### Danger Light ![#E19D9A](https://placehold.it/15/E19D9A/000000?text=+)

> Hex : `#E19D9A`

> Resource : `{x:Static dxui:StatusColorPalette.DangerLight}`

### Danger Air ![#FFDEDE](https://placehold.it/15/FFDEDE/000000?text=+)

> Hex : `#FFDEDE`

> Resource : `{x:Static dxui:StatusColorPalette.DangerAir}`

## Warning

### Warning Dark ![#D29F0F](https://placehold.it/15/D29F0F/000000?text=+)

> Hex : `#D29F0F`

> Resource : `{x:Static dxui:StatusColorPalette.WarningDark}`

### Warning ![#FFDC52](https://placehold.it/15/FFDC52/000000?text=+)

> Hex : `#FFDC52`

> Resource : `{x:Static dxui:StatusColorPalette.Warning}`

### Warning Light ![#EDD5A6](https://placehold.it/15/EDD5A6/000000?text=+)

> Hex : `#EDD5A6`

> Resource : `{x:Static dxui:StatusColorPalette.WarningLight}`

### Warning Air ![#F3E9BC](https://placehold.it/15/F3E9BC/000000?text=+)

> Hex : `#F3E9BC`

> Resource : `{x:Static dxui:StatusColorPalette.WarningAir}`

## Success

### Success Dark ![#006700](https://placehold.it/15/006700/000000?text=+)

> Hex : `#006700`

> Resource : `{x:Static dxui:StatusColorPalette.SuccessDark}`

### Success ![#5CB85C](https://placehold.it/15/5CB85C/000000?text=+)

> Hex : `#5CB85C`

> Resource : `{x:Static dxui:StatusColorPalette.Success}`

### Success Light ![#9FD99F](https://placehold.it/15/9FD99F/000000?text=+)

> Hex : `#9FD99F`

> Resource : `{x:Static dxui:StatusColorPalette.SuccessLight}`

### Success Air ![#CCEBCC](https://placehold.it/15/CCEBCC/000000?text=+)

> Hex : `#CCEBCC`

> Resource : `{x:Static dxui:StatusColorPalette.SuccessAir}`

## Info

### Info Dark ![#266B89](https://placehold.it/15/266B89/000000?text=+)

> Hex : `#266B89`

> Resource : `{x:Static dxui:StatusColorPalette.InfoDark}`

### Info ![#337AB7](https://placehold.it/15/337AB7/000000?text=+)

> Hex : `#337AB7`

> Resource : `{x:Static dxui:StatusColorPalette.Info}`

### Info Light ![#7FAFD8](https://placehold.it/15/7FAFD8/000000?text=+)

> Hex : `#7FAFD8`

> Resource : `{x:Static dxui:StatusColorPalette.InfoLight}`

### Info Air ![#C4DBEF](https://placehold.it/15/C4DBEF/000000?text=+)

> Hex : `#C4DBEF`

> Resource : `{x:Static dxui:StatusColorPalette.InfoAir}`

## Idle

### Idle Dark ![#697577](https://placehold.it/15/697577/000000?text=+)

> Hex : `#697577`

> Resource : `{x:Static dxui:StatusColorPalette.IdleDark}`

### Idle ![#92A1A3](https://placehold.it/15/92A1A3/000000?text=+)

> Hex : `#92A1A3`

> Resource : `{x:Static dxui:StatusColorPalette.Idle}`

### Idle Light ![#B1BEBF](https://placehold.it/15/B1BEBF/000000?text=+)

> Hex : `#B1BEBF`

> Resource : `{x:Static dxui:StatusColorPalette.IdleLight}`

### Idle Air ![#D3DDDE](https://placehold.it/15/D3DDDE/000000?text=+)

> Hex : `#D3DDDE`

> Resource : `{x:Static dxui:StatusColorPalette.IdleAir}`