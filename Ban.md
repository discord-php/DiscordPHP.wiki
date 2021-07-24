Bans are part of [Guild](Guild) (Server).

A Ban is a ban on a user specific to a guild. It is also IP based.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Ban.html)

### getCreatableAttributes
### getUpdatableAttributes
### getRepositoryAttributes

***

## Creating a Role in the Guild
Your BOT must have permission `manage_roles` in the server

```php
$member->ban(5, 'bad person')->done(function (Ban $ban) {
    // ...
});
```

## Get a specific Ban
Retrieving a ban requires `GUILD_BANS` discord intent and `ban_members` channel permission

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the User ID you want to retrieve.

Cached:
```php
$ban = $guild->bans->get('user_id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$guild->bans->fetch('123123123123123123')->done(function (Ban $ban) {
    // ...
});
```