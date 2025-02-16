### Explanation
Representation of 3D vectors and points. This class is used in places where 3D positions and vectors are needed. While `Vector2` is used in some scenarios for 2D representations, `Vector3` is more commonly used for 3D applications.

### Static Variables

| Name       | Description                                  |
|------------|----------------------------------------------|
| down       | Shorthand for writing `Vector3(0, 1, 0)`     |
| forward    | Shorthand for writing `Vector3(0, 0, 1)`     |
| left       | Shorthand for writing `Vector3(-1, 0, 0)`    |
| one        | Shorthand for writing `Vector3(1, 1, 1)`     |
| right      | Shorthand for writing `Vector3(1, 0, 0)`     |
| up         | Shorthand for writing `Vector3(0, -1, 0)`    |
| zero       | Shorthand for writing `Vector3(0, 0, 0)`     |
| backward   | Shorthand for writing `Vector3(0, 0, -1)`    |

### Variables

| Name  | Description                                  |
|-------|----------------------------------------------|
| `x`   | The x-component of the vector.               |
| `y`   | The y-component of the vector.               |
| `z`   | The z-component of the vector.               |

### Functions

| Name                     | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `magnitude()`            | Returns the length (magnitude) of the vector.                               |
| `magnitudeSqr()`         | Returns the squared length (magnitude) of the vector.                       |
| `dotProduct(v1, v2)`     | Computes and returns the dot product of two Vector3 objects.                |
| `crossProduct(v1, v2)`   | Computes and returns the cross product of two Vector3 objects as a Vector3. |
| `VectorAngle(v1, v2)`    | Returns the angle between two Vector3 objects in radians.                   |
| `VectorLerp(v1, v2, t)`  | Performs linear interpolation between two Vector3 objects.                  |
| `VectorReflect(v, n)`    | Computes and returns the reflection of a vector off a surface normal.       |
| `VectorMin(v1, v2)`      | Computes and returns the component-wise minimum of two Vector3 objects.     |
| `VectorMax(v1, v2)`      | Computes and returns the component-wise maximum of two Vector3 objects.     |
| `VectorRotate(v, angle)` | Rotates a Vector3 object by a given angle around the Z-axis.                |
| `VectorMoveTowards(v, target, maxDistance)` | Moves a Vector3 object towards a target by a maximum distance.    |
| `VectorClamp(v, min, max)` | Clamps a Vector3 object within a minimum and maximum Vector3 bounds.      |
| `VectorClampValue(v, min, max)` | Clamps the magnitude of a Vector3 object between a minimum and maximum value. |
| `VectorRefract(v, n, r)` | Computes the refraction of a Vector3 object through a surface with a normal and a refraction ratio. |



### Operators

| Operator                       | Description                                                             |
|---------------------------------|-------------------------------------------------------------------------|
| `operator+`                     | Adds two `Vector3` objects component-wise.                              |
| `operator-`                     | Subtracts one `Vector3` object from another component-wise.            |
| `operator*`                     | Multiplies the vector by a scalar value.                                |
| `operator/`                     | Divides the vector by a scalar value. |
| `operator+=`                    | Adds another `Vector3` to the current vector and assigns the result back.|
| `operator-=`                    | Subtracts another `Vector3` from the current vector and assigns the result back.|
| `operator*=`                    | Multiplies the current vector by a scalar and assigns the result back.  |
| `operator/=`                    | Devides the current vector by a scalar and assigns the result back.  |
| `operator==`                    | Checks if two `Vector3` objects are equal by comparing `x`, `y`, and `z` components.|
| `operator!=`                    | Checks if two `Vector3` objects are not equal by negating the result of the equality operator.|
| `operator<`                     | Compares two `Vector3` objects lexicographically based on their `x`, `y`, and `z` components.|
| `operator[]` (Accessor)            | Allows access to the `x`, `y`, or `z` component of the vector by index (0 for `x`, 1 for `y`, 2 for `z`). Returns `-1` for invalid indices.|
| `operator[]` (Mutator)        | Allows modification of the `x`, `y`, or `z` component by index (0 for `x`, 1 for `y`, 2 for `z`). Throws an exception for invalid indices. |


