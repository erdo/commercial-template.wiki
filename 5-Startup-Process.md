TODO

Quite a lot is happening while the animation spinner is showing - it's meant to be a "commercial" template so we are doing things like:

- calling the phone home service which returns a static file letting the client know if it is still supported or not so that it can prompt the user for upgrade if necessary (http not https so that in the event of a certificate invalidation we can still deprecate clients)
- downloading the list of endpoints which drives the rest of the app (let's the server side redirect app users on the fly in the event of DDOS attacks or for load balancing purposes)
- downloading the config (for instance the maximum number on the counter screen is driven by config)
- downloading the feature flags (the app does nothing with these flags at the moment)
- the navigation model is read in from persistent storage so that we start in the same place that the user was last

If all that works, the splash screen is removed and the user is in the app, if there is a failure or an upgrade required, the user will be informed and prevented from using the app. It would be reasonable to let the user in to the app even if there is no network connection (by relying on cached data) but that's not been implemented at the moment