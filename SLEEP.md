Instructs Mousr to go into sleep mode. BLE will remain active and polling for connections. 

# SLEEP structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x30
| 2-13 | Empty
| 14 | Byte | Always 0xa
| 15 | Bool | Always 0x0
