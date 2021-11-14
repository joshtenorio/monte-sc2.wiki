# Important Classes
- BuildingManager: Responsible for making sure structures get built
- BuildingPlacer: Responsible for finding suitable locations for structures
- CombatCommander (WIP): Army decision making
- InformationManager: Looks at the current state of the game to make changes in decision making, e.g. building turrets or adjusting army composition
- Mapper*: Finds expansion locations and ramps
- ProductionManager: Builds units, structures and researches upgrades according to either a build order or the macro cycle
- ScoutManager: Responsible for scouting the map
- WorkerManager*: Primarily responsible for distributing workers and keeping track of their tasks

Starred (*) classes are global and can be accessed anywhere in the code