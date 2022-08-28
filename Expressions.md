# Expressions
Expressions always are capsuled with `()` and describe an calculation.  
Any `VariableType` can be used for calculation as long as an overload of the operator exists.  

Operators with higher priority will be calculated first.  
*Node: all operator overloads have the same priority!*

## + (Plus)
Priority: 1  
Adds things together.
```
print (1+1) # 2
print ("Hello, " + "World!") # Hello, World!
```

## - (Minus)
Priority: 1  
Subtracts things.
```
print (3 - 2.2) # 0.8
```

## * (Times)
Priority: 2  
Multiplicates things.
```
print (10*2) # 20
print (2*4-1) # 7
```

## / (Divided by)
Priority: 2  
Divides things.
```
print (20/2) # 10
print (4/2-0.5) # 1.5
print (1/0) # error
```

## % (Modulo)
Priority: 2  
The mod right of left.
```
print (20%2) # 0
print (3%2) # 1
print (1%0) # error
```


## ^ (Power)
Priority: 3  
Left the power of right.
```
print (2^2) # 4
print (5^2-4) # 21
```

## == (Equal)
Priority: 0  
Returns 1 of both are equal, 0 if not.
```
print (2 == 2) # 1
print (3==2) # 0
print (1+1 == 2) # 1
```

## != (Not equal)
Priority: 0  
Returns 0 of both are equal, 1 if not.
```
print (2 != 2) # 0
print (3!=2) # 1
print (1+1 != 2) # 0
```

## > (Greater than)
Priority: 0  
Returns 1 of left is greater than right, 0 if not.
```
print (1 > 1) # 0
print (3 > 2) # 1
print (2*2 > 3) # 1
```

## > (Lesser than)
Priority: 0  
Returns 1 of left is lesser than right, 0 if not.
```
print (1 > 1) # 0
print (3 > 2) # 1
print (2*2 > 3) # 1
```

## && (And)
Priority: -1  
Returns 1 if left is 1 AND right is 1, 0 if not.
```
print (1 && 1) # 1
print (0 && 1) # 0
print (1 == 1 && 2 == 1+1) # 1
```

## || (Or)
Priority: -1  
Returns 1 if left is 1 OR right is 1, 0 if not.
```
print (1 || 1) # 1
print (0 || 1) # 1
print (1 == 1 || 3 == 1+1) # 1
print(0 || 1 == 2) # 0
```

## ^^ (Xor)
Priority: -1  
Returns 1 if either left or right is 1, but not both. Returns 0 else.
```
print (1 ^^ 1) # 0
print (0 ^^ 1) # 1
print (1 == 1 ^^ 2 == 1+1) # 0
```

<<< [Previous article](https://github.com/SirWolfi/MeowScript/wiki/I-O)  
\>\>\> [Next article](https://github.com/SirWolfi/MeowScript/wiki/Flow-Control)