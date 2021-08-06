## Syntax Overview
Ibralogue's syntax is extremely simple as it is built for readability and ease of use.

`~` is used to denote the speaker's name  
`-` is used to denote a sentence.  

 These sentences can be stringed together like so:
```
- Hi.
- How are you?
- Hope you're well.
```
`!` is used to denote additional metadata. As of now, it is only for character portraits and is used like so
```
~NPC
!"Images/CharacterPortraits/NPC/Smiling.png"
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