# Introduction
*Node: This is written for people who have at least some experience with programming!*

MeowScript is an interpreted dynamically typed, lexical scoped scripting language.

The purpose of MeowScript is to be used as an automation tool or for small projects.

## Lexing
The tokens in MeowScript are separated by spaces, taps and special characters.  
For example, this text:
```
name(Name 134)     "some text" {
	more text
}
```  
will be lexed to:  
```  
name,(Name 134),"some text",{more text}
```
### Comments
Line-comments can be made using the `#` character, and multi line-comments using `##` to capsule them.  
For example:
```
# This is a line-comment.

##
This is a multi line-comment.
This line is still a comment.
##
```

## Parsing

### Parsing Types
The parser analyzes the tokens and assigns each one a type.  
These types are:

 - Number
 - String
 - List
 - Function
 - Command
 - Compound
 - Name
 - Expression
 - Argumentlist
 - Operator
 - Module
 
 #### Number
 Any integer or float.  
 To make it a negative number, you need to put it into `()`  
 Possible numbers:
 ```
 1
 42.001
 (-34.60)
 ```
 
 #### String
 Any characters in quotes (`""`)  
 Possible strings:
 ```  
 "Hello, "
 " World!"
 " Bye World! "
 ```
 
 #### List
 A list of token with the types: `Number`, `String`, `List`  
 Possible lists:
 ```
 [1,2,3]
 ["This","looks","cool!"]
 [[1,2],[3,4],[5,6]]
 [1,"2",[3]]
 ```

#### Function
Any already defined function's name.

#### Command
Any built in command's name.

#### Compound
A compound capsules code which return value will be used.  
Possible compounds:
```
{...}
{
	...
}
```  
For example, let us assume we have a command `a` which always returns 0.  
```
print {a}
```  
This would output: `0`  
*Node: see [this article]() for more information about `print`*

#### Name
Any characters which:
 - do not **start** with a number
 - have use `[A-Za-z0-9_]`  
 
Possible names:
```  
name
Name34
c00l_name
```
 
#### Expression
A mathematical expression capsuled with `()`.  
Possible expressions:
```  
((1+2) * 3)  
(34)  
("He" + "llo, " + "World!)
```  
For a list of operators and their priority see [this article]().

#### Argumentlist
An argumentlist is a list of tokens separated by `,` and capsuled in `()`.  
Possible argumentlists:
```  
(1, 2, 3)
("text !",[1,2,3],42)
```  
  
#### Operator
A character sequence matching `[+-~=><^!?*/%.]`  
Operators get merged together so `x! =y` will be parsed as `x != y`  
Possible operators:
```
+
==
^^
```
*Node: operators can be any length, but most operators are only 1-2 characters long.*

#### Module
A name of an loaded module.  
See [this article]() for more information about modules  

As module detected get also disabled modules but not unloaded ones.  
Possible modules (from the standard library):
```
os
filesystem
math
```

### Returning
Every command and every function returns something. (This can also be `"Void"`)  
This return will be passed down and handled by the current parsing instance.  

Let assume we have a command `a` which return 0  
and a command `b` which returns nothing (`Void`).  

```
a # output: 0
b # no output

print {a} # output: 0
print {b} # error: "compound did not return something!"
```
  
\>\>\> [Next article](https://github.com/SirWolfi/MeowScript/wiki/Variables)