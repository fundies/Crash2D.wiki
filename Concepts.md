# Shape
An abstraction of a geometrical solid including points, lines, circles, and generic convex polygons.

# Convex vs. Concave
Convex shapes do not have intersecting edges. Concave shapes are not currently supported by Crash2D because of its use of the Separating Axis Theorem.

![Concave versus Convex Shapes](http://back2basic.phatcode.net/images/convex_poly.png)

# Minimum Translation Vector
When there is a collision between two shapes, this is the minimum distance that you would have to move one of the objects so that they are no longer colliding. This should intuitively make sense why it is 0 when there is no collision, because if there is no collision you shouldn't have to move either of the shapes for them to no longer collide.