Mousr sends various messages to the listener using the characteristic 6e400003-b5a3-f393-e0a9-e50e24dcca9e (UART RX) and receives messages (commands) using the characteristic 6E400002-B5A3-F393-E0A9-E50E24DCCA9E (UART TX)

Messages are all simple byte streams that follow a similar format.

> Note:
>
> * RX messages are typically 20 bytes
> * TX messages are typically 15 bytes

## Message types
The first byte always defines the message type. The known message types are:

| Message Type | Value Hex | Value Dec | Note |
|--------------|-----------|-----------|------|
| [[AUTO_ACK]] | 0x0f | 15 |
| [[FIRMWARE_VERSION]] | 0x1c | 28
| [[HARDWARE_VERSION]] | 0x1d | 29
| [[INIT_DONE]] | 0x1e | 30 
| [[ROBOT_POSE]] | 0x30 | 48 | Used both for sending commands as well as communicating status back to listener.
| [[RESETTAIL_FAILINFO]] | 0x32 | 50 | Will be raised if a tail flick event is sent without the tail being calibrated.
| [[STUCK\_TOF_MSG]] | 0x40 | 60
| [[CRASH\_LOG_FINISH]] | 0x5f | 95 
| [[CRASH\_LOG_STRING]] | 0x60 | 96 | Bytes following 0x60 are ASCII-encoded text
| [[DEBUG_INFO]] | 0x61 | 97
| [[BATTERY_VOLTAGE]] | 0x62 | 98 | Contains battery voltage information
| [[ROBOT_STOPPED]] | 0x63 | 99 | Will be raised when robot stops moving
| [[RC_STUCK]] | 0x64 | 100
| [[NACK]] | 0xff | 255 | Will be raised if an invalid command is received by Mousr

## ROBOT_POSE messages
ROBOT_POSE is the most commonly used message type. It is used both for sending commands to Mousr and receiving accelerometer information.

When sending messages, the message contains 15 bytes.

There are three types of TX ROBOT_POSE message that I've observed:
* Type 1 has no parameters. These are the simplest commands as most of the bytes are 0's.
* Type 2 has one Int32 parameter for bytes 2-5
* Type 3 is used for controlling movement. Bytes 2-13 represent 3 different floating point values.

### Type 1 structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1 | Byte | Always 0x30
| 2-13 | N/A | Zero fill
| 14 | Byte | Command 
| 15 | Byte | New command*

> Example: POWER_OFF 
> `0x300000000000000000000000000900`

### Type 2 structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1 | Byte | Always 0x30
| 2-13 | ?? | Arbitrary value
| 14 | Byte | Command
| 15 | Byte | New command*

> Example: SOUND_VOLUME (100%)
> `0x306400000000000000000000001300`

### Type 3 structure
| Byte(s) | Data Type | Value | Note | 
|---------|-----------|-------|------|
| 1 | Byte | Always 0x30
| 2-5 | Float | Speed (0.0-100) | Acceleration
| 6-9 | Float | Held (-180.0 - 180.0) | Tilt
| 9-13 | Float | Angle (-180.0 - 180.0) | Degrees from center
| 14 | Byte | Command
| 15 | Byte | New command*

> Example: MOVE (move 90&deg; from center at 23% acceleration)
> `0x30bdcd6c3e00000000a40eba420200`

### ROBOT_POSE Commands (TX)
The following commands can be sent to Mousr:

| Command Type | Value Hex | Value Dec | Type | Description | Notes
|--------------|-----------|-----------|------|------|----|
| STOP | 0x00 | 0 | Type 1
| SPIN | 0x01 | 1 | Type 3 | Spins Mousr in place. | Only bytes 9-13 ("Angle") are used.
| MOVE | 0x02 | 2 | Type 3 | Start movement using specified speed, tilt, and angle | Movement will continue until STOP command is sent or Mousr hits something.
| RESET_HEADING | 0x03 | 3 | Type 1 | Resets North to wherever Mousr's head is pointing | "Angle" degrees are based on ths value.
| GET\_DEBUG_LOG | 0x04 | 4 | Type 1 | Send debug log | Receives CRASH\_LOG\_STRING message(s) followed by a CRASH\_LOG_STOP when debug log is finished sending.
| SPIN_PLAN | 0x05 | 5 | ?? | ??
| ENTER\_DFU_MODE | 0x08 | 8 | ?? | Enters DFU mode to update device firmware
| TURN_OFF | 0x09 | 9 | Type 1 | Powers off Mousr | Mousr will disconnect from BLE
| SLEEP | 0x0a | 10 | Type 1 | Mousr goes into standby mode | Mousr will remain connected to BLE
| CONFIG\_AUTO_MODE | 0x0f | 15 | Type 2 | Configures auto-play mode | Bytes specify various mode attributes.
| CHIRP | 0x12 | 18 | Type 2 | Mousr makes sound | First 2 bytes are volume level?
| SOUND_VOLUME | 0x13 | 19 | Type 3 | Sets volume level | First byte is level in percent (0-100 / 0x00-0x64).
| Flick_SIGNAL | 0x17 | 23 | ?? 
| Reverse_SIGNAL | 0x18 | 24 | ??
| Tail\_Calib_SIGNAL | 0x19 | 25 | Type 1 | Perform tail calibration | Tail will move up and down while this happens.
| Set\_Tail_SIGNAL | 0x1a | 26 | ??
| INITIALIZE_DEVICE | 0x1c | 28 | ??
| FLIP_ROBOT | 0x1f | 32 | Type 1 | Flips robot | NOOP unless Mousr is upside down
| CFG\_DRIVER_ASSIST | 0x29 | 41 | ??
| TUTORIAL_STEP | 0x2d | 45 | ??
| CMD\_SET_TIME | 0x2e | 46 | ??
| INVALID | 0x64 | 100 | ??

### ROBOT_POSE Messages (RX)
Mousr sends a constant stream of ROBOT_POSE messages to the UART TX characteristic. These messages contain information from Mousr's accelerometer. Unlike the 15 byte RX messages, these TX messages are 20 bytes long.

These appear to be sent at a rate of ~5 per second. 

#### ROBOT_POSE TX structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x30
| 2-5 | Float | Speed (0.0-100) | Acceleration
| 6-9 | Float | Held (-180.0 - 180.0) | Tilt
| 9-13 | Float | Angle (-180.0 - 180.0) | Degrees from center
| 14 | Byte | 0x1 if flipped, 0x0 if not
| 15-20 | ?? | Unknown

> Example: (1.15&deg; from center, -0.2&deg; tilt, -0.5% acceleration)
> `0x307b3c0b3fce824a3ebd45933f00030000000000`

## BATTERY_VOLTAGE (RX)

BATTERY_VOLTAGE is used to tell the listener what Mousr's battery level is. 

These appear to be sent at a rate of 1 per second.

On initial examination, it appears that the second byte contains the battery level percent. It is unknown what the other bytes indicate at this time.

### BATTERY_VOLTAGE structure
| Byte(s) | Data Type | Value | Note |
|---------|-----------|-------|------|
| 1       | Byte      | Always 0x62
| 2 | Byte | Percent

> Example (92%?):
> 0x625c000000002015000000000000000000000000

## Unknown messages (RX)

### 0x50
> Example:
> 0x5000000000000000000000000000000000000000
