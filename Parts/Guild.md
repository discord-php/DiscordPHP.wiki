Guilds are part of discord. Guilds are known as 'Discord Servers' in the Discord application.

```php
use Discord\Parts\Guild\Guild;
```

A Guild is Discord's equivalent of a server. It contains all the Members, Channels, Roles, Bans etc.


### Repositories

| name                   | type                               | notes                                                                       |
| ---------------------- | ---------------------------------- | --------------------------------------------------------------------------- |
| roles                  | [Role](#role)                      |                                                                             |
| emojis                 | [Emoji](#emoji)                    |                                                                             |
| members                | [Member](#member)                  | May not contain offline members, see the [`loadAllMembers` option](#basics) |
| channels               | [Channel](#channel)                |                                                                             |
| stage_instances        | [StageInstance](#stage_instance)   |                                                                             |
| guild_scheduled_events | [ScheduledEvent](#scheduled_event) |                                                                             |
| stickers               | [Sticker](#sticker)                |                                                                             |
| invites                | [Invite](#invite)                  | Not initially loaded                                                        |
| bans                   | [Ban](#ban)                        | Not initially loaded without [`retrieveBans` option](#basics)               |
| commands               | [Command](#command)                | Not initially loaded                                                        |
| templates              | [GuildTemplate](#guild_template)   | Not initially loaded                                                        |
| integrations           | [Integration](#integration)        | Not initially loaded                                                        |

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#methods)

### [createdTimestamp()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_createdTimestamp)

**Return**
* **float** the timestamp of when the guild was created.

**Example**
```php
echo $guild->createdTimestamp();
```

### [createRole()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_createRole)

```php
function createRole([array<string|int, mixed> $data = [] ]) : ExtendedPromiseInterface
```
Creates a role in the guild with a given array of attributes.
Shortcut for `$guild->roles->save($role);`
Returns the created role in a promise.


https://discord.com/developers/docs/resources/guild#create-guild-role


#### Parameters

| name          | type    | description                  | default               |
| ------------- | ------- | ---------------------------- | --------------------- |
| name          | string  | Role name                    | new role              |
| permissions   | string  | Bitwise value of permissions | @everyone permissions |
| color         | integer | RGB color value              | 0                     |
| hoist         | bool    | Hoisted role?                | false                 |
| icon          | string  | image data for Role icon     | null                  |
| unicode_emoji | string  | unicode emoji for Role icon  | null                  |
| mentionable   | bool    | Mentionable role?            | false                 |


**Example**
```php
$guild->createRole([
    // All options are optional
    'name' => 'PHP',
    'hoist' => true,
    'mentionable' => false,
    // more options in Docs
])
->then(function (Role $role) {
    echo "Created role {$role->name}";
})
->done();
```

### [getAuditLog()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_getAuditLog)

Returns an audit log object for the query.

https://discord.com/developers/docs/resources/audit-log#get-guild-audit-log

**Example**
```php
$guild->getAuditLog([
    'user_id' => '123123123123123123'
    'action_type' => Entry::MEMBER_KICK,
    // more options in Docs
])->then(function (AuditLog $auditLog) {
    var_dump($auditLog);
})->done();
```

### [getInvites()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_getInvites)

Returns the channels invites.

https://discord.com/developers/docs/resources/guild#get-guild-invites

```php
function getInvites() : ExtendedPromiseInterface
```
Retrieves a list of invites in the guild. Returns a collection of invites in a promise.

**Example**
```php
$guild->getInvites()->then(function (Collection $invites) {
    foreach ($invites as $invite) {
        echo "Invite code {$invite->code} on {$invite->channel->name}";
    }
})->done();
```

### [getVoiceRegions()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_getVoiceRegions)

```php
function getVoiceRegions() : ExtendedPromiseInterface
```
Retrieves a list of valid voice regions. Returns a collection of objects describing voice regions in a promise.

https://discord.com/developers/docs/resources/voice#list-voice-regions

### [leave()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_leave)

Leaves the guild. Alias for `$discord->guilds->leave($guild->id)`.

https://discord.com/developers/docs/resources/user#leave-guild

**Example**
```php
$guild->leave();
```

### [transferOwnership()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_transferOwnership)

```php
function transferOwnership(Member|int $member) : ExtendedPromiseInterface
```
Transfers the ownership of the guild to another member. The bot must be the owner of the guild.
Takes a member object or a member ID.
Returns a promise with no data.

#### Parameters

| name   | type                | description                 |
| ------ | ------------------- | --------------------------- |
| member | Member or member ID | The member to get ownership |
| reason | string              | Reason for Audit Log        |

**Example**
```php
$guild->transferOwnership($member)->then(...)->done();
// or
$guild->transferOwnership('member_id')->then(...)->done();
```

### [unban()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_unban)

Unbans a member when passed a `User` object or a user ID. Alias for `$guild->bans->unban($user)`. If you have the ban object, you can do `$guild->bans->delete($ban);`

https://discord.com/developers/docs/resources/guild#remove-guild-ban

```php
function unban(User|string $user) : ExtendedPromiseInterface
```

#### Parameters

| name    | type              | description       |
| ------- | ----------------- | ----------------- |
| user_id | `User` or user ID | The user to unban |

**Example**
```php
$guild->unban('123123123123123123');
```

### [updateRolePositions()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_updateRolePositions)

Updates the positions of a list of given roles.

https://discord.com/developers/docs/resources/guild#modify-guild-role-positions

### [validateRegion()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Guild.html#method_validateRegion)

Validates the specified region.

## [Repositories](https://discord-php.github.io/DiscordPHP/namespaces/discord-repository-guild.html)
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

Cached Guild can be also retrieved from related objects:
* [AuditLog](AuditLog) `$guild = $auditLog->guild;` guild where the Audit Log is part of
* [Ban](Ban) `$guild = $ban->guild;` guild where the ban is part of
* [Channel](Channel) `$guild = $channel->guild;` guild where the channel is part of
* [Emoji](Emoji) `$guild = $emoji->guild;` guild where the emoji is part of
* [Invite](Invite) `$guild = $invite->guild;` guild where the invite is for
* [Member](Member) `$guild = $member->guild;` guild where the member is part of
* [Message](Message) `$guild = $message->guild;` guild where the message is on
* [Role](Role) `$guild = $role->guild;` guild where the role is part of
* [Webhook](Webhook) `$guild = $webhook->guild;` guild where the webhook is part of


If the code above returns `null` (which most likely won't since guilds are always cached), you may need to fetch it first (Promise, asynchronous):
```php
$discord->guilds->fetch('123123123123123123')->then(function (Guild $guild) {
    // ...
})->done();
```
