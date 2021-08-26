**ArduPlane telemetry messages**

params are truncated, ex:  mavlink_heartbeat_t.base_mode = heartbeat.base_mode  

|**kjarni parameter**| **Plane parameter** | transformation  |  |  |
| ------------------ | ------------------- | ------- | --------- | --------------- |
| callsign           |                     |  |           |  |
| type               | heartbeat.type      |  |           |  |
| state              | heartbeat.system_status|  |           |  |
| mode               | heartbeat.base_mode |  |           |  |
| modes              |                     | |           |  |
| pitch              | attitude.pitch  | fromRadiansToDegrees   ||  |
| roll               | attitude.roll      | fromRadiansToDegrees | |  | 
| heading            |                     |  |    |  | 
| course             |                     |  |    |  |
| latitude           |                     |  |   |  |
| longitude          |                     |  |   |  |
| gs                 |                     |  |           |  |
| ias                |                     |  |           |  |
| tas                |                     |  |           |  |
| ?satelliteAltitude |                     |  |           |  |
| ?relativeHeight    |                     |  |           |  |
| climb              |                     |  |           |  |
| ?elevation         |                     |  |           |  |
| wp                 |                     |  |           |  |
| wpDistance         |                     |  |           |  |
| homeDistance       |                     |  |           |  |
