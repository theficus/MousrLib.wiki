Instructs Mousr to flick its tail. Command is sent as part of a [[ROBOT_POSE]] message.

# Flick_SIGNAL structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x30
| 2 | Byte | 0 = Bounce, 1 = Flick, 2 = Chase
| 3-13 | Empty
| 14 | Byte | Always 0x17
| 15 | Bool | Always 0x0
