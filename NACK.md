A NACK message is written when a ROBOT_POSE command is refused by Mousr. 

# NACK structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0xff
| 2 | Byte | Requested ROBOT_POSE command
| 3-20 | unknown

> Example:
> 0xff18000003000000000000000300000000000000