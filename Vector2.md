### Explanation
Representation of 2D vectors and points. This class is used in some places to represent 2D positions and vectors. In the majority of other cases,
a Vector3 is used. 

### Static Variables

| Name | Description |
|-----------|-------------|
| down      | Shorthand for writing `Vector2(0, 1)` |
| left      | Shorthand for writing `Vector2(-1, 0)` |
| one       | Shorthand for writing `Vector2(1, 1)` |
| right     | Shorthand for writing `Vector2(1, 0)` |
| up        | Shorthand for writing `Vector2(0, -1)` |
| zero      | Shorthand for writing `Vector2(0, 0)` |

### Variables
| Name | Description |
|------|-------------|
| `x`  | The x-component of the vector. |
| `y`  | The y-component of the vector. |

### Functions

| Name                | Description |
|---------------------|-------------|
| `magnitude()`       | Returns the length (magnitude) of the vector. |
| `magnitudeSqr()`    | Returns the squared length (magnitude squared) of the vector. |
| `normalized()`      | Returns a unit vector in the same direction as the original vector (with magnitude 1). If the magnitude is 0, it returns the zero vector. |
| `dotProduct()`      | Returns the dot product of two `Vector2` objects. |
| `crossProduct()`    | Returns the cross product of two `Vector2` objects (as a scalar in 2D). |
| `VectorAngle()`     | Returns the angle between two `Vector2` objects. |
| `lineAngle()`       | Returns the angle of a line defined by two `Vector2` objects. |
| `VectorLerp()`      | Returns the linear interpolation between two `Vector2` objects. |
| `VectorReflect()`   | Returns the reflection of a `Vector2` off a surface with a normal. |
| `VectorMin()`       | Returns the minimum of two `Vector2` components. |
| `VectorMax()`       | Returns the maximum of two `Vector2` components. |
| `VectorRotate()`    | Returns a `Vector2` rotated by a given angle. |
| `VectorMoveTowards()`| Moves a `Vector2` towards a target with a maximum distance. |
| `VectorClamp()`     | Clamps a `Vector2` between two other `Vector2` objects. |
| `VectorClampValue()`| Clamps the magnitude of a `Vector2` between minimum and maximum values. |
| `VectorRefract()`   | Returns the refraction of a `Vector2` through a surface with a normal and refraction ratio. |



### Operators

| Operator                       | Description |
|---------------------------------|-------------|
| `operator+`                     | Adds two `Vector2` objects component-wise. |
| `operator-`                     | Subtracts one `Vector2` object from another component-wise. |
| `operator*`                     | Multiplies the vector by a scalar value. |
| `operator/`                     | Devides the vector by a scalar value. |
| `operator+=`                    | Adds another `Vector2` to the current vector and assigns the result back. |
| `operator-=`                    | Subtracts another `Vector2` from the current vector and assigns the result back. |
| `operator/=`                    | Devides the current vector by a scalar and assigns the result back.  |
| `operator==`                    | Checks if two `Vector2` objects are equal by comparing `x` and `y` components. |
| `operator!=`                    | Checks if two `Vector2` objects are not equal by negating the result of the equality operator. |
| `operator[]` (Accessor)            | Allows access to the `x` or `y` component of the vector by index (0 for `x`, 1 for `y`). Returns `-1` for invalid indices. |
| `operator[]` (Mutator)        | Allows modification of the `x` or `y` component by index (0 for `x`, 1 for `y`). Throws an exception for invalid indices. |