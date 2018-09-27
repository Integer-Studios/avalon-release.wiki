# Avalon Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2018-9-27
### Added
- Unit System
- Explorer Unit
- Settler Unit
- Trader Unit
- Swordsman Unit
- Worker Unit
- Chat
- Shops
- Chunk Claiming
- Biomes
- Forest Biome
- Prairie Biome
- Desert Biome
- Camp with any Unit to eat / collect food
- Visit your towns with your units for them to eat and sleep
- Berries
- Town Founding UI
- Can now Name Towns
- Fog of War based on proximity to your groups
- Placement Tooltips
- Dan the Helpman (basic tutorial)
- Carts
- Ability to move groups using WASD
- Building Feedback
- New trees! 
- New rocks!
- Villager Happiness (Controls Repopulation)
- Chunk based resource bonuses 
- Certain Units have different speeds
- Roads speed units / villagers up
- Music
- Ambient Noise
- Various Villager Noises (such as chopping)
- World Date
- Town / Unit Nametags
- Auto Face Buildings toward Roads
- Coal Deposits
- Salt Deposits
- Luxury Item System (+Happiness)
- [EVEN MORE]

### Changed
- Start as a Settler now
- Not all items take up 1 square unit
- Can only build certain buildings based on group mode
- Workers now have jobs that they do all day 
- For construction or user based commands, workers will forgo their jobs and prioritize that
- Fog is now Dynamic based on time of day and height of player
- Player objects are now persistent
- Villagers now sleep at night
- Repopulation is based on town happiness
- Roads must be placed adjacent to roads
- Villagers now randomly sway their paths to avoid being on top of each other
- All production buildings now have an amount they produce per day
- Better ability to interpret nearest group 
- [So Many Other Things]

### Fixed
- General Game Balance
- Villagers being very inefficient 
- Villager hunger being annoying
- Resource Scarcity
- World Loading Efficiency
- [So Many Other Things]

## [0.2.1] - 2018-07-11
### Added
- Day/Night in Login Screen
- Building Lights (houses only)
- Foresters can replant trees

### Changed
- Repopulation is random and takes longer
- Inventories aren't directly visualized but instead use percentages
- Much larger inventories
- Borders are now lines
- Item piles can now be used for tasks 

### Fixed
- Villagers holding items display in inventory
- You can no longer infinitely place buildings when out of resources
- Pseudo (baked) pieces not respawning on time out

## [0.2.0] - 2018-07-01 
### Added
- Low Poly (smooth) terrain
- LOD Stepper Scheme
- Model LOD's
- Day/Night Cycle

### Changed
- New Roads
- Trees and Rocks are baked into terrain, much faster for loading
- _Much_ higher render distance
- Villagers Snap to Terrain
- FPS Controller angles
- Buildings snap to highest point on tile

## [0.1.0] - 2018-06-27
### Added
- Wants Editor for Stockpiles
- Remove Building Button
- Button to Change Number of Workers at a forester or quarry
- Villager Death (from starvation)
- New Item! Corpse.
- Hunger Notifications for Villagers

### Changed
- Significant Balancing Changes
- Improved Item Management 
- You now respawn at your town when logging back in

### Fixed
- Villagers Break Eventually
- Infinite Item March
- Farms no longer break at random

## [0.0.2] - 2018-06-19
### Added
- Stockpile Building
- Granary / Silo Building
- On Disconnect Screen 
- ESC Menu

### Changed
- Changed Construction Requirements for several buildings
- Forester's range to find trees is increased
- Foresters now only allow 2 workers at a time (from 4)
- Buildings must be placed facing a road with some exceptions (town center, farm, granary, stockpile, roads)
- Roads take wood to build instead of stone
- When you tell the villagers to chop a tree they will do it first now instead of waiting to finish everything else
- Added information to building descriptions
- Nerfed quarry production


### Fixed
- Foresters no longer break
- When villagers are idle and wandering around, they will now immediately stop to do any task queued
- Chop Command now chops all trees on the tile
- Farm tiles can be walked on now
- UI elements such as inspect are now more intuitive (or should be)
- Fixed a bug where tasks to build things where the items could not be found would bog down the queue
- Dramatically reduced lag from movement
- Loading no longer reuses phrases
- Inspector UI blocked people from interacting
- Fixed town center ghost

## [0.0.1] - 2018-06-13
### Added
- Core base city building mechanics
- Foresters
- Quarrys
- Villagers
- Town Centers
- Roads
- Houses
- World
- Farm