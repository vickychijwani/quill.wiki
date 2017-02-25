Also see: [What To Test | Android Developers](http://developer.android.com/tools/testing/what_to_test.html)

Test with a **RELEASE** build (because of Proguard).

Device configurations:

- APIs 15 through 23 + N preview
- Different manufacturers: LG, Samsung, Motorola, HTC...
- Screen rotation
- Incoming call (APIs 15 through 19)
- Multi-tasking scenarios
- Tablets

Blog configurations:

- Last 2 minor versions of Ghost - 0.6 and 0.7 as of this writing
- HTTPS
- Ghost Pro
- Blog under example.com/blog/ (e.g., [issue #161](../issues/161))
- Hundreds of blog posts + drafts: test usability, network usage, battery usage
- Multi-author setups
- Tens of blog posts with large cover images (may crash because [we don't ask Picasso to downsample while decoding](https://github.com/vickychijwani/quill/commit/a2ff6d7ad045ec80022044f551f0cf759ce18804#diff-1dfd375e703dec2928034354f35b8227R280))
- Very long posts (1000s of words) => test Markdown preview performance
- Long string in UI (check ellipsizing / text-wrapping)
- Blog down

Features:

- Offline mode
- Slugs (post URLs)
- Crash reporting (Crashlytics; Proguard may mess with source line mappings)
- Interaction among offline mode, auto-saves, explicit saves, publish/unpublish state change, ...
- Every single transition in the [[Post State Machine|State-machine-for-posts]]
- Refresh token expiry / GhostAuth code expiry / password change - edit some posts offline => expire token / change pwd => go online => login => edits should be preserved
- ...