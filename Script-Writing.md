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

# Commands

