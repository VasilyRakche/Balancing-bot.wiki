### Linker variables
Variables declared in linker script, can be accessed in a c code. [1]    

In contrast, when variable is created in c, compiler:  
1.reserves enough space in the program’s memory to hold the value of the symbol  
2. creates an entry in the program’s symbol table which holds the symbol’s address  

When linker variable is created, compiler:  
1.Just creates an entry in the symbol table called with the name of linker variable, with the address initialised to the "value" of linker variable, but nothing is stored as its value. 

**When using a linker script defined symbol in source code always take the address of the symbol.**  

_For example suppose you want to copy the contents of a section of memory called .ROM into a section called .FLASH and the linker script contains these declarations:_  
```
  start_of_ROM   = .ROM;
  end_of_ROM     = .ROM + sizeof (.ROM);
  start_of_FLASH = .FLASH;
```  
_Then the C source code to perform the copy would be:_  
```
extern char start_of_ROM, end_of_ROM, start_of_FLASH;  
memcpy (& start_of_FLASH, & start_of_ROM, & end_of_ROM - & start_of_ROM);
```
Alternative way:
```
extern char start_of_ROM[], end_of_ROM[], start_of_FLASH[];
memcpy (start_of_FLASH, start_of_ROM, end_of_ROM - start_of_ROM);
```
Function `Default_Handler` in boot-script should be placed right after the vector table, to catch if some of the external interrupts were called on accident.  

### Undefined symbols  
In the script is used to ensure that Reset_Handler is referenced, if not defined.   
Passing flag to the linker with command line:  
-u=symbol / --undefined=symbol  
> Usage, causes the linker to:  
>     1. Create a symbol reference to the specified symbol name.  
>     2. Issue an implicit --keep=symbol to prevent any sections brought in to define that symbol from being removed.  
> [Source](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0474m/pge1362075610387.html)


[1]https://sourceware.org/binutils/docs-2.32/ld/Source-Code-Reference.html#Source-Code-Reference  