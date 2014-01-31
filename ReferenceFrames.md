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