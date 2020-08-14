Path planning is relatively simple in B&W, it does not use any modern techniques and seems to rely on pre-computed paths and is performed in 2D.

It is impossible to truly understand how path planning works without looking at the [[Villager State Machine]]. A move is done as a result of a state transition or a requirement for an action from a state.

The following illustration shows how path planning is done. The footpath (in green) goes from the storage pit to the worship site and has 3 segments (4 nodes).

![ezgif com-video-to-gif-cropped](https://user-images.githubusercontent.com/1013356/90240034-d1e93080-de28-11ea-98bf-6ae87b6b0f3b.gif)

The worship quota has been set to 100% so the two villagers have the `STATE_ARRIVES_AT_WORSHIP_SITE_FOR_WORSHIP` pushed as their final states.
The first villager (green-outlined triangle) is close enough to the second node of the footpath and starts to follow it with the `STATE_MOVE_ON_PATH` state as its top state.
The second villager (not outlined triangle) is too far from the footpath so it walks in a straight line towards the worship site entrance with `STATE_MOVE_TO_POS` state as its top state.

Once both villagers have reached the entrance (arrives at end of footpath or arrives at pos), The final state becomes the top state.

# Footpaths

Footpaths are pre-computed paths which are generated when buildings are constructed. These take into account height differential so they will create paths that do no climb steep angles.

They are not perfect and often generate longer paths than necessary. A villager walking on footpath will always take longer than a direct root unless the direct root has many obstacles.

Footpaths tend to link abodes to the storage pit and the storage pit to a worship site. Storage pits far from the citadel do not create footpaths. Sometimes footpaths are created linking piles within the storage pit and the storage pit itself.

Interrupting a footpath with an obstacle, such as placing a stone on the path, will generate other footpaths. These footpaths are cleaned-up when the obstacle is removed, though some still remain. Note that placing a stone turns it into an artifact and footpaths are also generated to go to them

Footpaths generated during play connect more buildings to the storage pit than building generated through the map file such as custom skirmish maps. It is unclear if footpaths can be created via scripts.

## Construction

TODO: explain how a footpath is constructed

# Villagers

Villagers will walk up steep angles if there is no available footpath.

## With footpath

Villagers moving on a footpath will have `STATE_MOVE_ON_PATH` as their top state and the action they want to perform once there as the final action.

Once the villager reaches a node of the footpath, it will continue to the next one (maintaining the forwards or backwards traversal).

Villagers can begin walking on a footpath at any node either forwards or backwards. It is unclear if they can exit at a node other than the first or last: 

![image](https://user-images.githubusercontent.com/1013356/90237216-39e94800-de24-11ea-9b6d-4cf6e42c3c73.png)

When walking on a badly made footpath, the villager can walk though solid objects such as buildings. It is unclear if the same is true about mobile obstacles such as rocks.

![image](https://user-images.githubusercontent.com/1013356/90244315-cdc11100-de30-11ea-921e-8ff83dd2f02e.png)

It seems that villagers walking on footpaths do not know their final destination and if they cannot exit at any other node than an end node, this would support this. Villagers will exit at one end of the footpath and check their state machine final state or previous state to either issue another move without a footpath or they will perform the action they have assigned.

## Without footpath

Villagers moving without a footpath will have `STATE_MOVE_TO_POS` as their top state and the action they want to perform once there as the final action.

If there is no close footpath to the start or the destination, the villagers default to moving directly to a position. They will take the shortest path to the position ignoring altitude, walking in a straight line to their goal.

They will climb vertical terrain and cross shallow water:

![upcliff](https://user-images.githubusercontent.com/1013356/90241301-11188100-de2b-11ea-9af3-90c6427e9677.gif)

There seem to be a possible bug with the speed at which villagers walk without footpaths. Ignoring the longer paths that are taken with footpaths, the villagers walking without footpaths seem to walk much faster and even when the game speed is slowed down.

## Wall Hugging

If the villager encounters an obstacle such as deep water, rocks, fire or buildings, they will circle around the obstacle.
The shortest path around an object is not computed so villagers might take the long way around an obstacle.

The manner in which they do this is not yet fully explored.

# Creature

Unlike villagers, creatures cannot walk up vertical surfaces. Their path finding is different than typical wall hugging.

![creature_walk_around](https://user-images.githubusercontent.com/1013356/90241905-483b6200-de2c-11ea-9443-cdf45bb29c53.gif)

It is unclear if creatures take footpaths or not.

# Animals

## Land

## Air

## Water