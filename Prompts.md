# Text Prompt

A text prompt is the most basic prompt type for CommandPrompter. It simply uses chat to get answers from the player.

| Text Prompt     |                                                              |
| --------------- | ------------------------------------------------------------ |
| Prompt Argument | None                                                         |
| Break lines     | Yes, `{br}` signifies a break-line and CommandPrompter will send each line one by one |
| Color Support   | Yes                                                          |

**Example**

The example below shows the command with a prompt and a corresponding image for its appearance

```
/gamemode <&6&lWhat gamemode?{br}0. Survival{br}1. Creative{br}2. Adventure{br}3. Creative>
```

![](https://i.imgur.com/4oWkMon.png)

# Anvil Prompt

As the name suggests, anvil prompt uses the native anvil interface to prompt the player.

| Anvil Prompt    |                                                              |
| --------------- | ------------------------------------------------------------ |
| Prompt Argument | `-a` (space after is required)                               |
| Break lines     | Yes, `{br}` signifies a break-line and CommandPrompter will put every line (except the first one, since it's the title/item display name) and make them as the item's lore. |
| Color Support   | Yes                                                          |
| Configurable    | Yes (`prompt-config.yml`)                                    |

**Example**

The example below shows the command with a prompt and a corresponding image for its appearance

```
/gamemode <-a &6&lWhat gamemode?{br}0. Survival{br}1. Creative{br}2. Adventure{br}3. Creative>
```

<img src="https://i.imgur.com/aDNfv3j.png" style="zoom: 50%;" />

# PlayerUI Prompt

The player ui prompt uses the native inventory interface and places all of the online players into the it to allow players to select a player.

| PlayerUI Prompt |                                                              |
| --------------- | ------------------------------------------------------------ |
| Prompt Argument | `-p` (space after is required)                               |
| Break lines     | No                                                           |
| Color Support   | Yes, UI colors configuration can be found in `prompt-config.yml` |
| Configurable    | Yes (`prompt-config.yml`)                                    |

**Example**

The example below shows the command with a prompt and a corresponding image for its appearance

```
/mute <-p Who do you want to mute?>
```

<img src="https://i.imgur.com/1aPNEWf.png" style="zoom:50%;" />



# SignUI Prompt

Sign UI is a new addition that was introduced on `Project Secundum` and was only tested on 1.17+ versions of Minecraft.

| SignUI Prompt   |                                                              |
| --------------- | ------------------------------------------------------------ |
| Prompt Argument | `-s` (space after is required)                               |
| Break lines     | Yes                                                          |
| Color Support   | No. Due to limitations, for now, SignGUI does not support colors. |
| Configurable    | No. (Will be configurable in the future)                     |
| Dependency      | [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) |

**Notable feature** (Subject to change)

- Two types: `Single Argument` and `Multi Argument`
  - **Single Argument:** A single argument SignUI prompt is the default type. It will simply put the prompt on the very first line of the sign and will combine every following line into one (separated by spaces).
  - **Multi Argument**: A multi argument SignUI is determined by an occurrence of the character `:`. Everything typed after the `:` is considered an answer.

**Example**

The examples below shows the command with a prompt and a corresponding image for its appearance

- Single Argument:

  ```
  /gamemode <-s What gamemode?>
  ```

  ![](https://i.imgur.com/AwiAJL8.png)

- Multi Argument:

  ```
  /time <-s Time Command{br}Add or Set:{br}Value:>
  ```

  Let's say I typed `add` and `1600`, the command to dispatch is going to be `/time add 1600`

  ![](https://i.imgur.com/40ayTIG.png)
