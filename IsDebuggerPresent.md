# IsDebuggerPresent
The function kernel32!IsDebuggerPresent() determines whether the current process is being debugged by a user-mode debugger such as OllyDbg or x64dbg. 
Generally, the function only checks the BeingDebugged flag of the [Process Environment Block](https://www.nirsoft.net/kernel_struct/vista/PEB.html) (PEB).

## Reference
[Anti-Debug Tricks](https://anti-debug.checkpoint.com/techniques/debug-flags.html#using-win32-api-isdebuggerpresent)