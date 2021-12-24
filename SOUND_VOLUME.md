SOUND_VOLUME sets the speaker output volume on Mousr

# SOUND_VOLUME structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x30
| 2 | UInt8 | 0-100 
| 3-13 | Empty
| 14 | Byte | Always 0x13
| 15 | Bool | Always 0x0
