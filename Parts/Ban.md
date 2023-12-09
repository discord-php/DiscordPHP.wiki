Bans are part of [Guild](Guild) (Server).

```php
use Discord\Parts\Guild\Ban;
```

A Ban is a ban on a user specific to a guild. It is also IP based.

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Part.html#methods)


## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILDS` intent
### GUILD_BAN_ADD
### GUILD_BAN_REMOVE

***

## Ban a Member

Your BOT must have `ban_members` [permission](Permission)

You must first get the [Guild](Guild) object and the [Member](Member) object to use the code below

Ban the `$member` with reason "_bad person_" and delete their messages from 5 days back:
```php
$member->ban(5, 'bad person')->then(function (Ban $ban) {
    // ...
})->done();
```
https://discord.com/developers/docs/resources/guild#create-guild-ban

## Unban an User

Your BOT must have `ban_members` [permission](Permission)

You must first get the [Guild](Guild) object and the [User](User) object or User ID to use the code below

Unban with `$user` object:
```php
$guild->unban($user)->then(function () {
    // ...
})->done();
```

Or, change `123123123123123123` below with the User ID:
```php
$guild->unban('123123123123123123')->then(function () {
    // ...
})->done();
```
https://discord.com/developers/docs/resources/guild#remove-guild-ban

## Get a Specific Ban

Retrieving a ban requires `GUILD_BANS` intent and `ban_members` permission

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the User ID you want to retrieve

Cached, synchronous (i.e `retrieveBans` option is `true`):
```php
$ban = $guild->bans->get('user_id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first (Promise, asynchronous):
```php
$guild->bans->fetch('123123123123123123')->then(function (Ban $ban) {
    // ...
})->done();
```
https://discord.com/developers/docs/resources/guild#get-guild-ban