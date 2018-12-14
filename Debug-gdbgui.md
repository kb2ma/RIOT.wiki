Set `/proc/sys/kernel/yama/ptrace_scope` to 0 to allow debug as unprivileged user.

   `$ sudo sysctl -w kernel/yama/ptrace_scope=0`

1. Start RIOT app in terminal.
1. Start gdbgui.
1. Find the pid for gcoap, and start in gdbgui command line, with 'attach <pid>'.
1. Set breakpoints and go.