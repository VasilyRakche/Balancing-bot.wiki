### Passing an array:
Three ways to pass an array[1]: 
```
/*The constant U should be known at compile-time.*/
void by_value(const T* array)   // const T array[] means the same //wont give proper sizeof
void by_pointer(const T (*array)[U]) //will return proper sizeof
void by_reference(const T (&array)[U]) //will return proper sizeof
```
In the first example, array decay takes place, as the information about array size is lost. 

Array assignment[2]:
```
T arr[U];

...= arr //gives T * //same as &arr[0]
by_value(arr) //valid
by_reference(arr) //valid, preserving sizeof
...= &arr //gives T (*)[U]
by_pointer(&arr) //valid, preserving sizeof
```  

### Function pointers[3]:
```
void f(int);          // example function

void(*p1)(int) = &f;  // no decay of "f" here, &f returns pointer void (*)(int)
void(*p2)(int) = f;   // "f" decays, f is a starting address of function
void(&r1)(int) = f;   // no decay of "f" here, passing by reference
```
### Weak functions:
_Functions defined with `__weak` export their symbols weakly. A weakly defined function behaves like a normally defined function unless a nonweakly defined function of the same name is linked into the same image. If both a nonweakly defined function and a weakly defined function exist in the same image then all calls to the function resolve to call the nonweak function._[4]

Another definition:  
_A weak definition can be used to resolve any reference to that symbol in the same way as a normal definition.  However, if another (non-weak) definition of that symbol exists in the build, the linker will use that definition instead of the weak definition, and not produce an error due to multiply-defined symbols._[5]  

_If declaration is marked as `__weak`, then an unresolved weak function call will be replaced either with a NOP (no-operation instruction), or a BL (Branch with link instruction) to the following instruction - effectively the function call just does not happen._[5]



[1]https://stackoverflow.com/questions/1461432/what-is-array-decaying  
[2]https://stackoverflow.com/questions/3959705/arrays-are-pointers  
[3]https://stackoverflow.com/questions/34437557/difference-between-voidint-void-int  
[4]http://www.keil.com/support/man/docs/armcc/armcc_chr1359124970859.htm    
[5]http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.faqs/ka14171.html    