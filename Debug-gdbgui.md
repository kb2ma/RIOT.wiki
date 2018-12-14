### Setup
Set `/proc/sys/kernel/yama/ptrace_scope` to 0 to allow debug as unprivileged user.

    $ sudo sysctl -w kernel/yama/ptrace_scope=0

Compile the program with debug symbols:

    $ make all-debug

Start gdbgui as described in its [documentation](https://gdbgui.com/docs.html). For example, to have gdbgui start the executable and break at the first line in main:

    $ gdbgui "bin/native/cord_epsim.elf"

### Running
* See breakpoints.
* Click gdbgui Run button (tooltip "Start inferior program...").
* Click Pause button to enter a gdb command.

