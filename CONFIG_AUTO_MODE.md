CONFIG_AUTO_MODE configures auto-play modes

# CONFIG_AUTO_MODE structure
| Byte(s) | Data Type | Value | Note | 
|---------|-----------|-------|------|
| 1 | Byte | Always 0x30
| 2-13 | Byte[] | Auto-play configuration 
| 14 | Byte | Always 0xf
| 15 | Byte | Always empty

Auto-play configuration has settings for mode, tail type, floor type, and other settings. Structure currently unknown.