# Waypoint Analysis

Waypoints define where the robot should travel.

QGIS can help inspect waypoint quality before or after a mission.

## Useful Checks

- Are waypoints in the correct order?
- Are waypoints spaced consistently?
- Are there duplicate points?
- Are there sudden jumps?
- Are all points inside the boundary?
- Is the turn area large enough?

## Why This Matters

Poor waypoint quality can cause:

- unstable steering
- wrong closest point selection
- path tracking errors
- unnecessary stopping
- poor coverage

## Basic CSV Format

```csv
id,latitude,longitude,type
1,12.971600,77.594600,start
2,12.971650,77.594650,waypoint
3,12.971700,77.594700,end
```

## Future Work

- Add spacing calculation script
- Add duplicate waypoint detector
- Add simple path continuity checker
