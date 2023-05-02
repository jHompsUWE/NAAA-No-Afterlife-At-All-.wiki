# World Manager

## Overview

### What is the world manager?
The world manager is derived from the Manager class.

The world manager is used to initially create the world and generate the rocks and rivers used during gameplay.

After generation, the world manager continuously updates the tiles in the world. This includes the updates for buildings, vibes and connections.

The world manager has several functions which are used to update elements of the world during gameplay.

## Functions

![World Manager Public](https://github.com/jHompsUWE/NAAA-No-Afterlife-At-All-/wiki/Assets/world_manager_public.png)

*This image shows all the public members of the world manager class.*

![](https://i.imgur.com/CceSGAo.jpg)

There are several Enums used within the world manager. These include ZoneTypes, PlaneTypes and TileTypes. They are to keep track of the status of each tile so it's known what zone it is, what plane it's on or what type of tile it is - zone, road, rock, etc.
