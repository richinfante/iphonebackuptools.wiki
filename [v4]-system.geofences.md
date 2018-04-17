This report gets information about geofences used by iOS
- Name: `system.geofences`
- Parameters
  - `backup` can be a string representing the ID, or a `Backup3` instance.
- Output: Array of objects, formatted like below.

```js
{
  date: String, // String representing the date
  latitude: Number, // Latitude of the fence origin
  longitude: Number, // Longitude of fence origin
  distance: Number // Distance from the fence's origin
}
```