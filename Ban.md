Bans are part of [Guild](Guild) (Server).

A Ban is a ban on a user specific to a guild. It is also IP based.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Ban.html)

### getCreatableAttributes
### getUpdatableAttributes
### getRepositoryAttributes

***

## Ban a Member
Your BOT must have `ban_members` [permission](Permission).

Ban the `$member` with reason "_bad person_" and delete messages from 5 days back:
```php
$member->ban(5, 'bad person')->done(function (Ban $ban) {
    // ...
});
```

## Unban a Member
Your BOT must have `ban_members` [permission](Permission).

Unban the `$user` or by user ID:
```php
$guild->unban($user)->done(...);
// or
$guild->unban('user_id')->done(...);
```

## Get a Specific Ban
Retrieving a ban requires `GUILD_BANS` [discord intent](Intent) and `ban_members` [guild permission](Permission)

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the User ID you want to retrieve.

Cached (i.e `retrieveBans` intent was set to `true`):
```php
$ban = $guild->bans->get('user_id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$guild->bans->fetch('123123123123123123')->done(function (Ban $ban) {
    // ...
});
```