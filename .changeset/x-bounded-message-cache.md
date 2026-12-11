---
"@chat-adapter/x": patch
---

Bound the X adapter's message cache and reply targets. The post thread cache is now a `MessageStore` from `@chat-adapter/shared`, keeping the newest 100 messages per thread within about 64 MB, as the Telegram, Messenger, and Instagram adapters do. Reply targets are kept for the 10,000 most recently used conversations; an older conversation replies to its root post. Deleting a post also removes it from the cache.
