# **Variables**: 
* are containers that can store different values. 
* provide ways to store and manipulate objects in your program
* statically typed: means explicitly tell what kind of value will be held
   * Eg: int num = 40;
  * int: stores a whole number
  * float: stores a floating point number, single precision floating-point
  * double: stores a floating point number, single precision floating-point
  * char: stores a single character
  * BOOL: stores a "yes" or "no"

# **const**:
* a variable modifier to tell the compiler that a variable is never allowed to change
* Eg: double const pi = 3.14;

# **format specifiers**: 
* is used to print variables, are used for i/p and o/p functions in your app
* Eg: NSLog(@"num equals %i:, num);
* %i - int
* %f - floats and doubles
* %c - char
* %@   Object
* %d, %i   Signed Integer
* %u     Unsigned Integer
* %f     Float / Double
* %x, %X   Hexidecimal Integer
* %o     Octal Integer
* %zu   size_t
* %p     Pointer
* %e     Float / Double (in scientific notation)
* %g     Float / Double (as %f or %e, based on value)
* %s     C String
* %.*s   Pascal String
* %c     Character
* %C     Unicode Character
* %ll     Long Long
* %llu   Unsigned Long Long
* %Lf   Long Double

Online resources:
1. [FormatSpecifiers](https://www.mobiledev.nl/nslog-format-specifiers/)