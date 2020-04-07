**`Shift 1` Command**

> On Unix-like operating systems, shift is a builtin command of the Bash shell. When executed, it shifts the positional parameters (such as arguments passed to a bash script) to the left, putting each parameter in a lower position.  
> When you run shift, the current positional parameters are shifted left n times. Positional parameter x is given the value of parameter x+n. If parameter x+n does not exist, parameter x is unset.  
> If not specified, the default value of n is 1. So the commands "shift 1" and "shift" (with no argument) do the same thing.  
> [Source](https://www.computerhope.com/unix/bash/shift.htm)  

> The $@ variable expands to all the parameters used when calling the bash script  
> [Source](https://superuser.com/questions/694501/what-does-mean-as-a-bash-script-function-parameter)  

File dependencies generation:

[Source](http://make.mad-scientist.net/papers/advanced-auto-dependency-generation/)