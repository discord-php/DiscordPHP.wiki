Members can be either part of [Guild](Guild) or Voice [Channel](Channel). See [User](User) for Discord User object.

A member is a relationship between a user and a guild. It contains user-to-guild specific data like roles.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Member.html)

### updateFromPresence
### ban
### setNickname
### moveMember
### addRole
### removeRole
### sendMessage
### getPermissions
### getUpdatableAttributes
### getRepositoryAttributes

## [Events](//discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_MEMBERS` intent
### GUILD_MEMBER_ADD
### GUILD_MEMBER_REMOVE
### GUILD_MEMBER_UPDATE

***

## Get a Specific Member

Retrieving a Guild Member requires `GUILD_MEMBERS` intent

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the Message ID you want to retrieve

Cached (i.e. `loadAllMembers` option is `true`):
```php
$member = $guild->members->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$guild->members->fetch('123123123123123123')->done(function (Member $member) {
    // ...
});
```

## Set a Nickname of a Member

Your BOT must have `manage_nicknames` [permission](Permission)

Set `$member` nick name to "_newnick_":
```php
$member->setNickname('newnick')->done(function () {
    // ...
});
```