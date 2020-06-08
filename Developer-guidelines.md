# Developer guidelines

## Branch policies
`master` is our default branch. It is protected and every commit has to be a part of a pull request in order for it to be merged. A pull request will trigger a Azure pipeline build that will build and run tests. It will also need a approval from a reviewer.

## Releasing

Starting a releasing is done by tagging.

* Tag the `master` branch with the following patterns
    * Pre-release: `v<major>.<minor>.<patch>-pre<incrementingNumber>`. i.e: `v1.0.0-pre001`
    * Release: `v<major>.<minor>.<patch>`. i.e: `v1.0.0`

This will trigger a Azure pipeline build that will create a `.nupkg` and publish it as a artifact. A release pipeline build will trigger and publish the nuget package [here](https://www.nuget.org/packages/DIPS.Xamarin.UI/).

## Public contributions

A fork has to be used when contributing to this repository.

### Adding new functionality

When adding new UI components you should:
- Add the code for the new functionality to a suiting namespace.
- Make sure that namespace is a part of our our [`XmlnsDefinitions`](https://github.com/DIPSAS/DIPS.Xamarin.UI/blob/c888bbebe71c3cb35debcc793da82de1dcacfcbc/src/DIPS.Xamarin.UI/AssemblyInfo.cs#L12)
- Comment all public properties. (CI build will break if you don't)
- Add an sample in the [samples](https://github.com/DIPSAS/DIPS.Xamarin.UI/tree/master/src/Samples) app.
    - Follow the same namespace that you added the code to.

Contact a team-member if you need any guideance. 👍