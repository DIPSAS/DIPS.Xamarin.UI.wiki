# Description

The `FloatingActionMenu` is an expandable action menu. `MenuButton`'s can be added to the menu. Each `MenuButton` in the menu have a command and a (optional) title. 

# Getting started

> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) 

The `FloatingActionMenu` needs to live inside of a `ModalityLayout`. The `ModalityLayout` will provide an overlay that is enabled until the menu is closed. It will also add the possibility of tapping the overlay to close the menu. The `ModalityLayout` should be placed at the root of your page for the best user experience. 

```xml
<Contentpage 
   ...
   xmlns:dxui="http://dips.xamarin.ui.com"
   ... >
<dxui:ModalityLayout>
            <dxui:ModalityLayout.Behaviors>
                <dxui:FloatingActionMenuBehaviour>
                    <dxui:MenuButton Title="Title 1"
                                     Command="{Binding DoSomething}"/>
                    <dxui:MenuButton Title="Title 2"
                                     Command="{Binding DoSomething}"/>
                    <dxui:MenuButton Title="Title 3"
                                     Command="{Binding DoSomething}"/>
                </dxui:FloatingActionMenuBehaviour>
            </dxui:ModalityLayout.Behaviors>
    <!-- page content goes here -->
<dxui:ModalityLayout>
```

> 👉 Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/Samples/DIPS.Xamarin.UI.Samples/Controls/FloatingActionMenu)

## Opening and closing

The menu opens and closes on tapping the expand button.

