file: //stm32.ld//  

Source for the code on the page:  
[RUS](http://ziblog.ru/2011/01/06/pervyiy-start-s-stm32-discovery-chast-3.html)  
[ENG](https://embedds.com/programming-stm32-discovery-using-gnu-tools-linker-script/)    

Minimum initialization context:    
-flash and ram memory  
-code, data placement  
-placement of stack  
-entry point   





![image](https://user-images.githubusercontent.com/30003101/77252439-214d7b00-6c54-11ea-92fe-7bbd4a4fe235.png)  
[2], page 193. Memory layout.

```
MEMORY
{
  flash (rx) : ORIGIN = 0x08000000, LENGTH = 128K
  ram (rwx) : ORIGIN = 0x20000000, LENGTH = 8K
}
```
flash- name of area  
rwx-read,writte, execute  

```
.text :
{
  . = ALIGN(4);
  KEEP(*(.interrupt_vector))
  *(.text)
  *(.text*)
  *(.rodata)
  *(.rodata*)
  . = ALIGN(4);
} > flash
```  

> `*(.text)` to include all input `.text` sections, Here the ‘*’ is a wildcard which matches any file name.[7]  
Two ways to include more than one section:  
> ```
> *(.text .rdata)
> *(.text) *(.rdata)
> ```
>In the first example, they will be intermingled, appearing
 in the same order as they are found in the linker input. In the second example, all ‘.text’
input sections will appear first, followed by all ‘.rdata’ input sections.  
[Source](https://doc.ecoscentric.com/gnutools/doc/ld.pdf)  

.text {} > flash - loading output section `.text` into flash(from flash start address)    
The expression `*(.text)` means all `.text` input sections in all input files.[5]  
ALIGN(exp)Return the location counter (.) aligned to the next exp boundary (exp number of bytes) [5]    
KEEP(*(.interrupt_vector)) - When link-time garbage collection is in use (`--gc-sections'), it is often useful to mark sections that should not be eliminated. This is accomplished by surrounding an input section's wildcard entry with KEEP() [3]

For variables with initial values:  
Initial values are stored in flash and loaded on execution.
```
_data_flash = .;
.data : AT ( _data_flash )
{
  . = ALIGN(4);
  _data_begin = .;
  *(.data)
  *(.data*)
  . = ALIGN(4);
  _data_end = .;
} > ram
```

>`.` actually refers to the byte offset from the start of the current containing object. Normally this is the SECTIONS statement, whose start address is 0, hence . can be used as an absolute address. If . is used inside a section description however, it refers to the byte offset from the start of that section, not an absolute address.  
If symbol is set outside of section scope, then one should be careful. Linker assumes that all assignments or other statements belong to the previous output section, except for the special case of an assignment to `.` i.e. `.=.`. Some orphan section(input section which was not specified in the linker script) can be placed between:
> ```
> _data_flash = .;
> .some_section:{ *(.some_section) }
> .data : AT ( _data_flash )
> ```
>[Source](https://doc.ecoscentric.com/gnutools/doc/ld.pdf)  

Every section in linker script has two addresses, its load address (LMA) and its virtual address (VMA). In a firmware context, the LMA is where your JTAG loader needs to place the section and the VMA is where the section is found during execution.

You can think of the LMA as the address “at rest” and the VMA the address during execution i.e. when the device is on and the program is running.[6]  
AT directive is used to specify LMA of the section.  
Another way to do it:
```
.data :
{
    *(.data*);
} > ram AT > rom  /* "> ram" is the VMA, "> rom" is the LMA */
```
```
.bss :
{
  _bss_begin = .;
  __bss_start__ = _bss_begin;
  *(.bss)
  *(.bss*)
  *(COMMON)
  . = ALIGN(4);
  _bss_end = .;
  __bss_end__ = _bss_end;
} > ram
```

Using COMMON directive:
```
int a = 0;  // goes into BSS
int b;  // goes into COMMON section
```

Variables declared in multiple files, without values, can be marked as `common` , and the linker will locate them at the same location. The types don't even need to be the same, so it is some kind of link time union. [4]

Stack initialization:  

```
_stack_size = 200;
_stack_end = 0x20000000 + 8K;
_stack_begin = _stack_end - _stack_size;
. = _stack_begin;
._stack :
{
  . = . + _stack_size;
} > ram
```
Entry point:
`ENTRY(handler_reset)`
>In current situation, entry point is not useful for much except to make sure the S7 record is proper, because the reset vector actually defines the "entrypoint"
[Source](https://gcc.gnu.org/wiki/Building_Cross_Toolchains_with_gcc?action=AttachFile&do=get&target=billgatliff-toolchains.pdf)

**Checking the default linker script:**
`arm-none-eabi-ld --verbose`  

### PROVIDE (symbol=expression)
> ```
> SECTIONS
> {
> .text :
>     {
>     *(.text)
>     _etext = .;
>     PROVIDE(etext = .);
>     }
> }
> ```
> In this example, if the program defines `_etext` (with a leading underscore), the linker will give a multiple definition error.  If, on the other hand, the program defines `etext` (with no  leading  underscore),  the  linker  will  silently  use  the  definition  in  the  program.   If  the program references `etext` but does not define it, the linker will use the definition in the linker script.  
> [Source](https://doc.ecoscentric.com/gnutools/doc/ld.pdf)

###  Output Sections 
Output section structure:
> ```
> section[address] [(type)] :
>     [AT(lma)]
>     [ALIGN(section_align)]
>     [SUBALIGN(subsection_align)]
>     [constraint]
>     {
>     output-section-command
>     output-section-command...
>     } [>region] [AT>lma_region] [:phdr:phdr...] [=fillexp]
> ```
> 
> **Types of the sections [(type)]:**
> NOLOAD -The section will be marked as not loadable, it will not be loaded into memory when the program is run.  
> Types that mean the same, and are supported for backwards compatibility: DSECT COPY INFO OVERLAY  
> [Source](https://doc.ecoscentric.com/gnutools/doc/ld.pdf)
***

[1][RUSSIAN]: http://ziblog.ru/2011/01/06/pervyiy-start-s-stm32-discovery-chast-3.html   
[ENGLISH]: 
[2]Assembly language programming: Arm cortex M3, Vincent Mahout  
[3]http://www.scoberlin.de/content/media/http/informatik/gcc_docs/ld_3.html#SEC24  
[4]https://stackoverflow.com/questions/16835716/bss-vs-common-what-goes-where   
[5]http://www.scoberlin.de/content/media/http/informatik/gcc_docs/ld_3.html#SEC24  
[6]https://interrupt.memfault.com/blog/how-to-write-linker-scripts-for-firmware
[7]https://doc.ecoscentric.com/gnutools/doc/ld.pdf