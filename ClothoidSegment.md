This is the base level object that holds information about a segment of the curve. These objects hold no reference to where they are oriented in space, they are always generated in the +X axis, starting at the origin. As such, if you want an oriented segment, you will need to add it to a [ClothoidCurve](./ClothoidCurve) object first.

Note: If the segment is close enough to a line segment or circular segment, it is flagged as such with the `LineType` property.

### Properties & Fields
- `double ArcLengthStart`
  - The arc length on the parent [ClothoidCurve](./ClothoidCurve) that this segment starts.
- `double ArcLengthEnd`
  - The arc length on the parent [ClothoidCurve](./ClothoidCurve) that this segment ends.
- `double StartCurvature`
- `double EndCurvature`
- `double B`
  - The scaling factor of this segment. This is calculated with $B = \sqrt{\frac{ArcLengthEnd - ArcLengthStart}{\pi * \mid EndCurvature - StartCurvature \mid}}$
- `LineType LineType`
  - The LineType of the segment, this can be a **LINE**, **CIRCLE**, or **CLOTHOID**.

### Constructors
- `ClothoidSegment(double arcLengthStart, double arcLengthEnd, double startCurvature, double endCurvature)`
- `ClothoidSegment(double startCurvature, double sharpness, double totalArcLength)`

### Useful Methods
- `GetSamples(int n)`
  - Get a number of evenly spaced samples of the clothoid segment.
- `SampleSegmentByTotalArcLength(double arcLength)`
  - Sample this segment by a given arc length (must be between ArcLengthStart and ArcLengthEnd inclusive).
- `SampleSegmentByRelativeLength(double value)`
  - Sample this segment by a relative value between 0 and 1 inclusive.
- `Tangent(double arcLength)`
  - Sample the tangent angle at some arc length along the segment.