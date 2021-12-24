MOVE instructs Mousr to move in a direction

# MOVE structure
| Byte(s) | Data Type | Value | Note | 
|---------|-----------|-------|------|
| 1 | Byte | Always 0x30
| 2-5 | Float | Speed (0.0-100) | Acceleration
| 6-9 | Float | Held | 1.0 = yes, 0.0 = no | Is button held?
| 9-13 | Float | Angle (-180.0 - 180.0) | Degrees from center (yaw)
| 14 | Byte | Always 0x2
| 15 | Byte | Always empty

# Notes
0 degrees of yaw is a "north" heading

To reset heading, send a [[RESET_HEADING]] command