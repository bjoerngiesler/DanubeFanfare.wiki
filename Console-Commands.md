# Console Commands

Courtesy of [LibBB](https://github.com/bjoerngiesler/BBDroids), Danube Fanfare supports a full editable command line on the USB (and Wifi telnet...) line of the ESP32. Here are its commands.

In the following, something in angular brackets `<>` is the variable name of an argument (so `<path>` means a valid file system path such as `/mp3`), and square brackets `[]` denote that something is optional. Arguments separated by pipes `|` means there are different possible arguments, and you should choose one of them.

## File System Commands
`/` is the name of the root directory, and also the path separator. This is not Windows land, we don't understand backslashes 😄 

The file system manager maintains a concept of the /current working directory/. This is global, not local to a console connection (this is not a shell even though I try to make it look like one). It is also not relevant to play commands submitted outside of the console, so you can't `cd somewhere` and expect all play commands from the outside serial port now to reference `somewhere/001.mp3`. But you can `cd somewhere` and then `ls` and `play 001.mp3` from the console.

If you specify a path to a command that does not start with "/", it will be normalized using the current working directory. So 
```
> cd /mp3
> play 001.mp3
```
will play `/mp3/001.mp3`, i.e. a file in the folder `/mp3`, but
```
> cd /mp3
> play /001.mp3
```
will play `/001.mp3`, i.e. a file in the root folder.

### `cd [<path>]`
Changes to `<path>` as the new working directory. If `<path>` is omitted, changes to `/` (the root directory).

### `pwd`
Prints the current working directory.

### `ls [<path>]`
Lists the contents of `<path>`, or the current working directory if omitted.

### `cat <filename>`
Prints the contents of `<filename>` on the console. Useful for inspecting INI or stream files, not so much for WAVs or MP3s.

### `mv <path1> <path2>`
Move the file or directory named `<path1>` (which must exist) to `<path2>` (which is overwritten without additional questions if it does not exist). Be careful with this command.

### `filemap`
Print the file map the file manager builds at startup, or at insert of the SD card. This file map governs which numerical play command issued over the serial interface is mapped to which audio file.

## Player commands

### `play <filename>`
Plays `<filename>`, which must end in `.wav`, `.mp3`, `.stream` or `.m3u`, and is treated accordingly. 

### `play <number>`
Plays a file in the root directory. Resolves `<number>` to a file name according to the resolving rules set in `config.ini` (or defaults), displays the resolved filename, and plays the file.

### `play <foldernumber> <filenumber>`
Plays a file in a folder or directory. Resolves `<foldernumber>` to a folder name according to the resolving rules set in `config.ini` (or defaults), then resolves `<filenumber>` to a file in that folder according to the same rules, displays the resolved filename, and plays the file.

### `pause [on|off]`
Pauses or unpauses the playback. Without an argument, it toggles pause on or off.

### `end`
Stops playback. (`stop` was taken by LibBB...)

### `vol [<volume>]`
Sets the master volume to `<volume>` (between 0 and 1), or queries the master volume if not given.

### `siggen on|off|sine|square|saw|volume <num>`
Controls the signal generator.
* `on` / `off`: Switch the signal generator on or off.
* `sine` / `square` / `saw`: Specify the waveform.
* `volume <num>`: Set the volume to `<num>` (between 0 and 1).