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
* 11 double root(double x0, double x1, double eps) // assuming (f(x0)*f(x1)<=0, returns f(x2) such that:                                       
     // (i) x0<=x2<=x2 & (ii) {f(x2)<eps 
* 12 String toString() // returns a String of this Polynom 
* 13 void add(Monom m) // add m to this Polynon 
* 14 String sorted //Function that helps to the function of the toString to print it by order from the highest to the 
     lowest 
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
* 6 void mul(function f1) // Multiply this complex_function with the f1 complex_function
* 7 void div(function f1) // Divides this complex_function with the f1 complex_function
* 8 void max(function f1) // Computes the maximum over this complex_function and the f1 complex_function
* 9 void min(function f1) // Computes the minimum over this complex_function and the f1 complex_function
* 10 void comp(function f1) // This method wrap the f1 complex_function with this function: this.f(f1(x))
* 11 function left() // Returns the left side of the complex function - this side should always exists (should NOT be 
     null)
* 12 function right() // Returns the right side of the complex function - this side might not exists (aka equals null).
* 13 Operation getOp() // The complex_function operation: plus, mul, div, max, min, comp
* 14 double f(double x) // Function that calculate the complex function with x at with right operator
* 15 function initFromString(String s) // Function that gets a string and init to a complex function
* 16 boolean equals(Object obj) // Function that checks if the object instance of ComplexFunction and if true 
     checks they r equals.
* 17 String toString() // Returns the string of our complexFunction
* 18 function copy() // Returns the copied complexFunction of this complex
 
*********************************************************************************************************

Class: Functions_GUI

* 1 Functions_GUI () // Constructor
* 2 void initFromFile (String file) throws IOException // Init a new collection of functions from a file
     * @param file - The filename
     * @throws IOException if the file does not exist of unreadable (wrong format)
* 4 void saveToFile (String file) throws IOException // this function saves to file.
     * @param file - The filename
     * @throws IOException if the file is not writable
* 5 void drawFunctions(int width, int height, Range rx, Range ry, int resolution) // Draws all the functions in the collection in a GUI window using the
     * given parameters for the GUI windo and the range & resolution
     * @param width - the width of the window - in pixels
     * @param height - the height of the window - in pixels
     * @param rx - the range of the horizontal axis
     * @param ry - the range of the vertical axis
     * @param resolution - the number of samples with in rx: the X_step = rx/resulution
* 6 boolean addAll(Collection<? extends function> c)
* 7 void clear()
* 8 boolean contains(Object o)
* 9 boolean containsAll(Collection<?> c)
* 10 boolean isEmpty()
* 11 Iterator<function> iterator()
* 12 boolean remove(Object o)
* 13 boolean removeAll(Collection<?> c)
* 14 boolean retainAll(Collection<?> c)
* 15 int size()
* 16 Object[] toArray()
* 17 <T> T[] toArray(T[] a)
* 18 boolean add(function e)
* 19 void drawFunctions(String json_file) // Draws all the functions in the collection in a GUI window using the given 
     JSON file
     * @param json_file - the file with all the parameters for the GUI window.
     * Note: is the file id not readable or in wrong format should use default values.









