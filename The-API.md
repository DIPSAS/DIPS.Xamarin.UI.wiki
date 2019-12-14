# Table of contents
- [Table of contents](#table-of-contents)
- [PropertyChangedExtensions](#propertychangedextensions)
  - [Raise property changed for a property](#raise-property-changed-for-a-property)
    - [Outside of a property](#outside-of-a-property)
    - [Inside of a property](#inside-of-a-property)
  - [Raise on property changed after setting a value to a backing store](#raise-on-property-changed-after-setting-a-value-to-a-backing-store)
  - [Raise multiple property changes](#raise-multiple-property-changes)
- [AsyncCommand](#asynccommand)
- [ObjectExtensions](#objectextensions)
  - [GetPropertyValue()](#getpropertyvalue)

# PropertyChangedExtensions

Notifying property changed is a common scenario when working with Xamarin.Forms and the MVVM-pattern. We do not want our consumers to have to inherit from a base class to notify when property changed. We provide an extension based solution for our consumers.

A view model normally implement `INotifyPropertyChanged`. With our API you only need to implement the `PropertyChangedEventHandler`.

> The `PropertyChangedEventHandler` is called `PropertyChanged` in our examples.

## Raise property changed for a property

### Outside of a property

```csharp
public void DoSomething()
{
    ...
    this.OnPropertyChanged(nameof(MyProperty), PropertyChanged);
    //or
    PropertyChanged.Raise(nameof(MyProperty));
    ...
}

```

### Inside of a property

```csharp
public string MyProperty
{
    get => m_myBackingStore;
    set 
    {
        ...
        this.OnPropertyChanged(PropertyChanged);
        //or
        PropertyChanged.Raise();
        ...
    }
}
```

## Raise on property changed after setting a value to a backing store

```csharp
public string MyProperty
{
    get => m_myBackingStore;
    set 
    {
        ...
        this.Set(ref m_myBackingStore, value, PropertyChanged);
        //or
        PropertyChanged.RaiseWhenSet(ref m_myBackingStore, value);
        ...
    }
}
```

> `Set()` and `RaiseAfter()` returns a boolean value indicating if the value was set or not.

## Raise multiple property changes

```csharp
public void DoSomething()
{
    ...
    this.OnMultiplePropertiesChanged(
        nameof(MyProperty), 
        nameof(MySecondProperty),
        nameof(MyThirdProperty),
        PropertyChanged);
    //or
    PropertyChanged.RaiseForEach(
        nameof(MyProperty),
        nameof(MySecondProperty),
        nameof(MyThirdProperty));
    ...
}

```

Other samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Extensions/PropertyChangedViewModel.cs).

# AsyncCommand

Creates a task based `ICommand` to help clean up view models when using the MVVM-pattern. We want to minimize the amount of async void code. This command supports exception handling, by absorbing exceptions, unless you specify how you want to handle it.

Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/0.4.0/src/Samples/DIPS.Xamarin.UI.Samples/Commands/AsyncCommandViewModel.cs).

# ObjectExtensions

## GetPropertyValue()

Uses reflection to get an property value of an `object` using only an ``string`` as an identifier. This is to get the appropriate value for `RadioButtonGroup.DisplayMemberPath`.