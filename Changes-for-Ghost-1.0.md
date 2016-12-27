### [Numeric, auto-incrementing IDs => String UUIDs](https://github.com/TryGhost/Ghost/pull/7495)

Remove all instances where we're relying on the numeric nature of IDs (e.g., [Comparator for sorting posts](https://github.com/vickychijwani/quill/blob/ee1b9f425810653890437565baa73bfc35c98dc2/app/src/main/java/me/vickychijwani/spectre/util/PostUtils.java#L83))

### OAuth login via Ghost.org

I have no details on how this will work yet, it's only hinted at in the [plan for 1.0 blog post](https://dev.ghost.org/lts/).