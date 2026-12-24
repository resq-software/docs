# adapters

## Interfaces

- [LatLon](./interfaces/LatLon)
- [LocalOffset](./interfaces/LocalOffset)

## Variables

- [DEFAULT\_MAX\_AGE\_MS](./variables/DEFAULT_MAX_AGE_MS)

## Functions

- [bearingDeg](./functions/bearingDeg)
- [courseToVelocity](./functions/courseToVelocity)
- [distanceNm](./functions/distanceNm)
- [isPosition](./functions/isPosition)
- [isStale](./functions/isStale)
- [normalizeBearing](./functions/normalizeBearing)
- [readingAge](./functions/readingAge)
- [toLocalNm](./functions/toLocalNm)

## References

### AisPositionReport

Re-exports [AisPositionReport](./ais/interfaces/AisPositionReport)

***

### aisToContact

Re-exports [aisToContact](./ais/functions/aisToContact)

***

### aisToContacts

Re-exports [aisToContacts](./ais/functions/aisToContacts)

***

### applyDelta

Re-exports [applyDelta](./signalk/functions/applyDelta)

***

### Approach

Re-exports [Approach](./ais/interfaces/Approach)

***

### attitudeToHeading

Re-exports [attitudeToHeading](./mavlink/functions/attitudeToHeading)

***

### attitudeToTilt

Re-exports [attitudeToTilt](./mavlink/functions/attitudeToTilt)

***

### batteryStateToProps

Re-exports [batteryStateToProps](./ros2/functions/batteryStateToProps)

***

### batteryStatusToProps

Re-exports [batteryStatusToProps](./mavlink/functions/batteryStatusToProps)

***

### computeApproach

Re-exports [computeApproach](./ais/functions/computeApproach)

***

### DepthFromPressureOptions

Re-exports [DepthFromPressureOptions](./mavlink/interfaces/DepthFromPressureOptions)

***

### EulerAngles

Re-exports [EulerAngles](./ros2/interfaces/EulerAngles)

***

### flattenDelta

Re-exports [flattenDelta](./signalk/functions/flattenDelta)

***

### imuToHeading

Re-exports [imuToHeading](./ros2/functions/imuToHeading)

***

### imuToTilt

Re-exports [imuToTilt](./ros2/functions/imuToTilt)

***

### laserScanToProps

Re-exports [laserScanToProps](./ros2/functions/laserScanToProps)

***

### latestTimestamp

Re-exports [latestTimestamp](./signalk/functions/latestTimestamp)

***

### MavlinkAttitude

Re-exports [MavlinkAttitude](./mavlink/interfaces/MavlinkAttitude)

***

### MavlinkBatteryStatus

Re-exports [MavlinkBatteryStatus](./mavlink/interfaces/MavlinkBatteryStatus)

***

### MavlinkScaledPressure

Re-exports [MavlinkScaledPressure](./mavlink/interfaces/MavlinkScaledPressure)

***

### MavlinkVfrHud

Re-exports [MavlinkVfrHud](./mavlink/interfaces/MavlinkVfrHud)

***

### occupancyGridToProps

Re-exports [occupancyGridToProps](./ros2/functions/occupancyGridToProps)

***

### odometryToPose

Re-exports [odometryToPose](./ros2/functions/odometryToPose)

***

### OwnShip

Re-exports [OwnShip](./ais/interfaces/OwnShip)

***

### parseTopic

Re-exports [parseTopic](./vda5050/functions/parseTopic)

***

### pressureToDepth

Re-exports [pressureToDepth](./mavlink/functions/pressureToDepth)

***

### quaternionToEuler

Re-exports [quaternionToEuler](./ros2/functions/quaternionToEuler)

***

### readNumber

Re-exports [readNumber](./signalk/functions/readNumber)

***

### Ros2BatteryState

Re-exports [Ros2BatteryState](./ros2/interfaces/Ros2BatteryState)

***

### Ros2Imu

Re-exports [Ros2Imu](./ros2/interfaces/Ros2Imu)

***

### Ros2LaserScan

Re-exports [Ros2LaserScan](./ros2/interfaces/Ros2LaserScan)

***

### Ros2OccupancyGrid

Re-exports [Ros2OccupancyGrid](./ros2/interfaces/Ros2OccupancyGrid)

***

### Ros2Odometry

Re-exports [Ros2Odometry](./ros2/interfaces/Ros2Odometry)

***

### Ros2Quaternion

Re-exports [Ros2Quaternion](./ros2/interfaces/Ros2Quaternion)

***

### Ros2Twist

Re-exports [Ros2Twist](./ros2/interfaces/Ros2Twist)

***

### SIGNALK\_PATHS

Re-exports [SIGNALK_PATHS](./signalk/variables/SIGNALK_PATHS)

***

### SignalKDelta

Re-exports [SignalKDelta](./signalk/interfaces/SignalKDelta)

***

### SignalKPaths

Re-exports [SignalKPaths](./signalk/type-aliases/SignalKPaths)

***

### signalKToCompass

Re-exports [signalKToCompass](./signalk/functions/signalKToCompass)

***

### signalKToDepth

Re-exports [signalKToDepth](./signalk/functions/signalKToDepth)

***

### SignalKUpdate

Re-exports [SignalKUpdate](./signalk/interfaces/SignalKUpdate)

***

### SignalKValue

Re-exports [SignalKValue](./signalk/interfaces/SignalKValue)

***

### stateToBattery

Re-exports [stateToBattery](./vda5050/functions/stateToBattery)

***

### stateToCommand

Re-exports [stateToCommand](./vda5050/functions/stateToCommand)

***

### stateToErrorSummary

Re-exports [stateToErrorSummary](./vda5050/functions/stateToErrorSummary)

***

### stateToPose

Re-exports [stateToPose](./vda5050/functions/stateToPose)

***

### teleopToTwist

Re-exports [teleopToTwist](./ros2/functions/teleopToTwist)

***

### Vda5050AgvPosition

Re-exports [Vda5050AgvPosition](./vda5050/interfaces/Vda5050AgvPosition)

***

### Vda5050BatteryState

Re-exports [Vda5050BatteryState](./vda5050/interfaces/Vda5050BatteryState)

***

### Vda5050Error

Re-exports [Vda5050Error](./vda5050/interfaces/Vda5050Error)

***

### Vda5050ErrorSummary

Re-exports [Vda5050ErrorSummary](./vda5050/interfaces/Vda5050ErrorSummary)

***

### Vda5050State

Re-exports [Vda5050State](./vda5050/interfaces/Vda5050State)

***

### Vda5050TopicParts

Re-exports [Vda5050TopicParts](./vda5050/interfaces/Vda5050TopicParts)

***

### Vda5050Velocity

Re-exports [Vda5050Velocity](./vda5050/interfaces/Vda5050Velocity)

***

### vfrHudToCompass

Re-exports [vfrHudToCompass](./mavlink/functions/vfrHudToCompass)
