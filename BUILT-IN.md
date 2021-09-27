## . (a period)
`. filename [arguments]`
* Read and execute commands from the filename argument in the current shell context.
* If filename does not contain a slash, the PATH variable is used to find filename.
* When Bash is not in posix mode, the current directory is searched if filename is not found in $PATH.
* If any arguments are supplied, they become the positional parameters when filename is executed. Otherwise the positional parameters are unchanged.
* The return status is the exit status of the last command executed, or zero if no commands are executed.
* If filename is not found, or cannot be read, the return status is non-zero.
* This builtin is equivalent to source.
## cd
`cd [directory]`
* Change the current working directory to directory. If directory is not supplied, the value of the HOME shell variable is used.
* Any additional arguments following directory are ignored.
* If the shell variable CDPATH exists, it is used as a search path: each directory name in CDPATH is searched for directory, with alternative directory names in CDPATH separated by a colon (‘:’). If directory begins with a slash, CDPATH is not used.
* By default symbolic links in directory are resolved after cd processes an instance of ‘..’ in directory.
* If ‘..’ appears in directory, it is processed by removing the immediately preceding pathname component, back to a slash or the beginning of directory.
* If directory is ‘-’, it is converted to $OLDPWD before the directory change is attempted.
* If a non-empty directory name from CDPATH is used, or if ‘-’ is the first argument, and the directory change is successful, the absolute pathname of the new working directory is written to the standard output.
* The return status is zero if the directory is successfully changed, non-zero otherwise.
## echo
`echo [-n] [arg ...]`
* Output the args, separated by spaces, terminated with a newline.
* The return status is 0 unless a write error occurs. 
* If -n is specified, the trailing newline is suppressed.
* echo does not interpret -- to mean the end of options.
## env
`env`
* Same as export with no name supplied: dislay a list of names of all exported variables.
## exit
`exit [n]`
* Exit the shell, returning a status of n to the shell’s parent.
* If n is omitted, the exit status is that of the last command executed.
* Any trap on EXIT is executed before the shell terminates.
## export
`export [name[=value]]`
* Mark each name to be passed to child processes in the environment.
* If no names are supplied, or if the -p option is given, a list of names of all exported variables is displayed.
* The return status is zero unless an invalid option is supplied, one of the names is not a valid shell variable name, or -f is supplied with a name that is not a shell function.
## pwd
`pwd`
* Print the absolute pathname of the current working directory.
* The return status is zero unless an error is encountered while determining the name of the current directory or an invalid option is supplied.
## source
`source filename`
* A synonym for .
## unset
`unset [name]`
* Remove each variable or function name.
* Each name refers to a variable; if there is no variable by that name, a function with that name, if any, is unset.
* Readonly variables and functions may not be unset.
* Some shell variables lose their special behavior if they are unset; such behavior is noted in the description of the individual variables.
* The return status is zero unless a name is readonly.