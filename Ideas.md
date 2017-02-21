**NOTE:** Many of these ideas may never be implemented - this page is not a roadmap of any kind, but a random collection of ideas I happen to have thought of. To get a sense of what will be worked on next (for some arbitrary definition of "next"), see the ["Up next" project board](https://github.com/vickychijwani/quill/projects/1). To suggest a new feature/improvement, you can [file a new issue](https://github.com/vickychijwani/quill/issues/new).

> **Note to self:** glance through [Ghost's community wishlist](http://ideas.ghost.org/forums/285309-wishlist) from time to time for more ideas.

### Little enhancements (few hrs of effort)

- [ ] [#151](../issues/151): Word / character count at the bottom of the post editor
  - [ ] Related: reading time estimate
- [x] Share published post link on social media ([7bbffd1](https://github.com/vickychijwani/quill/commit/7bbffd117c3f6c42a5da08c1ceb7580035045d0b))
- [ ] Scroll to top
- [ ] Auto-save visual indicator
- [ ] Notify user when their blog is down?
- [ ] Markdown help (like Ghost web)

### Feature ideas (few days of effort)

- [x] [#144](../issues/144): Conflict resolution / notification
- [ ] :star: [#148](../issues/148): Multiple accounts (should be ~~simple~~ possible to do by having a separate Realm file for each login)
- [ ] :star: [#137](../issues/137): Schedule posts for publishing
- [ ] Insert image in post editor by sharing from another app
- [ ] :star: [#153](../issues/153) Create new posts by sharing from other apps (e.g., write posts in Evernote and export/share to Quill)
- [ ] PIN lock
- [ ] [Give tips in the app, ask for feedback / ratings, etc. ](https://github.com/dexafree/MaterialList/wiki/WelcomeCard) (implementation of swipe-to-dismiss with `RecyclerView`: https://medium.com/@ipaulpro/drag-and-swipe-with-recyclerview-b9456d2b1aaf)
- [x] ~~[#128](../issues/128): Optimize post editor for tablets and landscape mode (something like [this](https://github.com/JakeWharton/adjacent-fragment-pager-sample) or [this](https://github.com/Pixplicity/MultiViewPager) for post preview / editor side-by-side)~~ (user feedback says that the current UX works pretty well!)
- [ ] Customizable themes / curated selection of themes (https://github.com/negusoft/GreenMatter, http://www.hidroh.com/2015/02/16/support-multiple-themes-android-app/) -- a night mode would be great for writing in the dark
- [ ] Option to automatically add a specified set of tags on posts created (or published?) from mobile, e.g., published-from-mobile, quill, etc => this might also provide an alternate channel for public analytics

### Big ideas (weeks of effort)

- [ ] :star: Integrate with Disqus to [view, reply to, and maybe even moderate comments](https://disqus.com/api/docs/)
- [ ] Integrate analytics in the app (Google Analytics etc) - to start off a simple graph with daily visitors to the entire blog over the last month would be good
- [x] ~~Chat heads! Write while you research!~~ (kinda obviated by multi-window mode in Android N)
- [ ] Post templates (is this worth it?)

### Moonshot ideas (need I say more?)

- [ ] Backups on edit / sync
  - Similar planned feature in Ghost: https://trello.com/c/1wAHv8jZ/34-post-revisions and screenshot in https://github.com/TryGhost/Ghost/pull/5273
  - If implementing from scratch, persistent data structures might help (actually, persistent `Post` objects, modifiable with a `Builder`-like pattern maybe?)
- [ ] Auto-backup blog to Dropbox, etc? (including images)
- [ ] See diffs while editing, to verify changes before publishing
- [ ] Connect to Google Analytics and maybe deliver on Ghost's long-overdue dashboard ;)