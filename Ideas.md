### Little enhancements (<= 1 hr of effort)

- [ ] Word / character count at the bottom of the post editor
- [x] Share published post link on social media ([7bbffd1](https://github.com/vickychijwani/quill/commit/7bbffd117c3f6c42a5da08c1ceb7580035045d0b))
- [ ] Notify user when their blog is down?
- [ ] [Give tips in the app, ask for feedback / ratings, etc. ](https://github.com/dexafree/MaterialList/wiki/WelcomeCard) (implementation of swipe-to-dismiss with `RecyclerView`: https://medium.com/@ipaulpro/drag-and-swipe-with-recyclerview-b9456d2b1aaf)
- [ ] Markdown help (like Ghost web)

### Feature ideas (several hours / single day of effort)

- [ ] Insert image in post editor by sharing from another app
- [ ] Create new posts by sharing from other apps (e.g., write posts in Evernote and export/share to Quill)
- [ ] PIN lock
- [ ] :star: Optimize UI for tablets and landscape mode (something like [this](https://github.com/JakeWharton/adjacent-fragment-pager-sample) or [this](https://github.com/Pixplicity/MultiViewPager) for post preview / editor side-by-side)
- [ ] Display unique pageviews for each post right on its card in the post list
- [ ] :star: Allow users to login to multiple blogs simultaneously (should be simple to do by having a separate Realm file for each login)
- [ ] Customizable themes / curated selection of themes (https://github.com/negusoft/GreenMatter, http://www.hidroh.com/2015/02/16/support-multiple-themes-android-app/)

### Big ideas (several days of effort)

- [ ] Chat heads! Write while you research!
- [ ] Multi-author setups
- [ ] Integrate with Disqus to [view and manage comments](https://disqus.com/api/docs/)
- [ ] Instabug for in-app feedback

### Crazy ideas (need I say more?)

- [ ] Backups on edit / sync
  - Similar planned feature in Ghost: https://trello.com/c/1wAHv8jZ/34-post-revisions and screenshot in https://github.com/TryGhost/Ghost/pull/5273
  - If implementing from scratch, persistent data structures might help (actually, persistent `Post` objects, modifiable with a `Builder`-like pattern maybe?)
- [ ] Auto-backup blog to Dropbox, etc? (including images)
- [ ] See diffs while editing, to verify changes before publishing
- [ ] Conflict resolution / notification
- [ ] Connect to Google Analytics (maybe deliver on Ghost's long-overdue dashboard ;)