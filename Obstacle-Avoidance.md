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

_An excerpt on Obstacle Avoidance Steering Algorithms from Ian Millington's Artificial Intelligence for Games_

The collision avoidance discussed at the beginning of the paragraph refers to a previous steering behavior explained by Millington, which makes use of the assumption that most objects in a game can be represented as spheres. Obstacle avoidance is different from collision avoidance as it does not make this assumption and thus must be able to deal with objects not easily maneuvered around. In place of keeping objects out of their assumed radii, obstacle avoidance makes use of the ray casting technique. As described in the text, one or multiple rays are shot out a set distance from the navigating character's position. The idea of using a set length rather than shooting out an infinite ray is that we are not concerning ourselves with obstacles that are not impeding our immediate path. These rays are checking for possible collisions and if they find one, they set a new, temporary target for the character to seek that allows them to avoid collision. Once the obstacle is successfully avoided, the character can resume seeking out their initial target. The temporary target that is being set might differ depending on what type of obstacle is being avoided, but for a simple wall it would be a good idea to take the normal vector from the point of collision and set that as our temporary target. By seeking out the normal of the point of collision, the agent should end up being perpendicular to the wall that it was about to collide with.



