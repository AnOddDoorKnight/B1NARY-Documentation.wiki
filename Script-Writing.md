# The Basics

Script-writing in B1NARY's engine revolves a main thing: It is per line-by-line basis. This means that if you put a next line, it will be treated as a different line, similar to something like python.

Taking a look at this, it should look like:
```
{command}
Dialogue
Speaker::
[Happy]
Other dialogue
```

Additionally, most lines will simply allow the stream of lines be continued until it hits the non-passable line. Something like Speakers and Expressions will be freely skipped within the same frame, while Speaking or standard lines will not. For commands, it will show a special override in its documentation.

### Standard Lines

This is simply just simple text that characters on-screen talks about. Think of it as subtitles.

Example: This shows the same character named ExampleCharacter speaking 3 times.
```
ExampleCharacter::
Bruh,
Did you speak abt food?
Cringe
```


### Speakers 

Whenever you activate a character in script via a command which is later on mentioned, you will need to assign them to actually let them speak. Typically assigning their name with some specialized speech boxes and allowing their voice to be controlled with its built-in voice assigning feature, along with setting the selected setting on internally. 

Additionally, this allows you to target the selected character with some commands without explicitly mentioning them. The Expression custom writing is a good example.

Here are a few examples:

1. 

```
Asterella::
I Am Alive!
```

This sets the speaker to Asterella, and says `I Am Alive!` right afterwards.

2.

```
Speaker1::                
I like pineapple on pizza!
Speaker2::                
[Angry]                   
Speaker1::                
[Surprised]               
What's with that face?    
```

Speaker1 says some unforgivable war crimes, and this greatly displeases Speaker2, and this displays an angry expression. But because the script simply changes the emotion when Speaker2 is changed, it will not stop until it switches back to Speaker1, where speaker1 will be surprised and say the next line.

### Expressions

This emits a special command with different syntax that typically exclusively just changes the current speaker's expression.

```
Speaker1::
[Happy]
```

This changes the speaker named `Speaker1`'s expression with `Happy`. 

### Commands

For most things, this is your bread and butter for what is going on the screen. You can do basic things like changing commands, or do more fancy stuff like pushing buttons or causing some special popups that the player has to interact with to progress. 

Here is a basic command:

`{setbool: boolName, true}`

Using the player's current saved data, it will set an on/off switch named `boolName`, and with the additional argument provided `true`, it will be turned on. This can also work for parameterless values like `{stopOnLine}`, where it simply acts like a speech, but doesn't say anything.



# Blocks
For using stuff like booleans and conditions to make the story different based on how players answer questions and choices, you will need to understand blocks. Blocks in B1NARY has a starting line, 1 starting bracket and 1 ending bracket, with additional lines of text in the middle. The basic blocks that you are typically given with is the If block and the Choice block.

An If Block looks like this:

```
{if: boolName}
{
    Speaker1::
    Haha poopoo
}
```

using the boolean provided earlier that is stored in the player's save file or data, it will try to change the speaker and say the line.

### If Block

text

### Choice Block

text
