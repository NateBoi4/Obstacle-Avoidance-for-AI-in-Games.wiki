# Obstacle Avoidance
The general idea behind obstacle avoidance is to allow in-game units/characters to navigate around the map and not crash into everything on their way to reaching their destination. 

"The collision avoidance behavior assumes that targets are spherical. It is interested in avoiding
getting too close to the center point of the target.
This can also be applied to any obstacle in the game that is easily represented by a bounding
sphere. Crates, barrels, and small objects can be avoided simply this way.
More complex obstacles cannot be easily represented in this way. The bounding sphere of a
large object, such as a staircase, can fill a room. We certainly don’t want characters sticking to the
outside of the room just to avoid a staircase in the corner. By far the most common obstacles in
the game, walls, cannot be simply represented by bounding spheres at all.
The obstacle and wall avoidance behavior uses a different approach to avoiding collisions. The
moving character casts one or more rays out in the direction of its motion. If these rays collide
with an obstacle, then a target is created that will avoid the collision, and the character does a
basic seek on this target. Typically, the rays are not infinite. They extend a short distance ahead of
the character (usually a distance corresponding to a few seconds of movement)."

_An excerpt on Obstacle Avoidance Steering Algorithms from Miller Text_

