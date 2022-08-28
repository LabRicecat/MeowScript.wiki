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

<<< [Previous article](https://github.com/SirWolfi/MeowScript/wiki/Flow-Controle)  
\>\>\> [Next article](https://github.com/SirWolfi/MeowScript/wiki/Escape-Sequences)