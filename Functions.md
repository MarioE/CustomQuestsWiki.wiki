# Functions
The following are the available global functions.

* `Broadcast(message, color)`: Broadcasts the message in the given color.
* `Broadcast(message, r, g, b)`: Broadcasts the message in the given color.
* `ExecuteCommand(command)`: Executes the command as the server.
* `GetTile(x, y)`: Gets the tile located at the coordinates. The following are properties of the tile object:
    - `type`: The block ID.
    - `wall`: The wall ID.
* `RandomInt(min, max)`: Gets a random integer within the range.
* `SpawnCustomMob(name, x, y, radius = 10, amount = 1)`: Spawns the custom mob in the given area.
* `SpawnMob(name, x, y, radius = 10, amount = 1)`: Spawns the mob in the given area.

* `GetQuestState(state)`: Gets the quest state (a string).
* `RevokeQuest(name)`: Revokes the quest with the given name.
* `SetQuestState(state)`: Sets the quest state (a string). This quest state will be saved if a player leaves and rejoins.
* `UnlockQuest(name)`: Unlocks the quest with the given name.