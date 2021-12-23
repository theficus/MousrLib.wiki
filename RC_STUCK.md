RC_STUCK is used to tell the subscriber that Mousr cannot move.

In the Mousr app, this will cause the handset to vibrate if supported.

# RC_STUCK structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x64
| 2-15 | Ignored

> Example:
> 0x6400000000000000000000000000000000000000
