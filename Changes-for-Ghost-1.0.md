> **This page is out-of-date at the moment. Only the [Ghost 1.0 issue](https://github.com/vickychijwani/quill/issues/162) is updated now.**

## Links

- [Original blog post announcing a rough plan for 1.0](https://dev.ghost.org/lts/)
- [Todo list for changes required in Quill - #162](https://github.com/vickychijwani/quill/issues/162)

## Required changes

### Data model changes

Epic link: https://github.com/TryGhost/Ghost/issues/7432

There are lots of changes, here are some that seem immediately relevant:
- Numeric, auto-incrementing IDs => String UUIDs ([PR link](https://github.com/TryGhost/Ghost/pull/7495))
  - Remove all instances where we're relying on the numeric nature of IDs (e.g., [Comparator for sorting posts](https://github.com/vickychijwani/quill/blob/ee1b9f425810653890437565baa73bfc35c98dc2/app/src/main/java/me/vickychijwani/spectre/util/PostUtils.java#L83))
- ...

--

### OAuth login via Ghost.org (aka GhostAuth)

Epic link: https://github.com/TryGhost/Ghost/issues/7452

> From Ghost v1.0 the default way to create an account on a new Ghost install will be to "Login with Ghost". We're going to be providing a centralised global authentication system via Ghost.org, so that you can seamlessly login to Ghost.org, multiple blogs, and any other services we offer, with a single account.
> 
> This will be provided via a new "GhostAuth" service running an OAuth2 provider.
> 
> Account creation, user login, password resets and user invites will all go through the GhostAuth system. GhostAuth will also provide several global profile fields, so that, for exmaple, if you update your avatar, it'll automatically update across all blogs.

--

### 2 auth systems: Ghost Auth *and* local auth

Epic link: same as above

> **What if I don't want to use GhostAuth?** No worries, there will be a config option to switch to using traditional local auth instead of GhostAuth. From this point forward GhostAuth will be the new default authentication mechanism for Ghost

---

### Configuration endpoint schema changed

New schema:
```
{
  "configuration": [{
    "fileStorage": true,
    "useGravatar": true,
    "publicAPI": false,
    "blogUrl": "http://192.168.1.13:2368/",
    "blogTitle": "My Blog",
    "routeKeywords": {
      "tag": "tag",
      "author": "author",
      "page": "page",
      "preview": "p",
      "private": "private",
      "subscribe": "subscribe",
      "amp": "amp"
    },
    "clientId": "ghost-admin",
    "clientSecret": "05d5c7eef017"
  }]
}
```

---

### Token expiry increased

Details: https://github.com/TryGhost/Ghost/issues/5202#issuecomment-278934768

Access token expires after 30 days and refresh token after 180 days.

---

### File storage will always be available, instead of being configurable like in Ghost 0.x

~~**NOTE:** This is not final yet. See the issue status below for the latest.~~ Yup, [it's official](https://github.com/TryGhost/Ghost/pull/8144).

Details: https://github.com/TryGhost/Ghost/issues/8032 

---

### The new Mobiledoc-based editor

Epic link: https://github.com/TryGhost/Ghost/issues/7429

Will need to think about whether to support Mobiledoc in Quill via a WebView, or stick to Markdown.