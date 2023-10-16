There is a single consistent pattern that runs throughout the app.

The UI is driven by observed state changes (the single source of truth is the state in the domain module). And user Actions get sent back to the domain in UDF style.

![udf simplified](udf.png)

A lot of the time we have composables that are observing state changes in multiple models, there is a different ActionHandler for each Screen, and each ActionHandler can be calling functions on several domain models

![udf more realistic](udf-real.png)


## Feature Models

Every feature (like the TodoList, the Counter etc) is implemented as a model. You can find these models [here](https://github.com/erdo/commercial-template/tree/main/domain/src/main/kotlin/foo/bar/clean/domain/features)

Each model contains the internal logic of the feature, and exposes immutable state which is observed by other parts of the app. They tend to be a few hundreds lines long, pure kotlin and easily unit testable.

An easy one to understand is probably the [CounterModel.kt](https://github.com/erdo/commercial-template/blob/main/domain/src/main/kotlin/foo/bar/clean/domain/features/counter/CounterModel.kt). Some models persist their data using the file system (like CounterModel.kt does) others are backed by a db (like TodoModel.kt), some make GraphQL network calls (like SpaceLaunchModel.kt) others make regular REST calls (like TicketModel.kt). Those details are not exposed publicly by the model though.

The public structure of the CounterModel.kt looks like this:

![module structure](counter-structure.png)

It only exposes its state, and two mutator functions: increase() and decrease()

The assumption is these functions will be called on the UI thread, so they return immediately, and they are not suspend functions (asynchronous work when needed happens behind the public API). The functions also don't return any data, any results are returned via observed state changes. State changes can happen at any time, not just as a result of user actions (network changes, timeouts, notifications being received to the device etc can all cause observable state changes that will automatically update the UI).


## State driven UI Screens

In the Screen classes eg [CounterScreen.kt](https://github.com/erdo/commercial-template/blob/main/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/screens/counter/CounterScreen.kt) we get a reference to the CounterModel, and observe it for its state changes.

![counter screen code](counter-screen.png)

This state then drives the UI [CounterView.kt](https://github.com/erdo/commercial-template/blob/main/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/screens/counter/CounterView.kt). A screen can be driven from multiple states from multiple different models like in [TicketScreen.kt](https://github.com/erdo/commercial-template/blob/main/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/screens/ticket/TicketScreen.kt)


## User Action Handlers

When an action is taken by the user, we send Action classes to an ActionHandler eg: [ActionHandlerCounterScreen.kt](https://github.com/erdo/commercial-template/blob/main/ui/src/main/kotlin/foo/bar/clean/ui/actionhandlers/screens/ActionHandlerCounterScreen.kt)

![counter action handler](counter-action-handler.png)

This action handler is responsible for making calls in to the domain layer and it does that by making fire and forget function calls on the models.


---


## Thinner UI layer

This process means there is no need for suspend calls or coroutine management in the UI layer, nothing is waiting around for a response from an action (the UI layer continues to observe any state changes regardless). The UI is still completely asynchronous and reactive, but without the typical boiler plate. There are in fact almost no coroutines in the whole of the UI layer.

The whole app works with this observing state pattern, even the splash screen and the navigation!

## Where are the ViewModels?

There is nothing stopping us adding ViewModels between the composables and the domain, but with this setup there is a lot less for a ViewModel to do.

We are using derived states in some Screens like TicketScreen.kt (view states based on combining different domain model states). But these fit quite comfortably within the Screen or View classes (or could be included in their own file).

![ticket viewState](ticket-viewstate.png)

Another operation we are doing that we might have done in a ViewModel previously is mapping between domain objects and localised String representations, but in this case all that is required is a simple extension function like in TicketView.kt:

![ui mapping](ui-mapping.png)




