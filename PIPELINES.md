### PIPELINES
* A pipeline is a sequence of one or more commands separated by the control operator `|`.
* The format for a pipeline is `command1 [ | command2 ] ...`
* The output of each command in the pipeline is connected via a pipe to the input of the next command. That is, each command reads the previous command’s output. This connection is performed before any redirections specified by the command.
* If the pipeline is not executed asynchronously, the shell waits for all commands in the pipeline to complete.
* Each command in a pipeline is executed in its own subshell, which is a separate process.
* The exit status of a pipeline is the exit status of the last command in the pipeline. The shell waits for all commands in the pipeline to terminate before returning a value.