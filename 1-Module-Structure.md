![module structure](kmm-clean.png)

## Clean

There are 3 main clean style modules written in pure kotlin (shown in the centre of the diagram): _data_ -> _domain_ <- _ui_ with the usual dependency relations.

The direction of the dependencies are based on the assumption that over the lifetime of an app, the core functionality (in the domain module) is relatively stable for a given app project. The things that tend to change most over multiple years are the UI (a rebranding for example) or the data sources (perhaps moving from Rest APIs to GraphQL APIs, or from one third party provider to another). Given a situation like that, it makes sense for the domain code to be unaware of its data sources or UI so that changes in either the data or ui modules will not necessitate a rewrite of the domain module.

Of course in reality, sometimes changes are needed in all 3 modules, but occasionally it can really pay off especially for mature projects.

## Kotlin only modules

In a lot of clean architecture android projects, it's only the _domain_ module that is pure kotlin, the _data_ and _ui_ modules are often implemented as android modules. Here we've been able to implement all 3 modules as kotlin only because a lot of the third party libraries we are using are kotlin libraries rather than android libraries (e.g. Ktor rather than Retrofit) so we can remove android from a lot of places, especially in the data layer.

It's less effective with the ui module as we are still using android compose for the ui layer (rather than compose multiplatform), and if you take a look, there isn't much in the kotlin only ui module apart from the UDF action handlers which are just plain kotlin.

## Platform specific app modules

While this isn't a KMM project yet, the possibility of a KMM future is the reason we are confining android code to a single place: the _app-android_ module. (If KMM is not a consideration for you at all, a module structure like [this one](https://github.com/erdo/clean-modules-sample) is going to be simpler to maintain).

Inside the _app-android_ module you will again see the typical clean modules _data_ and _ui_ and this is where all the android specific data or ui related code goes. For example, sqldelight is mostly pure kotlin, but it does need an android specific driver, so that gets put in the _data-android_ module.

There is no _domain-android_ module as the domain module is usually completely platform independent anyway

The _app-android_ module has visibility of all the other modules and it's mainly there to hold the android manifest and handle the DI (injecting the android implementations of various interfaces defined in the kotlin only modules).

## Testing

I prefer putting tests in the _app-android_ module for simplicity and so that I can get a decent visual overview of all the tests I have (the module has visibility of all the other modules, so it supports the writing of unit tests but also integration tests that use code from more than one module). But it's not unusual to put unit tests in the modules of the code they are testing (though shared test code can then become a problem, which often leads to a dedicated test module being created etc)

## An eye on complexity

A Clean KMM app has considerable potential for becoming a complex mess unless it's approached carefully. One of the simplifications made here relates to how dependencies are managed. Firstly it uses a Version Catalog (.toml file) to prevent the issue where you have multiple versions of the same library listed in multiple different modules. Secondly, all the dependencies are listed in separate, dedicated dependencies.gradle files. One for each of the main clean modules _data_, _domain_, _ui_ and one for all of the android modules: dependencies-android.gradle.

It's highly maintainable, but there is a risk that code could get written in the _ui-android_ module which directly accesses a third party _data-android_ dependency class (because they use the same dependency file) therefore tying the two together. Maybe this is ok, maybe not. As with everything: it depends. Currently at least, there aren't that many third party data dependencies listed in the android-dependencies.gradle file anyway, it's mainly UI related.

