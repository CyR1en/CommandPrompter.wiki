# Installation
* Download the latest version of CommandPrompter at [SpigotMC](https://www.spigotmc.org/resources/commandprompter.47772/)
* Drag and drop the downloaded `.jar` file into your server's `plugins` folder.
* Start the server and you're done!

## Adding support to SignGUI
_SignGUI was only tested on 1.17+ versions of Minecraft_
* To add support for SignGUI, you need to download [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) and add it to your `plugins` folder

## How to use CommandPrompter
After the installation, CommandPrompter intercepts all of the commands that are being executed by players. If one of the commands contains `Prompt(s)` (by default it is signified with a `<>`, but could be changed in the configuration.) CommandPrompter will then cancel that command and prompt the player with whatever that prompt was. When all prompts have been resolved, CommandPrompter will then make the player execute the full command.

#### Example
```
Player: /command <prompt 1> <prompt 2>
CommandPrompter: prompt 1
Player: answer1
CommandPrompter: prompt 2
Player: answer2
```
Now that the command completion is done, CommandPrompter will now execute the following command:
`/command answer1 answer2`

To see different types of `Prompts`, click [here]()