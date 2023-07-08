# Kick
Command: /kick &lt;player&gt; [reason...]
<br>Permission to use: `adminprotect.kick.use`

Kick the specified player from the server. If the player has protection permission `adminprotect.kick.protect` he will not be kicked.<br>
But super-admins (OP or console) who has `adminprotect.kick.use.protected` can kick players with protection anyway.

## Multiple kick
Command: /mkick &lt;players&gt; [reason...]
<br>Permission to use: `adminprotect.kick.use.multiple`

Kick the specified players, separated by commas. For example `/mkick Steve,Alex Get out!`.<br>
This command will send in chat broadcasts for every specified players. If one of specified players has protection permission `adminprotect.kick.protect`, he will not be kicked and you will get an a error message, but other specified players who hasn't this permission will be kicked anyway.

# Ban
Command: /ban &lt;player&gt; [reason...]
<br>Permission to use: `adminprotect.ban.use`

Permanently ban the specified player. If the player has protection permission `adminprotect.ban.protect` he will not be banned.<br>
But super-admins (OP or console) who has `adminprotect.ban.use.protected` can ban players with protection anyway.

If the player is offline, you must have permission `adminprotect.ban.use.offline` to ban him.<br>
NOTE: if player is offline, plugin can't check, has he protection permission or not.

Also if the player is already banned by &lt;admin&gt; and you have permission `adminprotect.unban.except.<admin>` (where &lt;admin&gt; is admin nick in lowercase) you will be not able to change the ban.<br>
For example: Steve has been temporary banned by WeekThor. If you have `adminprotect.unban.except.weekthor` you are not permitted to permanently ban Steve or change his ban duration before Steve will be unbanned.

## Multiple ban
Command: /mban &lt;players&gt; [reason...]
<br>Permission to use: `adminprotect.ban.use.multiple`

Ban the specified players, separated by commas. For example `/mban Steve,Alex Get out!`.<br>
This command will send in chat broadcasts for every specified players.<br>
Also all the protection permissions (`adminprotect.ban.protect`,`adminprotect.ban.use.offline` and `adminprotect.unban.except.<admin>`) are working with multiple ban command and you will get a error messages for every player you can't ban, but other players (who can be banned by you) will be banned.

# Temporary ban
Command: /tempban &lt;player&gt; &lt;date or duration&gt; [reason...]
<br>Aliases: /tban
<br>Permission to use: `adminprotect.tempban.use`

Temporary ban the specified player. If the player has protection permission `adminprotect.tempban.protect` he will not be banned.<br>
But super-admins with `adminprotect.tempban.use.protected` can ban players with protection.

If the player is offline, you must have permission `adminprotect.tempban.use.offline` to ban him.

Also if the player is already banned by &lt;admin&gt; and you have permission `adminprotect.unban.except.<admin>` (where &lt;admin&gt; is admin nick in lowercase) you will be not able to change the ban. If you don't, ban duration will be overwritten.<br>

### Ban duration
There are 3 ways to specify the ban durations:
- You can specify the ban end date in format dd.mm.YYYY
- You can specify the ban duration in days: `/tban Steve 15` will ban Steve for 15 days
- You can specify the ban duration in the special format.
#### Ban duration format
- `1s` - 1 second
- `1m` – 1 minute
- `1h` – 1 hour
- `1d` – 1 day
- `1w` – 1 week
- `1mo` – 1 month
- `1y` – 1 year

Ban duration is specifying without spaces: `/tban Steve 1h30m` will ban Steve for 1 hour 30 minutes; `/tban Steve 1w3d` will ban Steve for 1 week 3 days, etc.

# IP ban
### Temporary IP ban command
Command: /tempban-ip &lt;player|IP&gt; &lt;date or duration&gt; [reason...]
<br>Aliases: /tban-ip, /tbanip, /tempbanip
<br>Permission to use: `adminprotect.banip.use`

Temporary ban IP address belonging to the specified player or temporary ban the specified IP.
### Permanently IP ban command
Command: /ban-ip &lt;player|IP&gt; [reason...]
<br>Aliases: /banip
<br>Permission to use: `adminprotect.banip.use.permanent`

Permanently ban IP address that belongs to the specified player or permanently ban the specified IP.

If the specified player has protection protection permission `adminprotect.banip.protect` his IP will not be banned.<br>
But super-admins with `adminprotect.banip.use.protected` can ban players with protection.

If the specified player is offline, you must have permission `adminprotect.banip.use.offline` to ban his IP. Also without this permission you will be not able to ban specified IP address. You can only ip-ban specified online player.

Also if the player is already banned by &lt;admin&gt; and you have permission `adminprotect.unban.except.<admin>` (where &lt;admin&gt; is admin nick in lowercase) you will be not able to change the ban. If you don't, ban duration will be overwritten.<br>

# Unban
Command: /pardon &lt;player&gt;
<br>Aliases: /unban
<br>Permission to use: `adminprotect.unban.use`

Unban the specified player. If the player was banned by &lt;admin&gt; and you have permission `adminprotect.unban.except.<admin>` (where &lt;admin&gt; is admin nick in lowercase) he will be not unbanned.

# Unban IP
Command: /pardon-ip &lt;address&gt;
<br>Aliases: /unban-ip, /unbanip, /pardonip
<br>Permission to use: `adminprotect.unbanip.use`

Unban the specified IP address. If the address was banned by &lt;admin&gt; and you have permission `adminprotect.unban.except.<admin>` (where &lt;admin&gt; is admin nick in lowercase) IP will be not unbanned.

# Baninfo
Command: /baninfo &lt;player|address&gt;  
Aliases: /bi  
Permission to use: `adminprotect.baninfo.use`

Displays information about player's (or IP's) active ban and shows can you unban this player or not.