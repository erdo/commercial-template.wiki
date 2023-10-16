There's quite a bit of reasoning behind the decision to drive the app completely with state, and it's not really necessary to know the details in order to understand the app, but for background, the thought process goes something like this:

## State Change = Event

Firstly it's interesting to note that *States and Events are equivalent*. For any event, you can come up with a before and after state to represent it. Similarly, any state and especially changes of state, can be represented as events.

![state changes are events](state-event.png)

Note: the events happen at the state change boundaries

## Why not use events everywhere?

Events like "sign-in-succeeded" seem pretty intuitive, why not just use events throughout the app? Basically because **unrivalled and unexpected complexity rapidly ensues!** even for trivial UIs.

[This post](https://dev.to/erdo/tutorial-spot-the-deliberate-bug-165k) highlights how easy it is to write buggy event driven code from simple requirements. And there's a fairly good real world example in this [re-write of an android architecture components sample app](https://dev.to/erdo/tutorial-android-architecture-blueprints-full-todo-app-mvo-edition-259o#fixing-the-view-layer) (originally written using events, re-written to be driven by state).

## Why not use state everywhere?

Ok so why don't we just use state everywhere then? Well we can, (that's what the [fore](https://erdo.github.io/android-fore) library is meant for). None the less we often come across the *duplicate event* problem...

### The duplicate event problem

Let's say you have a UI that shows a number of seconds left, counting down to 0. If we wanted to drive that UI by state, we could use a state like this:


```
data class CountDownState(
   val secondsLeft = 0
)

```

Every second, the UI is notified that there has been a state change so that it can redraw its UI as appropriate:

```
CountDownState(secondsLeft=5)
CountDownState(secondsLeft=4)
CountDownState(secondsLeft=3)
CountDownState(secondsLeft=2)
CountDownState(secondsLeft=1)
```

In our UI we'll have some code like this:

```
syncView() { // or the flow equivalent... viewModelScope.launch { vm.stateFlow.collect { state ->

   secondsLeftTextView.text = state.secondsLeft

}
```


**New requirement**: now we want to pop up a warning dialog when there are 3 seconds or fewer left

```
data class CountDownState(
   val secondsLeft = 0,
   val showWarning = false
)

```

These will be our new states:

```
CountDownState(secondsLeft=5, showWarning = false)
CountDownState(secondsLeft=4, showWarning = false)
CountDownState(secondsLeft=3, showWarning = true)
CountDownState(secondsLeft=2, showWarning = true)
CountDownState(secondsLeft=1, showWarning = true)
```

And our new UI code:

```
syncView() {

   secondsLeftTextView.text = state.secondsLeft

   if (state.showWarning){
       showDialogFragment()
   }

}
```

Looks innocent but it **doesn't work at all**. This is going to result in at least 3 identical dialogs being shown as the whole UI synchronisation function gets called multiple times (any time there is a state change). If someone later adds another piece of state that could change, we'll get even more calls to this function.

_Our function needs to be written with the understanding that it might be called **multiple times**._

The following would work but it's pretty nasty (and not really scalable once you have more things to keep track of)

```
var dialogShown = false

syncView() {

   secondsLeftTextView.text = state.secondsLeft

   if (state.showWarning && !dialogShown){
       dialogShown = true
       showDialogFragment()
   }

}

```


There are many many ways to handle this, it's a common enough problem: [example](https://www.reddit.com/r/androiddev/comments/g6kgfn/comment/foabqm0/), [example](https://medium.com/androiddevelopers/livedata-with-snackbar-navigation-and-other-events-the-singleliveevent-case-ac2622673150), [example](https://gist.github.com/JoseAlcerreca/e0bba240d9b3cffa258777f12e5c0ae9), [example](https://github.com/android/architecture-samples/blob/dev-todo-mvvm-live/todoapp/app/src/main/java/com/example/android/architecture/blueprints/todoapp/SingleLiveEvent.java), [example](https://github.com/android/architecture-components-samples/issues/63#issuecomment-310422475). The fore library also has it's own solution called a [Trigger](https://erdo.github.io/android-fore/01-views.html#synctrigger)


```
val warningTrigger = TriggerWhen({ state.showWarning }) {
  showDialogFragment()
}

syncView() {

   secondsLeftTextView.text = state.secondsLeft
   warningTrigger.check()

}

```

That function is now safe and can be called an arbitrary number of times without causing any problems. But wouldn't it be nice not to have to bother with all that?

---

## Enter Compose

```
@Composable
fun CountDown(
    State: CountDownState,
) {

   Text(state.secondsLeft)

   if (state.showWarning){
       WarningDialog()
   }

}
```

### 🧐 Why does that work, when the one above doesn't?

When this code is compiled, Compose adds all its magic and ensures that WarningDialog() is only _effectively_ called when the state _changes_.

A similar guideline does exist for Composables by the way: just like syncView(), Composables need to be able to be called **multiple times without causing problems**. That's why I say _effectively_ called in the sentence above.

The truth is WarningDialog() could be called more than once, but as long as we remain in Compose land, Compose takes care of that for us, it will all work out in the end, things will get cancelled at the last minute and no weird UI behaviour will make its way to the display.

But if you were to call something outside of Compose (like a regular function in the domain layer) you'd need to wrap that kind of thing in a LaunchedEffect to absolutely **guarantee** it only gets called once. (LaunchedEffect is conceptually the same thing as fore's Trigger).

The compose runtime is an expert at dealing with trees of nodes (which is our state in this case) and working out what parts have changed i.e. we can write in state, compose will take care of the state changes (events) for us. Jake Wharton published an interesting [blog post](https://jakewharton.com/a-jetpack-compose-by-any-other-name/) about that a while back.

---

So this app is entirely driven by observed state, even the splash screen and navigation are driven by state. But thanks to how compose works, things that were previously tricky: one off animation events, dialogs, error messages etc are now completely natural.

Some more discussion of this as it relates to Compose and MVP is [here](https://dev.to/erdo/tic-tac-toe-from-mvp-to-jetpack-compose-57d8)

