## Syntax Overview
Ibralogue's syntax is extremely simple as it is built for readability and ease of use.

### Basic Dialogue

`~` is used to denote the speaker's name  
`-` is used to denote a sentence.  

 These sentences can be stringed together like so:
```
- Hi.
- How are you?
- Hope you're well.
```
`!` is used to denote additional metadata and special expressions. As of now, it is only for character portraits and is used like so
```
~NPC
!"Images/CharacterPortraits/NPC/Smiling.png"
```

`#` is used to denote comments. There are no multi-line comments.
```
#This is the moment where the fight gets heated up
~NPC
-Time to die.
```

### Global Variables
Global variables allow for predefined variables that can be used in dialogues for things like player names and other options that can be chosen or changed at runtime. They would be defined in the code like so:
```cs
private void Awake() =>
    DialogueManager.GlobalVariables.Add("PLAYERNAME","Ibrahim");
```
and would be used in `.ibra` files like so:  
```
~NPC
-Hi, %PLAYERNAME%.
```
### Function Invocation
Static functions can now be invoked directly from Ibralogue! To set up a static function to be recognized by Ibralogue, add the `DialogueFunction` attribute like so:
```cs
[DialogueFunction]
public static void Die() 
{
    Debug.Log("Dead.");
}
```
...and invoking the function is extremely simple! It would look something like this
```
~NPC
-Time To Die.
Die()
```

## Styling Guideline
Characters are allowed to have or not to have spaces between them and the information they represent, however whichever style is chosen must stay consistent throughout all dialogue files: 

✔️  
`~ NPC`  
`- Hello`  

❌  
`~NPC`  
`- Hello`

Global Variables must be in UPPERCASE.  
 
✔️  
`~NPC`  
 `-Hello, %PLAYERNAME%`  
❌  
`~NPC`  
  `-Hello, %playername%` 