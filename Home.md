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

## Directories
* char *getcwd(char *buff, size_t size) : returns the _buff_ argument, containing an absolute pathname of the current working directory. The size argument is the size in bytes of the character array pointed to by the _buff_ argument.
* int chdir(const char *path) : used to change the current working directory. Sometimes 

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

## Various
* printf
* malloc
* free
* write
* exit





