# opengl-sphere 
## (my first ever rendering project long long ago)
![alt text](https://github.com/inzhefop/OpenGL-SDL-2D_Sphere/blob/main/sample.png?raw=true) </br>  </br> 

A small project that uses shaders to make a flat circle look like a 3D sphere. The circle is built from polygons generated in the program, and their number is stored in the `count` variable.

## Requirements

- SDL2
- GLEW
- OpenGL
- cglm

## Building (Windows)

```
.\build.bat
```

## Controls

| Key | Action                          |
|-----|---------------------------------|
| `+` | Increase the number of polygons |
| `-` | Decrease the number of polygons |

## How it works

### Building the circle

Each polygon covers an angle β of the circle:

```
β = 2π / count
```

The program starts at an angle of 0 and adds β at each step until it reaches 2π. The more polygons there are, the smaller β becomes and the smoother the circle looks.

The points on the circle follow from the circle equation. For a point at angle θ:

```
x = r · cos(θ)
y =  √(r² - x²)    (upper half)
y = -√(r² - x²)    (lower half)
```

### Why x = r · cos(θ)

The radius to a point (x, y) is the hypotenuse of a right triangle whose adjacent side is x. By the definition of the cosine:

```
cos(θ) = adjacent / hypotenuse = x / r
```

For a unit circle (r = 1), this is simply `cos(θ) = x`.

### The 3D lighting effect

The lighting is calculated in the fragment shader:

1. **Reconstruct the depth.** Each point of the flat circle is mapped onto a sphere. Solving the sphere equation `x² + y² + z² = r²` for z gives:

   ```
   z = √(r² - x² - y²)
   ```

2. **Get the normal vector.** The vector from the center of the sphere to the point (x, y, z) is the surface normal.

3. **Compare it with the light.** The angle between the normal and the light direction (passed in as a uniform) is converted to a brightness between 0 and 1.

4. **Increase the realism.** The brightness is raised to the power of 4 (or 3) and used for the red, green and blue channels.
