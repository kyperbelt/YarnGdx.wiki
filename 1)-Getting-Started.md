After you have included [YarnGdx](https://github.com/kyperbelt/YarnGdx) in your project The next step will be to make sure you have everything you need in order to begin creating interactive dialogues. I will be referring to the files created for use with this library as programs,scripts or dialogues. 


## Tools
These are tools you are able to use to make creation of yarn dialogues much easier.
- [Yarn Editor](https://github.com/InfiniteAmmoInc/Yarn#builds)

## Prerequisites
A list of things that you will need in order to create working Yarn Dialogues.
- Knowledge of the [Yarn Language](https://github.com/kyperbelt/YarnGdx/wiki/Yarn-Language)

## Creating A Dialogue
in order to run your yarn dialogues you must first create a Dialogue object. The main things to keep in mind are:

- Dialogue Contains Your Yarn Nodes.
- Nodes Contain your lines/commands/text.
- Result Objects are produced by the dialogues internal virtual machine.
- You use Results in order to interface with your game in any way you desire.


To create a dialogue you must pass on a [Continuity](https://github.com/kyperbelt/YarnGdx/wiki/Access-and-Continuity) to through the Dialogue constructor. The library provides you a default implementation called DialogueData but you can extends this or make your own.

Example:

```java
    
    //this creates a new data storage/continuity
    DialogueData data = new DialogueData("test_data");

    //create a new dialogue with the continuity provided
    Dialogue dialogue = new Dialogue(data); 

``` 

## Loading Dialogues

Once your dialogue is created you are ready to start using that bad boy to run your Yarn programs - but first lets load some programs into it. Some things to note:

- You can load more than one program into a dialogue. 
- You can load programs from a String or a file.
- There are several formats supported including Json,yarn and [Twine - .twee](http://twinery.org/) format.

Example:
```java
    //loading from file
    dialogue.loadFile("FilePath",false,false,null); 
    //the parameters are loadFile(path,showtokens,show_parse,only_consider)
    //Note: the only consider should be left null unless you are only trying 
    //to load a single node from the file. 
    
    //loading from string
    dialogue.loadString("YourText","NameOfYourText",false,false,null);

    //the params are similar only you put the contents of your nodes inside the text parameter
    //and the name of the file is arbritrary name to use for logging purposes 
    //the rest of the params are the same as loadFile
    //loadString(text,filename,showtokens,showparse,onlyconsider)

```

## Using Results

Now that you have your programs loaded up into the dialogue you are going to want to do something with them. The way the dialogue currently works is you ask it for results and if it doesn't currently have any it will try to generate them by stepping through instructions in its Virtual Machine.

Once a result is generated it is up to you as the programmer to check what kind of result it is and use it. 

There are currently four types of results generated and they are as follows:
- **LineResult** - text lines of dialogue
- **OptionResult** - set of options for that requires a choice to be made
- **CommandResult** - custom commands that must be parsed by the programmer
- **NodeCompleteResult** - spat out when the current node is complete(Note: nodecomplete results don't necessarily mean end of execution)

Before you can start polling results from the dialogue you must start the dialogue. If no node is passed in as the parameter then the **default** node `"Start"` will be used._(This assumes you have a node named start in your program)_.
You should not continuously call the start method _(will cause a reset)_. 

Example:
```java
    //check to make sure that the dialogue is not running and we should talk
    //note: sometimes the dialogue will stop running if it is waiting for 
    // you to make an option selection - 
    if(dialogue.isRunning() == false && should_talk_to_dude == true){
        dialogue.start("Dude"); //starts the dialogue at a node called Dude
    }
```

Once that the dialogue is started it is entirely up to you to decide how you poll your Dialogue for results. In the background every time you poll a result the Virtual Machine will run instructions until it finds the appropriate result.

Here is a simple Example:

```java
    //class variables
    LineResult line;
    OptionResult option;
    //-------------------------
    
    //in your update method-----

    //check if next result is a command
    if(dialogue.isNextCommand()){
        CommandResult command = dialogue.getNextAsCommand();
        //arbitrary code to execute command
        //here well just print it out to console
        Gdx.app.log("Command:",command.getCommand());
    }

    //check that the current line is null and that the next result is a line
    if(line == null && dialogue.isNextLine()){
         line = dialogue.getNextAsLine(); //get the next result as a line
    }

   //check that there currently is no options and next result is options
   if(options == null && dialogue.isNextOptions()){
        option = dialogue.getNextAsOptions();
   }

   //check that there is no line and next result is node compelte
   //usually this means there is nothing executing
   if(line == null && dialogue.isNextComplete()){
       dialogue.stop(); //stop the dialogue if it is already not stopped

       //set some other arbitrary variable
       talking = false;
   }
```

Note that this is only one of the several different ways you can go about doing this. Depending on what you are trying to achieve you can modify this to your liking. This library makes no assumptions about how you will use the results it provides you. For a more in depth look check this [Test Class](https://github.com/kyperbelt/YarnGdx/blob/master/core/src/tests/YarnLibgdx.java).



