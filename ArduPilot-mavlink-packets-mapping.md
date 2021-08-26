**ArduPlane telemetry messages**

params are truncated, ex:  mavlink_heartbeat_t.base_mode = heartbeat.base_mode  

|**kjarni parameter**| **Plane parameter** | transformation  |  |  |
| ------------------ | ------------------- | ------- | --------- | --------------- |
| callsign           |                     |  |           |  |
| type               | heartbeat.type      |  |           |  |
| state              | heartbeat.system_status|  |           |  |
| mode               | heartbeat.base_mode |  |           |  |
| modes              |                     | |           |  |
| pitch              | attitude.pitch  | * 180 / PI||  |
| roll               | attitude.roll      | * 180 / PI| |  | 
| heading            | global_position.hdg | / 100 |    |  | 
| course             |                     |  |    |  |
| latitude           | global_position.lat | / 1e7 |   |  |
| longitude          | global_position.lon | / 1e7 |   |  |
| gs                 |                     |  |           |  |
| ias                | ?vfr_hud.airspeed |  |           |  |
| tas                | *                    |  |           |  |
| ?satelliteAltitude | global_position.alt | / 1000 |           |  |
| ?relativeHeight    |                     |  |           |  |
| climb              |                     |  |           |  |
| ?elevation         |                     |  |           |  |
| wp                 |                     |  |           |  |
| wpDistance         |                     |  |           |  |
| homeDistance       |                     |  |           |  |

tas is calculated as indicatedAirspeed + (indicatedAirspeed * 0.02 * altitude / 1000). But ardcopted may be sending true airspeed and even groundspeed as airspeed in vfr_hud packet. Arduplane:
//  airspeed sensors are best.  While the AHRS airspeed_estimate
    // will use an airspeed sensor, that value is constrained by the
    // ground speed.  When reporting we should send the true airspeed
    // value if possible:
