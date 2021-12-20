A NACK message is written when a [ROBOT_POSE](https://github.com/theficus/MousrLib/wiki/ROBOT_POSE#robot_pose-commands-tx  command) is refused by Mousr. 

# NACK structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0xff
| 2 | Byte | Requested ROBOT_POSE command
| 3-20 | unknown

> Example (0x18 is `Reverse_SIGNAL`):
> 0xff18000003000000000000000300000000000000