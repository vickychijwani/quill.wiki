## Links

- [Original blog post announcing a rough plan for 1.0](https://dev.ghost.org/lts/)
- [Github Project board for 1.0](https://github.com/TryGhost/Ghost/projects/1)

## Required changes

### Numeric, auto-incrementing IDs => String UUIDs

PR link: https://github.com/TryGhost/Ghost/pull/7495

Remove all instances where we're relying on the numeric nature of IDs (e.g., [Comparator for sorting posts](https://github.com/vickychijwani/quill/blob/ee1b9f425810653890437565baa73bfc35c98dc2/app/src/main/java/me/vickychijwani/spectre/util/PostUtils.java#L83))

### OAuth login via Ghost.org (aka GhostAuth)

Epic link: https://github.com/TryGhost/Ghost/issues/7452

I have no details on how this will work yet, it's only hinted at in the [plan for 1.0 blog post](https://dev.ghost.org/lts/).

> An official Ghost OAuth login system. You will have 1 login which gives you global access to all of your Ghost blogs, no matter where they're hosted. We'll also be able to add 2-factor auth, and all sorts of things which we couldn't do previously to streamline the user experience.

### The new Mobiledoc-based editor

Epic link: https://github.com/TryGhost/Ghost/issues/7429

Will need to think about whether to support Mobiledoc in Quill via a WebView, or stick to Markdown.