# What is a `commands.json`?

A `commands.json` is used to control the bot in a quick way, here's a quick rundown of the aspects of one:


### `events`

Type: Array

Contains: Array of [event object](#events-object)

### Events Object

#### Contains:

 * type - type of [event](#event-types), determines optional params requirement.
 * function - function to execute on trigger
 * target (optional)
 * interval (optional)

#### Event Types

 * timer - execute every `interval` ms
 * one-shot - execute on `target` "run-level"
  * init - right after the event table is parsed
  * stream - right after the bot is successfully connected to the stream.

 **NOTE:** One-shots are deleted from the event table after run.


### `commands`

Type: Array

Contains: Array of [commands object](#commands-object)

### Commands Object

 * stream - stream to listen on
  * home - home timeline
  * mentions - mentions
  * public - public tweets

 **NOTE:** Mentions don't show up in the home timeline, nor the same for home and mentions.

 **NOTE:** Your bots tweets are filtered from any and all events.
 
 * pattern - **object** | **array** with multiple objects **Optional**
  * string - **string** regex pattern
  * flag - **string** regex flag

 * order - **string** lower number is better, **Optional** **default**=0
 * command - **string** one word to match, mentions only. **Optional**
 * validator - **function** to execute, on false fail, on true success. Can be array of function names.
 * function - **function** to execute on pattern match, command match, or etc.
 * response - **string** handlebarsjs template that is precompilied **Optional**
 * matchAll - **boolean** if true, all patterns, or validators have to pass in order for this to be triggered.

### `streams`

Type: Array

Contains: Array of [streams](#streams)

#### Streams

 * home - allows access to the home stream
 * mentions - allows access to the mentions stream
 * public - allows access to the public stream

### `public_opts`

Type: object

Contains: n/a

* endpoint - **string** statuses/<your-endpoint> (not slash needed)
* opts - **object** pass to T.stream, i.e track param.

 


