Version 4.0.0 contains a lot of large changes that changes the way the whole wrapper works. One of the largest changes is that a lot of functions now return ReactPHP Promises (which is something you should read up on, click [here](https://github.com/reactphp/promise#introduction)).

## All Changes

- ReactPHP Promises
    - Anything that you would expect to wait for (e.g. anything that sends an HTTP request such as sending messages or retrieving something) will now return a promise. This is because PHP is single-threaded without extension and everything has to run on the single thread. If something is "blocking" (where the thread is waiting for something to finish e.g. a blocking HTTP request) it stops **everything** else from running. With promises, we can now use asynchronous non-blocking methods.
- Moving to the repository pattern
    - We will be switching to the repository pattern (compared to the active record patter we were using). This means that instead of running `$guild->save();` you will be running something similar to `$discord->guilds->save($guild);`.

## Possible Changes

- Converting attributes such as `$channel->guild` to functions so promises aren't weird.

## Nothing is final!

We are early into the development of Version 4 and things are bound to change before it is released. 