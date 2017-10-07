Using TRAC
-------------------------------------------------------------------------------

Each TRAC command starts with one or two hash characters, and are surrounded by parentheses, like so:
  
    #(PS,Hello World!)
    #(DS,test,##(RS))
  
The first word after the open parenthesis is the command, while the other words after are the arguments.  The commands above will print "Hello World!" and then set the variable "test" to whatever you type in.  A complete list of TRAC commands appears later in this file.
  
You can either enter TRAC commands in a file and have the file executed, or type them in at the command prompt while in the TRAC interpreter.  Either way, to let the parser know that you're ready for it to execute the command, you must end the command with a single quote, known as the meta character.  The meta character should not appear within comments, nor within protecting parentheses.

TRAC was originally written for a teletype - a computer attached to a typewriter.  Whatever you typed would be printed on a piece of paper, not a screen, so there was no such thing as backspacing over your mistakes.  So working at the prompt is going to be different from what you're used to. The "\" character will tell TRAC to ignore the last character you typed and the "@" character will tell TRAC to ignore everything you've typed.  So if you type the following:

 	#,\(,@#(O\Ps\S,Hello)

the TRAC interpreter will see this:

  	#(PS,Hello)

Also, the enter key will not make a command be executed.  Instead the meta character will, as explained above.  So the following is valid TRAC, and will print two new lines:

  	#(PS,(
  	
  	))

Text can be mixed freely in TRAC code files, and will be ignored.  If you want some code to be ignored, just protect it with parentheses, like so:

    (
    #(PS,This will not be printed)
    )

TRAC does not do a lot of error checking.  If you give it a command it doesn't recognize, it will ignore it.  You can take advantage of this by using the empty command to create comments in scripts:
  
    #(, This will also not be executed)'
  
Although the command above is executed, since it doesn't exist as a valid command it will be replaced by the empty string when it's processed.
  
There are three syntactic groupings in TRAC:
  
* Active Command
    * Starts with single hash character, delimited by matching parentheses
    * Result is result of TRAC or user defined command
    * Result is rescanned for more commands
* Neutral Command
    * Starts with two hash characters, delimited by matching parentheses
    * Result is result of TRAC command
    * Result is not scanned again
* Protected Parentheses
    * Delimited by matching parentheses
    * Result is text between parentheses
    * Result is not scanned again
  
There's one last concept about TRAC that needs to be reviewed.  When the TRAC command DS gives a name to a string, that defined string is called a form.  Each form has a form pointer, that points to a character in the string.  Different commands will return what the form pointer is pointing to and then increment the form pointer.  What is returned and how the form pointer is incremented depends on which command is called.  

