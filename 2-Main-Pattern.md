TODO

There is a single consistent pattern that runs throughout the app

It starts with state, that state is kept in the domain layer, in a single source of truth called a (Whatever)Model, these are all single instance objects which have application life cycle scope (don't worry their memory foot print is tiny). If it's something we want to keep around, it's persisted in the domain layer to survive process death.

These models are observable, so if anything is interested in what state they contain, they just observe them (typically it's the UI that is observing the domain models and refreshing their displays whenever the state changes)

The easiest one to understand is probably the [CounterModel.kt](https://github.com/erdo/commercial-template/blob/main/domain/src/main/kotlin/foo/bar/clean/domain/features/counter/CounterModel.kt)

All of the models are in the feature package inside the kotlin only domain model and they drive the entire app, some are backed by a db (like the TodoModel.kt) some are backed by network calls (like the SpaceLaunchModel.kt)

The API between the domain and the ui modules is very UDF based

In the Screen classes eg [CounterScreen.kt](https://github.com/erdo/commercial-template/blob/main/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/screens/counter/CounterScreen.kt) we get a reference to the CounterModel and treat it as a state provider

``` counterStateProvider: ReadableState<CounterState> = (koinInject() as CounterModel)```

this state then drives the UI (as screen can be driven from multiple states from multiple different models)

When an action is taken by the user, we send Action classes to an ActionHandler eg: [ActionHandlerCounterScreen.kt](https://github.com/erdo/commercial-template/blob/main/ui/src/main/kotlin/foo/bar/clean/ui/actionhandlers/screens/ActionHandlerCounterScreen.kt)

This action handler calls the domain with fire and forget function calls (and the UI picks up on any state changes as usual).

This process means there is no need for suspend calls or coroutine management in the UI layer, nothing is waiting around for a response from an action (state observation continues regardless)

There is plenty of asynchronous work going, it's just happening in the domain or data layer (away from tricky life cycle issues). An example model that is doing asynchronous work with coroutines: [SpaceLaunchModel.kt](https://github.com/erdo/commercial-template/blob/main/domain/src/main/kotlin/foo/bar/clean/domain/features/spacelaunch/SpaceLaunchModel.kt)

The whole app works like this, even the splash screen and the navigation!

Where are the ViewModels? Well there currently aren't any, but there are occasionally derived states, or formatting mappers in the UI layer (which is one of the jobs that a view model might do). Nothing stopping us adding view models, but so far with our state mainly kept in the domain layer, there hasn't been any benefit to doing that