A CRASH_LOG_FINISH message is sent after the final [[CRASH_LOG_STRING]] message has been sent.

# CRASH_LOG_FINISH structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x5f
| 2-20 | empty

> Example:
> 0x5f00000000000000000000000000000000000000