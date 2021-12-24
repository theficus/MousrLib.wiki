Instructs Mousr to power down. BLE will disconnect and Mousr will not be connectable until it is docked or the [[multi-function button]] is pressed.

# TURN_OFF structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x30
| 2-13 | Empty
| 14 | Byte | Always 0x9
| 15 | Bool | Always 0x0
