<p align="center">
  <img src="https://i.imgur.com/vZgf8cS.png" alt="Commands-img">
</p>

## Overview
* [Main](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#main)
* [Create](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#create)
* [Delete](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#delete)
* [List](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#list)
* [Move](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#move)
* [Teleport](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#teleport)
* [Type](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#type)
* [Lines](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#lines)
* [Skin](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#skin)
    * [Using username](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#using-username)
    * [Using URL](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#using-url)
* [Height](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#height)
* [Action](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#action)
    * [CMD](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#cmd)
    * [CONSOLE](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#console)
    * [CHAT](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#chat)
    * [MESSAGE](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#message)
    * [SERVER](https://github.com/ZNetworkW/znpc-servers/wiki/Commands#server)
* [List Actions](https://github.com/ZNetworkW/znpc-servers/wiki/commands#list-actions)
* [Remove Action](https://github.com/ZNetworkW/znpc-servers/wiki/commands#remove-action)
* [Action Cooldown](https://github.com/ZNetworkW/znpc-servers/wiki/commands#action-cooldown)
* [Toggle](https://github.com/ZNetworkW/znpc-servers/wiki/commands#toggle)
    * [LOOK](https://github.com/ZNetworkW/znpc-servers/wiki/commands#look)
    * [HOLO](https://github.com/ZNetworkW/znpc-servers/wiki/commands#holo)
    * [MIRROR](https://github.com/ZNetworkW/znpc-servers/wiki/commands#mirror)
    * [GLOW](https://github.com/ZNetworkW/znpc-servers/wiki/commands#glow)
* [Equip](https://github.com/ZNetworkW/znpc-servers/wiki/commands#equip)
* [Customize](https://github.com/ZNetworkW/znpc-servers/wiki/commands#customize)
* [Path](https://github.com/ZNetworkW/znpc-servers/wiki/commands#path)
    * [Create path](https://github.com/ZNetworkW/znpc-servers/wiki/commands#create-path)
    * [Exit path](https://github.com/ZNetworkW/znpc-servers/wiki/commands#exit-path)
    * [Set Path](https://github.com/ZNetworkW/znpc-servers/wiki/commands#set-path)
* [Conversation](https://github.com/ZNetworkW/znpc-servers/wiki/commands#conversation)
    * [Create Conversation](https://github.com/ZNetworkW/znpc-servers/wiki/commands#create-conversation)
    * [Open Gui](https://github.com/ZNetworkW/znpc-servers/wiki/commands#open-gui)
    * [Remove Conversation](https://github.com/ZNetworkW/znpc-servers/wiki/commands#remove-conversation)
    * [Set conversation](https://github.com/ZNetworkW/znpc-servers/wiki/commands#set-conversation)

***
## Main
> Displays help for the plugin.
* **`/znpcs`**

***
## Create
> To create a NPC.
* **`/znpcs create <id> <type> <name>`**
    * **`<id>`** is the NPC id.
    * **`<type>`** is the NPC type. All NPC types are listed [here](https://github.com/ZNetworkW/znpc-servers/wiki/Others#npc-types).
    * **`<name>`** is the text above the NPC.

**Example:**

   * **`/znpcs create 1 PLAYER jeff`**

***
## Delete
> To delete a NPC.
* **`/znpcs delete <id>`**
    * **`<id>`** is the NPC id.

**Example:**

   * **`/znpcs delete 1`**

***
## List
> To list all the NPCs.
* **`/znpcs list`**

***
## Move
> To Move a NPC to your location.
* **`/znpcs move <id>`**
    * **`<id>`** is the NPC id.

**Example:**

   * **`/znpcs move 1`**

***
## Teleport
> To teleport to a NPC.
* **`/znpcs teleport <id>`**
    * **`<id>`** is the NPC id.

**Example:**

   * **`/znpcs teleport 1`**

***
## Type
> To Change the type of a NPC.
* **`/znpcs type <id> <type>`**
    * **`<id>`** is the NPC id.
    * **`<type>`** is the NPC type. All NPC types are listed [here](https://github.com/ZNetworkW/znpc-servers/wiki/Others#npc-types).

**Example:**

   * **`/znpcs type 1 VILLAGER`**

***
## Lines
> To change text above a NPC.
* **`/znpcs lines <id> <text>`**
    * **`<id>`** is the NPC id.
    * **`<text>`** is the text that will show above the NPC.

**Example:**

   * **`/znpcs lines 1 line-1 line-2`**

***
## Skin
> To Change the skin of a NPC.
### Using username
* **`/znpcs skin <id> <username>`**
    * **`<id>`** is the NPC id.
    * **`<username>`** is the username of the player whos skin will be set to the NPC.

**Example:**

   * **`/znpcs skin 1 Notch`**

### Using URL
* **`/znpcs skin <id> <url>`**
    * **`<id>`** is the NPC id.
    * **`<url>`** is the link to the skin image(should end in `.png` or `.jpg`).

**Example:**

   * **`/znpcs skin 1 http://novask.in/5126623161.png`**

***
## Height
> To change height of the hologram above NPC.
* **`/znpcs height <id> <height>`**
    * **`<id>`** is the NPC id.
    * **`<height>`** is the height that hologram is set to(Default is 1).

**Example:**

   * **`/znpcs height 1 0.75`**
   * **`/znpcs height 1 1.5`**

***
## Action
> To set actions(commands/messages) in a NPC.
### CMD
   * The command is run as the player who clicks the NPC.
* **`/znpcs action add <id> CMD <command>`**
    * **`<id>`** is the NPC id.
    * **`<command>`** is the command that will be executed.

**Example:**

   * **`/znpcs action add 1 CMD menu`**

### CONSOLE
   * The command is run as the console.
* **`/znpcs action add <id> CONSOLE <command>`**
    * **`<id>`** is the NPC id.
    * **`<command>`** is the command that will be executed.

**Example:**

   * **`/znpcs action add 1 CONSOLE eco give %player_name% 10`**

### CHAT
   * To send message as the player who clicked the NPC.
* **`/znpcs action add <id> CHAT <text>`**
    * **`<id>`** is the NPC id.
    * **`<text>`** is the message that will be sent.

**Example:**

   * **`/znpcs action add 1 CHAT sample text`**

### MESSAGE
   * To send message to the player who clicked the NPC.
* **`/znpcs action add <id> MESSAGE <text>`**
    * **`<id>`** is the NPC id.
    * **`<text>`** is the message that will be sent.

**Example:**

   * **`/znpcs action add 1 MESSAGE Welcome`**

### SERVER
   * To send the player who clicked the NPC to another server.
* **`/znpcs action add <id> SERVER <server>`**
    * **`<id>`** is the NPC id.
    * **`<server>`** is the name of server(in the bungeecord config).
> **NOTE:** You need a bungeecord proxy to use this

**Example:**

   * **`/znpcs action add 1 SERVER smp`**

## List Actions
> To list actions set in a NPC.
* **`/znpcs action list <id>`**
    * **`<id>`** is the NPC id.

**Example:**

   * **`/znpcs action list 1`**

## Remove Action
> To remove an action from a NPC.
* **`/znpcs action remove <id> <actionId>`**
    * **`<id>`** is the NPC id.
    * **`<actionId>`** is the action id.
> **NOTE:** You can find the action id using [List Actions](https://github.com/ZNetworkW/znpc-servers/wiki/commands#list-actions) command.

**Example:**

   * **`/znpcs action remove 1 0`**

## Action Cooldown
> To set cooldown for an action in a NPC.
* **`/znpcs action cooldown <id> <actionId> <delay>`**
    * **`<id>`** is the NPC id.
    * **`<actionId>`** is the action id.
    * **`<delay>`** is the cooldown delay in seconds.
> **NOTE:** Cooldown means the delay between using the action again.
> ******** cooldown of 5 seconds will mean that the action can be run every 5 seconds
**Example:**

   * **`/znpcs action cooldown 1 0 5`**

***
## Toggle
> To toggle different settings for a NPC.
### LOOK
   * To toggle if NPC looks towards nearby players or not.
* **`/znpcs toggle <id> LOOK`**
    * **`<id>`** is the NPC id.

**Example:**

   * **`/znpcs toggle 1 LOOK`**

### HOLO
   * To toggle the hologram above the NPC.
* **`/znpcs toggle <id> HOLO`**
    * **`<id>`** is the NPC id.

**Example:**

   * **`/znpcs toggle 1 HOLO`**

### MIRROR
   * To toggle self skin view for a NPC.
* **`/znpcs toggle <id> MIRROR`**
    * **`<id>`** is the NPC id.

**Example:**

   * **`/znpcs toggle 1 MIRROR`**

### GLOW
   * To toggle if the npc has the glow effect.
* **`/znpcs toggle <id> GLOW <color>`**
    * **`<id>`** is the NPC id.
    * **`<color>`** is the color of glowing effect.

**Example:**

   * **`/znpcs toggle 1 GLOW RED`**
   * **`/znpcs toggle 1 GLOW BLUE`**

***
## Equip
> To equip items/armor to a NPC.
* **`/znpcs equip <id> <slot>`**
    * **`<id>`** is the NPC id.
    * **`<slot>`** is slot that the item is equipped in.
    * The <slots> are `HAND`,`OFFHAND`,`HELMET`,`CHESTPLATE`,`LEGGINGS` and `BOOTS`.
> **NOTE:** Hold the item that you want to equip in your hand

**Example:**

   * **`/znpcs equip 1 HELMET`**

***
## Customize
> To customize settings for a NPC.
* **`/znpcs customize <id> <type> <value>`**
    * **`<id>`** is the NPC id.
    * **`<type>`** is the type of customization. All customize methods [here](https://github.com/ZNetworkW/znpc-servers/wiki/Others#all-znpcs-customize-methods).
    * **`<value>`** is the value for the respective customization type.

> **NOTE:** There are different customization type's for different NPC type's. 

***
## Path
> To make a NPC move in a path.
### Create Path
   * To enter path creation mode.
* **`/znpcs path create <name>`**
    * **`<name>`** is path name.

**Example:**

   * **`/znpcs path create test1`**
> **NOTE:** After running this command,Move where you want the npc to move.
>     Then run the exit command shown below.

### Exit Path
   * To exit path creation mode.
* **`/znpcs path exit`**

**Example:**

   * **`/znpcs path exit`**

### Set Path
   * To set path for a NPC.
* **`/znpcs path set <id> <name>`**
    * **`<id>`** is the NPC id.
    * **`<name>`** is path name.

**Example:**

   * **`/znpcs path set 1 test1`**

***
## Conversation
> To setup conversations.
### Create conversation
   * To create a conversation.
* **`/znpcs conversation create <name>`**
    * **`<name>`** is conversation name.

**Example:**

   * **`/znpcs conversation create test1`**
> **NOTE:** After running this command, use the command below.

### Open Gui
   * To open the editor gui for conversations.
* **`/znpcs conversation gui`**

**Example:**

   * **`/znpcs conversation gui`**

### Remove conversation
   * To delete a conversation.
* **`/znpcs conversation remove <name>`**
    * **`<name>`** is conversation name.

**Example:**

   * **`/znpcs conversation remove test1`**

### Set Conversation
   * To set converastion for a NPC.
* **`/znpcs conversation set <id> <name> <type>`**
    * **`<id>`** is the NPC id.
    * **`<name>`** is conversation name.
    * **`<type>`** is conversation type.
    * Available conversation type's are:
        * `CLICK` : Executes when the player clicks the NPC.
        * `RADIUS` : Executes when the player is in set radius from the NPC.
**Example:**

   * **`/znpcs conversation set 1 test1 CLICK`**
   * **`/znpcs conversation set 1 test1 RADIUS`**