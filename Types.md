# vec2
A vec2 (short for vector2) is a class that represents a point in Cartesian space.
### Definitions:
`vec2(x: float, y: float)`
**TODO: Accept lists or tuples as inputs**
### Attributes:
 * `x`: the X position
 * `y`: the Y position
### Examples:
```py
a=vec2(3,5) # Define a point 3 across and 5 up

print(a.x) # Prints "3.0"
print(a) # Prints "(3.0, 5.0)"

b=vec2(2,4)

print(a*b) # Prints "(6.0, 20.0)"
print(a/2) # Prints "(1.5, 2.5)"
print(10-a) # Prints "(-7.0, -5.0)"
```
 