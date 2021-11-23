## Welcome to the DiscordPHP wiki!

[![PHP Discorders](https://img.shields.io/badge/chat-PHP%20Discord-blue.svg)](https://discord.gg/0duG4FF1ElFGUFVq)

This wiki is currently a work in progress. Content may be missing or inaccurate. Feel free to join our Discord server to get additional help.

### Library Architecture

### Promises

As a stateful library there is mass data that needs to be processed. This requires asynchronous execution to prevent data loss and slow downs. This means that promises are required to be used for most methods that would require contact with the Discord servers. Methods are indicated if they return promises. Read up on the usage of promises [here](https://web.dev/promises/), albeit in a JavaScript context, but the concepts carry over to PHP.

#### Promise Usage

Here is an example of sending a message in a channel, which will return a promise:

```php
echo 'before message'.PHP_EOL;

$channel->sendMessage('my message')->then(function (Message $message) {
    echo 'Message sent!'.PHP_EOL;
    // Message was successfully sent, continue with execution.
})->otherwise(function (\Exception $e) {
    echo 'Error sending message: '.$e->getMessage().PHP_EOL;
    // Message was not sent and an error occured.
});

echo 'after message'.PHP_EOL;
```

The output from this code would be the following:

```
before message
after message
Message sent!
```

#### Parts

Parts act as data containers and represent Discord objects such as messages, guilds and channels. 

#### Repositories

Repositories contain many parts. An example is a channel repository:
- A guild has **one** channel repository.
- The channel repository has **many** channel parts.

Creating and modifying parts must be done through the respective channel. An example is if you are modifying a channel:
1. The channel part is modified.
2. The channel part is saved through the repository, which sends an HTTP request to the Discord servers to update the object remotely, and stores the part in the local repository.

Depending on the repository, you may use:
* `create()` to create a Part (just in your script)
* `fetch()` to fetch a Part (from Discord server)
* `save()` to save a Part (submit & apply into Discord server)
* `delete()` to delete a Part (delete from Discord server if exist)

Additionally you may:
* `fresh()` load or refresh a part from the Discord server
* `freshen()` load or refresh all parts from the Discord server

An example of a message part life cycle in a Channel:
1. a Member sends "hello" Message
2. Your BOT triggers Event::MESSAGE_CREATE then `create()` the [Message](Message) Part
   1. Additionally store it to your $[channel](Channel)->[messages](Message) Repository if you enabled `saveMessages` option (a.k.a Cached)
3. If your BOT has the appropriate permission, you may for instance `delete()` the [Message](Message) Part
4. Your BOT sends a HTTP request to Discord server to DELETE that message
5. When `done()` your BOT removes the Message Part from the $[channel](Channel)->[messages](Message) Repository