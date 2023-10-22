The app (as of Oct 22nd 2023) is 9,937 lines of kotlin code. If you want to do this kind of break down for your own app, the lines were counted using the cloc command line tool, then I added them to google sheets to make the pie charts.

If we break it down from a clean architecture perspective, it looks like this:

![lines of code, data~32%, domain~23%, ui~40%](cloc-clean-doughnut.png)

Seems ok, the UI module is fairly chunky (but that's because compose is also replacing what we would have done with XML previously). And the domain module looks healthy (the domain module is where the most stable and shareable code lives, so we want to maximise the amount of code in there ideally). I think this looks quite favourable to most apps I've studied, the domain module can sometimes turn into a ghost town of interfaces and one line usecases and that's not the case here.

![lines of code, pure kotlin ~56%, android kotlin ~44%](cloc-kmm.png)

This isn't a KMM app yet, but we have managed to isolate android to about 44% of the app's code base, 56% of the code is in pure kotlin modules and much more cross platform ready as a result. Most of the android code is compose related of course, and shifting to multiplatform compose would make a big difference. But if we were to add an iOS native UI, sharing more than half the app code base with android is not too shabby IMO