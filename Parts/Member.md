Members can be either part of [Guild](Guild) or Voice [Channel](Channel). See [User](User) for Discord User object.

```php
use Discord\Parts\User\Member;
```

This requires SERVER MEMBERS INTENT && configure in Discord call.
```php
$discord = new Discord([
        'token' => 'YOURTOKEN',
	'intents' => Intents::getDefaultIntents() | Intents::GUILD_MEMBERS,
	'loadAllMembers' => true
]);
```
https://discord.com/developers/applications/1039252384523755580/bot

A member is a relationship between a user and a guild. It contains user-to-guild specific data like roles.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#methods)

### [addRole()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#method_addRole)
```php
function addRole(Role|string $role) : ExtendedPromiseInterface
```
### [ban()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#method_ban)
```php
function ban([int|null $daysToDeleteMessages = null ][, string|null $reason = null ]) : ExtendedPromiseInterface
```

### [getPermissions()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#method_getPermissions)
```php
function getPermissions([Channel|null $channel = null ]) : RolePermission
```

### [moveMember()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#method_moveMember)
```php
function moveMember(Channel|string $channel) : ExtendedPromiseInterface
```

### [removeRole()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#method_removeRole)
```php
function removeRole(Role|string $role) : ExtendedPromiseInterface
```

### [setNickname()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#method_setNickname)
```php
function setNickname([string|null $nick = null ]) : ExtendedPromiseInterface
```

### [sendMessage()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html#method_sendMessage)
```php
function sendMessage(MessageBuilder $message) : ExtendedPromiseInterface
```

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_MEMBERS` intent
### GUILD_MEMBER_ADD
### GUILD_MEMBER_REMOVE
### GUILD_MEMBER_UPDATE

***

## Get a Specific Member

Retrieving a Guild Member requires `GUILD_MEMBERS` intent

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the User ID you want to retrieve

Cached, synchrounous (i.e. `loadAllMembers` option is `true`):
```php
$member = $guild->members->get('id', '123123123123123123');
```

Cached Member can be also retrieved from related objects:
* [Message](Message) `$member = $message->member;` member who sent the message (only in a guild)


If the code above returns `null`, you may need to fetch it first (Promise, asynchrounous):
```php
$guild->members->fetch('123123123123123123')->done(function (Member $member) {
    // ...
});
```
https://discord.com/developers/docs/resources/guild#get-guild-member

## Set a Nickname of a Member

Your BOT must have `manage_nicknames` [permission](Permission)

Set `$member` nick name to "_newnick_":
```php
$member->setNickname('newnick')->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/guild#modify-guild-member