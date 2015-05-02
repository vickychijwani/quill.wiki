### State matrix (excluding delete action)

| Status (pending actions)     | User action | New status       | Pending actions | Visible status (remarks)          |
|------------------------------|-------------|------------------|----------------|------------------------------------|
| --                           | create      | new              | create         | "Creating draft..."                |
| new (create)                 | edit        | new              | create         | "Creating draft..."                |
| draft                        | edit        | draft            | edit           | "Updating draft..."                |
| draft                        | publish     | draft            | publish        | "Publishing draft..."              |
| draft (edit)                 | edit        | draft            | edit           | "Updating draft..."                |
| draft (edit)                 | publish     | draft            | edit, publish  | "Updating and publishing draft..." |
| draft (publish)              | edit        | draft            | edit, publish  | "Updating and publishing draft..." |
| draft (publish)              | unpublish   | draft            | --             | "Draft"                            |
| draft (edit, publish)        | edit        | draft            | edit, publish  | "Updating and publishing draft..." |
| draft (edit, publish)        | unpublish   | draft            | edit           | "Updating draft..."                |
| published                    | edit        | invisible, published_edited | --             | "Edited. Publish to update post." (**[see notes](#handling-edits-to-published-posts)**)  |
| published                    | unpublish   | published        | unpublish      | "Unpublishing post..."             |
| published_edited             | publish     | published        | edit           | "Updating post..."                 |
| published (unpublish)        | publish     | published        | --             | "Published on xyz"                 |

### Deletion

| Status (pending actions)     | User action | New status       | Pending actions | Visible status (remarks)          |
|------------------------------|-------------|------------------|----------------|------------------------------------|
| new                          | delete      | --               | --             | (delete immediately)               |
| published_edited             | delete      | published        | delete         | "Deleting post..." (unactionable)  |
| X (any state *except* new)   | delete      | X                | delete         | "Deleting xyz..." (unactionable)   |

### Algorithm for data sync

It's pretty straight-forward:

1. Upload local changes to server (**NOTE**: this will overwrite any changes on the server that have not been synced to the app, but for now we'll live with that).
2. Download remote changes from server and update the db.

### Handling edits to published posts

Say the user edits a post with `uuid == "123"` (call this `realPost`). Then:

1. Create a copy of this post, with the *same uuid* and the given edits, and save it in a new `Realm`.
2. Set `realPost.invisible = true`.
3. Update the UI.

Since the post list only displays posts with `invisible != true`, the real post is temporarily hidden in the app. Now, when the user opens up the copy and taps "Publish":

1. Set `realPost.markdown = postCopy.markdown`, `realPost.invisible = false` and `realPost.pendingAction = { "update" }`.
2. Delete the copy.
3. Update the UI.

### Misc notes

- Post list displays all posts for which `invisible == false`.
- When posts are deleted on the server, the potential targets on the client are those with status in [draft, published, published_edited].