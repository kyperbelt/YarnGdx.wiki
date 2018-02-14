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

Options are great, but if your node is not that big it could be cleaner and easier to read the flow of conversation if we can keep the options and answers in the same node. For this we can use Shortcut Options:

```
Jon: Hey, are you feeling ok?
-> yeah, why do you ask?
    Jon: Oh, you just look a bit down.
-> no
    Jon: Ok.
Jon: I'll talk to you later.
```
When this is ran, YarnGdx will behave just as if this was all broken up into multiple nodes. 

You can also give these shortcut options conditions, which can add another layer of interactivity by making options only appear if certain conditions are met:

```
Cashier: What would you like?
-> Some gum please <<if $money >= 3>>
    Cashier: Excellent choice!
-> A Jack Daniels !<<if $money >= 12 and $age > 21>>
    Cashier: Hmmm. Having a bit of a party are we?
-> Nothing.
Cashier: Thank you for shopping with us!
```
Notice that in the last shortcut option, we didn't have any text attached to it. If the user selected the last option `"Nothing."`, then the next line to appear would be `"Cashier:Thank you for shopping with us!"`.

Shortcut options can be nested an unlimited amount of times, but like nesting in any language - too much can cause readability problems.

## Commands
Showing lines and giving the user options is great, but sometimes you might want to do something extra - like "change player sprite to sadface" or "move player to 22,25". You can use commands for this like so:

```
<<change player sprite to sadface>>
``` 
Any text inside the double-chevrons will be sent directly to your game as a String. It is up to you to decide how you will use this string. 

Yarn has a special command called `stop`. If you include `<<stop>>` in your node, The entire conversation will stop. 

## Variables and If Statements
You can store values in variables. To do this, use the `set` command:
```
<<set $dead to true>>
```
You can check the value of a variable using the `if` command:
```
<<if $dead is true>>
    You are dead!(This will only appear if dead is equal to true).
<<endif>>
```

## Expressions and Types
There are four different types of values in Yarn. They are `String`, `Number`, `Boolean`, and `Null`.
- Strings contain text.
- Numbers are floating-point numbers.
- Booleans are either true of false
- Null means no value.

Yarn will automatically convert between types for you. For example:

```
<< if "hello world" == "hello world">>
    The two strings are identical!
<<endif>>

<<if 1+2+"sup" == "3sup">>
    Strings get joined together with other values!
<<endif>> 
``` 

As you can see doing math in yarn is simple. Here is how it looks using variables:
```
<<set $score = 1>>
<<set $score = $score + 1 >>
```
Normal Order of Operations are followed, but using brackets will increase your readability( ͡° ͜ʖ ͡°). Your future self will thank you!

You can also do this inside an `if` command like so:
```
<<if $score > 10>>
    Your score is more than 10!
<<endif>>
```
BUT WAIT! there is more. You can do more complicated stuff like this:
```
<<if $gems_collected == $total_gems and $time_remaining > 0>>
    You win!
<<elseif $gems_collected < $total_gems and time_remaining > 0>>
    You need more gems!
<<elseif $time_remaining <= 0>>
    You ran out of time!
<<endif>> 
```
## Functions

You can call functions in your `if` commands. For example, YarnGdx provides a function called `visited` that takes in one parameter(`The name of the node to check`); It returns true or false depending on whether or not the node you specified has been ran.
```
<<if visited("Ship")>>
    We already came to the ship!
<<endif>>
```

You can't define your own functions inside Yarn itself, but they can be added at run-time. See [Custom Commands and Library Functions](https://github.com/kyperbelt/YarnGdx/wiki/CustomCommands-&-Library-Functions) for more information. 

## Operator Synonyms

### Assignment
| word | symbol
|:---:|:---:|
| `to` | `=` |

### Comparison
| word | symbol
|:---:|:---:|
| `and` | `&` |
| `le`  | `<` |
| `gt`  | `>` |
| `or`  | `\|\|` |
| `leq` | `<=` |
| `geq` | `>=` |
| `eq`  | `==` |
| `is`  | `==` |
| `neq` | `!=` |
| `not` | `!` |