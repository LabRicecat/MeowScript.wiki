# Events

Events can be defined, listen to and be occurred.

## event
Define an event.
```
event <visibility> <name> <parameters>
```
There are 4 possible visibilities:
 - `public`: can be accessed by any file
 - `private`: can be accessed only by the file it was defined in
 - `listen_only`: any file can listen to this event, but only the file it was defined in can let it occur
 - `occur_only` any file can let this event occur, but only the file it was defined in can listen to it

`parameters` are the same as function parameters.  

For example:
```
# No parameters, can be accessed by any file
event public new_event()

# One parameter of type Number, can only be accessed by this file
event private number_event(num :: Number)

# Two parameters of type String and List, can only be listened to by this file
event call_only call_event(str :: String, some_list :: List)
```

Events are always global, but bind to their file based on their visibility.

## listen
With `listen` you can attach code to an event.
```
listen <event> <parameters> <compound>
```
`event` must exist and be accessible by the current file.  
`parameters` must be the same as the parameters of the event.  

Examples:
```
event public new_event(a :: Number, b :: Number)

# Will print `a+b` if the event gets triggered 
listen new_event(a :: Number, b :: Number) {
	print (a+b)
}

# This works also!
listen new_event(a,b) {
	print (a-b)
}
```

Listeners can't return anything!

## occur

Executes all listeners of the given event with the given arguments if the event is accessible.

```
occur <event> <arguments>
```

The listeners will be executes in order they were registered.

For example:  
```
event public new_event(num :: Number)

listen new_event(num) {
	print num
}

occur new_event(12)

listen new_event(num) {
	print "Triggered!"
}

occur new_event(9)
```
```
12
9
Triggered!
```

<<< [Previous article](https://github.com/SirWolfi/MeowScript/wiki/Escape-Sequences)  
\>\>\> [Next article](https://github.com/SirWolfi/MeowScript/wiki/Member-Functions)