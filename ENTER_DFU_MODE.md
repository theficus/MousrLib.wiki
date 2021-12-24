ENTER_DFU_MODE instructs Mousr to enter DFU mode for updating the firmware

# ENTER_DFU_MODE structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x30
| 2-13 | Empty
| 14 | Byte | Always 0x8
| 15 | Bool | Always 0x0
