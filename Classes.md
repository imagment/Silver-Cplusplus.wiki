# Classes
The Silver C++ library provides several essential classes that simplify game development by handling common tasks like vector math, object management, and more. Below are some of the key classes available in the library.

## Vector2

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

| Name         | Description |
|--------------|-------------|
| `magnitude()`| Returns the length (magnitude) of the vector. |
| `normalized()`| Returns a unit vector in the same direction as the original vector (with magnitude 1). If the magnitude is 0, it returns the zero vector. |

### Operators

| Operator                       | Description |
|---------------------------------|-------------|
| `operator+`                     | Adds two `Vector2` objects component-wise. |
| `operator-`                     | Subtracts one `Vector2` object from another component-wise. |
| `operator*`                     | Multiplies the vector by a scalar value. |
| `operator+=`                    | Adds another `Vector2` to the current vector and assigns the result back. |
| `operator-=`                    | Subtracts another `Vector2` from the current vector and assigns the result back. |
| `operator*=`                    | Multiplies the current vector by a scalar and assigns the result back. |
| `operator==`                    | Checks if two `Vector2` objects are equal by comparing `x` and `y` components. |
| `operator!=`                    | Checks if two `Vector2` objects are not equal by negating the result of the equality operator. |
| `operator<`                     | Compares two `Vector2` objects lexicographically based on their `x` and `y` components. |
| `operator[]` (Const)            | Allows access to the `x` or `y` component of the vector by index (0 for `x`, 1 for `y`). Returns `-1` for invalid indices. |
| `operator[]` (Non-const)        | Allows modification of the `x` or `y` component by index (0 for `x`, 1 for `y`). Throws an exception for invalid indices. |

 
## Vector3




