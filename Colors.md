# Getting started

Use Colors like so:

```xml
<Frame BackgroundColor="{dxui:DIPSColor Theme=TealPrimary}" />
```
or
```xml
<Frame BackgroundColor="{x:Static dxui:Theme.TealPrimary}" /> 
```

> :point_right: `DIPS.Xamarin.UI` library does not have anything built in to support changing between dark / light mode. All of our controls have colors and you are free to use [AppThemeBindings](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/theming/system-theme-changes#appthemebinding-markup-extension) to get the style you want for the different themes.

> :point_right:  We have not included a `ResourceDictionary` with `Color`s because of the lack of Intellisense from our IDE's. With the [`DIPSColor` markup extension](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/MarkupExtensions#dipscolor) we minimize the chances of potential errors when you develop your apps.

> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) 

# Theme
## Teal
### Primary ![#047F89](https://placehold.it/15/047F89/000000?text=+)

> Hex : `#047F89` 

> Resource : `{dxui:DIPSColor Theme=TealPrimary}`

### Primary Light ![#65868F](https://placehold.it/15/65868F/000000?text=+)

> Hex : `#65868F` 

> Resource : `{dxui:DIPSColor Theme=TealPrimaryLight}`

### Primary Air ![#98B2AE](https://placehold.it/15/98B2AE/000000?text=+)

> Hex : `#98B2AE`

> Resource : `{dxui:DIPSColor Theme=TealPrimaryAir}`


### Secondary ![#97C8CD](https://placehold.it/15/97C8CD/000000?text=+)

> Hex : `#97C8CD`

> Resource : `{dxui:DIPSColor Theme=TealSecondary}`

### Secondary Light ![#ECF3F4](https://placehold.it/15/ECF3F4/000000?text=+)

> Hex : `#ECF3F4`

> Resource : `{dxui:DIPSColor Theme=TealSecondaryLight}`

### Secondary Air ![#F0F5F7](https://placehold.it/15/F0F5F7/000000?text=+)

> Hex : `#F0F5F7`

> Resource : `{dxui:DIPSColor Theme=TealSecondaryAir}`

# Color Palette

## Dark

### Dark ![#000000](https://placehold.it/15/000000/000000?text=+)

> Hex : `#000000`

> Resource : `{dxui:DIPSColor ColorPalette=Dark}`

### Dark Light ![#111111](https://placehold.it/15/111111/000000?text=+)

> Hex : `#111111`

> Resource : `{dxui:DIPSColor ColorPalette=DarkLight}`

### Dark Air ![#3B3D3D](https://placehold.it/15/3B3D3D/000000?text=+)

> Hex : `#3B3D3D`

> Resource : `{dxui:DIPSColor ColorPalette=DarkAir}`

## Tertiary

### Tertiary ![#404040](https://placehold.it/15/404040/000000?text=+)

> Hex : `#404040`

> Resource : `{dxui:DIPSColor ColorPalette=Tertiary}`

### Tertiary Light ![#4A4A4A](https://placehold.it/15/4A4A4A/000000?text=+)

> Hex : `#4A4A4A`

> Resource : `{dxui:DIPSColor ColorPalette=TertiaryLight}`

### Tertiary Air ![#646464](https://placehold.it/15/646464/000000?text=+)

> Hex : `#646464`

> Resource : `{dxui:DIPSColor ColorPalette=TertiaryAir}`

## Quaternary

### Quaternary ![#76797A](https://placehold.it/15/76797A/000000?text=+)

> Hex : `#76797A`

> Resource : `{dxui:DIPSColor ColorPalette=Quaternary}`

### Quaternary Light ![#7F7F7F](https://placehold.it/15/7F7F7F/000000?text=+)

> Hex : `#7F7F7F`

> Resource : `{dxui:DIPSColor ColorPalette=QuaternaryLight}`

### Quaternary Air ![#8C8C8C](https://placehold.it/15/8C8C8C/000000?text=+)

> Hex : `#8C8C8C`

> Resource : `{dxui:DIPSColor ColorPalette=QuaternaryAir}`

## Quinary

### Quinary ![#ACACAC](https://placehold.it/15/ACACAC/000000?text=+)

> Hex : `#ACACAC`

> Resource : `{dxui:DIPSColor ColorPalette=Quinary}`

### Quinary Light ![#B2B2B2](https://placehold.it/15/B2B2B2/000000?text=+)

> Hex : `#B2B2B2`

> Resource : `{dxui:DIPSColor ColorPalette=QuinaryLight}`

### Quinary Air ![#D9D9D9](https://placehold.it/15/D9D9D9/000000?text=+)

> Hex : `#D9D9D9`

> Resource : `{dxui:DIPSColor ColorPalette=QuinaryAir}`

## Light

### Light ![#EBEBEB](https://placehold.it/15/EBEBEB/000000?text=+)

> Hex : `#EBEBEB`

> Resource : `{dxui:DIPSColor ColorPalette=Light}`

### Light Light ![#F9F9F9](https://placehold.it/15/F9F9F9/000000?text=+)

> Hex : `#F9F9F9`

> Resource : `{dxui:DIPSColor ColorPalette=LightLight}`

