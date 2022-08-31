# Functions
Functions in MeowScript are defined using the `func` command.  
```
func <name> <arguments> -> <return_type> <compound>
```
Possible return types are:
 - String
 - Number
 - List
 - Any (aka String or Number or List)
 - Void (No return-value)  

Returns can be performed using the `return` command.
```
return <value>
```

## Examples
```
# No parameters, returns a number
func foo()->Number {
	return 12
}

# One parameter of type Any, returns nothing
func bar(a)->Void {
	print {typeof a}
}

# Two parameters of type Number and String, returns a list
func baz(a :: Number,b :: String)->List {
	if({string(a)} == b) {
		return [a,b]
	}
	return []
}

foo() # prints 12
bar(12) # prints "Number"
baz(1,"1") # prints [1,"1"]

```

## Block returns
You can block the return of a function by adding a "!" after the call.  
This can be useful if you don't want the return value of the function to be printed if it's not caught.  
```
new x 0
func foo()->Number {
	set x (x+1)
	return x
}

foo() # 1
foo()! # nothing
foo() # 3
```

<<< [Previous article](https://github.com/SirWolfi/MeowScript/wiki/Flow-Controle)  
\>\>\> [Next article](https://github.com/SirWolfi/MeowScript/wiki/Escape-Sequences)