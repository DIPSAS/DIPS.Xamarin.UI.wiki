# Table of contents
1. [PropertyChangedExtensions](#propertychangedextensions)
2. [AsyncCommand](#asynccommand)
3. [ObjectExtensions](#objectextensions)

> Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/Samples/DIPS.Xamarin.UI.Samples).

Our API includes the following:

# PropertyChangedExtensions

Notifying property changed is a common scenario when working with Xamarin.Forms and the MVVM-pattern. We do not want our consumers to have to inherit from a base class to notify when property changed. We provide an extension based solution for our consumers.

[Samples](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Extensions/PropertyChangedViewModel.cs).

# AsyncCommand

Creates a task based `ICommand` to help clean up view models when using the MVVM-pattern. We want to minimize the amount of async void code. This command supports exception handling, by absorbing exceptions, unless you specify how you want to handle it.

[Sample](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/0.4.0/src/Samples/DIPS.Xamarin.UI.Samples/Commands/AsyncCommandViewModel.cs)

# ObjectExtensions

## GetPropertyValue()

Uses reflection to get an property value of an `object` using only an ``string`` as an identifier. This is to get the appropriate value for `RadioButtonGroup.DisplayMemberPath`.