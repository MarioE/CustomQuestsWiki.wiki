# Triggers
The following are the available triggers:

* `All(triggers...)`: Satisfied when all of the specified triggers are satisfied.
* `Any(triggers...)`: Satisfied when any of the specified triggers is satisfied.
* `ChatResponse(party, response)`: Satisfied when the party leader types in chat the response.
* `Condition(condition: () -> boolean)`: Satisfied when the condition evaluates to `true`.
* `DropItems(party, itemName = nil, amount = 1)`: Satisfied when the party collectively drops the specified amount of an item with the given item name. If a surplus is dropped, then the surplus will be returned.
* `InArea(player, x, y, x2, y2, isEveryone)`: Satisfied when the party (everyone, or at least one person) is within the specified area.
* `KillNpcs(player, npcName = nil, amount = 1)`: Satisfied when the party collectively kills the specified amount of an NPC with the given NPC name.
* `Wait(delay)`: Satisfied after a delay has occurred.

In the `utils.lua` script provided, there are "quick" versions of all of these except `All` and `Any`. They take an extra callback argument at the end, but are immediately added to the trigger list when called.