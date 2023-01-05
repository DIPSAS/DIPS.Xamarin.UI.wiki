## ContextMenuButton/Control
namespace `DIPS.Xamarin.UI.Controls.ContextMenu`

DIPS Context Menu as a popup is inspired by the [iOS Pop-up button guideline](https://developer.apple.com/design/human-interface-guidelines/components/menus-and-actions/pop-up-buttons)/[iOS Pull-down button guideline](https://developer.apple.com/design/human-interface-guidelines/components/menus-and-actions/pull-down-buttons) and the [Android popup menu guideline](https://developer.android.com/develop/ui/views/components/menus#PopupMenu). A popup button that opens a context menu can help people to make choices that affects the their content or the surrounding views.

The way you can organise the context menu is limited, but we will add more possibilities later as our requirements changes.
Samples can be found [here](...) < add later

> :point_right: To get started, make sure you have followed the [getting started steps](Https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started) 
### Example usage
### `ContextMenuButton` / `ContextMenuControl `
To start off, you will need to either add a `ContextMenuButton` or a `ContextMenuControl ` to your view. A `ContextMenuButton` gives you a Xamarin.Forms `Button` that will open a context menu when the user clicks on it. A `ContextMenuController` gives you a way to customise the view of the content of the button by setting the `ContextMenuController.TheContent` property. To add a context menu you to either of these two controls you will have to set the `ItemSource` property with `ContextMenuItem`.

> :point_right: `ItemSource` is a bindable property which makes this easy to use using the MVVM pattern.

> :point_right: `ItemClickedCommand` / `ItemClicked` event can be used to get a callback with the `ContextMenuItem` that was tapped by the user.

#### Menu item as an action
Present items in the menu as actions that the user can tap. You can achieve this behaviour by simply adding a `ContextMenuItem` and setting the `ContextMenuItem .Title`. 

```xml
<!-- Single item -->
<contextMenu:ContextMenuControl VerticalOptions="Start"
                                ItemClickedCommand="{Binding ItemClickedCommand}">
    <contextMenu:ContextMenuControl.ItemsSource>
        <contextMenu:ContextMenuItem Title="Item" />
    </contextMenu:ContextMenuControl.ItemsSource>
    <Button Text="Single item"
            BackgroundColor="White" />
</contextMenu:ContextMenuControl>
```

When the user opens the context menu it will look like this on both platforms:
< insert picture here >

#### Menu item in groups
Display menu items inside of a group / submenu to group up items that are similar to each other or to limit the number of items on the root of the context menu.

```xml
<!-- Grouped items -->
<contextMenu:ContextMenuControl VerticalOptions="Start"
                                ItemClickedCommand="{Binding ItemClickedCommand}">
    <contextMenu:ContextMenuControl.ItemsSource>
        <contextMenu:ContextMenuGroup Title="Group 1">
            <contextMenu:ContextMenuItem Title="Item 1" />
            <contextMenu:ContextMenuItem Title="Item 2" />
        </contextMenu:ContextMenuGroup>
        <contextMenu:ContextMenuGroup Title="Group 2">
            <contextMenu:ContextMenuItem Title="Item 1" />
            <contextMenu:ContextMenuItem Title="Item 2" />
        </contextMenu:ContextMenuGroup>
    </contextMenu:ContextMenuControl.ItemsSource>
    <Button Text="Grouped items"
            BackgroundColor="White" />
</contextMenu:ContextMenuControl>
```
When the user opens the context menu it will look like this on both platforms:
< insert picture here >


#### Menu item as an checkable action
Present items as menu items that the user can click to toggle something on / off. 
##### "Single" check-mode
Every item is individual and checking them do not un-check the other items surrounding items.

```xml
<!--Checkable items (single)-->
<contextMenu:ContextMenuControl VerticalOptions="Start"
                                ItemClickedCommand="{Binding ItemClickedCommand}">
    <contextMenu:ContextMenuControl.ItemsSource>
        <contextMenu:ContextMenuGroup IsCheckable="True">
            <contextMenu:ContextMenuItem Title="Item 1" />
            <contextMenu:ContextMenuItem Title="Item 2" />
        </contextMenu:ContextMenuGroup>
    </contextMenu:ContextMenuControl.ItemsSource>
    <Button Text="Checkable items (single)"
            BackgroundColor="White" />
</contextMenu:ContextMenuControl>
```

When the user opens the context menu it will look like this on both platforms:
< insert picture here >

##### "All" check-mode
Items that are grouped together and checked will un-check the surrounding items, like a radio button.

```xml
<!--Checkable items (all)-->
<contextMenu:ContextMenuControl VerticalOptions="Start"
                                ItemClickedCommand="{Binding ItemClickedCommand}">
    <contextMenu:ContextMenuControl.ItemsSource>
        <contextMenu:ContextMenuItem Title="Item 1"
                                     IsCheckable="True" />
        <contextMenu:ContextMenuItem Title="Test 2"
                                     IsCheckable="True" />
    </contextMenu:ContextMenuControl.ItemsSource>
    <Button Text="Checkable items (all)"
            BackgroundColor="White" />
</contextMenu:ContextMenuControl>
```

When the user opens the context menu it will look like this on both platforms:
< insert picture here >


### Properties
<Add links to properties classes from code>




