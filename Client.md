Client is your discord BOT.

The client is the main interface for the client. Most calls on the main class are forwarded here.

Accesing client properties and methods can be done simply with the [$discord](Discord) object.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html)

### `save()`
Used to save the client instance to discord server

API Documentation: https://discord.com/developers/docs/resources/user#modify-current-user
```php
$discord->save()->done(function () {
    echo 'Updating bot data is done!';
});
```
**Returns**
* **ExtendedPromiseInterface**

### `setAvatar(string $file_path)`
Used to change the bot avatar / profile picture
```php
$discord->setAvatar('/path/to/file');

// To apply the avatar change in discord server:
$discord->save();
```
**Returns**
* **bool** `true` success

## [Repositories](//discord-php.github.io/DiscordPHP/reference/namespaces/discord-repository.html)
* [Guild Repository](Guild) `$discord->guilds`
* [Private Channel Repository](Channel) `$discord->private_channels`
* [User Repository](User) `$discord->users`

## [Updateable attributes](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-User-Client.html#method_getUpdatableAttributes)
### Change the bot username
```php
$discord->username = 'NewBotName';

// To apply the name change in discord server:
$discord->save();
```