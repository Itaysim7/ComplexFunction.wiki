has two variables: coefficient and power.

# constructors
***
1. a regular constructor that gets a (double) coefficient and a (int) power.
the power must be positive, if the power isn't positive the constructor returns an error.
2. a String constructor that gets a string like ax^b (a and b are parameters).
3. a copy constructor that gets a Monom.

# function
***
 ### Comparator<Monom> getComp() 
returns the comparator.

### get_coefficient()
returns the coefficient.

### get_power()
returns the power.

### derivative()
updates the Monom to be its derivative.

### f(double x)
returns the value of the Monom in the given x.

### isZero()
returns true if the Monom is the zero Monom(if the coefficient equals to 0).

### add(Monom m)
updates the monom to be this monom +m. works only if m has the same power or else it returns an error.

### multipy(Monom d) 
updates the monom to be this monom *d.

### toString()
returns a string that represents the Monom.

### equals(Object m1)
returns true if the object is equal to the monom.
the objects that can be equals are functions(monom,polynom or complexFunction).else the function return false.
if the object is monom it needs to be with the same value in the variables.
if the object is Polynom it needs to has only one monom that should be equal to this monom.
if the object is ComplexFunction the test will be by f(x) in range of numbers and in random numbers, if all the value are equal the function return true. this test is not a 100% sure, but it covers most cases.

### initFromString(String s)
returns a function (type of monom) that represnts the given string.

### copy()
returns a function(type of monom) that is a copy of this Monom.





