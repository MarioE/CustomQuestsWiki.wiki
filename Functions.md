# Functions
The following are some available global functions.

* `Broadcast(message, color)`: Broadcasts the message in the given color.
* `Broadcast(message, r, g, b)`: Broadcasts the message in the given color.
* `ExecuteCommand(command)`: Executes the command as the server.
* `FindNpcByName(name)`: Finds and returns the first NPC with the specified `GivenOrTypeName`.
* `FindNpcByType(type)`: Finds and returns the first NPC with the specified type ID.
* `GetTile(x, y)`: Gets the tile located at the coordinates.
* `GetTileType(tile)`: Gets the type of a tile. This is required since NLua does not handle unsigned shorts, as they are not CLR-compliant.
* `PlaceChest(x, y, style)`: Places a chest at the coordinates. This should always succeed.
* `PutItemIntoChest(x, y, type, stack, prefix)`: Puts an item into the chest at the coordinates.
* `RandomInt(min, max)`: Gets a random integer within the range.
* `SetTileType(tile, type)`: Sets the type of a tile. This is required since NLua does not handle unsigned shorts, as they are not CLR-compliant.
* `SpawnCustomMob(name, x, y, radius = 10, amount = 1)`: Spawns the custom mob in the given area. Returns an array of the spawned NPCs.
* `SpawnMob(name, x, y, radius = 10, amount = 1)`: Spawns the mob in the given area. Returns an array of the spawned NPCs.

Check the `QuestFunctions.cs` file for more functions.

* `GetQuestState(state)`: Gets the quest state (a string).
* `SetQuestState(state)`: Sets the quest state (a string). This quest state will be saved if a player leaves and rejoins.

The following are available functions when importing `utils.lua`:
* `CountBlocks(x, y, x2, y2, id)`: Counts the blocks matching the ID in the area.
* `CountWalls(x, y, x2, y2, id)`: Counts the walls matching the ID in the area.
* `ForEachPlayer(callback)`: Applies the callback to each `TSPlayer` object in the team.
* `MatchesBlock(x, y, id)`: Determines whether the block at the coordinates matches the ID.
* `MatchesWall(x, y, id)`: Determines whether the block at the coordinates matches the ID.
* `QuickChatResponse(response, onlyLeader, callback)`: Shorthand for
```lua
local trigger = ChatResponse(party, response, onlyLeader)
trigger.Callback = callback
AddTrigger(trigger)
```
* `QuickCondition(condition, callback)`: Shorthand for
```lua
local trigger = Condition(condition)
trigger.Callback = callback
AddTrigger(trigger)
```
* `QuickDropItems(name, amount, callback)`: Shorthand for
```lua
local trigger = DropItems(party, name, amount)
trigger.Callback = callback
AddTrigger(trigger)
```
* `QuickGatherItems(name, amount, callback)`: Shorthand for
```lua
local trigger = GatherItems(party, name, amount)
trigger.Callback = callback
AddTrigger(trigger)
```
* `QuickInArea(x, y, x2, y2, isEveryone, callback)`: Shorthand for
```lua
local trigger = InArea(party, x, y, x2, y2, isEveryone)
trigger.Callback = callback
AddTrigger(trigger)
```
* `QuickKillNpcs(name, amount, callback)`: Shorthand for
```lua
local trigger = KillNpcs(party, name, amount)
trigger.Callback = callback
AddTrigger(trigger)
```
* `QuickWait(seconds, callback)`: Shorthand for
```lua
local trigger = Wait(TimeSpan.FromSeconds(seconds))
trigger.Callback = callback
AddTrigger(trigger)
```
* `SetBlock(x, y, id)`: Sets the block at the coordinates.
* `SetBlocks(x, y, x2, y2, id)`: Sets the blocks in the area.
* `SetWall(x, y, id)`: Sets the wall at the coordinates.
* `SetWalls(x, y, x2, y2, id)`: Sets the walls in the area.

## Examples

### Waiting until a tree is cut down
```lua
require "quests/utils"

QuickCondition(function()
    return CountBlocks(4200, 400, 4210, 450, 5) == 0
end, function()
    party:SendInfoMessage("You've cut down the trees!")
end)
```

### Placing and editing a chest
```lua
require "quests/utils"

local chest = PlaceChest(4200, 500, 2) -- Locked golden chest
chest.item[0].netID = 1553 -- SDMG
chest.item[0].stack = 1
chest.item[0].prefix = 83 -- Unreal
```
You can access the `item` field of a chest object to edit the chest items.

### Saving Quest State
```lua
require "quests/utils"

state = GetQuestState()
if state != "Checkpoint A" then
    QuickWait(5, function()
        party:SendInfoMessage("Waited 5 seconds. Reached checkpoint A")
        SetQuestState("Checkpoint A")
    end)
end

QuickWait(5, function()
    party:SendInfoMessage("Waited another 5 seconds.")
end)
```

Now, if a player quits the server after receiving checkpoint A and rejoins the server, `state` will be `Checkpoint A` and the first trigger is skipped.