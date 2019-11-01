> Samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/Samples/DIPS.Xamarin.UI.Samples).

Our API includes the following:

# PropertyChangedExtensions

Notifying property changed is a common scenario when working with Xamarin.Forms and the MVVM-pattern. We do not want our consumers to have to inherit from a base class to notify when property changed. We have landed on providing several extension methods, and the samples can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/master/src/Samples/DIPS.Xamarin.UI.Samples/Extensions/PropertyChangedViewModel.cs).

# AsyncCommand

Creates a task based on the execute of a command to clean up ViewModels in the MVVM-pattern. We want to minimise the amount of async void code. This command supports exception handling, by absorbing exceptions, unless you specify how you want to handle it.
Sample of usages can be found [here](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/0.4.0/src/Samples/DIPS.Xamarin.UI.Samples/Commands/AsyncCommandViewModel.cs)
