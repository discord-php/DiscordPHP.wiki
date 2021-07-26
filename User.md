Users are part of discord. See [Member](Member) for Guild Member object.

A user is a general user that is not attached to a guild.
## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-User.html)

### getPrivateChannel
### sendMessage
### broadcastTyping
### getAvatarAttribute
### createdTimestamp
### getRepositoryAttributes

***

## Get a Specific User

Your BOT must share Guild with the User

Change `123123123123123123` below with the User ID you want to retrieve

Cached (i.e. `loadAllMembers` option is `true`):
```php
$member = $discord->users->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$discord->users->fetch('123123123123123123')->done(function (User $User) {
    // ...
});
```