Data Structure =/= ADT (Abstract Data Type) =/= Class

ADT: Non-Program specific description of some program construct. Could be mathematically described.

Data structure: language specific implementation of the ADT.

Stack Frame = Activation Record
^order of functions

Al Gohl changed the memory model, he studied the theory of computer science. 
There are three areas of memory: Data Section, Data Stack, & Freestore (Heep)

Data Section & Data Stack are "Static Memory" known amount of memory
Free Store is "Dynamic Memory" which means it only knows how much memory once it
Atomic Memory means it only has one location, used for non-pointers
Pointers require static memory and at least two locations (The static location, and the Freestore location it points to)

*Data Section: (have to be around during the entire program)
Global Variables
Static Variables

*Data Stack:
Non-Static Global Varriables (& parameters)

*Free Store
Dynamic Memory ("New")

If you loose the pointed to item, it's memory leak
Invalid address that is pointed to is a dangling pointer
int *x = new int(6); //<- initializes a new int with a value of 6
int *x = new int[6]; //<- Dynamic array consisting of 6 elements
&n is pass by reference, n is by value

Pushed on top of the stack, popped off the top of the stack

Recursion: 
int fact(int n) //same as n!
{ //n is going to be in the Data Stack
 if (n==0)
  return 1;
 else
  n * fact(n-1);
}

Quiz due by class next wednesday