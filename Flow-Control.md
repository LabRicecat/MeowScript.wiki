# Flow Control

## if

Checks for an expression to be 1, and if yes, runs the given compound.
```
if <expression> <compound>
```
For example:
```
new a 12

if(a == 12) {
	print "a is 12!"
}
if(a != 12) {
	print "a is not 12!"
}
```
```
a is not 12!
```
*Node: if the expression fails, the compound will not be run and potential errors will not be checked for.*

## elif
If the last if statement in the current scope failed and a given expression is 1, a compound will be run.
```
elif <expression> <compound>
```
For example:
```
new in {input()}

if(in == "Hello") {
	print "Hii!"
}
elif(in == "Bye") {
	print "cya!"
}
```

## else

If the last if statement failed, a compound will be run.
```
else <compound>
```
For example:
```
if(1 == 1) {
	print "Math works!"
}
else {
	print "Oh no..."
}
```

This also works:  
```
if(...) {...}  
elif (...) {...}  
elif (...) {...}  
else {...}
```

## Loops

### for

The for loop iterates over a given type.  
If it's a number, the loop iterates from 0 to the given number.  
If it's a string, the loop iterates over each character of the string.  
If it's a list, the loop iterates over each element.  

```
for <name> in <iterate> <compound>
```

For example:
```
new to_iter 5
for i in to_iter {
	print i
	if(i == 4) {
		print "Nearly the end..."
	}	
}
```
```
0
1
2
3
4
Nearly the end...
5
```

### while

Executes a compound until an expression is no longer 1. 
```
while <expression> <compound>
```  
For example:
```
new num 4

while(num != 0) {
	print num
	set num (num-1)
}
```
```
4
3
2
1
```

### continue

Instantly go to the next iteration of a loop.
```
continue
```
For example:
```
for i in ["A","B","C","D"] {
	if(i == "B") {
		continue
	}
	print i
}
```
```
A
C
D
```

### break
Breaks out of a loop instantly.
```
break
```
For example:
```
new answ "-"

while(1) {
	set answ {input("> ")}
	if(answ == "b") {
		break
	}
	print answ
}
```
```
> Hello
Hello
> Bye
Bye
> b
```

<<< [Previous article](https://github.com/SirWolfi/MeowScript/wiki/Expressions)  
\>\>\> [Next Article](https://github.com/SirWolfi/MeowScript/wiki/Functions)
