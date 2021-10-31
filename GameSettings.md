The `GameSettings` class contains all settings needed to start a game. It mostly holds just data and is therefore very simple.

# Properties

* `map: int` - Alias for `GameSettings.map_id`
* `civs: list[int]` - Alias for `GameSettings.civilisations`

# Fields

* `names: list[str]` - A list of strings containing all names for the AI's that need to participate.
* `civilisations: list[int]` - A list of integers containing the ID's of the civs that AIs will play. 
* `map_id: int` - The map ID.
* `map_size: int` - The size of the map.
* `difficulty: int` - The difficulty of the game.