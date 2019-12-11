has 3 variables.
function(Polynom,monom or complexFunction) left.
function right.
Operation op.
(operation is an enum that contains: Plus, Times, Divid, Max, Min, Comp , None and Error)

# constructors
***
1. Constructor that gets two function and an operation (enum)

2. Constructor that gets two function and a string operation.

3. Constructor that gets one function(puts this function in the right function, the left function is null, and the operation is none).

4. Constructor that gets string such as operation(left,right) or a string of polynom.

*the operation must be plus, mul, div, max, min or comp.
if the operation is none so the right function must be null.

# functions
***
### f(double x)
returns the value in the given x.

### copy()
returns a function(type of ComplexFunction) that is a copy of this ComplexFunction

### initFromString(string s)
returns a function (type of ComplexFunction) that represnts the given string.
The function use the constructor by string,that check if the structure of the parenthesis and comma in the string is legal and than divide the string to 3 part In recursion : Operation, left function, right function.The function divide the left and the right function by the first place in the string that the number of comma is equals to the number of the open parenthesis (diffrent from 0).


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
*you can read more about it in issues

### toString()
returns a string that represents this ComplexFunction

