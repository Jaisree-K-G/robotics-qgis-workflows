# GPS Data Workflow

This document explains a simple workflow for visualizing robot GPS data in QGIS.

## Input Data

GPS data can come from:

- robot logs
- ROS topics
- CSV exports
- GeoJSON files
- manually created waypoint files

A simple CSV format can look like:

```csv
id,latitude,longitude,type
1,12.971600,77.594600,start
2,12.971650,77.594650,waypoint
3,12.971700,77.594700,end
```

## QGIS Workflow

1. Open QGIS.
2. Add a delimited text layer.
3. Select the CSV file.
4. Set X field as longitude.
5. Set Y field as latitude.
6. Set CRS as EPSG:4326.
7. Style the points based on type.
8. Inspect route direction and spacing.

## Robotics Checks

After loading GPS data, check:

- Is the path continuous?
- Are there unexpected jumps?
- Are points inside the mission boundary?
- Is waypoint spacing consistent?
- Does the actual route match the expected route?
