# Terminal State (WIP FOR NOW)
Yeah baby, (documentation still wip)

## How to enter it
Type "terminal" in the Main Menu

## How to use it
If you wanna make a mod, you’ll need to make (or edit) a `.txt` file in the `data` named `terminalCharactersList.txt` and then type there all of your characters. 

So the file directory would be like this:<br>
`mods/mod-name/data/terminalCharactersList.txt`, if it isn’t, you’re **f\*cked.**
<br><br>

Then, use one of these for your character’s **action**:
- [Play Song (`song`)](https://github.com/miksel1/FNF-ScrewedEngine/wiki/Terminal-State#playing-a-song)

<br>

## Character actions
Still in process, but you still can use them.

In your txt file, add a new line like this:<br>
`characterName--action--argument1,argument2,etc`

* **characterName**: the name of the character or item you want to add
* **action**: what action does the engine have to do when selected
* **arguments**: a list of argument splited by «,» defined by the actions under this text.

<br>

### Playing a song
**Description**: plays a song at a specified difficulty.<br>
**Action name**: `song`<br>
**Arguments**: `difficulty` (Int)<br>