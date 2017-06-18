# Triggers
The following are the available triggers:

* `All(triggers...)`: Satisfied when all of the specified triggers are satisfied.
* `Any(triggers...)`: Satisfied when any of the specified triggers is satisfied.
* `ChatResponse(party, response)`: Satisfied when the party leader types in chat the response.
* `Condition(condition: () -> boolean)`: Satisfied when the condition evaluates to `true`.
* `DropItems(party, itemName = nil, amount = 1)`: Satisfied when the party collectively drops the specified amount of an item with the given item name. If a surplus is dropped, then the surplus will be returned.
* `GatherItems(party, itemName = nil, amount = 1)`: Satsified when the party collectively gathers the specified amount of an item with the given item name. Cheating attempts are detected and ignored.
* `InArea(player, x, y, x2, y2, isEveryone)`: Satisfied when the party (everyone, or at least one person) is within the specified area.
* `KillNpcs(player, npcName = nil, amount = 1)`: Satisfied when the party collectively kills the specified amount of an NPC with the given NPC name.
* `Wait(delay)`: Satisfied after a delay has occurred.

In the `utils.lua` script provided, there are "quick" versions of all of these except `All` and `Any`. They take an extra callback argument at the end, but are immediately added to the trigger list when called.

## DropItems or QuickItems: `itemName` being `nil`
Use `nil` if you want all item drops or gathers to be counted. Useful for tricking players into dropping a specific item when really anything works.

## InArea: `isEveryone`
Use `true` if you want all of the party to be in the area, or `false` if at least one person has to be in the area. For example, the first use case could be having everyone in the area for a boss to spawn, or the second use case would be to spring any sort of trap is someone goes in that area.

## KillNpcs: `npcName` being `nil`
Use `nil` if you want all NPC kills to be counted. This is useful for simulating escort missions.