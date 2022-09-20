Webhooks are part of [Channel](Channel).

```php
use Discord\Parts\Channel\Webhook;
```

Webhooks are a low-effort way to post messages to channels in Discord. They do not require a bot user or authentication to use.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Webhook.html#methods)

### [execute()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Webhook.html#method_execute)

### [isPartial()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Part.html#method_isPartial)

## [Events](https://http://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_WEBHOOKS` intent
### WEBHOOKS_UPDATE

***

## Get a Specific Webhook

Retrieving a webhook requires `manage_webhooks` permission

You must first get the [Channel](Channel) object to use the code below. Change `123123123123123123` below with the Webhook ID you want to retrieve

Cached, synchronous (i.e `retrieveBans` option is `true`):
```php
$webhook = $channel->webhooks->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first (Promise, asynchronous):
```php
$channel->webhooks->fetch('123123123123123123')->done(function (Webhook $webhook) {
    // ...
});
```
https://discord.com/developers/docs/resources/webhook#get-channel-webhooks