# CustomQuests

CustomQuests provides highly customizable Lua-based quests.

## Quests
Quests are located in the `quests` folder, with each quest having an entry in the `quests.json` file, as follows:
```js
  {
    "Description": "This is an example description!",
    "FriendlyName": "Example",
    "MaxConcurrentParties": 100,
    "MaxPartySize": 1,
    "MaxRepeats": 0,
    "MinPartySize": 1,
    "Name": "example",
    "RequiredRegionName": null
  }
```

The `Name` property is used for internal uses, but the `FriendlyName` property is always used when communicating with users. There must also be a corresponding `name.lua` file, which will be run when the quest is accepted by a user.

The `MaxRepeats` property indicates the maximum number of times this quest can be repeated. If it is negative, then it may always be repeated. The party properties are fairly obvious. The `RequiredRegionName` property indicates what region a user has to be in to see the quest and accept the quest. If `null`, then no region is required.

## Writing your own Quests
Available to your Lua script is the global variable `party`, which is either the party that accepted the quest or the singular player that accepted the quest. See [here](https://github.com/MarioE/CustomQuestsWiki/wiki/Parties) for more information.

Imported are all Terraria types, meaning you can use functions in `WorldGen` and `Wiring` for instance, provided that they use CLR-compliant types. All System types are also imported, meaning you can use basic types such as `TimeSpan`.

There are also global functions; see [here](https://github.com/MarioE/CustomQuestsWiki/wiki/Functions) for more information. Included also is a `utils.lua` file, which you may use with `require "utils"`.

Set the global variable `OnAbort` to a function in order to have that function run when the quest is aborted. Useful for removing items from players.

### Triggers
Triggers form the backbone of quests; they are conditions that, if met, will cause progress with an optional callback occurring when the condition is met. They may be added using `AddTrigger(trigger, prioritize = false)`. The prioritize parameter indicates whether to push the trigger to the front to be immediately dealt with or to the back to be handled after previous triggers. You can also pop a trigger with `PopTrigger()`. It will return `nil` if there are no triggers to pop.

For example,
```lua
trigger = DropItems(party, "Dirt Block", 10)
trigger.Callback = function()
    party:SendMessage("You dropped dirt!", Color.Yellow)
end

AddTrigger(trigger)
```

will add a trigger that tests if the party collectively drops 10 dirt blocks, and if so, sends "You dropped dirt!" to everyone.

See [here](https://github.com/MarioE/CustomQuestsWiki/wiki/Triggers) for more information.

### Ending the Quest
To end the quest, use `Complete(isSuccess)`.

## Examples
Below are some examples.

### Specifying an arbitrary trigger
```lua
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
```lua
triggerA1 = KillNpcs(party, "Green Slime", 10)
triggerA1.Callback = function()
    party:SendSuccessMessage("You succeeded! Leader, type accept to claim the reward.")
    QuickChatResponse("accept", function()
        party:GiveItem("Gold Coin")
        Complete(true)
    end)
end

triggerB1 = Wait(TimeSpan.FromMinutes(1))
triggerB1.Callback = function()
    party:SendErrorMessage("You ran out of time!")
    Complete(false)
end

AddTrigger(Any(triggerA1, triggerB1))

party:SendInfoMessage("You have 1 minute to kill 10 green slimes.")
```

## Example 1
```lua
require "quests/utils"

t1 = ChatResponse(party, "heads", true)
t1.Callback = function()
    party:SendMessage("Very well; heads it is.", Color.Magenta)
    QuickWait(1, function()
        party:SendMessage("I ask that you kill 5 green slimes for me, please.", Color.Magenta)
        SpawnMob("Green Slime", 4284, 492, 20, 10)
    end)
    QuickKillNpcs("Green Slime", 5, function()
        party:SendMessage("Nice job! Here are your rewards.", Color.Magenta)
    end)
    QuickWait(1, function()
        party:GiveItem("S.D.M.G.", 1, 82)
        party:GiveItem("Luminite Bullet", 999)
        Complete(true)
    end)
end

t2 = ChatResponse(party, "tails", true)
t2.Callback = function()
    party:SendMessage("Very well; tails it is. Please give me a dirt block.", Color.Magenta)
    QuickDropItems("Dirt Block", 1, function()
        party:SendMessage("Thank you for you generosity. This will not go unnoticed.", Color.Magenta)
        Complete(true)
    end)
end

AddTrigger(Any(t1, t2))

party:SendMessage("Leader, flip a coin and tell me whether it was heads or tails.", Color.Magenta)
party:Teleport(4284, 492)
```

## Example 2
```lua
require "quests/utils"

QuickChatResponse("man", false, function()
    party:SendMessage("How did you know!?", Color.Magenta)
end)
QuickWait(1, function()
    SetBlocks(4284, 492, 4285, 494, "lava")
    party:SendTileSquare(4284, 492, 5)
    party:SendMessage("Take that for your insolence!", Color.Magenta)
end)
QuickWait(1, function()
    SetBlocks(4284, 492, 4285, 494, "air")
    party:SendTileSquare(4284, 492, 5)
    party:Heal(600)
    party:SendMessage("Hope you didn't mind the lava bath. Get out now.", Color.Magenta)
    Complete(true)
end)

party:SendMessage("What has four legs in the morning, two legs at noon, and three legs in the evening?", Color.Magenta)
party:Teleport(4284, 492)
```

## Example 3
```lua
require "quests/utils"

party:SendMessage("Hello. Go to the right island, and a chest shall spawn.", Color.Magenta)
party:Teleport(4284, 492)

QuickInArea(4295, 489, 4303, 492, true, function()
    local chest = PlaceChest(4302, 494, 2)
    party:SendTileSquare(4302, 494, 3)
    chest.item[0].netID = 1553
    chest.item[0].stack = 1
end)
QuickWait(5, function()
    party:SendMessage("The key can be found from these zombies.", Color.Magenta)
    SpawnMob("Zombie", 4302, 494, 10, 5)
end)
QuickKillNpcs("Zombie", 5, function()
    party:GiveItem("Golden Key")
    party:SendMessage("Here is your key. Now retrieve the item!", Color.Magenta)
end)
QuickDropItems("S.D.M.G.", 1, function()
    party:SendMessage("Thank you for returning the item.", Color.Magenta)
    Complete(true)
end)
```

## Example 4
```lua
require "quests/utils"

party:SendMessage("Hello. Keep the guide alive, please. Now kill 5 blue slimes.", Color.Magenta)
party:Teleport(4284, 492)
guide = FindNpcByType(22)

QuickKillNpcs("Blue Slime", 5, function()
    party:SendInfoMessage("Successfully killed 5 blue slimes.")
    party:SendMessage("Now drop 1 gel.", Color.Magenta)
end)
QuickDropItems("Gel", 1, function()
    party:SendInfoMessage("Successfully dropped 1 gel.")
end)

-- BELOW MAINTAINS THE ESCORT TRIGGER

escort = Condition(function()
    return guide.life < 0
end)
escort.Callback = function()
    party:SendWarningMessage("The guide has died.")
    Complete(false)
end

trigger = PopTrigger()
triggers = {}
i = 1
while trigger ~= nil do
    triggers[i] = trigger
    trigger = PopTrigger()
    i = i + 1
end
for j = 1, i do
    Console.WriteLine(triggers[i])
    AddTrigger(Any(escort, triggers[i]))
end
```