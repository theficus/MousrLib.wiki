TUTORIAL_STEP executes a set of pre-programmed tutorial steps. Used in the Mousr app's tutorial.

# TUTORIAL_STEP structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x30
| 2 | UInt8 | Step number
| 3-13 | Empty
| 14 | Byte | Always 0x8
| 15 | Bool | Always 0x0

# Tutorial step values
??