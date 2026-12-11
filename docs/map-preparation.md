# Map Preparation for Robotics

QGIS can be used to prepare and review mission maps for outdoor robots.

## Common Map Layers

Useful layers include:

- Mission boundary
- Expected path
- Actual GPS track
- Waypoints
- No-go zones
- Obstacle regions

## Mission Boundary

A mission boundary represents the operating area of the robot.

It can be stored as a polygon using formats like:

- GeoJSON
- Shapefile
- KML

## Why Boundary Review Matters

Before running a robot mission, it is useful to confirm:

- the boundary shape is correct
- the path stays inside the boundary
- the robot has enough space to turn
- there are no obvious map errors
- the working area is safe and valid

## Suggested Layer Order

```text
Base Map
Boundary
Expected Path
Actual GPS Track
Waypoints
Notes / Markers
```
