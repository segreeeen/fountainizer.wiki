## Fountainizer Syntax
For the most part, the syntax compatible woth fountainizer, is the Fountain syntax (found here: http://fountain.io/syntax) but of course we couldn't resist to put some of our own ideas in the pot.
As of yet, it's not much, but there will be more in the future.

### Character Name Abbreviation 
To some (extremely lazy) people (like me) it seems annoying, to write a Charactername in all UPPERCASE, (because it's slightly more work to hold down shift while typing, and ... it's just annoying.) we came up with a solution to that problem... 

Abbreviations!!! (because there is no such thing as autocompletion in "Editor" or "GEdit" for example.) 

How it works: 

CHARACTERNAME := char

defines "char" as an abbreviation for CHARACTERNAME (which is shorter and, well :P)
an Example:

    CHARACTERNAME := char
    Hi!
    
    BERT := b
    Hi!

so now, that might seem lazy, but actually, if you NOW feel like it you can be a lot more lazy, e.g.:

    char := c
    What are you doing?
    
    b
    oh nothing really, what about you?

of course using only a single character as charactername doesn't add to the readability of the raw script. But anyway, you can define as many abbreviations as you like, and you also can abbreviate abbreviations (which of course will be substituted by the original Charactername).

What you can't do (as of yet) is make abbreviated names bold, by that I mean doing things like

    *b*
    Hey, where are you going?

this will just not work and will be interpreted wrongly. What you can do however, is:

    *FATCHARNAME* := fatso
    I'm fat.

but this is not really recommended yet, because there is a bug that let's the charactername 
    *FATCHARNAME*
including the asterisks in the characterpage... But well, you may use it anyway.
    