![image](https://user-images.githubusercontent.com/22314146/74728833-c0d9b100-5243-11ea-8719-ddbc487d4cda.png)

It will also close if the overlay is tapped. 

Programatically the menu can be closed or opened by binding to `IsOpen`.

```xml
    <dxui:FloatingActionMenuBehaviour IsOpen="{Binding Show}">
                    <dxui:MenuButton Title="Title"
                                     Command="{Binding }"/>
    </dxui:FloatingActionMenuBehaviour>
```

## Customization

### Expand button

Customization of the expand button is done with properties on the `FloatingActionMenuBehaviour`:

```xml
    <dxui:FloatingActionMenuBehaviour Size="60"
                                      ExpandButtonBackgroundColor="CadetBlue"
                                      ExpandButtonText="Open"
                                      ExpandButtonFontSize="12"
                                      ExpandButtonTextColor="Azure"
                                      ExpandButtonFontFamily="">

```

The size of the menu buttons will be the same as the expand button. Set with the `Size` property.

![image](https://user-images.githubusercontent.com/22314146/74728668-7bb57f00-5243-11ea-8398-d467fc632c39.png)


### Menu buttons

Customization of a `MenuButton`:

```xml
    <dxui:MenuButton BackgroundColor="CornflowerBlue"
                        Text="Icon"
                        TextColor="GreenYellow"
                        FontSize="14"
                        Title="A title"
                        TitleTextColor="Black"
                        TitleFontSize="16"
                        FontFamily=""/>
```

![image](https://user-images.githubusercontent.com/22314146/74728453-13ff3400-5243-11ea-8593-0e89d261488c.png)

The title and the text inside the button shares the `FontFamily`.

## Positioning

Valid values between 0-1. Will position the menu relative to the width and height of the `ModalityLayout` using proportional values. Values of 1 will put the menu at the bottom right corner of the `ModalityLayout`. The only supported direction of animation is up and there are no checks to stop the animation moving the buttons off the screen. 

```xml
    <dxui:FloatingActionMenuBehaviour XPosition=".9"
                                      YPosition=".9">

```

## Disable/Enable a menubutton

Use the `IsEnabled` property to change the behaviour of the menu button. When disabled the button will be greyed out and the command will not fire. The menu will automatically close when tapping a disabled button. 

```xml
    <dxui:MenuButton IsEnabled="{Binding IsEnabled}">
```

A disabled button: 

![image](https://user-images.githubusercontent.com/22314146/74729235-6856e380-5244-11ea-87e0-099c18dde238.png)

## Bindingcontext

The control inherits the bindingcontext of the `ModalityLayout`.

## Properties `FloatingActionMenuBehaviour`

| Property | Explanation | Remarks | default value |
|---------------|---------------|---------------|---------------|
| `IsOpen` | Describes the current state of the menu. | Use this to open or close the menu programatically | `False` |
| `IsVisible` | Determines the visibility of the floating action menu. | | `True` |
| `Children` | List of menu button children. | | |
| `XPosition` | The X-position of the control. Is proportional to the Layout it's added to. Values between 0-1. | A value of 1 will align the right edge of the menu to the layout's right side. | |
| `YPosition` | The Y-position of the control. Is proportional to the Layout it's added to. Values between 0-1. | A value of 1 will align the bottom edge of the menu to the layout's bottom edge. | |
| `ExpandButtonTextColor` | The text color of the text in the expand button. | | `White` |
| `ExpandButtonBackgroundColor` | The background color of the expand button. | | `MediumPurple` |
| `ExpandButtonText` | The text in the expand button. | | | 
| `ExpandButtonFontFamily` | FontFamily of the text in the expand button. | | |
| `Size` | The size of the buttons. | The `MenuButtons` inside of this menu will inherit this size. | `60` | 
| `ExpandButtonFontSize` | FontSize of the text in the expand button. | | `12` |
| `OnBeforeOpen` | Event that is raised before opening animation starts. | | |
| `OnBeforeOpenCommand` | Command that is executed before opening animation starts. | | |
| `OnBeforeOpenCommandParameter` | The parameter passed to `OnBeforeOpenCommand`. | | `null`|
| `OnAfterOpen` | Event that is raised after opening animation completes. | | |
| `OnAfterOpenCommand` | Command that is executed after opening animation completes. | | |
| `OnAfterOpenCommandParameter` | The parameter passed to `OnAfterOpenCommand`. | | `null`|
| `OnBeforeClose` | Event that is raised before closing animation starts. | | |
| `OnBeforeCloseCommand` | Command that is executed before closing animation starts. | | |
| `OnBeforeCloseCommandParameter` | The parameter passed to `OnBeforeCloseCommand`. | | `null`|
| `OnAfterClose` | Event that is raised after closing animation completes. | | |
| `OnAfterCloseCommand` | Command that is executed after closing animation completes. | | |
| `OnAfterCloseCommandParameter` | The parameter passed to `OnAfterClose    Command`. | | `null`|

## Properties `MenuButton`

| Property | Explanation | Remarks | default value |
|---------------|---------------|---------------|---------------|
| `FontSize` | The font size of the text in the button. | | `12` |
| `TitleFontSize` | The font size of the title. | | `12` |
| `IsEnabled` | Disables the button command. | | `true` |
| `FontFamily` | The font family of the text in the button and the title. | | |
| `Text` | The text in the button. | | |
| `TextColor` | The color of the text in the button. | | `Black` |
| `TitleTextColor` | The color of the text in the title. | | |
| `BackgroundColor` | The background color of the button. | | `White` |
| `CommandParameter` | The parameter sent with the `Command` | | |
| `Command` | The command that is executed when the button is tapped. | | |
| `Title` | The text of the title next to the button. | | | 
| `TitleFontFamily` | Font family of the title. | | |
| `CloseOnOverlayTapped` | Determines if the modality component should close when the overlay is tapped.  || true|

## Properties `MenuBadge`
| Property | Explanation | Remarks | default value |
|---------------|---------------|---------------|---------------|
| `BadgeFontFamily` | The `FontFamily` of the text in the badge | This is a bindable property | `Null` |

## Preview Features

Pass the `String Identifier` value to `EnableFeature()`.

*Available preview features* 
| Feature | Description | Property | String Identifier | 
| --- | --- | --- | --- |
| `MenuButtonBadgeAnimation` | Adds two animations to the `MenuButton` badge: When the `IsBadgeVisible` property changes to `true` and when the `BadgeCount` property changes. | `MenuButtonBadgeAnimation` | `"MenuButtonBadgeAnimation"` |
