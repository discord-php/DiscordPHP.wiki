## Welcome to the DiscordPHP wiki!

[![PHP Discorders](https://img.shields.io/badge/chat-PHP%20Discord-blue.svg)](https://discord.gg/0duG4FF1ElFGUFVq)

This wiki is currently a work in progress. Content may be missing or inaccurate. Feel free to join our Discord server to get additional help.

### Library Architecture

#### Parts

Parts act as data containers and represent Discord objects such as messages, guilds and channels. 

#### Repositories

Repositories contain many parts. An example is a channel repository:
- A guild has **one** channel repository.
- The channel repository has **many** channel parts.

Creating and modifying parts must be done through the respective channel. An example is if you are modifying a channel:
1. The channel part is modified.
2. The channel part is saved through the repository, which sends an HTTP request to the Discord servers to update the object remotely, and stores the part in the local repository.