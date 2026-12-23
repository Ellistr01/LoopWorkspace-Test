# Approved source for a future compilation test

Upstream: https://github.com/LoopKit/LoopWorkspace

Pinned commit: `90fba6bc17991136f4da9990ae9955f2944ec07b`

The current workflow only tests standard hosted runner allocation and installed Xcode. It does not check out, compile, sign, upload, or distribute Loop. Any future compilation test must use the pinned commit and its recorded submodule revisions without signing or distribution.
