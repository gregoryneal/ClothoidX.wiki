The clothoid curve is essentially a container for a list of [ClothoidSegment](./ClothoidSegment) objects. Each segment will record its own endpoint offset and tangent angle. The curve is responsible for stitching these segments end to end, using those offsets and tangent angles. The curve records its own offset and rotation, which are normally the position and tangent angle of the first point given to the solution algorithms.



