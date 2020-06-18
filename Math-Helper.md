In addition to gScriptAPI, this is another global module you can access in scripts. It contains several useful math shortcuts.

* `MathHelper.modulo( a, b )`
   * Modulo operator (%) with a guaranteed non-negative result.
* `MathHelper.lerp( x, y, t, epsilon )`
   * Linearly interpolate from x toward y by t, where t is between 0 and 1 (inclusive).
   * Epsilon is optional, and should be a very small positive number. If the result of interpolation is almost y (their difference is <= epsilon), then you will get y back.
* `MathHelper.numberEqualApprox( x, y, epsilon )`
   * Checks approximate equality, meaning if the distance between x and y is less than or equal to epsilon, it returns true.
* `MathHelper.vector2EqualApprox( a, b, epsilon )`
   * Similar to the previous function, but with THREE.Vector2
* `MathHelper.vector3EqualApprox( a, b, epsilon )`
   * Again, similar, but with THREE.Vector3
* `MathHelper.getSign( x )`
* `MathHelper.bringValueCloserToBy( value, targetValue, step )`
* `MathHelper.bringAngleDegCloserToBy( angle, targetAngle, step )`
   * Move by one “step” from angle toward targetAngle.
* `MathHelper.normalizeAngleDeg( angle )`
   * Normalizes an angle in degrees to be within [-180, 180].
* `MathHelper.dampen( value, step )`
* `MathHelper.dampenVector2( vector, amount )`
* `MathHelper.getAngleFromVector( vector )`
* `MathHelper.createQuaternionFromUpVector( upVector )`
   * Uses a THREE.Vector3 indicating which way is “up” to generate a THREE.Quaternion.
   * A quaternion is a common representation of rotation in modern 3D programming. You don’t need to know a lot about these to use them, though, as THREE.js provides a lot of convenient functionality.
* `MathHelper.getAngleBetween2DVectorsInRad( v1, v2 )`
* `MathHelper.getAngleBetween3DVectorsInRad( v1, v2, vn )`
* `MathHelper.roundValueTo( value, step )	`
   * Rounds value to a multiple of step, i.e. MathHelper.round(0.12, 0.15) would be 0.15.
