## Syntax Overview
Ibralogue's syntax is extremely simple as it is built for readability and ease of use.

### Basic Dialogue
Enclose text in square brackets to define speaker names. Anything below that is part of the same sentence until the next
speaker name is reached, for example:
```
[NPC]
Hi!
How are you?
```
To move a sentence to the next `Dialogue`, just use the same speaker name again.
```
[NPC] 
Hi!
[NPC]
How are you?
```
### Invocations
Invocations are a very powerful feature in Ibralogue. They allow you to invoke static functions directly from Ibralogue, and also to define character protraits. they are enclosed like so: `<<Foo>>`. If the first argument of an invocation is not supplied, it will automatically be inferred as a function invocation.

#### Function Invocation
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
[NPC]
Time To Die.
<<Die>>
```
#### Image Invocation
Character portraits are really important in a lot of story games, and Ibralogue cant forget them. Ibralogue makes use of [Resources.Load](https://docs.unity3d.com/ScriptReference/Resources.Load.html) to load images directly from dialogue files.

To use Image invocations, make a Resources folder anywhere in your project and then specify directories relative from that folder in the dialogue file. For example:
- With a file located in `./Assets/Sprites/Resources/CharacterPortraits/AvaSmiling.png`, do:

```
[Ava]
<<Image,CharacterPortraits/AvaSmiling.png>>
It's a beautiful day outside!
```

### Global Variables
Global variables allow for predefined variables that can be used in dialogues for things like player names and other options that can be chosen or changed at runtime. They would be defined in the code like so:
```cs
private void Awake() =>
    DialogueManager.GlobalVariables.Add("PLAYERNAME","Ibrahim");
```
and would be declared in `.ibra` files like so:  
```
[NPC]
Hi, %PLAYERNAME%.
[%PLAYERNAME%]
Hi. What's up?
```
### Comments
`#` is used to denote comments. There are no multi-line comments.
```
#This is the moment where the fight gets heated up
#TODO: Hook up static event function.
[NPC]
Time to die.
```