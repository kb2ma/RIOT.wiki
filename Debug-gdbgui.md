Set `/proc/sys/kernel/yama/ptrace_scope` to 0 to allow debug as unprivileged user.

    $ sudo sysctl -w kernel/yama/ptrace_scope=0

Start gdbgui as described in its [documentation](https://gdbgui.com/docs.html). For example, to have gdbgui start the executable and break at the first line in main:

    $ gdbgui "bin/native/cord_epsim.elf"

See gdb docs for commands.

