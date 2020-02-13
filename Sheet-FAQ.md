# Sheet and navigationbar

The sheet component will not have anything built in to disable the back buttons in the navigation bar. It will also not have anything built in to handle the android back button.

The reason for this is because we have discussed that this might wary in different cases of an app. This should be handled by the consumers of the sheet.


## Disable navigation back button:

#### When something changed

```csharp
public void OnSomethingChangedEvent(..)
{
    if(Sheet.IsOpen)
    {
        NavigationBar.HasBackButton = false;
    }
    else
    {
        NavigationBar.HasBackButton = true;
    }
    
}
```

#### Bind it in your ContentPage

```xml
<ContentPage
    ...
    NavigationPage.HasBackButton="{Binding ViewModelProperty}"
    >
```

```xml
<ContentPage
    ...
    NavigationPage.HasBackButton="{Binding Source{x:reference Sheet}, Path=IsOpen}"
    >
        ...
        <dxui:SheetBehavior x:Name="Sheet" ... >
        ...
```

## Remove navigation bar

#### When something changed
```csharp
public void OnSomethingChangedEvent(..)
{
    if(Sheet.IsOpen)
    {
        NavigationBar.HasNavigationBar = false;
    }
    else
    {
        NavigationBar.HasNavigationBar = true;
    }
    
}
```

#### Bind it in your ContentPage

```xml
<ContentPage
    ...
    NavigationPage.HasNavigationBar="{Binding ViewModelProperty}"
    >
```

Or bind it to the sheet behavior
```xml
<ContentPage
    ...
    NavigationPage.HasBacHasNavigationBarkButton="{Binding Source{x:reference Sheet}, Path=IsOpen}"
    >
        ...
        <dxui:SheetBehavior x:Name="Sheet" ... >
        ...
```

# Setting your own autoclose position

## Scenario

You want the sheet to be visible from 50% of the screen, but close when people drag it to 47%.

## Problem 

The sheet component will automatically close at 5% of the screen, and there is no way of overriding that threshold.

## Solution 

* Set a fixed position for the sheet.
* Subscribe to the `OnPositionChanged` event.
* Check the current position and close the sheet when it reaches a treshold.
### MVVM
```xml
<dxui:SheetBehavior Position="0.5" 
                    IsOpen="{Binding IsOpen}" 
                    OnPositionChangedCommand="{Binding PositionChangedCommand}">
```

```csharp
public class ViewModel : INotifyPropertyChanged
{
    public ViewModel()
    {
        PositionChangedCommand = new Command(PositionChanged);
    }

    public bool IsOpen {get;set;} //Has implemented notify property changed
    public ICommand PositionChangedCommand {get;}

    private void PositionChanged(double newPosition)
    {
        if (newPosition == 0.47)
            {
                IsOpen = false;
            }
    }
}
```

### CodeBehind:
```xml
<dxui:SheetBehavior Position="0.5" 
                    OnPositionChanged="PositionChanged">
```

```csharp
private void PositionChanged(object sender, PositionEventArgs e)
{
    if (!(sender is SheetBehavior sheet)) return;
    if (e.NewPosition == 0.47)
    {
         sheet.IsOpen = false;
    }
}
```
