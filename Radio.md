# Radio

BCFlight implements a custom communication protocol that allows sending rich data compared to regular analog transmission.

### Packets
Each packet starts with a 16-bit ID, followed by any amount of data.
Exception goes to 0x8* packets used for continuous controls update, having an 8-bit only ID thus reducing payload size.

Data types :

|        Type        |         Value          |
|--------------------|------------------------|
| <center>u8</center>| unsigned 8 bits integer, big endian
| <center>s8</center>| signed 8 bits integer, big endian
|<center>u16</center>| unsigned 16 bits integer, big endian
|<center>s16</center>| signed 16 bits integer, big endian
|<center>u32</center>| unsigned 32 bits integer, big endian
|<center>s32</center>| signed 32 bits integer, big endian
|<center>float</center>| IEEE 754 floating-point value
|<center>string</center>| \0 terminated character string

|            ID             |            Name            | Ground to drone data | Drone to ground data | Comment                   |
|---------------------------|----------------------------|----------------------|----------------------|---------------------------|
|  <center> 0x00 </center>  | UNKNOWN                    |         none         |         none         | Should never happen       |
|  <center> 0x80 </center>  | STATUS                     |         none         | [status](https://github.com/dridri/bcflight/blob/master/libcontroller/ControllerBase.h#L61) bitmap ||
|  <center> 0x81 </center>  | PING                       | u16(current_ticks), u16(current_ping)|u16(received_ticks)| Controller sends current tick to drone, drone sends it back, controller compares the value sent back with actual current tick
|  <center> 0x82 </center>  | TELEMETRY                  |         none         |[Telemetry](https://github.com/dridri/bcflight/blob/master/libcontroller/ControllerBase.h#L78) structure|
|  <center> 0x83 </center>  | CONTROLS                   | [Controls](../https://github.com/dridri/bcflight/blob/master/libcontroller/ControllerBase.h#L66) structure  |
|  <center>0x0600</center>  | ACK_ID                     |
|  <center> 0x60 </center>  | CALIBRATE                  | u32(full), float(altitude) | u32(status) | **full** asks the FC to calibrate all connected sensors, **altitude** holds current ground altitude (if known, else 0). Drone will answer back continuously **CALIBRATING** while calibrating, ending with **status** (0=done, otherwise error)
|  <center> 0x61 </center>  | CALIBRATING                |       not impl.      |      u32(status)     | 1=calibrating, 0=not calibrating
|  <center> 0x62 </center>  | SET_TIMESTAMP              |    u32(timestamp)    |       not impl.      | Send current daytime to drone (in EPOCH seconds)
|  <center> 0x63 </center>  | ARM                        |         none         |         none         | Deprecated, directly implemented in continuous CONTROLS command
|  <center> 0x64 </center>  | DISARM                     |         none         |         none         | Deprecated
|  <center> 0x65 </center>  | RESET_BATTERY              |        u32(0)        |      u32(unused)     | Resets battery counters
|  <center> 0x66 </center>  | CALIBRATE_ESCS             |
|  <center> 0x67 </center>  | SET_FULL_TELEMETRY         |
|  <center> 0x68 </center>  | DEBUG_OUTPUT               |
|  <center> 0x69 </center>  | GET_BOARD_INFOS            |
|  <center> 0x6A </center>  | GET_SENSORS_INFOS          |
|  <center> 0x6B </center>  | GET_CONFIG_FILE            |
|  <center> 0x6C </center>  | SET_CONFIG_FILE            |
|  <center> 0x6D </center>  | UPDATE_UPLOAD_INIT         |
|  <center> 0x6E </center>  | UPDATE_UPLOAD_DATA         |
|  <center> 0x6F </center>  | UPDATE_UPLOAD_PROCESS      |
|  <center> 0x70 </center>  | ENABLE_TUN_DEVICE          |
|  <center> 0x71 </center>  | DISABLE_TUN_DEVICE         |
|  <center> 0x10 </center>  | PRESSURE                   |
|  <center> 0x11 </center>  | TEMPERATURE                |
|  <center> 0x12 </center>  | ALTITUDE                   |
|  <center> 0x13 </center>  | ROLL                       |
|  <center> 0x14 </center>  | PITCH                      |
|  <center> 0x15 </center>  | YAW                        |
|  <center> 0x16 </center>  | ROLL_PITCH_YAW             |
|  <center> 0x17 </center>  | ACCEL                      |
|  <center> 0x18 </center>  | GYRO                       |
|  <center> 0x19 </center>  | MAGN                       |
|  <center> 0x1A </center>  | MOTORS_SPEED               |
|  <center> 0x1B </center>  | CURRENT_ACCELERATION       |
|  <center> 0x1C </center>  | GYRO_DTERM                 |
|  <center> 0x20 </center>  | SENSORS_DATA               |
|  <center> 0x21 </center>  | PID_OUTPUT                 |
|  <center> 0x22 </center>  | OUTER_PID_OUTPUT           |
|  <center> 0x23 </center>  | ROLL_PID_FACTORS           |
|  <center> 0x24 </center>  | PITCH_PID_FACTORS          |
|  <center> 0x25 </center>  | YAW_PID_FACTORS            |
|  <center> 0x26 </center>  | OUTER_PID_FACTORS          |
|  <center> 0x27 </center>  | HORIZON_OFFSET             |
|  <center> 0x30 </center>  | VBAT                       |
|  <center> 0x31 </center>  | TOTAL_CURRENT              |
|  <center> 0x32 </center>  | CURRENT_DRAW               |
|  <center> 0x34 </center>  | BATTERY_LEVEL              |
|  <center> 0x35 </center>  | CPU_LOAD                   |
|  <center> 0x36 </center>  | CPU_TEMP                   |
|  <center> 0x37 </center>  | RX_QUALITY                 |
|  <center> 0x38 </center>  | RX_LEVEL                   |
|  <center> 0x39 </center>  | STABILIZER_FREQUENCY       |       not impl.      |      u32(freq)       | Current sensors + PID + stabilization algorithm update frequency
|  <center> 0x40 </center>  | SET_ROLL                   |
|  <center> 0x41 </center>  | SET_PITCH                  |
|  <center> 0x42 </center>  | SET_YAW                    |
|  <center> 0x43 </center>  | SET_THRUST                 |
|  <center> 0x47 </center>  | RESET_MOTORS               |
|  <center> 0x48 </center>  | SET_MODE                   |
|  <center> 0x49 </center>  | SET_ALTITUDE_HOLD          |
|  <center> 0x50 </center>  | SET_ROLL_PID_P             |
|  <center> 0x51 </center>  | SET_ROLL_PID_I             |
|  <center> 0x52 </center>  | SET_ROLL_PID_D             |
|  <center> 0x53 </center>  | SET_PITCH_PID_P            |
|  <center> 0x54 </center>  | SET_PITCH_PID_I            |
|  <center> 0x55 </center>  | SET_PITCH_PID_D            |
|  <center> 0x56 </center>  | SET_YAW_PID_P              |
|  <center> 0x57 </center>  | SET_YAW_PID_I              |
|  <center> 0x58 </center>  | SET_YAW_PID_D              |
|  <center> 0x59 </center>  | SET_OUTER_PID_P            |
|  <center> 0x5A </center>  | SET_OUTER_PID_I            |
|  <center> 0x5B </center>  | SET_OUTER_PID_D            |
|  <center> 0x5C </center>  | SET_HORIZON_OFFSET         |
|  <center> 0xA0 </center>  | VIDEO_PAUSE                |
|  <center> 0xA1 </center>  | VIDEO_RESUME               |
|  <center> 0xA2 </center>  | VIDEO_TAKE_PICTURE         |
|  <center> 0xA3 </center>  | VIDEO_START_RECORD         |         none         |     u32(recording)   | Send video record start event, must be handled in LUA config file. Returns 1 if **recording**
|  <center> 0xA4 </center>  | VIDEO_STOP_RECORD          |         none         |     u32(recording)   | Send video record stop event, must be handled in LUA config file. Returns 1 if still **recording**, otherwise 0
|  <center> 0xA5 </center>  | VIDEO_NIGHT_MODE           |    u32(night_mode)   |     u32(reported)    | Send video night-mode event, must be handled in LUA config file. **reported** returns new night-mode status (should be equal to **night_mode**)
|  <center> 0xB0 </center>  | VIDEO_BRIGHTNESS_INCR      |
|  <center> 0xB2 </center>  | VIDEO_BRIGHTNESS_DECR      |
|  <center> 0xB3 </center>  | VIDEO_CONTRAST_INCR        |
|  <center> 0xB4 </center>  | VIDEO_CONTRAST_DECR        |
|  <center> 0xB5 </center>  | VIDEO_SATURATION_INCR      |
|  <center> 0xB6 </center>  | VIDEO_SATURATION_DECR      |
|  <center> 0xB7 </center>  | VIDEO_ISO_INCR             |
|  <center> 0xB8 </center>  | VIDEO_ISO_DECR             |
|  <center> 0xB9 </center>  | VIDEO_SHUTTER_SPEED_INCR   |
|  <center> 0xBA </center>  | VIDEO_SHUTTER_SPEED_DECR   |
|  <center> 0xBB </center>  | VIDEO_ISO                  |
|  <center> 0xBC </center>  | VIDEO_SHUTTER_SPEED        |
|  <center> 0xC1 </center>  | VIDEO_WHITE_BALANCE        |
|  <center> 0xC2 </center>  | VIDEO_EXPOSURE_MODE        |
|  <center> 0xC3 </center>  | VIDEO_LOCK_WHITE_BALANCE   |
|  <center> 0xC5 </center>  | VIDEO_LENS_SHADER          |
|  <center> 0xC6 </center>  | VIDEO_SET_LENS_SHADER      |
|  <center> 0xD0 </center>  | GET_RECORDINGS_LIST        |
|  <center> 0xE0 </center>  | MOTOR_TEST                 |
|  <center>0x1001</center>  | GET_USERNAME               |         none         |        string        | Current username as set in LUA config file
|  <center>0x7301</center>  | ERROR_DANGEROUS_BATTERY    |
|  <center>0x7F01</center>  | ERROR_CAMERA_MISSING       |
|  <center>0x7F02</center>  | ERROR_MICROPHONE_MISSING   |
