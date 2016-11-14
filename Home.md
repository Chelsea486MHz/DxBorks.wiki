# Welcome to the DxBorks wiki!

DxBorks is an x86 operating system, mainly targetting recreational programmers.

DxBorks, after booting, will show a 80x25 shell (a standard VGA shell). From that shell, the user can enter commands. If the user requests the OS to launch a program using the shell, DxBorks will append a circular linked list. The circular linked list is in fact a program list: each program has its own memory and registers. DxBorks will execute 1 instruction in the program (n), switch to program (n + 1), and execute an instruction. This simulates multitasking, as it is important to mention that DxBorks only uses one processing thread.

DxBorks provides no memory safety: After all, programs are completely isolated from the OS, as they're basically running in a virtual machine.
