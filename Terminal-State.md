# Terminal State (WIP FOR NOW)
Yeah baby, (documentation still wip)

## How to enter it
Type `terminal` in the Main Menu

## How to use it
If you wanna make a mod, you’ll need to make (or edit) a `.txt` file in the `data` named `terminalCharactersList.txt` and then type there all of your characters. 

So the file directory would be like this:<br>
`mods/mod-name/data/terminalCharactersList.txt`, if it isn’t, you’re **f\*cked.**
<br><br>

Then, use one of these for your character’s **action**:
- [Play Song (`song`)](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#playing-a-song)
- [Open URL (`openurl`)](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#action-playing-a-song)

<br>

## Character actions
Still in process, but you still can use them.

In your txt file, add a new line like this:<br>
**[`characterName`](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=characterName%2D%2Daction%2D%2Dargument1%2Cargument2%2Cetc-,charactername,-%3A%20the%20name%20of)--[`action`](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=want%20to%20add-,action,-%3A%20what%20action%20does)--[`argument1,argument2,etc`](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=do%20when%20selected-,arguments,-%3A%20a%20list%20of)** (**`characterName--action--arguments`**)

* **characterName**: the name of the character or item you want to add
* **action**: what action does the engine have to do when selected
* **arguments**: a list of argument splited by «,» defined by the actions under this text.

<br>


<!--
[**Description**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=Example%3A-,description,-%3A%20The%20description%20of)

[**Action name**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=of%20the%20action.-,action%20name,-%3A%20The%20action%20declaration)

[**Arguments**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=action%20declaration%20(String).-,arguments,-%3A%20Optional%20arguments%20for)
-->


### Example:
**Description**: The description of the action.<br>
**Action name**: The action declaration (**String**).<br>
**Arguments**: Optional arguments for the engine to specify.<br>


### (Action) Playing a song
[**Description**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=Example%3A-,description,-%3A%20The%20description%20of) Plays a song at a specified difficulty.<br>
[**Action name**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=of%20the%20action.-,action%20name,-%3A%20The%20action%20declaration) `song`<br>
[**Arguments**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=action%20declaration%20(String).-,arguments,-%3A%20Optional%20arguments%20for) `difficulty` (MUST BE A **NUMBER**, **STILL WIP**)<br>


### (Action) Open URL
[**Description**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=Example%3A-,description,-%3A%20The%20description%20of) Opens an specified URL.<br>
[**Action name**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=of%20the%20action.-,action%20name,-%3A%20The%20action%20declaration) `openurl`<br>
[**Arguments**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=action%20declaration%20(String).-,arguments,-%3A%20Optional%20arguments%20for) `link` (**String**)


### (Action) Open URL and close game
[**Description**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=Example%3A-,description,-%3A%20The%20description%20of) Opens the specified URL and after a specific amount of seconds crash the game.<br>
[**Action name**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=of%20the%20action.-,action%20name,-%3A%20The%20action%20declaration) `openurl and explode`<br>
[**Arguments**:](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#:~:text=action%20declaration%20(String).-,arguments,-%3A%20Optional%20arguments%20for)
- URL (**String**): The URL to open.
- Seconds (**Float**): Amount of seconds to wait before closing the game.
