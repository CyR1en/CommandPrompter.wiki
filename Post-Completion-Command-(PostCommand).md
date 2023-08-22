_This feature is only available on versions 2.2.0+_

CommandPrompter now allows you to add a command to execute after all of the prompts have been completed called `PostCommand`

### Format
A `PostCommand` is an assignable `PromptQueueArgument` with the key `-exa `, which stands for `execute after`, that tells the parser to add a command that the plugin is going to execute after all of the prompts have been completed.

Here is an example:
```
/sampleCommand <this is a text prompt> <-exa say hello world!>
```
This should execute the command `/say hello world!` after completion.

### Placeholders
An additional feature is the ability to put placeholders if you want to use one of the answers from the prompts. The placeholder format is `p:<index>`. Since I'm using the index, the index of the first prompt will always be `0`.
```
/sampleCommand <what do you want to say> <-exa say p:0>
```
let's say, I enter `Hello World!` on the text prompt, the command to execute at the end should be `/say Hello World!`

### Multiple Post Command
Another feature available starting from `2.3.0` is the ability to have more than one `Post Command`.
Here's an example of this.
```
/time set <enter time to set> <-exa broadcast Time set to &cp:0> <-exa weather clear> <-exa broadcast Weather cleared!>
```
The main command is `/time set` however, we have three post commands that also clear the weather and also broadcast that the time and weather had been changed.
