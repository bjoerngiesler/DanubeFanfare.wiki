# INI file structure
The module reads an INI file called `config.ini` from the root directory of the SD card. This file is ignored in number-of-files requests. It is structured with section headings enclosed in square brackets. There is one special section called `global` that is active before any section heading is encountered. Each non-heading line has the form `key=value`. Spaces are permitted but stripped, except on the inside of the key and value strings. Lines that start with a `#` or a `;` are ignored as comments.

Here is an example INI file:
```
[global]
# The previous line can be omitted if the global section is at the beginning 
# of the file before any other section
bps = 9600
monaco = off
on_startup = /startup.wav
on_insert = /insert.wav


[file_manager]
ordering = num_al_strict
```

## `global` section
### `bps`
Sets the 