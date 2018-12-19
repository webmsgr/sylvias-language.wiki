# Commands:

```
static: Put some string on the context
invar: Take what is in context and put it into a variable
print: print stuff
input: put input from user into context
import: Import python code to add new commands.
$const: not really a command, is replaced with the current constant.
concat: Concat Things.
jump: jump (only available in parsemultiple or parsefile)

```
For a import example [click here](https://github.com/webmsgr/sylvias-language/blob/master/input_command.py)
# Functions:

```
addCommand(name,function,argcount,passcontext) Add a new command
parseSingle(command,context) Parse
parsemultiple(list) Parse Multiple lines
parsefile(filename) Parse a File
importFunc(name) import a pythonfile to add commands
listtostr(list) convert a list into a string (["hi","there"] -> "hithere")
error(message) Do a error
```