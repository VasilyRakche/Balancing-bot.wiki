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

Function pointers[3]:
```
void f(int);          // example function

void(*p1)(int) = &f;  // no decay of "f" here, &f returns pointer void (*)(int)
void(*p2)(int) = f;   // "f" decays, f is a starting address of function
void(&r1)(int) = f;   // no decay of "f" here, passing by reference
```

[1]https://stackoverflow.com/questions/1461432/what-is-array-decaying
[2]https://stackoverflow.com/questions/3959705/arrays-are-pointers
[3]https://stackoverflow.com/questions/34437557/difference-between-voidint-void-int