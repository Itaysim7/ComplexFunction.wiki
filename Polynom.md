its only variable is an arraylist of Monoms.

# Constructors
***
1. an empty constructor.(creates an empty arraylist)
2. a String constructor that gets a string like ax^b+cx^d-ex^f (a,b,c,d,e and f are parameter).

(the power must be positive,or else the function returns an error)

# functions
***
### f(double x)
returns the value of the polynom in the given x.

### add(Monom m1)
updates the Polynom to be this Polynom + m1.

### add(Polynom_able p1)
updates the Polynom to be this Polynom + p1.
(polynom_able is a polynom that has all the operation functions)

### substract(Polynom_able p1)
updates the Polynom to be this Polynom - p1.
(polynom_able is a polynom that has all the operation functions)

### multiply(Monom m1)
updates the Polynom to be this Polynom * m1.

### multiply(Polynom_able p1)
updates the Polynom to be this Polynom * p1.
(polynom_able is a polynom that has all the operation functions)

### equals(Object p)
returns true if the object is equal to the Polynom. the objects that can be equals are functions(monom,polynom or complexFunction).else the function return false. if the object is Polynom then all the monoms in his arraylist must be equals. if the object is Monom the this Polynom needs to has only one monom that should be equal to the given monom. if the object is CompexFunction the test will be by f(x) in range of number and in random numbers, if all the value are equal the function return true. this test is not a 100% sure, but it covers most cases.

### isZero()
returns true if the Polynom's size is 0.

### root(double x0, double x1, double eps)
returns the cutting with the X axis.
x0 must be smaller than x1 or else the function returns an error.
if there is no cutting with the X axis the function returns an error.

### copy()
returns a function(type of Polynom) that is a copy of this Polynom

### derivative()
updates this Polynom to be its derivative.

### area(double x0, double x1, double eps)
returns the value between x0,x1,the Polynom and the x axis.

### <Monom> iteretor()
returns the iterator.

### toString()
return a String that represents this Polynom

### initFromString(String s) 
returns a function (type of Polynom) that represnts the given string.