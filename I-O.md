# Input/Output 

## Output
You can either print things by passing a return value down (see [this section]() for more information about that)  
or the `print` command.
```
print <value>
```
For example:
```
new a "And bye!"

print 123 # output: 123
print "Hello World!" # output: Hello World
print a # output: And Bye!
```
*Node: the print function does not return anything.*  
*Node: passed down strings will be printed with quotes, if you use print, they don't!*

## Input
Get user input from the CLI.  
```
input([message])  
```
Prints `message` if given and then waits for user input.  
The received input will be returned.

For example:
```
print {input("> ")}
```
```
> This is a user input!
This is a user input!
```

<<< [Previous article](https://github.com/SirWolfi/MeowScript/wiki/Variables)  
\>\>\> [Next article](https://github.com/SirWolfi/MeowScript/wiki/Expressions)