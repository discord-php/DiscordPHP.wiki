Users are part of [Bot client](Client). See [Member](Member) for [Guild](Guild) Member object.

```php
use Discord\Parts\User\User;
```

A user is a general discord user that is not attached to a guild.
## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-User.html#methods)

### [broadcastTyping()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-User.html#method_broadcastTyping)
### [createdTimestamp()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-User.html#method_createdTimestamp)
### [getAvatarAttribute()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-User.html#method_getAvatarAttribute)
### [getPrivateChannel()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-User.html#method_getPrivateChannel)
### [sendMessage()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-User.html#method_sendMessage)

***

## Get a Specific User

Your BOT must share Guild with the User

Change `123123123123123123` below with the User ID you want to retrieve

Cached, synchronous (i.e. `loadAllMembers` option is `true`):
```php
$user = $discord->users->get('id', '123123123123123123');
```

Cached User can be also retrieved from related objects:
* [Application](Application) `$user = $application->user;` the application owner
* [Ban](Ban) `$user = $ban->user;` the banned user
* [Audit Log Entry](Entry) `$user = $entry->user;` user who made the changes
* [Guild](Guild) `$user = $guild->owner;` the guild owner
* [Invite](Invite) `$user = $invite->inviter;` user who created the invite
* [Member](Member) `$user = $member->user;` user of the member
* [Message](Message) `$user = $message->author;` author of the message
* [Webhook](Webhook) `$user = $webhook->user;` user who created the webhook


If the code above returns `null`, you may need to fetch it first (Promise, synchronous):
```php
$discord->users->fetch('123123123123123123')->done(function (User $user) {
    // ...
});
```

https://discord.com/developers/docs/resources/user#get-user