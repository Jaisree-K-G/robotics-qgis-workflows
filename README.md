# Robotics QGIS Workflows

**Can a robot reach its final waypoint and still leave the mission boundary?** In this five-fix example, it does. Load the map layers in QGIS to find where the simulated track departs from the plan and where it returns.

![Animated route review showing the fourth simulated position crossing the eastern boundary before the track returns to the final waypoint.](images/route-review.gif)

The blue line connects the planned waypoints. Amber traces the simulated positions in order. The animation interpolates between fixes for readability. All inputs are demonstration data.

## Reproduce the review in QGIS

1. Drag [the boundary](examples/sample_boundary.geojson), [planned route](examples/sample_route.geojson) and [simulated track](examples/simulated_track.geojson) into a blank QGIS project. Zoom to the boundary layer.
2. Give the polygon a transparent fill and a green outline. Place the planned route above it in blue, then place the simulated track on top in amber. Toggle the track to see where the lines overlap.
3. Add [the waypoint CSV](examples/sample_waypoints.csv) as a delimited text layer. Choose **longitude** for X, **latitude** for Y and **EPSG:4326** as its geometry CRS. Label the points by **id**. These five points belong to the plan.
4. Run **Extract vertices** on the simulated track. In **Select by Location**, select extracted points that are **disjoint** from the boundary. Expect one selected point, the fourth fix (vertex index 3). It lies east of the polygon. Both ends of the track are inside.

   **Expected result:** Fix 4 is 3.26 m beyond the eastern boundary and 10.30 m from the nearest point on the planned route (EPSG:32643).

## What to take back to the robot

Checking only the start and finish would miss this excursion. The map shows where to inspect the recording. To investigate the cause on a real vehicle, compare the timestamps of the position estimates, requested path and steering response around the first crossing.

For a distance estimate, reproject both line layers to **WGS 84 / UTM zone 43N (EPSG:32643)**, the local metric CRS for this example. Measure the shortest distance from the fourth fix to the planned line. Measuring to waypoint 4 instead answers a different question.

## Field notes

| Task | Guide |
| --- | --- |
| Import position fixes and check axis order | [GPS data workflow](docs/gps-data-workflow.md) |
| Choose a CRS for inspection or measurement | [Coordinate systems](docs/coordinate-systems.md) |
| Organize mission layers | [Map preparation](docs/map-preparation.md) |
| Inspect route continuity | [Path visualization](docs/path-visualization.md) |
| Review waypoint spacing | [Waypoint analysis](docs/waypoint-analysis.md) |

**Jaisree K. G.** · Robotics Engineer II · [GitHub profile](https://github.com/Jaisree-K-G)
