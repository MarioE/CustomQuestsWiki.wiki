# CustomQuests

CustomQuests provides highly customizable Lua-based quests.

## Quests
Quests are located in the `quests` folder, with each quest having an entry in the `quests.json` file, as follows:
```
#!js
  {
    "Description": "This is an example description!",
    "FriendlyName": "Example",
    "MaxConcurrentParties": 100,
    "MaxPartySize": 1,
    "MinPartySize": 1,
    "Name": "example"
  }
```

The `Name` property is used for internal uses, but the `FriendlyName` property is always used when communicating with users. There must also be a corresponding `name.lua` file, which will be run when the quest is accepted by a user.

The party properties are fairly obvious.

## Writing your own Quests
Available to your Lua script is the global variable `party`, which is either the party that accepted the quest or the singular player that accepted the quest. See [here](https://bitbucket.org/MarioE27/customquests/wiki/Party) for more information.

There are also global functions; see [here](https://bitbucket.org/MarioE27/customquests/wiki/Functions) for more information. Included also is a `utils.lua` file, which you may use with `require "utils"`.

### Triggers
Triggers form the backbone of quests; they are conditions that, if met, will cause progress with an optional callback occurring when the condition is met. They may be added using `AddTrigger(trigger, prioritize = false)`. The prioritize parameter indicates whether to push the trigger to the front to be immediately dealt with or to the back to be handled after previous triggers.

For example,
```
#!lua
trigger = DropItems(party, "Dirt Block", 10)
trigger.Callback = function()
    party:SendMessage("You dropped dirt!", Color.Yellow)
end

AddTrigger(trigger)
```

will add a trigger that tests if the party collectively drops 10 dirt blocks, and if so, sends "You dropped dirt!" to everyone.

See [here](https://bitbucket.org/MarioE27/customquests/wiki/Triggers) for more information.

### Ending the Quest
To end the quest, use `Complete(isSuccess)`.

## Examples
Below are some examples.

### Specifying an arbitrary trigger
```
#!lua
function MakeTrigger()
    local trigger = Condition(function()
        return party.Leader.TPLayer.statLife < 100
    end
    trigger.Callback = function()
        party.Leader:SendInfoMessage("Leader, you're too weak! Have some health.")
        party.Leader:Heal(600)
        AddTrigger(MakeTrigger())
    end
end

AddTrigger(MakeTrigger())
```

### Specifying a time limit on a trigger
```
#!lua
triggerA1 = KillNpcs(party, "Green Slime", 10)
triggerA1.Callback = function()
   party:SendSuccessMessage("You succeeded! Leader, type accept to claim the reward.")
   AddTrigger(triggerA2)
end

triggerA2 = ChatResponse(party, "accept")
triggerA2.Callback = function()
   party:GiveItem("Gold Coin")
   Complete(true)
end

triggerB1 = Wait(TimeSpan.FromMinutes(1))
triggerB1.Callback = function()
   party:SendErrorMessage("You ran out of time!")
   Complete(false)
end

AddTrigger(Any(triggerA1, triggerB1))

party:SendInfoMessage("You have 1 minute to kill 10 green slimes.")
```