# Commands
These are the following available commands.

## /p
Sends a chat message to everyone in your party (permission: `customquests.party`).

## /party
Manages parties (permission: `customquests.party`).

### /party form <name>
Forms a party with that name. You can't form a party if you're already in a party.

### /party invite <player>
Invites the player with that name into your party. You can't invite people if you're not the leader or if you're questing.

### /party kick <player>
Kicks the player with that name from your party. You can't kick people if you're not the leader.

### /party leave
Leaves your party. If you are the leader, then the party is disbanded and the quest is aborted.

## /quest
Manages quests (permission: `customquests.quest` or `customquests.quest.admin`).

### /quest abort
Aborts your current quest. You can't abort a quest if you're in a party and not the leader.

### /quest accept <name>
Accepts the quest with that name. You can't accept a quest when you're already questing, or if you're in a party and not the leader.

### /quest list [page]
Lists quests available to you and completed quests.

### /quest revoke [player] <name>
Admin command. Revokes the quest from the player, or yourself if player is not specified.

### /quest unlock [player] <name>
Admin command. Unlocks the quest for the player, or yourself if player is not specified.