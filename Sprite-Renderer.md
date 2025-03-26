### Explanation
The `SpriteRenderer` class handles how objects appear on screen. It manages:  
- The visual shape of objects  
- Pivot points (center or custom anchor positions)  
- Transparency and colors  
- Special text formatting  

## Constructors   

| Constructor                                                                 | Description                                                                                             |  
|-----------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|  
| `SpriteRenderer()`                                                           | Default constructor.        |  
| `SpriteRenderer(std::string newShape)`                                        | Initializes the sprite with a specific shape.                                                            |  
| `SpriteRenderer(std::string newShape, Vector2 newPivot)`                     | Initializes the sprite with a specific shape and pivot.                                                   |  
| `SpriteRenderer(bool useRelative, Vector2 newPivot, std::string newShape)`   | Initializes the sprite with a specific shape, pivot, and a flag indicating whether the pivot is relative.|  
| `SpriteRenderer(bool useRelative, Vector2 newPivot, std::string newShape, bool transparent, bool markdown, Color newColor)` | Initializes the sprite with shape, pivot, transparency, markdown support, and color.  |  
| `SpriteRenderer(const SpriteRenderer& other)`                               | Copy constructor. Initializes the sprite by copying another `SpriteRenderer` instance.                  |
| `SpriteRenderer& operator=(const SpriteRenderer& other)`                     | Copy assignment operator, creates a copy of another `SpriteRenderer` instance.                          |



## Member Variables

| Variable Name        | Description                                                                                             |
|----------------------|---------------------------------------------------------------------------------------------------------|
| `useRelativePivot`     | A boolean indicating whether the pivot is relative.                                                     |
| `pivot`                | A Vector2 that defines the position of the pivot.                                                       |
| `pivotFactor`          | A Vector2 that represents the default pivot factor.                                                     |
| `isTransparent`        | A boolean that determines if the sprite is transparent.                                                 |
| `spriteColor`         | A Color representing the color of the sprite.                                                           |
| `useMarkdown`          | A boolean that indicates whether markdown support is used for the sprite.                               |

## Member Functions

| Function Name             | Description                                                                                             |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| `std::shared_ptr<Component> Clone() const` | Creates and returns a copy of this `SpriteRenderer` object. |  
| `getShape()`               | Returns the shape of the sprite as a string.                                                            |
| `setShape(std::string)`    | Sets the shape of the sprite to the specified string.                                                   |
| `alignShapeTo(double)`     | Aligns the shape to the specified alignment value.                                                     |
| `GetSize()`                | Returns the size of the sprite as a `Vector2`.                                                          |
| `GetPivot()`               | Returns the pivot of the sprite as a `Vector2`.                                                         |
| `GetPivotBounds()`         | Returns the bounding box of the pivot as a tuple of four integers.                                      |
| `GetCellString(int, int)`  | Returns the string representation of the sprite at the specified column and line.                       |
| `CalculatePivotExpansion()`| Calculates the expansion of the sprite around the pivot.                                                |
| `Update(float)`            | Updates the sprite renderer based on the given delta time.                                               |


## Private Member Variables

| Variable Name        | Description                                                                                             |
|----------------------|---------------------------------------------------------------------------------------------------------|
| `shape`              | The shape of the sprite.                                                                                |
| `cleanShape`         | A clean version of the shape.                                                                           |
| `spriteWidth`        | The width of the sprite.                                                                                |
| `spriteHeight`       | The height of the sprite.                                                                               |
| `ss`                 | A stringstream used for storing sprite-related data.                                                    |
| `ansiExtracted`      | A vector storing the extracted ANSI data for the sprite.                                                |

## Related Functions

| Function Name                  | Description                                                                                             |
|---------------------------------|---------------------------------------------------------------------------------------------------------|
| `StripAnsi(const std::string& input)` | Strips ANSI escape codes from the input string, returning the clean string without formatting.       |
| `ExtractAnsi(const std::string& input)` | Extracts ANSI escape codes from the input string, returning a 2D vector of strings containing the ANSI sequences. |


## Notes

The `shape` variable represents the sprite’s visual appearance and needs to be formatted properly for correct display. Since the shape is not frequently changed, we made it private. This helps improve efficiency by eliminating the need to reapply formatting to objects that haven't been modified.









