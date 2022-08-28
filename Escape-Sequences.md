# Escape sequences
Escape sequences are placeholders for special instructions to the terminal or the interpreter.  
These sequences always begin with an backslash. (`\`)  
Unknown sequences will be ignored.  

Known sequences are:

- `\n`  
-- represents a new line
- `\\`  
-- represents a single backslash
- `\t`  
-- represents a horizontal tap
- `\r`  
-- moves the cursor to the start of a line again
- `\"`  
-- represents a single quote which will not be handled as a quote

## Example
```
print "Many \"prints\"\ncan be put into one line\nusing some \\ !"
```
```
Many "prints"
can be put into one line
using some \ !
```
<<< [Previous article](https://github.com/SirWolfi/MeowScript/wiki/Functions)  
\>\>\> [Next article](https://github.com/SirWolfi/MeowScript/wiki/Events)
