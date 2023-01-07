## ContextMenuButton/Control
namespace `DIPS.Xamarin.UI.Controls.ContextMenu`

To help people to make choices that affect the content or the surrounding views, a context menu can be opened by tapping a button / area within a page. This component lets you place a desired view in your page with an attached context menu. The implementation is inspired from these online sources:
- [iOS Pop-up button guideline](https://developer.apple.com/design/human-interface-guidelines/components/menus-and-actions/pop-up-buttons)
- [iOS Pull-down button guideline](https://developer.apple.com/design/human-interface-guidelines/components/menus-and-actions/pull-down-buttons)
- [Android popup menu guideline](https://developer.android.com/develop/ui/views/components/menus#PopupMenu). 

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/v10.1.0/src/Samples/DIPS.Xamarin.UI.Samples/Controls/ContextMenu)

> :point_right: To get started, make sure you have followed the [getting started steps](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started)

### Example usage
To start off, you will need to either add a `ContextMenuButton` or a `ContextMenuControl ` to your page. A `ContextMenuButton` gives you a Xamarin.Forms `Button` that will open a context menu when the user clicks on it. A `ContextMenuController` gives you a way to customise the view of the content of the button by setting the `ContextMenuController.TheContent` property. To add a context menu you to either of these two controls you will have to set the `ItemSource` property with `ContextMenuItem`.

> :point_right: `ItemSource` is a bindable property which makes this easy to use using the MVVM pattern.

> :point_right: `ItemClickedCommand` / `ItemClicked` event can be used to get a callback with the `ContextMenuItem` that was tapped by the user.

> :point_right: The way you can organise the context menu is limited, but we will add more possibilities later as our requirements changes.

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
![image](https://user-images.githubusercontent.com/2527084/210967457-3a4073a3-d981-42c0-a945-90e7a736b5fa.png)
![image](https://user-images.githubusercontent.com/2527084/210967543-6c10a5fa-df92-48d7-b5c6-fd38dc6b2896.png)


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
![image](https://user-images.githubusercontent.com/2527084/210969259-a0d5c936-df16-453c-85b1-2fe7ddab857c.png)
When a user opens a group it looks like this:
![image](https://user-images.githubusercontent.com/2527084/210969301-e32a3503-d5f5-4e53-bc7f-d1d563d6447c.png)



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
![image](https://user-images.githubusercontent.com/2527084/210969356-2788c788-391f-44bc-858a-ebf4771dc931.png)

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
![image](https://user-images.githubusercontent.com/2527084/210969501-2934389f-08ec-4b46-b968-b8065a0263e2.png)



### Properties
- [`ContextMenuButton`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuButton.Properties.cs) and [`ContextMenuController`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuControl.Properties.cs). These implement the same properties from [`IContextMenu`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/IContextMenu.cs)
- [`ContextMenuGroup`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuGroup.Properties.cs)
- [`ContextMenuItem`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuItem.Properties.cs)




