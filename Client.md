Client is your discord BOT.

The client is the main interface for the client. Most calls on the main class are forwarded here.

Accesing client properties and methods can be done simply with the [$discord](Discord) object.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#methods)

### [save()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#method_save)
Used to save the client instance to discord server

API Documentation: https://discord.com/developers/docs/resources/user#modify-current-user
```php
public save() : ExtendedPromiseInterface
```

**Example**
```php
$discord->save()->done(function () {
    echo 'Updating bot data is done!';
});
```
**Return**
* **ExtendedPromiseInterface**

### [setAvatar()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#method_setAvatar)
Used to change the bot avatar / profile picture
```php
public setAvatar(string $filepath) : bool
```

**Example**
```php
$discord->setAvatar('/path/to/file');

// To apply the avatar change in discord server:
$discord->save();
```
**Return**
* **bool** `true` success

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