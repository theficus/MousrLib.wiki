A STUCK_TOF_MESSAGE message is sent when the TOF sensor gets an invalid (dirty) value

# CRASH_LOG_FINISH structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x40
| 2 | Byte | If > 0, TOF is dirty
| 3-20 | Unused
