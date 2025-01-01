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

| Name         | Description                                                                         |
|--------------|-------------------------------------------------------------------------------------|
| `magnitude()`| Returns the length (magnitude) of the vector.                                       |
| `magnitudeSqr()`| Returns the squared length (magnitude) of the vector.                                       |
| `normalized()`| Returns a unit vector in the same direction as the original vector (with magnitude 1). If the magnitude is 0, it returns the zero vector. |
| `angleBetween`       | Calculates the angle between two vectors using the dot product formula. |
| `clampMagnitude`     | Returns a copy of the vector with its magnitude clamped to a maximum length. |
| `crossProduct`       | Computes the cross product of two vectors, producing a vector perpendicular to both. |
| `distanceTo`         | Calculates the Euclidean distance between two vectors. |
| `dotProduct`         | Computes the dot product between two vectors, indicating their directional similarity. |
| `normalize`          | Scales the vector to have a magnitude of 1. Returns the zero vector if the magnitude is 0. |
| `projection`         | Projects one vector onto another, producing a vector that is the projection of the first on the second. |
| `reflect`            | Reflects a vector off a plane defined by a normal vector. |
| `rotateTowards`      | Rotates a vector towards a target vector with a defined maximum angle per step. |
| `scale`              | Multiplies two vectors component-wise, resulting in a vector with the product of the corresponding components. |
| `slerp`              | Spherically interpolates between two vectors, useful for smooth transitions in 3D space. |
| `smoothDamp`         | Smoothly changes a vector towards a target over time, useful for easing movement. |


### Operators

| Operator                       | Description                                                             |
|---------------------------------|-------------------------------------------------------------------------|
| `operator+`                     | Adds two `Vector3` objects component-wise.                              |
| `operator-`                     | Subtracts one `Vector3` object from another component-wise.            |
| `operator*`                     | Multiplies the vector by a scalar value.                                |
| `operator/`                     | Divides each component of the vector by a scalar. |
| `operator+=`                    | Adds another `Vector3` to the current vector and assigns the result back.|
| `operator-=`                    | Subtracts another `Vector3` from the current vector and assigns the result back.|
| `operator*=`                    | Multiplies the current vector by a scalar and assigns the result back.  |
| `operator==`                    | Checks if two `Vector3` objects are equal by comparing `x`, `y`, and `z` components.|
| `operator!=`                    | Checks if two `Vector3` objects are not equal by negating the result of the equality operator.|
| `operator<`                     | Compares two `Vector3` objects lexicographically based on their `x`, `y`, and `z` components.|
| `operator[]` (Const)            | Allows access to the `x`, `y`, or `z` component of the vector by index (0 for `x`, 1 for `y`, 2 for `z`). Returns `-1` for invalid indices.|
| `operator[]` (Non-const)        | Allows modification of the `x`, `y`, or `z` component by index (0 for `x`, 1 for `y`, 2 for `z`). Throws an exception for invalid indices. |


