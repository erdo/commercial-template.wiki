Quite a lot is happening while the splash screen is displaying - it's a commercial template, so we are doing things like:


- Loading the locally stored user settings, this includes things like darkMode preferences so they need to be loaded very early on
- Calling the phone home service which makes an HTTP call to a static file containing some key information, including the minimum supported version (so the app can nag or force the user to upgrade before continuing). For this static file I'd recommend using an HTTP end point because it will still be accessible to a client in the event that a root certificate is invalidated or otherwise removed from a device, which will let you continue to deprecate older clients to move them to a new endpoint
- Downloading the list of endpoints which drives the rest of the app (this step is sometimes quite useful because it can let the server side redirect app users on the fly for load balancing purposes or in the event of DDOS attacks)
- Downloading the config, this also needs to be done before the rest of the app is loaded as the values specified in the config drive some of the model behaviour. For instance the minimum and maximum values of the counter screen is driven by config, see [CounterModel.kt](https://github.com/erdo/commercial-template/blob/main/domain/src/main/kotlin/foo/bar/clean/domain/features/counter/CounterModel.kt)
- Downloading the feature flags file so that features can be remotely enabled/disabled. The app keeps these flags available to the rest of the app via the state of the FeatureFlagsModel, but currently there is no feature which is dependent on these flags.
- The navigation model is the last thing to be read in from persistent storage. This is so that we start the user in the same place that they were last. It is also the point at which any deep link information would be written to the navigation model, but that's not been implemented currently.

If all that works, the splash screen is removed and the user is dropped into the app proper, if there is a network failure or an upgrade required, the user will be informed and prevented from using the app.

It would be reasonable to let the user in to the app even if there is no network connection (by relying on cached data) but that's not been implemented at the moment
