The app really is all state driven, and what gets shown just depends on the state of various models. The following is the UI hierarchy that you'll see in the single [Activity.kt](https://github.com/erdo/commercial-template/blob/main/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/Activity.kt) class. Don't forget because of how compose works, many parts of this heirarchy are not in memory at any one time. (It's not like a huge XML structure which is all taking up RAM whilst we just show and hide bits of it.)


```

AppTheme {

    /**
     * anything in here has access to the theme:  LocalColors.current or MaterialTheme.typography
     * etc, the entire block will be recomposed if the theme changes (e.g. the system dark mode is
     * turned on)
     * This block is also observing the state of the SettingsModel, and will recompose if the settings
     * change. You can try this out for yourself by overriding the system dark mode from the settings
     * screen.
     */

    WindowSize {

        /**
         * anything in here has access to Fore's WindowSize classes: LocalWindowSize.current
         * if the window size changes, this entire block will be recomposed. This app supports
	 * split screen or pop up mode so that you can see how things change when the available size is
         * reduced
         */

        SplashScreen {

            /**
             * this block controls the splash screen, it's observing the state of the InitModel
             * once the initState is Ready, the contents will be displayed.
             * See Startup-Sequence in the wiki menu for more on that
             */

            NavHost {

                /**
                 * this block is observing the state of the NavigationModel, any code inside here
                 * will have access to the current location and the navigation graph, we can
                 * navigate by calling navigationModel.navigateTo(SettingsScreen) from anywhere in
                 * the app, but typically we access this functionality by sending an action, UDF
                 * style, eg: actionHandler.handle(Act.ToSettingsScreen)
                 */

                AppNavigation {

                    /**
                     * this block will be recomposed according to the state passed to it from the
                     * layers above, e.g. if the current Location changes, the menu and content
                     * will be redraw accordingly.
                     *
                     * here we specify:
                     *
                     * mainContent: @Composable (PaddingValues) -> Unit
                     * startDrawerItems: List<NavigationItem>
                     * actionItems: List<NavigationItem>
                     * bottomBarItems: List<NavigationItem>
                     * userActionHandler: ActionHandler<T>
                     */

                    ModalNavigationDrawer {
                        ModalDrawerSheet {

                            /**
                             * startDrawerItems for the slide out menu,
                             * the item matching the current location is highlighted
                             */

                        }
                        ContentScaffold {
                            Scaffold {
                                AdaptiveTopAppBar {

                                    /**
                                     * TopAppBar, adaptive according to WindowSize, includes a
                                     * list of actionItems specific to the current Location
                                     */

                                }

                                {
                                    /**
                                     * mainContent selected based on current Location
                                     **/
                                }

                                BottomNavBar {

                                    /**
                                     * NavigationBar with a list of bottomBarItems, this is
                                     * dependant on the current Location, and may not be
                                     * present at all for some locations
                                     */

                                }
                            }
                        }
                    }
                }
            }
        }
    }
}

```


What goes in mainContent are essentially Screens and Views, each Navigation Location is mapped to a Screen in the AppNavigation.kt [appScreenContent()](https://github.com/erdo/commercial-template/blob/ab6bbff7d05be24c79f14b80f80cfe089db387b2/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/navigation/AppNavigation.kt#L192) function. 

All the Screens and Views follow the exact same pattern, for example [CounterScreen.kt](https://github.com/erdo/commercial-template/blob/main/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/screens/counter/CounterScreen.kt) and [CounterView.kt](https://github.com/erdo/commercial-template/blob/main/app-android/ui-android/src/main/kotlin/foo/bar/clean/ui/screens/counter/CounterView.kt)

The Views themselves have their own mini hierarchy that looks like this:

```

CounterView {

    StateWrapperView {

        ViewTemplate {

            Counter()
        }
    }
}
```

The StateWrapperView wraps the underlying state which is driving the view and displays a "Hide UI" button that lets you view it. I've found it's quite useful for understanding what is going on (and it turns out, also for debugging). This state view is just as reactive as everything else, so you can see the state changes as they happen. Try displaying the Favourites state while toggling the heart at the top right hand corner of the display. Of course, if you're using this as a template, the StateWrapperView one of the things I'd recommend you delete (or hide for release builds) before releasing your app!

![state wrapper](state-wrapper.png)




