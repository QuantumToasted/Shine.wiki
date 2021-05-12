## Configuration
Commands for configuring the bot's features and settings.
|Command|Description|
|---|---|
|`s!configuration maximum-mains [maximum]`<br>`s!config maximum-mains [maximum]`|Configures the maximum number of mains a user can have at once.<br>`maximum`: The maximum number of mains allowed.<br>Supply nothing to view the current value. **(optional)**|
|`s!configuration tourney-id [id]`<br>`s!configuration tourney [id]`<br>`s!config tourney-id [id]`<br>`s!config tourney [id]`|Configures the ID of the currently active tournament.<br>`id`: The ID of the tournament you wish to use.<br>Supply nothing to view the current value. **(optional)**|
|`s!configuration entrant-channel [channel]`<br>`s!config entrant-channel [channel]`|Configures the channel you wish to have new entrants announced in.<br>`channel`: The channel you wish to announce entrants in.<br>Supply nothing to view the current value. **(optional)**|
|`s!configuration reset-entrants`<br>`s!config reset-entrants`|Resets the entrant count to 0 for this tournament, starting tracking from the beginning.|
|`s!configuration sync-entrants`<br>`s!config sync-entrants`|Sets the entrant count for this tournament to the number of currently entered players.|
## Mains
Commands for adding and removing characters you prefer playing, a.k.a. "mains".
|Command|Description|
|---|---|
|`s!add-main <emoji>`<br>`s!main <emoji>`<br>`s!add <emoji>`|Adds a character as a main.<br>`emoji`: The emoji for the character you wish to add.|
|`s!remove-main <emoji>`<br>`s!remove <emoji>`<br>`s!abandon <emoji>`|Removes a character as a main.<br>`emoji`: The emoji for the character you wish to remove.|
## Tournament
Commands for displaying information about the currently active tournament.
|Command|Description|
|---|---|
|`s!tournament`<br>`s!tournament info`<br>`s!tourney`<br>`s!tourney info`<br>`s!t`<br>`s!t info`|Displays information about the current tournament.|
