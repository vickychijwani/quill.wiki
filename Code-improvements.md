- Add automated tests
  - Use Jake Wharton's "Robot pattern" for UI tests: https://realm.io/news/kau-jake-wharton-testing-robots/

- Try to use Rx Java to refactor the ugly refresh and post upload logic (get rid of the queues!)

- Refactor the two-way event-based communication b/w Activities and NetworkService to instead use RxJava or simple methods with callbacks. [Using event buses like that can make code very hard to understand](http://endlesswhileloop.com/blog/2015/06/11/stop-using-event-buses/).

- Add own lifecycle callbacks to BaseFragment
  - `onBeforeBusUnregister` (needed in `PostEditFragment#onPause`)
  - `onBeforeButterKnifeUnbind` (needed in `WebViewFragment#onDestroyView`)
