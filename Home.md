**Small description of authorized functions **

* char *readline (const char *prompt) : Allows to read a line inputed after the prompt

* rl_clear_history(_void_) : Allows to clear the history
* rl_on_new_line(_void_) : (More information needed) move to new line, usually after outputting a newline??
* rl_replace_line(_const char *text, int clear_undo_) : replace the content of _rl_line_buffer_ with _text_. If _clear_undo_ is not zero, the undo list associated with the current line is cleared.
* rl_redisplay(void) : Change what's displayed on the screen to reflect the current contents of _rl_line_buffer_.
* add_history(char *line) : save the _line_ away in a history list of lines.

