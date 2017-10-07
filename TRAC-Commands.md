TRAC Commands
-------------------------------------------------------------------------------

Each command takes some action and then returns a string as a result.  
  
# **Basic Commands**

### DS _Define String_ `#(DS,name,value)` Result:  Empty string  

Defines a string, giving it a name and storing it in form storage. Strings that have been given names are called "forms".  Strings that have TRAC commands in them are called "scripts".  
     
When you define a script, remember to protect its definition with parentheses or you will end up running the script before it's named.
     
            #(DS,value,#(AD,a,5))
            #(DS,value2,(#(AD,a,5)))
     
Above `value` has been set to 5, since strings without numeric characters in them are considered equal to zero.  The `value2` on the other hand, has been set to `#(AD,a,5)` so later, if we put in a value for `a`, it will be able to calculate something.
     
### SS _Segment String_  `#(SS,name,arg1,arg2,...)`  Result: empty string
  
Break a defined string into segments, using the given arguments.  Each argument is searched for in turn, and if found in the named string, a numbered hole is punched in the string where the argument was found.  The parts of the string between the holes are called segments, and the holes themselves are called segment gaps.  Using the defintions from above:
     
            #(DS,value2,(#(AD,a,5)))
            #(SS,value2,a)
     
Now the form value2 has a hole where the "a" was, which can be filled with whatever we want when we call it using the next command.
     
### CL _Call_  `#(CL,name,arg1,arg2,...)` Result:  Value of form with gaps replaced by given arguments
  
Retrieve a form, replacing any segments gaps in it with the arguments provided.  Taking the commands from above as before:
     
            #(DS,value2,(#(AD,a,5)))
            #(SS,value2,a)
            #(CL,value2,5)           ==> result 10
            #(CL,value2,121)         ==> result 126
            #(CL,value2,#(ML,2,7))   ==> result 70	
            #(CL,value2)             ==> result 5 (gap replaced by empty string which has a value of zero)
     
Also, we can call this command neutrally to see what the value of a form is.  
     
     	    ##(CL,value2,--arg1--)	==> result( #(AD,--arg1--,5) )
     
### HL _Halt_  `#(HL)`  Result:  Empty string
     
Stop the TRAC processor.  
     

# Console I/O

### PS _Print String_  `#(PS,value)`  Result:  Empty string
     
Prints the given value to the console.  Unless the value is protected by parentheses, any carriage return or linefeed character in it will be stripped.  All other control characters can appear in the value however, including ANSI escape codes for controlling the terminal.
     
### RC _Read Character_  `#(RC)` Result:  Character read
     
Read a single character from the keyboard.  Any character can be entered this way, include parentheses, the meta character and the two editing characters.

### RS _Read String_  `#(RS)`  Result:  Value read
     
Read a string from the keyboard, up until the meta character is pressed. The string may have any character you can type at the keyboard, with the following exceptions:
     
* Edit character \	erases previous character from string
* Edit character @	erases entire entered string
* Meta character	ends input
     
The meta character is normally set to single quote but you can change it to another character using the following command.
     
### CM _Change Meta_  `#(CM)` Result:  Empty string
     
Change the meta character to a different character.  Once it's changed all input will use the new meta character until you call this command with a different value.  You can even change the meta character to the enter key if you wish.

# Form Reading
  
### CC _Call Character_  `#(CC,name,eos)`  Result:  Next character of form or eos value if at end of string
  
Returns the next character of the form and increments the form pointer by one.  If the form pointer is at the end of the string, the eos value is returned.  This is used to read a form character by character.
     
### CN _Call N Characters_  `#(CN,name,n,eos)`  Result:  Next n characters of form or eos value if at end of string
     
Returns "n" characters from the string and increments the form pointer by the same amount.  The "n" can be positive or negative.  When "n" is negative the characters are read from before the form pointer, but are still returned in the orginal order they are in the string.  So for example:

            #(DS,alpha,abcdefghijklmnopqrstuvwxyz)
            #(CN,alpha,5)           <= result is abcde, form pointer points to "f"
            #(CN,alpha,-2)          <= result is de, form pointer points to "d"
            #(CN,alpha,20)          <= result is defghijklmnoprstuvwx, form pointer points to "y"
            #(CN,alpha,10,*over*)   <= result is yz, form pointer points at end of string
            #(CN,alpha,5,*over*)    <= result is *over*, form pointer points at end of string

You can check if the form pointer is at the beginning or end of the string without moving the pointer by using -0 or 0 as the number of characters respectively.  For example:
     
            #(CN,string,-0,begin) <= returns "begin" if you're at the beginning of the form, and an empty string otherwise
            #(CN,string,0,end)    <= returns "end" if you're at the end of the form and an empty string otherwise
  
### CS _Call Segment_  `#(CS,name,eos)` Result:  Next segment of form or eos value if at end of string
     
When you punch holes in a form with the SS command, text between the holes is called a segment.  This command calls up each segment in turn, and then returns the eos argument when the form pointer is at the end of the form.  For example:
     
            #(DS,list,2;5;13;7;12)
            #(SS,list,;)	<= each number is now in an individual segment
            #(CS,list)		<= "2"
            #(CS,list)		<= "5"
            #(CL,list,/)	<= "13/7/12"
     
A gotcha to watch out for - if a segment gap starts the form, an empty string will be returned for the first call.  For example:
     
            #(DS,name,<first> <middle-init>. <last>)
            #(SS,name,<first>,<middle-init>,<last>)
            #(CS,name)         <= empty string
            #(CS,name)         <= single space
            #(CS,name)         <= ". "
            #(CL,name,Smith)   <= last segment gap is numbered three and no third argument was given, so empty string is returned
  
