Welcome to the monheAtzamim wiki!

Class: Monom 
 
* 1 monom(String s) // Function that gets a string builds a monom from the string and check all limit problems 
* 2 void add(Monom m) // Function that gets a monom adds the monom to this monom 
* 3 void multipy(Monom d) // Function that gets a monom multipy the monom with this monom 
* 4 String toString() // Returns a String of this monom 
* 5 boolean isNumeric(String s) // Boolean function that gets a string check if the string is numeric or not
* 6 boolean equals(Monom m) // Function that checks if the two monoms are equals
* 7 function copy() // Copy this monom
* 8 function initFromString(String s) // Function that gets a string and init to monom  

************************************************************************************************************

Class: Polynom

* 1 Init() // zero Polynom 
* 2 Polynom copy() // deep copy semantics 
* 3 void multiply(Monom m) // multiply this Polynom by Monom m 
* 4 void add(Polynom p) // add p to this Polynom 
* 5 void subtract(Polynom p) // subtract p from this Polynom 
* 6 void multiply(Polynom p) // multiply this Polynom by p 
* 7 isZero() // Function that checks if the polynom equals to "0"
* 8 Polynom derivative() // returns a new Polynom of the derivative ("NIGZERET"). 
* 9 double f(x) // return this Polynom value at p(x) 
* 10 boolean equals(Polynom p) // returns true if for any x: this.f(x) == p.f(x) 
* 11 double root(double x0, double x1, double eps) // assuming (f(x0)*f(x1)<=0, returns f(x2) such that:                                       // (i) x0<=x2<=x2 & (ii) {f(x2)<eps 
* 12 String toString() // returns a String of this Polynom 
* 13 void add(Monom m) // add m to this Polynon 
* 14 String sorted //Function that helps to the function of the toString to print it by order from the highest to the lowest 
* 15 void sortedTheArray // Function the add and substract the monoms with the same power 
* 16 iterator<Monom> // function that return this iterator 
* 17 double are // Function that calculate the integral of the polynom as close as possible 
* 18 function initFromString(String s) // Function that gets a string and init to polynom

***********************************************************************************************************************
 
class: ComplexFunction

* 1 ComplexFunction () // Zero (empty polynom)
* 2 ComplexFunction (Operation operation , function left , function right) // constructor
     * @param operation is a variable represents the operation between the functions
     * @param left is the left function
     * @param right is the right function
* 3 ComplexFunction (function left) // constructor in case we have only 1 function
     * the operation will be nothing and the right function as well
     * @param left is the left function
* 4 ComplexFunction (String s, function left, function right) // constructor in case we will get a operation as string
     * @param s is a variable represents the operation between the functions
     * @param left is the left function
     * @param right is the right function
* 5 void plus(function f1) // Add to this complex_function the f1 complex_function
* 6 void mul(function f1) // 
* 7 void div(function f1) //
* 8 void max(function f1) //
* 9 void min(function f1) //
* 10 void comp(function f1) //
* 11 function left() //
* 12 function right() //
* 13 Operation getOp() //
* 14 double f(double x) // 
* 15 function initFromString(String s) //
* 16 boolean equals(Object obj) //
* 17
* 18
 
******************************************************************************************************8