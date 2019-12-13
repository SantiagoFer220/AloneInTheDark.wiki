How does the Monster work?

Going through various iterations, the AI system now works through the unique Nav Mesh mechanics that Unity provides. So from the start, the monster uses a mesh of the entire map to decide where it can walk, the "floor" so to speak. This allows it to walk wherever it likes on the map regardless of of the objects. Next, to make it recognize walls and obstacles within this "floor" mesh, each obstacle needs to have a NavMesh Obstacle component in order for Unity to tell the monster that it should avoid it, which makes a pretty cohesive map for the monster to explore in.

Next, I'm going to explain the various stages of behaviors the monster goes through over the course of the game, and what the player is doing.
Within the MonsterChase code, I've implemented 2 main stages of "Patrolling" and "Chasing". Patrolling happens when the monster is far from the player, and when they are far from on another the monster will head towards the nearest waypoints on the map, which are empty game objects that have locations for the monster to go to. Chasing is the monster going after the player when they get to close, which in the code is just the function updating periodically to have the most updated player location to go to.

