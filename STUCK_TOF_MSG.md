A STUCK_TOF_MSG message is sent when the TOF sensor gets an invalid (dirty) value

# STUCK_TOF_MSG structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x40
| 2 | Byte | If > 0, TOF is dirty
| 3-20 | Unused
