### State matrix (excluding delete action)

| Status (pending actions)     | User action | New status           | Pending actions|
|------------------------------|-------------|----------------------|----------------|
| --                           | create      | draft                | create         |
| draft (create)               | edit        | draft                | create         |
| draft (create)               | publish     | published            | create         |
| published (create)           | edit        | published            | create         |
| published (create)           | unpublish   | draft                | create         |
| draft                        | edit        | draft                | edit           |
| draft                        | publish     | published            | edit           |
| draft (edit)                 | publish     | published            | edit           |
| published                    | edit        | **[see notes][1]**   | --             |
| published                    | unpublish   | draft                | edit           |
| published (edit)             | unpublish   | draft                | edit           |
| published_edited             | publish     | published            | edit           |

### Deletion

| Status (pending actions)     | User action | New status       | Pending actions         |
|------------------------------|-------------|------------------|-------------------------|
| new                          | delete      | --               | (delete immediately)    |
| published_edited             | delete      | published        | delete (unactionable)   |
| X (any other state)          | delete      | X                | delete (unactionable)   |

### Algorithm for data sync

It's pretty straight-forward:

1. Upload local changes to server (**NOTE**: this will overwrite any changes on the server that have not been synced to the app, but for now we'll live with that).
2. Download remote changes from server and update the db.

### Handling edits to published posts

For published posts, we want to make sure we don't publish edits automatically. So there will have to be a temporary copy on the device until the user explicitly hits "Publish". Say the user edits a post with `uuid == "123"` (call this `realPost`). Then:

1. Create a copy of this post, with `status = "published_edited"`, the `uuid = realPost.uuid` and the given edits, and save it in a new `Realm`.
2. Set `realPost.invisible = true`.
3. Update the UI.

Since the post list only displays posts with `invisible == false`, the real post is temporarily hidden in the app. Now, when the user opens up the copy and taps "Publish":

1. Set `realPost.markdown = postCopy.markdown`, `realPost.invisible = false` and `realPost.pendingAction = { "update" }`.
2. Delete the copy.
3. Update the UI.

### Misc notes

- Post list displays all posts for which `invisible == false`.
- When posts are deleted on the server, the potential targets on the client are those with status in [draft, published, published_edited].


[1]: #handling-edits-to-published-posts