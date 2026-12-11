# Path Visualization

Path visualization is one of the most useful QGIS workflows for robotics.

## Expected Path vs Actual Path

In robot testing, it is useful to compare:

- planned route
- saved path
- actual GPS track
- replayed robot trajectory

This helps identify navigation issues such as:

- path deviation
- GPS jumps
- incorrect waypoint spacing
- route discontinuity
- boundary crossing

## Recommended Styling

Use different colors or line styles for:

```text
Expected Path
Actual GPS Track
Mission Boundary
Waypoints
```

## What To Look For

When reviewing paths in QGIS, check:

- sharp GPS jumps
- missing path segments
- path crossing outside boundary
- inconsistent waypoint spacing
- repeated loops
- wrong route direction
