# Small description of authorized functions

## History management and display
* char *readline (const char *prompt) : Allows to read a line inputed after the prompt
* rl_clear_history(_void_) : Allows to clear the history
* rl_on_new_line(_void_) : (More information needed) move to new line, usually after outputting a newline??
* rl_replace_line(_const char *text, int clear_undo_) : replace the content of _rl_line_buffer_ with _text_. If _clear_undo_ is not zero, the undo list associated with the current line is cleared.
* rl_redisplay(void) : Change what's displayed on the screen to reflect the current contents of _rl_line_buffer_.
* add_history(char *line) : save the _line_ away in a history list of lines.

## File management and access
* access(const char *pathname, int aMode) : Check the existence and authorization of a given file. 0 is returned if access is provided with given mode.
* open
* read
* close
* int dup(int oldfd) : allocates a new file descriptor (the lowest possible) that refers to the same open file descriptor
* int dup2(int oldfd, int newfd) : allocates a new file descriptor (the newfd) that refers to the same open file descriptor

* int pipe(int *tube) : creates a pipe between tube[0] as the reading end and tube[1] as the writing end


* int stat(const char *path, struct stat *buf) : given the path to a file, returns informations about its state in the buf struct.
* int fstat(int fd, struct stat *buf) : given the fd to a file, returns informations about its state in the buf struct.
* int lstat(const char *path, struct stat *buf) : like stat, but goes through open first.

* int unlink(const char *pathname) : deletes a file.
* int execve(const char *pathname, char *const _Nullable argv, char *const _Nullable envp[]) : executes the program referred to by pathname.

## Directories
* char *getcwd(char *buff, size_t size) : returns the _buff_ argument, containing an absolute pathname of the current working directory. The size argument is the size in bytes of the character array pointed to by the _buff_ argument.
* int chdir(const char *path) : used to change the current working directory. Sometimes is similar to _cd_.

* DIR *opendir(const char *dirname) : opens a directory stream corresponding to the direcrtory named by the _dirname_ argument, positionned at the first entry.
* struct dirent *readdir(DIR *dirp) : returns a pointer to a structure representing the directory entry at the current position in the directory stream, which is an ordered sequence of all the directory entries in a particular directory.
* int closedir(DIR *dirp) : closes the directorz stream refered to by _dirp_.

## Processes and signals management
* fork
* wait : wait for any child process to finish
* waitpid : wait for specified child process to finish
* wait3 : similar to wait but also return resource usage about the child
* wait4 : similar to waitpid but also return resource usage about the child
* signal
* sigaction
* sigemptyset : (signal mask management)
* sigaddset : (signal mask management)
* kill

## Errors
* char *strerror(int errnum) : returns a pointer to a string that describes the error passed in the argument _errnum_.
* void perror(const char *prefix) : display on the error output the string associated to the code in errno.

## Strange TTY functions
* int isatty(int fd) : tests wether a file descriptor refers to a terminal
* char *ttyname(int fd) : returns a pointer to the pathname of the terminal device that is open on the file descriptor fd.
* int ttyslot(void) : returns the index of the current user's entry in some file.

*tcsetattr : set attributed associated with the terminal.
* tcgetattr : get the paramaters associated with the terminal.

## Routine functions:
_Apparently used to adapt to terminal types and capabilities dynamically, query and make decisions based on terminal features (like dimensions, colors, ...) etc.
* tgetent : this routine loads the entry for a given _name_.
* tgetflag : this routine gets the boolean entry for _id_.
* tgetnum : this routine gets the numeric entry for _id_.
* tgetstr : this routine returns the string entry for _id_.
* tgoto : this routine instantiates the parameters into the given capability (??).
* tputs : this routine applies padding information to the _str_ and outputs it. The _str_ must be a terminfo str varaible or the return value of _tgetstr_ or _tgoto_.

## Keyboard reconfiguration
* ioctt : "input/output control", used to control hardware devices (configure settings or retrieve information from devices such as terminals, disk drives, network interfaces and more) or custom operations (execute operations that are specific to a device or a driver, which are not standard I/O operations like _read_ or _write_.

## Various
* char *getenv(const char * varName) : Get the content the _varName_ environment variable.
* printf
* malloc
* free
* write
* exit
* getenv





