A FIRMWARE_VERSION message is sent when ??

# FIRMWARE_VERSION structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x1c
| 2 | Byte | ?? | 0xffffff00 mask
| 3 | Byte | Major version | 0xff mask
| 4-5 | UInt16 | Minor version | 0xffff mask
| 6-7 | UInt16 | Commit number | 0xffff mask
| 6-10 | UInt32 | Commit hash string | reversed, convert to UInt32, parse to string
| 11 | Byte | Mousr version
| 12-15 | UInt32 | Hardware version
| 16-20 | UInt32 | Bootloader version
