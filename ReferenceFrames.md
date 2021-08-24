We use several distinct frames of reference when thinking and talking about locations.

# Camera Frame

![Camera Frame](camera-frustum.gif)

The camera frame is the two dimensional matrix of pixels returned by the camera each think frame.

Note that the image provided by the camera is actually upside down, with `(0,0)` in the bottom-right corner of the image you see in [Round Table](RoundTable). You can see the coordinate system by moving your mouse over the camera module, where the image has been rotated a half turn to appear in the expected orientation.

# Agent Frame

![Agent Frame](agent-frame.png)

The agent's frame is relative to the torso of the agent. The origin is located directly below the midpoint of the torso on the ground plane. The Z-axis in the agent frame is perpendicular to the ground plane.

Objects observed in the camera frame may have their position in the agent frame determined by inverse projection of a three-dimensional ray from the camera through that pixel's midpoint in the camera image, and solving for the intersection with the ground plane, where z=0.

# World Frame

The world frame provides a way of identifying each point on the field in a consistent, fixed and shared way for all observers.

![World Frame](world-frame.png)

The origin is in the centre of the field. The positive x-axis points towards the opponent's goal (the direction of attack), irrespective of the side our team is playing on. At half-time when we change ends, the world frame rotates 180 degrees.

The agent's position in the world frame can be modelled using three parameters: `x`, `y` and `theta`. Given that the z-plane of the agent's frame is colinear with the z-plane of the world frame (that is, it can only translate in x/y and rotate around z), the mapping between agent and world frame can be specified with only these three parameters.

When `x==y==theta==0`, the agent is standing on the centre of the field, facing along the positive y-axis ('up' in the image above.) In this configuration the origins and axes of both systems are aligned, such that the transformation between them is the identity matrix.

As `theta` increases, the agent rotates clockwise.

# Transformations

Transforming coordinates from one reference frame to another is one of the most common operations for the robots, e.g. when determining a position in agent frame based on pixels coordinates in the camera frame, a position relative to a foot based on a position in agent frame, or a position in world frame based on an observation in agent frame.

There are 2 ways to interpret a transformation from one set of coordinates to another: *active* and *passive*. An active transformation actually changes the position of a point/object in a fixed reference frame, e.g. transformation of the ball's position in the world frame over time. A passive transformation keeps the objects position fixed, but changes the reference frame in which this position is measured. Which view to use to reason with depends on the problem, but it is useful to see that the two can be interchanged: for instance, a translation of the ball in the world frame (*active*) is equivalent to an inverted translation of the world frame in the 'ball frame', which is always centered on the ball. This is important to keep in mind for naming conventions and ordering a series of transformations, as described below (to be written).

Transformations are modeled by and applied using *transformation matrices*. Such a matrix has the form (for transformations in 3 dimensions):

    | m1,1 m1,2 m1,3 m1,4 |
    | m2,1 m2,2 m2,3 m2,4 |
    | m3,1 m3,2 m3,3 m3,4 |
    | m4,1 m4,2 m4,3 m4,4 |

Such a matrix represents any combination of possible linear transforms: rotation, translation, scaling and skewing. In practice we usually only perform the first two, the combination of which forms the set of *affine transformations*. In this case, the upper left 3x3 block of the matrix represents a rotation, and the first 3 elements of the last column represent a translation; the last row is always `| 0 0 0 1 |`.

Given a 3D vector `p`, a transformation is applied by multiplying the transformation matrix with this vector, *to which a 4th element with value 1 is added*.

Assume we have two reference frames, `A` and `B`, we can construct a transformation matrix `T^A_B`, which is read as the 'transformation of `B` with respect to `A`, as follows:

* Take the normalized directions of the 3 axes of `B` in reference frame `A` (i.e. three 3 orthogonal 3 dimensional vectors of length 1), and insert them as the columns of the 3x3 rotation block.
* Take the position of the origin of `B` in reference frame `A`, and insert it as the first 3 elements of the last column, i.e. the translation part.
* Fill the last row with `0 0 0 1`

Now, the actual transformation that this matrix performs when applied by multiplication as given above, is the transformation of a point in frame `B` to a point in frame 'A'.

So: to find the coordinates in frame `A` of a point given in frame `B`, we multiple a matrix that describes frame `B` with respect to frame `A`.

Example 1: let the robot be placed at some position `p = | x y 0 |^T` in the world frame. If with this we build a matrix (ignoring rotation, represented by 3x3 identity matrix for the rotation block):

        | 1 0 0 x |
        | 0 1 0 y |
    T = | 0 0 1 0 |
        | 0 0 0 1 |

this matrix can be seen describing the *agent frame* (fixed to the center of the agent) with respect to the *world frame*. Therefor, the transformation that is performed by multiplying with this matrix, is to find coordinates in the *world frame* given a position in the *agent frame*: if `p` is a point relative to the agent, `T * p'` gives the coordinates of that point relative to the origin of the world (where `p' = |x y 0 1 |^T`.

## Code conventions

For all transformations we use the `[http://eigen.tuxfamily.org/dox/group__Geometry__Module.html](Eigen Geometry)` module, which makes it easy to build transformations without handcrafting the matrices as described above. Most notably the `Eigen::Affine3d` class is used to hold 3D (the `d` in `Affine3d` stands for `double`, the type of its elements, not 'dimensional') affine transformations. To prevent confusion, the name of an object of this type should always follow the following convention: 

```c++
Affine3d barFooTr;
```

where `foo` and `bar` are the names of two reference frames, such that the transform describes frame `foo` with respect to frame `bar`. So, such a name can be read from right to left, as 'frame `foo` w.r.t frame `bar`', or equivalently 'transform points in frame `foo` to coordinates in frame `bar`'. For instance, in the following:

```c++
Vector3d point1;
Affine3d worldAgentTr;
Vector3d point2 = worldAgentTr * point1;
```

`point1` should be w.r.t the agent frame, and `point2` is then measured in the world frame. The right-to-left convention is chosen to match the right-to-left ordering of chained transformations:

```c++
Vector3d pa;
Affine3d BATr, CAtr;
// Transform point in frame A first to point in frame B, and finally in frame C
Vector3d pc = CBTr * BATr * pa;
```
