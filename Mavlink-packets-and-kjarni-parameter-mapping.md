**Mavlink telemetry messages**

params are truncated, ex:  mavlink_heartbeat_t.base_mode = heartbeat.base_mode  

|**kjarni parameter**| **Mavlink parameter** | transformation  | backup | note |
| ------------------ | ------------------- | ------- | --------- | --------------- |
| callsign           |                     |  |           |  |
| type               | heartbeat.type      |  |           |  |
| state              | heartbeat.system_status|  |           |  |
| mode               | heartbeat.base_mode *4 |  |           |  |
| modes              |                     | |           |  |
| pitch              | attitude.pitch  | * 180 / PI||  |
| roll               | attitude.roll      | * 180 / PI| |  | 
| yaw                | attitude.yaw  | * 180 / PI  |  |  uses plane's local coordinate system |
| heading            | global_position.hdg | / 100 |  | uses GPS global coordinate system  | 
| course             | gps_raw.cog         | / 100 |    |  |
| latitude           | global_position.lat | / 1e7 |   |  |
| longitude          | global_position.lon | / 1e7 |   |  |
| gs                 | vfr_hud.groundspeed |   | gps_raw.vel / 100  |  |
| ias                | ?vfr_hud.airspeed |  |           |  |
| tas                | *1                    |  |           |  |
| climb              | vfr_hud.climb      |  |           |  |
| altitudeAmsl       | altitude.altitude_amsl *2 |  | global_position.alt/ 1000 |  |
| altitudeRelative   | altitude.altitude_relative *2  |  |           |  |
| altitudeTerrain    | altitude.altitude_terrain *2 |  | rangefinder.distance *3, global_position.relative_alt/ 1000 |  |
| wp                 | mission_current.seq |  |           |  |
| wpDistance         | nav_controller_output.wp_dist |  |           |  |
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

*3 rangefinder.distance is APM specific message

*4 ArduPilot fills base_mode with ambigious data - https://github.com/ArduPilot/ardupilot/blob/8a6661eeebad08f9420be40b3fce111a994e7bbc/ArduPlane/GCS_Mavlink.cpp#L50

***

**Mavlink inspector**

arduplane
![изображение](https://user-images.githubusercontent.com/37814163/130930067-b80ff74e-50de-47a6-acea-ac25007aef37.png)

arducopter
![изображение](https://user-images.githubusercontent.com/37814163/130930214-85b77519-8f43-4329-8d62-4b591adeddfb.png)

px4 jmavsim copter
![изображение](https://user-images.githubusercontent.com/37814163/130930287-dc070ef0-5dbc-4eaf-abf9-60a98bd55ad3.png)

px4 gazebo plane
![изображение](https://user-images.githubusercontent.com/37814163/130930298-68a31abe-dae7-407a-9eec-bc0651d1dd09.png)