### IN _In String_ `#(IN,name,value,eos)` Result:  String preceeding found value or eos value if at end of string

The IN command searches for a string in the given form starting at the form pointer.  If the value is found, this command returns everything between the form pointer and the found string, and then the form pointer is moved beyond the found string.  If the value is not found, the eos value is returned and the form pointer is unchanged.
     
This command can also be used to test if a form with a given name exists.  Let value be the empty string, something that will never be found in an existing form.  
     
            #(IN,x123,,exists)
       
If a form with the name x123 exists, "exists" will be returned.  Otherwise the empty string will be returned since the form doesn't exist.
     
### CR _Call Return_  `#(CR,name)` Result:  Empty string
     
This command moves the form pointer back to the start of the form.  There is no corresponding command that moves the pointer to the end of the form.

# Form Storage

### LN _List Names_  `#(LN,delimiter)`  Result:  List of form names delimited by given delimiter
     
This command lists the names of all defined forms using the given delimiter.  Two examples, using space and newline as delimiters:
     
            #(LN, )scrub count times backslash space return tab escape ...
            #(LN,(
            ))
            scrub
            count
            times
            ...
  
### DD _Delete Definition_  `#(DD,name1,name2,...)` Result:  Empty string
  
Deletes the named definitions.  If one of the names doesn't correspond to an existing definition, it's ignored.
     
### DA _Delete All_  `#(DA)`   Result:  Empty string
  
Delete all defined forms.
     
### SB _Store Block_  `#(SB,block-name,form-name1,form-name2,...)`  Result:  Empty string
  
Saves the given forms in a file with the given name and an extension of .trl in the default save directory.  The file format will be a text file with TRAC commands in it for defining, segmenting and possibly moving the form pointer of the given forms.  The listed forms will be removed from the list of definitions, and a new form will be created, with the same name as the block name.  This form will be used in the following command.
     
### FB _Fetch Block_  `#(FB,block-name)`  Result:  Empty string
     
Reads the file defined by the given form and loads all TRAC commands in that file.  The file can either have been created by the SB command above or created by hand using an editor.  
     
# Integer Mathematics

Numbers in TRAC are just strings; they are just read in a special way.  Any leading non-numeric characters are ignored, so numbers can have descriptive prefixes, like "apples5" or "salary-john:150000".  Numbers have an optional sign, and then a string of digits.  A string without any digits in it is interpreted as a zero.
  
### AD _Add_  `#(AD,n1,n2)` Result:  Sum of n1 and n2
  
Add two numbers.  The prefix for n1 will be copied to the result.
     
### SU _Subtract_ `#(SU,n1,n2)`  Result:  Difference of n1 and n2
     
Subtract two numbers.  The prefix for n1 will be copied to the result.
  
### ML _Multiply_ `#(ML,n1,n2)`  Result:  Product of n1 and n2
  
Multiply two numbers.  The prefix for n1 will be copied to the result.
     
### DV _Divide_ `#(DV,n1,n2,z)`  Result:  Quotient of n1 and n2, or z if n2 is zero

Divide n2 into n1.  TRAC truncates down, so for instance, -7 / 3 is -3. If n2 is zero, the z parameter is returned.
     
# Octal Mathematics

Bit operations are done on octal numbers in TRAC.  Unlike integers, octal numbers do not carry a non-numeric prefix.  TRAC also does not have a word size defined, so octal numbers can be of arbitrary length.  This means the shift and rotate commands will work with the bits you have given them, instead of working within a fixed word size.
  
### BU _Bit Union_ `#(BU,o1,o2)` Result: Bitwise OR of two octal numbers.
     
### BI _Bit Intersection_  `#(BI,o1,o2)` Result:  Bitwise AND of two octal numbers.
     
### BC _Bit Complement_  `#(BC,o1)`  Result:  Bitwise complement of octal number.
     
### BS _Bit Shift_  `#(BS,o1,n1)` Result:  Bit shift of octal number by the decimal number given.
     
### BR _Bit Rotate_  `#(BR,o1,n1)`  Result:  Bit rotation of octal number by the decimal number given.

# Debugging

### PF _Print Form_  `#(PF,name)`  Result:  Empty string
     
Print the value of a form, with indicators to show where the form pointer is and where the segment gaps are.  For example:
     
            #(DS,form,abcdefghijklmnop)
            #(SS,form,c,f,j)
            #(CS,form)  ==> ab
            #(CS,form)  ==> de
            #(CC,form)  ==> g
            #(PF,form)  ==> ab<1>de<2>g<^>hi<3>klmnop
     
### TN _Trace On_  `#(TN)` Result:  Empty string

Turns trace on.  When trace is on, every time TRAC is ready to execute a string, it will display it first, and wait for your response.  The string will be displayed in a special form, delimited by slashes instead of parentheses and with asterisks separating arguments instead of commas.  If you want to execute the command, press enter, and the next command will be displayed to you.  If you want to quit, press any other key and the TRAC processor will be cleared and the idle string will be reloaded.  The idle string is the following TRAC command:
     
            #(PS,#(RS))
     
This reads a string, executes it, and prints the result.  This is loaded on startup, whenever a serious error occurs, and when you exit from trace.
     
### TF _Trace Off_  `#(TF)`  Result:  Empty string

Turn tracing off.  You can debug certain sections of code by surrounding it with a trace on and trace off command.  