### Light Air ![#FFFFFF](https://placehold.it/15/FFFFFF/000000?text=+)

> Hex : `#FFFFFF`

> Resource : `{dxui:DIPSColor ColorPalette=LightAir}`

## Accent

### Accent ![#AB69BF](https://placehold.it/15/AB69BF/000000?text=+)

> Hex : `#AB69BF`

> Resource : `{dxui:DIPSColor ColorPalette=Accent}`

### Accent Light ![#AB69BF](https://placehold.it/15/AB69BF/000000?text=+)

> Hex : `#D297E3`

> Resource : `{dxui:DIPSColor ColorPalette=AccentLight}`

### Accent Air ![#F4DDFA](https://placehold.it/15/F4DDFA/000000?text=+)

> Hex : `#F4DDFA`

> Resource : `{dxui:DIPSColor ColorPalette=AccentAir}`

# Status Color Palette

## Danger

### Danger Dark ![#C9524D](https://placehold.it/15/C9524D/000000?text=+)

> Hex : `#C9524D`

> Resource : `{dxui:DIPSColor StatusColorPalette=DangerDark}`

### Danger ![#F76D6D](https://placehold.it/15/F76D6D/000000?text=+)

> Hex : `#F76D6D`

> Resource : `{dxui:DIPSColor StatusColorPalette=Danger}`

### Danger Light ![#E19D9A](https://placehold.it/15/E19D9A/000000?text=+)

> Hex : `#E19D9A`

> Resource : `{dxui:DIPSColor StatusColorPalette=DangerLight}`

### Danger Air ![#FFDEDE](https://placehold.it/15/FFDEDE/000000?text=+)

> Hex : `#FFDEDE`

> Resource : `{dxui:DIPSColor StatusColorPalette=DangerAir}`

## Warning

### Warning Dark ![#D29F0F](https://placehold.it/15/D29F0F/000000?text=+)

> Hex : `#D29F0F`

> Resource : `{dxui:DIPSColor StatusColorPalette=WarningDark}`

### Warning ![#FFDC52](https://placehold.it/15/FFDC52/000000?text=+)

> Hex : `#FFDC52`

> Resource : `{dxui:DIPSColor StatusColorPalette=Warning}`

### Warning Light ![#EDD5A6](https://placehold.it/15/EDD5A6/000000?text=+)

> Hex : `#EDD5A6`

> Resource : `{dxui:DIPSColor StatusColorPalette=WarningLight}`

### Warning Air ![#F3E9BC](https://placehold.it/15/F3E9BC/000000?text=+)

> Hex : `#F3E9BC`

> Resource : `{dxui:DIPSColor StatusColorPalette=WarningAir}`

## Success

### Success Dark ![#006700](https://placehold.it/15/006700/000000?text=+)

> Hex : `#006700`

> Resource : `{dxui:DIPSColor StatusColorPalette=SuccessDark}`

### Success ![#5CB85C](https://placehold.it/15/5CB85C/000000?text=+)

> Hex : `#5CB85C`

> Resource : `{dxui:DIPSColor StatusColorPalette=Success}`

### Success Light ![#9FD99F](https://placehold.it/15/9FD99F/000000?text=+)

> Hex : `#9FD99F`

> Resource : `{dxui:DIPSColor StatusColorPalette=SuccessLight}`

### Success Air ![#CCEBCC](https://placehold.it/15/CCEBCC/000000?text=+)

> Hex : `#CCEBCC`

> Resource : `{dxui:DIPSColor StatusColorPalette=SuccessAir}`

## Info

### Info Dark ![#266B89](https://placehold.it/15/266B89/000000?text=+)

> Hex : `#266B89`

> Resource : `{dxui:DIPSColor StatusColorPalette=InfoDark}`

### Info ![#337AB7](https://placehold.it/15/337AB7/000000?text=+)

> Hex : `#337AB7`

> Resource : `{dxui:DIPSColor StatusColorPalette=Info}`

### Info Light ![#7FAFD8](https://placehold.it/15/7FAFD8/000000?text=+)

> Hex : `#7FAFD8`

> Resource : `{dxui:DIPSColor StatusColorPalette=InfoLight}`

### Info Air ![#C4DBEF](https://placehold.it/15/C4DBEF/000000?text=+)

> Hex : `#C4DBEF`

> Resource : `{dxui:DIPSColor StatusColorPalette=InfoAir}`

## Idle

### Idle Dark ![#697577](https://placehold.it/15/697577/000000?text=+)

> Hex : `#697577`

> Resource : `{dxui:DIPSColor StatusColorPalette=IdleDark}`

### Idle ![#92A1A3](https://placehold.it/15/92A1A3/000000?text=+)

> Hex : `#92A1A3`

> Resource : `{dxui:DIPSColor StatusColorPalette=Idle}`

### Idle Light ![#B1BEBF](https://placehold.it/15/B1BEBF/000000?text=+)

> Hex : `#B1BEBF`

> Resource : `{dxui:DIPSColor StatusColorPalette=IdleLight}`

### Idle Air ![#D3DDDE](https://placehold.it/15/D3DDDE/000000?text=+)

> Hex : `#D3DDDE`

> Resource : `{dxui:DIPSColor StatusColorPalette=IdleAir}`