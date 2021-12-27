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

# Example message
> 0x1c020101000400075e571701881300000c000000

0x1c
0x02
0x01
0x01
0x0004
0x00075e57
0x17
0x0188
0x1300
0x000c00000
