A RESETTAIL_FAILINFO message is sent when the tail cannot be reset

# RESETTAIL_FAILINFO structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x40
| 2 | Byte | If > 0, TOF is dirty
| 3-20 | Unused
