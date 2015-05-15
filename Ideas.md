### Little ideas

- Word / character count at the bottom of the post editor
- Share published post link on social media
- Export

### Big ideas

- Allow users to login to multiple blogs simultaneously
- Multi-author setups
- PIN lock
- Auto-backup blog to Dropbox, etc? (including images)
- Optimize UI for tablets and landscape mode
- Instabug for in-app feedback

### Crazy ideas

- Notify user when their blog is down
- Backups on edit / sync
  - Similar planned feature in Ghost: https://trello.com/c/1wAHv8jZ/34-post-revisions
  - If implementing from scratch, persistent data structures might help (actually, persistent `Post` objects, modifiable with a `Builder`-like pattern maybe?)
- See diffs while editing, to verify changes before publishing
- Try to auto-merge if remote copy has changed
- Connect to Google Analytics (maybe deliver on Ghost's long-overdue dashboard ;)
- Integrate with Disqus to [view and manage comments](https://disqus.com/api/docs/)