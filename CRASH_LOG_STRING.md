One or more CRASH_LOG_STRING messages are sent when a [[ROBOT_POSE]] command of GET_DEBUG_LOG (0x4) is submitted. When there are no more debug log messages, a [[CRASH_LOG_FINISH]] message is sent. 

The first byte (0x60) is the message type while the remaining bytes are ASCII-encoded text. 

Known crash log strings from firmware via `strings` command:
* No Error
* Calibration Warning Error
* Min clipped error
* Undefined error
* Invalid parameters error
* Not supported error
* Interrupt not Cleared
* Range error
* Time out error
* Mode not supported error
* Buffer too small
* GPIO not existing
* GPIO funct not supported
* Control Interface Error
* Invalid Command Error
* Division by zero Error
* Reference Spad Init Error
* Not implemented error
* Unknown Error Code