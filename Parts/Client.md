Client is your Discord BOT.

```php
use Discord\Parts\User\Client;
```

The client is the main interface for the client. Most calls on the main class are forwarded here.

Accessing client properties and methods can be done simply with the [$discord](Discord) object.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#methods)

### [save()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#method_save)
Saves the client Part. Call this function after you are modifying the client attributes to apply the change.
```php
function save() : ExtendedPromiseInterface
```

API Documentation: https://discord.com/developers/docs/resources/user#modify-current-user

**Return**
* **ExtendedPromiseInterface**

**Example**
```php
$discord->save()->done(function () {
    echo 'Bot data updated!';
});
```

### [setAvatar()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#method_setAvatar)
Sets the Bot avatar.
```php
function setAvatar(string $filepath) : bool
```

**Return**
* **bool** `true` on success

**Example**
```php
$discord->setAvatar('/path/to/file');

// To apply the avatar change in Discord:
$discord->save();
```

## [Repositories](https://discord-php.github.io/DiscordPHP/reference/namespaces/discord-repository.html)
* [Guild Repository](Guild) `$discord->guilds`
* [Private Channel Repository](Channel) `$discord->private_channels`
* [User Repository](User) `$discord->users`

## [Updateable attributes](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#method_getUpdatableAttributes)
### Set a new username for the bot
```php
$discord->username = 'NewBotName';

// To apply the name change in discord server:
$discord->save();
```