Welcome to the SomethingToThinkAbout wiki! I'll update this wiki daily(or every 2 days), whenever I learn something new C++ stuff. 

Everything I write here is for fun.  

1- Static variable for C++


When a static variable is declared(within a class or method or whatever), the compiler will make 

only one (one and only) of that variable and store it in memory. Let's say you have a static variable in a class.

If you instantiate that class 100 times, those 100 objects will share the same memory address for static variable.

DAMN STATIC! YOU SCARY! 

***

2- inline method for C++

A- 'inline method' reminds me of Schrödingers Katze(Schrödinger's cat). Cat in the box might be dead or alive. During the compiling time, the compiler will choose to make the inline method 'inline' or not(even if you force inline, it's completely up to the compiler to do so). 

B- 'inline method' must be implemented in .h file(or .inl), because .h and .cpp files are compiled seperately. The implementation must be known by the compiler while compiling .h file to make it an inline method. 
  

