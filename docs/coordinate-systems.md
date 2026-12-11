# Coordinate Systems in Robotics

Coordinate systems are important when working with outdoor robotics and GPS-based navigation.

## Common Coordinate Types

### Latitude and Longitude

Latitude and longitude are global geographic coordinates.

They are commonly used by GPS receivers.

Example:

```text
latitude: 12.9716
longitude: 77.5946
```

### WGS84

WGS84 is the standard coordinate reference system used by GPS.

In QGIS, this is commonly represented as:

```text
EPSG:4326
```

### Projected Coordinates

For distance measurements in meters, projected coordinate systems are often easier to work with.

Examples include UTM zones or local projected coordinate systems.

## Why It Matters in Robotics

Robots often need distances in meters, while GPS gives latitude and longitude.

If coordinate systems are not handled correctly, path analysis can become incorrect.

Common problems include:

- wrong distance measurement
- offset paths
- incorrect map overlay
- mismatch between GPS track and mission boundary

## Practical Advice

For simple visualization:

```text
Use EPSG:4326 for GPS latitude/longitude data.
```

For distance and area measurement:

```text
Use a projected coordinate system suitable for the local region.
```
