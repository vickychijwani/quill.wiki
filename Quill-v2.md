This is a brain-dump of thoughts for the next major version of Quill.

### Write tests first

Before doing a big rewrite, **write acceptance tests**. Read [this summary](http://softwareengineering.stackexchange.com/a/122100/13821) of Michael Feathers' _Working Effectively with Legacy Code_.

### Design 

Consider a white+accent minimal theme like Medium and Asana. Current theme doesn't fit well with an app focused on writing. Other inspirations: iA Writer.

### Axes of change

What changes will need to be done frequently?

- Compatibility changes as Ghost evolves (hopefully there will be fewer breaking changes after 1.0)
- Adding new fields in domain objects and exposing them in the UI
- Editor refinements
- Offline operation improvements (do we need to persist state as described [here](https://www.youtube.com/watch?v=xHXn3Kg2IQE) and in other recent "Building for Billions" talks?)
- Post content check-pointing for undo/time travel
- UI refinements

### Considerations

- Testability
- Independence from 3rd-party libs (using adapters?), **especially Realm** because its model is counter-intuitive which causes a _lot_ of crashes (best option: do a **[safe integration](https://realm.io/news/viraj-tank-safe-vs-deep-integration-of-realm/)** of Realm, rather than a _deep integration_)
- Independence of core business logic from Android-specific APIs (quite difficult to do)
- [Ghost 1.0 changes](./Changes-for-Ghost-1.0) (especially at the DB level)
- Complexity of network code (e.g., `onSyncPostsEvent` code; `forceNetworkCall` vs `loadCachedData`; ...)
- Complexity of [post state machine](./State-machine-for-posts)
- Background sync
- Figuring out what has changed on the server since the last time we checked - [this is not as easy as it seems](../issues/81)
- Multiple blogs logged in simultaneously
- Fully-offline operation (**including image upload?**)
- Image upload decoupled from editor UI (e.g., when sharing photos from other apps)

### Known issues in current design
- Edit draft on phone, lock screen, publish from Ghost, unlock screen => published post is overwritten! ([issue link](https://github.com/vickychijwani/quill/issues/144#issuecomment-258960491))
- Spurious conflicts detected, aggravated by naive sync timing (see Fabric for stats)
- Temporal dependency of network requests is unoptimized, e.g., user info must be loaded before loading posts (to enforce Ghost's role-based permissions), and post upload must happen before download - there should be a declarative way to specify these dependencies, instead of the naive "refresh events queue" that we have now
- When a post is changed in the background while it is being edited, the logic to handle it is very flaky (`PostReplacedEvent` etc). Relevant issues: [#125](../issues/125)
- Can't cancel ongoing requests (e.g., stuck image uploads). With large timeouts (5 mins for `WRITE_TIMEOUT`), the ability to cancel - exposed to the user - is even more critical.
- See [`FIXME` comments in code](https://github.com/vickychijwani/quill/search?utf8=%E2%9C%93&q=FIXME)
- Keep other known issues in mind, see the [labelled issues](../issues?q=is%3Aissue+is%3Aopen+label%3Abug)

### Persistence architecture

**Validate this against Ghost 1.0 OAuth plans** (iirc they're planning to have a single auth mechanism for all blogs related to a single person - "person" might mean a Ghost account, or something else entirely).

- Provide a `BlogDataStore` interface to query and update a blog/account's data, have 2 implementations (`NetworkBlogDataStore` and `CacheBlogDataStore` perhaps, since we use a [write-back cache strategy](https://en.wikipedia.org/wiki/Cache_(computing)#Writing_policies) mostly).
- For the `CacheBlogDataStore`:
  - ✓ Store data for each blog in a separate Realm file
  - ✓ Move all blog url, credentials, etc (everything in `UserPrefs` currently) to the default Realm
    - ✓ Additionally map blog url + username => Realm file for that blog (store this mapping in the default Realm itself)

### Dependency upgrades

- ✓ [Retrofit 2.x](./Changes-for-Retrofit-2)
- ✓ [Realm 2.x](../issues/112)
- ✓ RxJava 2.x - https://realm.io/news/gotocph-jake-wharton-exploring-rxjava2-android/
- ...

### Ideas

- Architecture inspiration (use wisely!):
  - http://hannesdorfmann.com/android/mosby3-mvi-1
- Represent the post state machine in its own class, independent of Android/Realm stuff for testability
  - Use a lightweight state machine library for structure
- Functional core, imperative shell (https://www.destroyallsoftware.com/talks/boundaries)
  - Make domain objects like `Post` immutable
  - If mutability is necessary, try to draw on ideas from React and the concept of Monads
- Make all network calls synchronous:
  - To allow reusing in [background sync](../issues/103)
  - To enhance code readability
- Inject dependencies as far as possible, avoid singletons except for logging/analytics
- Use [Jake Wharton's "Robot pattern"](https://realm.io/news/kau-jake-wharton-testing-robots/) for UI tests
- Maybe use RxJava to refactor the ugly refresh and post upload logic (get rid of the queues!)
- Must store several copies of each post, at least these:
  1. Current edited, unsynced copy
  2. Copy of the post as it was when last synced from the server (in order to support ["discard unpublished edits" offline](https://github.com/vickychijwani/quill/issues/107); to show diff before publishing edits; and for better conflict-detection and possibly resolution, i.e., show the diff relative to common ancestor and the last-uploaded time of the device copy, maybe try a 3-way merge like git does - this last is probably overkill)