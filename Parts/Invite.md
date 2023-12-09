Invites are part of [Channel](Channel).

```php
use Discord\Parts\Channel\Invite;
```

An invite to a Channel and Guild.

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Invite.html#methods)

### [accept()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Guild-Invite.html#method_accept)

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_INVITES` intent
### INVITE_CREATE
### INVITE_DELETE

***

## Create an Invite in the Channel

Your BOT must have `create_instant_invite` permission

You must first get the [Channel](Channel) object to use the code below

Create an `$invite` to `$channel` with topic 60 seconds expiry and 5 limits:
```php
$channel->createInvite([
    // All options are optional
    'max_age' => 60, // 1 minute
    'max_uses' => 5, // 5 uses
    // more options in Docs
])->then(function (Invite $invite) {
    echo "Here is the invite link: {$invite->invite_url}";
})->done();
```

https://discord.com/developers/docs/resources/channel#create-channel-invite

## Get Invites of a Channel

You must first get the [Channel](Channel) object to use the code below.

Get all `$invites` to `$channel`:
```php
$channel->getInvites()->then(function (Collection $invites) {
    foreach ($invites as $invite) {
        // ...
    }
})->done();
```

https://discord.com/developers/docs/resources/channel#get-channel-invites

## Get a Specific Invite in a Guild

You must first get the [Guild](Guild) object to use the code below. Change `abc123` below with the Invite code you want to retrieve

Cached, synchronous:
```php
$invite = $guild->invites->get('code', 'abc123');
```

If the code above returns `null`, you may need to fetch it first (Promise, asynchronous):
```php
$guild->invites->fetch('abc123')->then(function (Invite $invite) {
    // ...
})->done();
```
https://discord.com/developers/docs/resources/invite#get-invite