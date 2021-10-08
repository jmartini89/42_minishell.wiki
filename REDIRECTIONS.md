* Before a command is executed, its input and output may be redirected using a special notation interpreted by the shell. Redirection allows commands’ file handles to be duplicated, opened, closed, made to refer to different files, and can change the files the command reads from and writes to. Redirection may also be used to modify file handles in the current shell execution environment. The following redirection operators may precede or appear anywhere within a simple command or may follow a command. Redirections are processed in the order they appear, from left to right.
* Each redirection that may be preceded by a file descriptor number may instead be preceded by a word of the form `{ varname }` . In this case, for each redirection operator except `>&-` and `<&-`, the shell will allocate a file descriptor greater than 10 and assign it to `{ varname }` . If `>&-` or `<&-` is preceded by `{ varname }` , the value of varname defines the file descriptor to close. If `{ varname }` is supplied, the redirection persists beyond the scope of the command, allowing the shell programmer to manage the file descriptor’s lifetime manually.
* In the following descriptions, if the file descriptor number is omitted, and the first character of the redirection operator is `<`, the redirection refers to the standard input (file descriptor 0). If the first character of the redirection operator is `>`, the redirection refers to the standard output (file descriptor 1).
* The word following the redirection operator in the following descriptions, unless otherwise noted, is subjected to brace expansion, tilde expansion, parameter expansion, command substitution, arithmetic expansion, quote removal, filename expansion, and word splitting. If it expands to more than one word, Bash reports an error.
* Note that the order of redirections is significant. For example, the command<br />
`ls > dirlist 2>&1`<br />
directs both standard output (file descriptor 1) and standard error (file descriptor 2) to the file `dirlist`, while the command<br />
`ls 2>&1 > dirlist`<br />
directs only the standard output to file `dirlist`, because the standard error was made a copy of the standard output before the standard output was redirected to `dirlist`.
* Bash handles several filenames specially when they are used in redirections, as described in the following table. If the operating system on which Bash is running provides these special files, bash will use them; otherwise it will emulate them internally with the behavior described below.<br /><br />
`/dev/fd/fd`<br />
If `fd` is a valid integer, file descriptor `fd` is duplicated.<br /><br />
`/dev/stdin`<br />
File descriptor 0 is duplicated.<br /><br />
`/dev/stdout`<br />
File descriptor 1 is duplicated.<br /><br />
`/dev/stderr`<br />
File descriptor 2 is duplicated.<br /><br />
`/dev/tcp/host/port`<br />
If `host` is a valid hostname or Internet address, and port is an integer port number or service name, Bash attempts to open the corresponding TCP socket.<br /><br />
`/dev/udp/host/port`<br />
If `host` is a valid hostname or Internet address, and port is an integer port number or service name, Bash attempts to open the corresponding UDP socket.<br /><br />
* A failure to open or create a file causes the redirection to fail.
* Redirections using file descriptors greater than 9 should be used with care, as they may conflict with file descriptors the shell uses internally.
## Redirecting Input
Redirection of input causes the file whose name results from the expansion of word to be opened for reading on file descriptor n, or the standard input (file descriptor 0) if n is not specified.<br />
The general format for redirecting input is:<br />
```
[n]<word
```
## Redirecting Output
Redirection of output causes the file whose name results from the expansion of word to be opened for writing on file descriptor n, or the standard output (file descriptor 1) if n is not specified. If the file does not exist it is created; if it does exist it is truncated to zero size.<br />
The general format for redirecting output is:<br />
```
[n]>[|]word
```
If the redirection operator is `>`, and the noclobber option to the set builtin has been enabled, the redirection will fail if the file whose name results from the expansion of `word` exists and is a regular file. If the redirection operator is `>|`, or the redirection operator is `>` and the noclobber option is not enabled, the redirection is attempted even if the file named by `word` exists.
## Appending Redirected Output
Redirection of output in this fashion causes the file whose name results from the expansion of `word` to be opened for appending on file descriptor `n`, or the standard output (file descriptor 1) if `n` is not specified. If the file does not exist it is created.<br />
The general format for appending output is:<br />
```
[n]>>word
```
## Here Documents
This type of redirection instructs the shell to read input from the current source until a line containing only `word` (with no trailing blanks) is seen. All of the lines read up to that point are then used as the standard input (or file descriptor `n` if `n` is specified) for a command.<br />
The format of here-documents is:<br />
```
[n]<<[−]word
	here-document
delimiter
```
* No parameter and variable expansion, command substitution, arithmetic expansion, or filename expansion is performed on `word`. If any part of `word` is quoted, the delimiter is the result of quote removal on `word`, and the lines in the here-document are not expanded. If `word` is unquoted, all lines of the here-document are subjected to parameter expansion, command substitution, and arithmetic expansion, the character sequence `\newline` is ignored, and `\` must be used to quote the characters `\`, `$`, and `‘`.
* If the redirection operator is `<<-`, then all leading tab characters are stripped from input lines and the line containing delimiter. This allows here-documents within shell scripts to be indented in a natural fashion.
## Opening File Descriptors for Reading and Writing
The redirection operator<br />
```
[n]<>word
```
causes the file whose name is the expansion of word to be opened for both reading and writing on file descriptor `n`, or on file descriptor 0 if `n` is not specified. If the file does not exist, it is created.