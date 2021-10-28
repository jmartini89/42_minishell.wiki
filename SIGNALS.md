* When Bash is interactive, in the absence of any traps, it ignores `SIGTERM` (so that `kill 0` does not kill an interactive shell), and `SIGINT` is caught and handled (so that the wait builtin is interruptible).<br />
When Bash receives a `SIGINT`, it breaks out of any executing loops.<br />
In all cases, Bash ignores `SIGQUIT`.
* Non-builtin commands started by Bash have signal handlers set to the values inherited by the shell from its parent.<br />