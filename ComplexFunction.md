has 3 variables.
function(Polynom,monom or complexFunction) left.
function right.
Operation op.
(operation is an enum that contains: Plus, Times, Divid, Max, Min, Comp , None and Error)

# constructors
***
1.a constructor that gets two function and an operation (enum)
2.a constructor that gets two function and a string operation.
3.a constructor that gets one function(puts this function in the right function, the left function is null, and the operation is none).
4.a constructor that gets string such as operation(left,right) or a string of polynom.

*the string operation must be plus, mul, div, max, min or comp.

# functions
***
### f(double x)
returns the value in the given x.
in case of divide in 0 the function returns an error.

### copy()
returns a function(type of ComplexFunction) that is a copy of this ComplexFunction

### initFromString(string s)
returns a function (type of ComplexFunction) that represnts the given string.

### function for any operation (but none and error)
for example plus(function f1).
put this Complex function in the left function,the function that we receive in the right function and updates the operation to be plus(in this case).

### left()
returns the left function.

### right()
returns the right function.

### getOp()
returns the operation.

### equals(Object o)
returns true if the object is equal to the ComplexFunction. the objects that can be equals are functions(monom,polynom or complexFunction).the test will be by f(x) in range of numbers and in random numbers, if all the value are equal the function return true. this test is not a 100% sure, but it covers most cases.

### toString()
returns a string that represents this ComplexFunction

