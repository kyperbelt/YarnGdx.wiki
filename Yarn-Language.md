this will be a run down of the yarn language syntax. for a more complete example [Check out the Yarnspinner docs](https://github.com/thesecretlab/YarnSpinner/blob/master/Documentation/YarnSpinner-Dialogue/README.md)

## Breakdown
  Yarn is a fascinating language and a powerful tool for creating interactive [dialogues](http://www.dictionary.com/browse/dialogue) in your games. It is simple enough that almost anyone can get started writing right away, but extensive enough that those dedicated few will be able to use it in ways that few even thought possible. Yarn consists of several different types of statements that come together to create something amazing. 
They are as follows:

- [Lines](#lines)
- [Options](#options) 
- [Shortcut Options](#shortcut-options)
- [Commands](#commands) 
- [Variables and If Statements](#variables-and-if-statements)
- [Expressions and Types](#expressions-and-types)
- [Functions](#functions)
- [Operator Synonyms](#operator-synonyms)

## Lines
 In Yarn all your dialogue data is stored in 'node'. Each node has a title - tags and a body. The body is the part that contains all the juicy bits that get used by your game. The simplest and most crucial one being lines of dialogue. Which are delivered one by one and are newline (`\n`) delimited.

They look like this:
```
 Kevin: Hey, Welcome to the YarnGdx wiki! I'm a Character in a dialogue. 

 Kevin: Isn't this exciting!?!

 Ben: Woah Kevin! You need to calm down bro.
```
## Options

To link a node to another node, you provide options for the end User to choose from. Options look like this:
```
 [[Escape the Lab|EscapeLab]]
 [[Enter Chamber|EnterChamber]]
```

Options contain two parts: the label, which is shown to the user, and the name of the node that we should go to when the user chooses this option. The label and the node name are separated by a vertical bar (`|`).

You don't need to give the option a label and instead simply use the node name:

```
 [[EscapeLab]]
```

If an option has no label, Yarn will automatically jump to the node when the line is reached, and it won't show any other options to the player. 

When there are no more lines in a node to be displayed the dialogue system gives your game a list of options. You then let the user choose an option, and continue loading more lines one at a time. 

If there are no options when the end of a node is reached, then the dialogue will be considered finished and you will receive a NodeComplete result. 

## Shortcut Options

## Commands

## Variables and If Statements

## Expressions and Types

## Functions

## Operator Synonyms
