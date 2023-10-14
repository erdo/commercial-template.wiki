TODO

- States and Events are equivalent [here](https://dev.to/erdo/tic-tac-toe-from-mvp-to-jetpack-compose-57d8)
- Often we have both in the same app (states for regular screen updates, events for one off alerts like errors)
- Why not just events everywhere? unrivaled unexpected complexity, even for trivial UIs [here](https://dev.to/erdo/tutorial-spot-the-deliberate-bug-165k), [see](https://dev.to/erdo/tutorial-android-architecture-blueprints-full-todo-app-mvo-edition-259o)
- Ok, so why not use State everywhere then (seeing as they are equivalent)? the duplicate event problem [here](https://erdo.github.io/android-fore/01-views.html#triggers)

- Driving UIs with state, as tends to happen in [fore](https://erdo.github.io/android-fore/#shoom), always bumped up against the android platform which often forces you to switch to events, you can't create a dialog from within the body of a sync() or render() function without adding hackery to prevent the dialog showing multiple times for instance.
- Enter Compose: It's born to deal with state. The compose runtime is an expert at dealing with trees of nodes (which is our state in this case) and working out what parts have changed i.e. we can write in state, compose will take care of the state changes (events) for us, [here](https://jakewharton.com/a-jetpack-compose-by-any-other-name/)

So this app is entirely driven by observed state, even the navigation is driven by state. But thanks to how compose works, we still get one of animations events, dialogs, error message etc