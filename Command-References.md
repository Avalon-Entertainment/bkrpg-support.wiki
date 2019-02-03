# Command References for Alethea
The Prefixes for Alethea are `a!`, `A!` and `##`.


## Profile Commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
`start` | Creates a character, if you haven't got one already. | _None_ | DMs and Server
`rename <Name ...>` | Renames your character and sets the nickname as the character in the Server. | _None_ | Server
`info` | Have your character page DM'd to you | _None_ | Server and DMs
`show` | Show your character page | _None_ | All Camp channels
`increase-stat <Stat code> [Amount of points]` | Increases a Stat on your character. `[Amount of points]`'s default value is 5. | `incStat`, `+s` | DMs and Server
`leaderboard` | Displays the Level leaderboard | `lb` | DMs and Server


## Inventory commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
`inventory [Item Position]` | If no `[Item Position]` has been provided, then all of your items your character currently carries will be sent. A detailed description of the item will be sent if `[Item Position]` has been provided. | `i` | Server and DMs
`equip <Item Position>` | Equips the Item in `<Item Position>`. | `e` | Server and DMs
`unequip <Item Position>` | Unequips thw Item in `<Item Position>` | `ue` | Server and DMs
`use <Item Position>` | Uses the item in `<Item Position>`. Can be used during combats. | `u` | Server and DMs
`drop <Item Position>` | Discards an item (the entire stack) from your Character's Inventory. | `d` | Server and DMs
`sort` | Sorts your inventory by category | _None_ | Server and DMs


## Talent commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
`show-talents` | Displays a list of talents available to you | `st` | Server and DMs
`show-talents-dm` | Displays a list of talents available to your DMs | `stp` | Server and DMs
`talent <Talent Name ...>` | Selects the talent. Make sure you select a new skill. | `tal` | Server and DMs


## Ability commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
`abilities` | Displays a list of abilities available to you | `ab` | Camp Channels
`abilities-dm` | Displays a list of abilities available to your DMs | `abp` | Server and DMs
`select-ability <Ability position>` | Selects the ability to use | `selab` | Server and DMs


## Quest Commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
`quests [Quest position]` | Shows quests available, if `[Quest position]` has not been provided. Otherwise a detailed description of the quest will be sent. | `q` | Camp Channels
`take-quest <Quest position>` | Accepts a quest | `tq` | Camp Channels
`my-quests [Quest position]` | Shows your active quests, if `[Quest position]` has not been provided. Otherwise a detailed description of the quest will be sent. | `mq` | Camp Channels
`turn-in <Quest position>` | Turns in a quest. | _None_ | Camp Channels
`drop-quest <Quest Position>` | Drops a quest. | dq | Camp Channels


## Shop commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
`shop` | Shows all items in stock that can be bought. | _None_ | Camp channels
`buy <Item position>` | Buy an item from the `shop` | _None_ | Camp channels 
`guilder-shop` | Displays the Guilder Shop | gs | Camp channels


## Battle commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
`attack [Ability position]` | Attacks an enemy. If no `[Ability position]` has been provided, then your currently selected ability will be used to attack. | `a` | Combat channels
`flee` | Flees from an encounter | `f` | Combat channels
`hp` | Shows your character's current HP and MP | _None_ | Server and DMs
`heal` | Heals your character | _None_ | Outside of combat in Camp-channels.

## Other commands
Command | Description | Aliases | Works in...
------  | ----------- | ------- | -----------
news | Gives you the "News" role | _None_ | Camp channels

_All required fields are wrapped with `<>` quotes._
_Optional fields are wrapped with `[]` quotes._
_All fields with ` ...` at the end can have spaces in them without wrapping it with quotes._