Guilds are part of discord. Guilds are known as 'Discord Servers' in the Discord application.

A Guild is Discord's equivalent of a server. It contains all the Members, Channels, Roles, Bans etc.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#methods)

### [createdTimestamp()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_createdTimestamp)

**Return**
* **float** the timestamp of when the guild was created.

**Example**
```php
echo $guild->createdTimestamp();
```

### [createRole()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_createRole)

```php
function createRole([array<string|int, mixed> $data = [] ]) : ExtendedPromiseInterface
```
Creates a role in the guild with a given array of attributes. Returns the created role in a promise.

https://discord.com/developers/docs/resources/guild#create-guild-role

### [getAuditLog()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_getAuditLog)

Returns an audit log object for the query.

https://discord.com/developers/docs/resources/audit-log#get-guild-audit-log

### [getInvites()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_getInvites)

Returns the channels invites.

https://discord.com/developers/docs/resources/guild#get-guild-invites

```php
function getInvites() : ExtendedPromiseInterface
```
Retrieves a list of invites in the guild. Returns a collection of invites in a promise.

### [getVoiceRegions()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_getVoiceRegions)

```php
function getVoiceRegions() : ExtendedPromiseInterface
```
Retrieves a list of valid voice regions. Returns a collection of objects describing voice regions in a promise.

### [leave()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_leave)

Leaves the guild. Alias for `$discord->guilds->leave($guild->id)`.

https://discord.com/developers/docs/resources/user#leave-guild

### [transferOwnership()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_transferOwnership)

```php
function transferOwnership(Member|int $member) : ExtendedPromiseInterface
```
Transfers the ownership of the guild to another member. The bot must be the owner of the guild. Returns a promise with no data.

### [unban()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_unban)

Unbans a member. Alias for `$guild->bans->unban($user)`.

https://discord.com/developers/docs/resources/guild#remove-guild-ban

```php
function unban(User|string $user) : ExtendedPromiseInterface
```

### [updateRolePositions()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_updateRolePositions)

https://discord.com/developers/docs/resources/guild#modify-guild-role-positions

### [validateRegion()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Guild.html#method_validateRegion)

## [Repositories](https://discord-php.github.io/DiscordPHP/reference/namespaces/discord-repository-guild.html)
* [BanRepository](Ban) `$guild->bans`
* [ChannelRepository](Channel) `$guild->channels`
* [EmojiRepository](Emoji) `$guild->emojis`
* [InviteRepository](Invite) `$guild->invites`
* [MemberRepository](Member) `$guild->members`
* [RoleRepository](Role) `$guild->roles`

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD` intent
### GUILD_CREATE
### GUILD_DELETE
### GUILD_UPDATE

***

## Get a Specific Guild

Your BOT must be member of the guild

Change `123123123123123123` below with the Guild ID you want to retrieve

Cached, synchronous:
```php
$guild = $discord->guilds->get('id', '123123123123123123');
// Or using offsetGet
$guild = $discord->guilds['123123123123123123'];
```

If the code above returns `null` (which most likely won't since guilds are always cached), you may need to fetch it first (Promise, asynchronous):
```php
$discord->guilds->fetch('123123123123123123')->done(function (Guild $guild) {
    // ...
});
```

Guild can be also retrieved from relative objects:
* [Channel](Channel) `$guild = $channel->guild;` returns the guild where the channel belongs to
* [Message](Message) `$guild = $message->guild;` returns the guild where the message is on