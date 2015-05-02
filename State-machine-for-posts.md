### State matrix (excluding delete action)

| Status (pending actions)     | User action | New status           | Pending actions|
|------------------------------|-------------|----------------------|----------------|
| --                           | create      | new                  | create         |
| new (create)                 | edit        | new                  | create         |
| draft                        | edit        | draft                | edit           |
| draft                        | publish     | draft                | publish        |
| draft (edit)                 | edit        | draft                | edit           |
| draft (edit)                 | publish     | draft                | edit, publish  |
| draft (publish)              | edit        | draft                | edit, publish  |
| draft (publish)              | unpublish   | draft                | --             |
| draft (edit, publish)        | edit        | draft                | edit, publish  |
| draft (edit, publish)        | unpublish   | draft                | edit           |
| published                    | edit        | **[see notes][1]**   | --             |
| published                    | unpublish   | published            | unpublish      |
| published_edited             | publish     | published            | edit           |
| published (unpublish)        | publish     | published            | --             |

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

Say the user edits a post with `uuid == "123"` (call this `realPost`). Then:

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