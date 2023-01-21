## ContextMenuButton / ContextMenuController
namespace `DIPS.Xamarin.UI.Controls.ContextMenu`

To help people make choices that affect the content or the surrounding views, a context menu can be opened by tapping a button / area within a page. This component lets you place a desired view in your page with an attached context menu. The implementation is inspired from these online sources:
- [iOS Pop-up button guideline](https://developer.apple.com/design/human-interface-guidelines/components/menus-and-actions/pop-up-buttons)
- [iOS Pull-down button guideline](https://developer.apple.com/design/human-interface-guidelines/components/menus-and-actions/pull-down-buttons)
- [Android popup menu guideline](https://developer.android.com/develop/ui/views/components/menus#PopupMenu). 

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/v10.1.0/src/Samples/DIPS.Xamarin.UI.Samples/Controls/ContextMenu)

---

To start off, you will need to either add a `ContextMenuButton` or a `ContextMenuControl ` to your page. A `ContextMenuButton` gives you a Xamarin.Forms `Button` that will open a context menu when people click it. A `ContextMenuController` gives you a way to customise the view of the content of the button by setting the `ContextMenuController.TheContent` property. To add a context menu you to either of these two controls you will have to set the `ItemSource` property with `ContextMenuItem`.

> :point_right: To get started, make sure you have followed the [getting started steps](https://github.com/DIPSAS/DIPS.Xamarin.UI/wiki/Getting-Started)

> :point_right: `ItemSource` is a bindable property which makes this easy to use using the MVVM pattern.

> :point_right: `ItemClickedCommand` / `ItemClicked` event can be used to get a callback with the `ContextMenuItem` that tapped by people.

> :point_right: The way you can organise the context menu is limited, but we will add more possibilities later as our requirements changes.

### Context menu item as an action
Present items in the menu as actions that people can tap. You can achieve this behaviour by simply adding a `ContextMenuItem` and setting the `ContextMenuItem .Title`. 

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
![image](https://user-images.githubusercontent.com/2527084/210967457-3a4073a3-d981-42c0-a945-90e7a736b5fa.png)


### Context menu item in groups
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
![image](https://user-images.githubusercontent.com/2527084/210969259-a0d5c936-df16-453c-85b1-2fe7ddab857c.png)

When people open a group it looks like this:

![image](https://user-images.githubusercontent.com/2527084/210969301-e32a3503-d5f5-4e53-bc7f-d1d563d6447c.png)



### Context menu item as an checkable action
Present items as menu items that people can click to toggle something on / off. 
#### "Single" check-mode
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
![image](https://user-images.githubusercontent.com/2527084/210969356-2788c788-391f-44bc-858a-ebf4771dc931.png)

#### "All" check-mode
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
![image](https://user-images.githubusercontent.com/2527084/210969501-2934389f-08ec-4b46-b968-b8065a0263e2.png)


### Icons
You do have the ability to add icons to your context menu items so people can more easily scan through and recognise the options they have. This requires you to follow the Xamarin approach by adding an image in your Android and iOS resources. Once that is done you can refer it like you would with any other Xamarin component that takes a image source:
```xml
<!-- Single item -->
<contextMenu:ContextMenuControl VerticalOptions="Start"
                                ItemClickedCommand="{Binding ItemClickedCommand}">
    <contextMenu:ContextMenuControl.ItemsSource>
        <contextMenu:ContextMenuItem Title="Edit" Icon="edit" />
    </contextMenu:ContextMenuControl.ItemsSource>
    <Button Text="Single item"
            BackgroundColor="White" />
</contextMenu:ContextMenuControl>
```
![](https://user-images.githubusercontent.com/2527084/211195156-45e3dd4a-4c19-4de6-8d1f-10a6f1cddabf.png)

##### Using built in icons
You can override the icon by specifying a android resource name or a iOS system symbol name:

**Android:**
```xml
<contextMenu:ContextMenuControl VerticalOptions="Start"
                                ItemClickedCommand="{Binding ItemClickedCommand}">
    <contextMenu:ContextMenuControl.ItemsSource>
        <contextMenu:ContextMenuItem Title="Edit" Icon="edit">
            <contextMenu:ContextMenuItem.AndroidOptions>
                <contextMenu:AndroidContextMenuItemOptions IconResourceName="material_ic_edit_black_24dp"/>
            </contextMenu:ContextMenuItem.AndroidOptions>
        </contextMenu:ContextMenuItem>
    </contextMenu:ContextMenuControl.ItemsSource>
    <Button Text="Single item"
            BackgroundColor="White" />
</contextMenu:ContextMenuControl>
```

**iOS:**
```xml
<!-- Single item -->
<contextMenu:ContextMenuControl VerticalOptions="Start"
                                ItemClickedCommand="{Binding ItemClickedCommand}">
    <contextMenu:ContextMenuControl.ItemsSource>
        <contextMenu:ContextMenuItem Title="Edit" Icon="edit">
            <contextMenu:ContextMenuItem.iOSOptions>
                <contextMenu:iOSContextMenuItemOptions SystemIconName="pencil"/>
            </contextMenu:ContextMenuItem.iOSOptions>
        </contextMenu:ContextMenuItem>
    </contextMenu:ContextMenuControl.ItemsSource>
    <Button Text="Single item"
            BackgroundColor="White" />
</contextMenu:ContextMenuControl>
```

On Android it would look exactly the same as `material_ic_edit_black_24dp` is the exact same icon as the one that was downloaded to `edit.png`, but on iOS this will replace the icon with [SF Symbol](https://developer.apple.com/sf-symbols/) `pencil`:

![](https://user-images.githubusercontent.com/2527084/211195237-1dccaafe-3550-4f3a-a4d5-c94f0f8d8f86.png)



### Properties
Here is a list of the properties available when using context menu and context menu items:
 
- [`ContextMenuButton`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuButton.Properties.cs) and [`ContextMenuController`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuControl.Properties.cs). These implement the same properties from [`IContextMenu`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/IContextMenu.cs)
- [`ContextMenuGroup`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuGroup.Properties.cs)
- [`ContextMenuItem`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/DIPS.Xamarin.UI/Controls/ContextMenu/ContextMenuItem.Properties.cs)




