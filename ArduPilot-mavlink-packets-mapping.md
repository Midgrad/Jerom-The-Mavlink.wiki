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
| course             | gps_raw.cog         | / 100 |    |  |
| latitude           | global_position.lat | / 1e7 |   |  |
| longitude          | global_position.lon | / 1e7 |   |  |
| gs                 | gps_raw.vel         |  / 100 |           |  |
| ias                | ?vfr_hud.airspeed |  |           |  |
| tas                | *1                    |  |           |  |
| ?satelliteAltitude | global_position.alt | / 1000 |           |  |
| ?relativeHeight    | *2                    |  |           |  |
| climb              |  vfr_hud.climb      |  |           |  |
| ?elevation         | *2                  |  |           |  |
| wp                 |                     |  |           |  |
| wpDistance         |                     |  |           |  |
| homeDistance       |                     |  |           |  |


***

*1 - tas is calculated as indicatedAirspeed + (indicatedAirspeed * 0.02 * altitude / 1000). 
Ardcopter may be sending true airspeed and even groundspeed as airspeed in vfr_hud packet - https://github.com/ArduPilot/ardupilot/blob/8a6661eeebad08f9420be40b3fce111a994e7bbc/ArduCopter/GCS_Mavlink.cpp#L195  
Arduplane - https://github.com/ArduPilot/ardupilot/blob/8a6661eeebad08f9420be40b3fce111a994e7bbc/ArduPlane/GCS_Mavlink.cpp#L213      
`//  airspeed sensors are best.  While the AHRS airspeed_estimate`  
`// will use an airspeed sensor, that value is constrained by the`  
`// ground speed.  When reporting we should send the true airspeed`  
`// value if possible:`

*2 - Relative height and true height (elevation from terrain) shound be sent in the altitude message, but arduplane doesn't do that
