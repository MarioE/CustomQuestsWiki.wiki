# Party
A party consists of multiple players in a specifically formed party or an ad hoc single-player party. You can access the following functions of a party:

* `Buff(buffType, seconds)`: Gives the specified buff type to everyone in the party.
* `Damage(damage)`: Damages everyone in the party.
* `GiveItem(name, stackSize = 1, prefix = 0)`: Gives the specified item to everyone in the party.
* `Heal(health)`: Heals everyone in the party.
* `RemoveItems(name, stackSize = 1, prefix = 0)`: Removes the specified item from everyone in the party. Requires SSC.
* `RevokeQuest(name)`: Revokes the quest for everyone in the party.
* `SendData(packetType, text = "", number = 0, number2 = 0, number3 = 0, number4 = 0, number5 = 0)`: Sends a packet to everyone in the party.
* `SendErrorMessage(message)`: Sends an error message to everyone in the party.
* `SendInfoMessage(message)`: Sends an informational message to everyone in the party.
* `SendMessage(message, color)`: Sends a message to everyone in the party.
* `SendMessage(message, r, g, b)`: Sends a message to everyone in the party.
* `SendStatus(status)`: Sends the status to everyone in the party.
* `SendSuccessMessage(message)`: Sends a success message to everyone in the party.
* `SendTileSquare(x, y, radius = 1)`: Sends the tile square to the party. **This is required if you modify tiles!**
* `SendWarningMessage(message)`: Sends a warning message to everyone in the party.
* `Teleport(x, y)`: Teleports everyone in the party.
* `UnlockQuest(name)`: Unlocks the quest for everyone in the party.

To obtain the party count, use `party.Count`. To obtain the party leader, use `party.Leader`.