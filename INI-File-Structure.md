The module reads an INI file called `config.ini` from the root directory of the SD card. This file is ignored in number-of-files requests, so if there is only the INI file in the root of the card, the protocol reports 0 files. 

The INI file is structured with section headings enclosed in square brackets. There is one special section called `global` that is active before any section heading is encountered. 

# Keys and values
* Each heading line has the form `[heading_name]`.
* Each non-heading line has the form `key=value`.
* Each valid key has a default value, so no value has to be specified for any key. If you're happy with all of the default settings, you don't need an INI file at all.
* Spaces are permitted but stripped from the start and end of the key and value strings. So a line `   hello =    all you  people    ` gets parsed into a key of `hello` and a value of `all you  people`. 
* If you need spaces at the beginning or end of a line, the value can be enclosed by double quotes `"`. So a line `   hello = "   all you  people    "` gets parsed into a key of `hello` and a value of `   all you  people    `, preserving all spaces between the quotes.
* Lines that start with a `#` or a `;` are ignored as comments.
* Boolean values can use `1`, `on`, `yes`, or `true` for a true value, and `0`, `off`, `no`, or `false` for a false value.

# Example INI file
```
[global]
# The previous line can be omitted if the global section is at the beginning 
# of the file before any other section
bps = 9600
restart_on_insert = true
play_on_startup = /startup.wav
play_on_insert = /insert.wav
file_indexing = alnum
```

# Sections and Keys

## `global` section

This section controls file sorting, communication parameters, and governs features to be turned on or off. Those individual features are then further parameterized in their own sections. The section `[global]` does not have to be explicitly declared, all settings encountered in the INI file before a section heading (other than `[global]`) are placed in this section.

### `ignore_dotfiles` (boolean, default: `true`)
If this is true, files and folders starting with a "." are ignored for all operations triggered by one of the protocols. They can still be used as direct filenames though (so for example `play_on_startup` can refer to a file in a folder starting with ".").

### `ignore_nonnumeric` (boolean, default: `false`)
If this is true, files and folders that do not start with numeric characters are ignored for all operations triggered by one of the protocols. So `hello.wav` would be ignored, but `1hello.wav` or `007hello.mp3` would not.

### `file_indexing` (One out of `orig`, `alnum`, `numal`, default: `numal`)
This setting defines the numbering scheme used to address files on the SD card.
* `orig`: This is the setting on the original, which uses the FAT file system table without any sorting as an index, so files are numbered in the order they were uploaded to the SD card, without looking at the file name at all. (Depending on the settings of `ignore_dotfiles` and `ignore`, numbering is skipped for ignored files or the actual original behavior is 100% replicated.)
* `alnum`: Alphanumeric ordering, following strict letter by letter order. Here if you're using a numerical scheme at the start of your file names, you have to be careful about leading zeroes etc., because 02.wav will be ordered before 1.wav.
* `numal`: Alphanumeric ordering that is aware of numeric prefixes. The algorithm will look at any leading digits and will use these for the numbering scheme. This scheme will order all files that do not have leading digits after all those who do. Note this scheme can cause gaps in the numbering, so it's possible that `last_file_index > num_files`.

Here is a comparison of the different schemes:
```
                                file_indexing scheme
Filename  |  Upload order  |  orig  |  alnum  |  numal
========     ============     ====     =====     =====
001.wav           3             3        2         1  
0002.mp3          1             1        1         2  
7.wav             4             4        3         7  
hello.wav         2             2        4         8  
```

### `volume` (float from 0 to 1, default: 1)
Sets the overall mixer output volume. The individual sound generators have their own `volume` setting which controls the mixer input volume.

### `bps` (integer >0, default: 9600)
Sets the bits-per-second speed on the serial line communicating with the host. Note that the original module only supports 9600bps, and some host libraries are fixed to that speed, but on some you can freely specify. Some host microcontrollers will require a fixed bps rating from the list 9600, 19200, 28800, 38400, 57600, 76800, 115200, 230400, 460800, 576000, 921600 or so. The ESP32 doesn't care and will happily accept bps rates of up to 5000000 (5Mbps). The recommendation is to experiment and go with the highest that reliably works.

### `monaco` (boolean, default: `false`)
Switches Monaco protocol on or off. See the `[monaco]` section below for configurable settings.

### `wifi` (boolean, default: `false`)
Switches Wifi on or off. See the `[wifi]` section below for configurable settings.

### `signal_generator` (boolean, default: `false`)
Switches the signal generator on or off ("plugs"/"unplugs" it in the mixer). See the `[signal_generator]` section below for configurable settings, including its own volume. 

## `[file_player]` section

### `volume` (float between 0 and 1, default: 1)
Set the volume of the file player mixer input. You can use this together with the other volume settings to mix the different audio inputs, and then attenuate the mix with the `volume` setting in the `global` section.

### `play_on_startup` (filename, default: empty)
If this is non-empty, the named file will be played on power on.

### `play_on_insert` (filename, default: empty)
If this is non-empty, the named file will be played when the SD card is inserted.

### `play_on_remove` (filename, default: empty)
If this is non-empty, the named file will be loaded from SD card into RAM, and played when the SD card is removed. For obvious reasons we can't play it from SD card 😄. Please note that unlike `play_on_startup` or `play_on_insert`, this must be an actual audio file (MP3 or WAV); playlists are not supported here, again for obvious reasons. Streams might be in the future... listening to the radio while you've pulled your SD card doesn't sound like a bad idea...

### `delay` (boolean, default: `false`)
Switch the delay effect on the file player on or off. The delay is just the first effect to be supported, and it only affects the file player stream for now (a digital delay on a static signal generator waveform doesn't make much sense).

### `delay_depth` (float between 0 and 1, default: 0.4)
Set the depth of the digital delay.

### `delay_feedback` (float between 0 and 1, default: 0.3)
Set the feedback of the digital delay.

### `delay_time` (float, default: 0.3)
Set the delay time in seconds.

## `[signal_generator]` section
The signal generator, together with the rudimentary volume meter provided by the ESP32's yellow onboard LED, is a very useful tool to debug your audio output. You can use it to see whether the player *thinks* it's making sound (yellow LED on), so if that works but your MP3s don't, maybe there's something wrong with the file format; you can use it to hook up an oscilloscope on the output and see if you're getting the expected peak to peak voltage (should be +-1.75V at 100% volume); you can use it with an oscilloscope to see where in your signal path you're getting distortion; etc etc.
***Note:*** The Audio BFF does not actually output a smooth analog waveform but a 300kHz PWM stream, and it relies on the speaker membrane's inertia to smooth this out into a proper signal. If you're looking at the signal with a scope, depending on your scope's resolution you may see a smooth signal, or a high-frequency PWM, or something in between.

### `frequency` (float (Hz), default: 440.0)
The frequency in Hz for the signal generator.
### `volume` (float between 0 and 1, default: 1)
The mixer input volume for the signal generator.
### `waveform` (one of `sine`, `square`, `sawtooth`)
The waveform for the signal generator. No PWM yet, sorry @Nick Batt...

## `[wifi]` section
### `ssid` (string)
This is the SSID for the network to join or create.
### `password` (string)
This is the password for the network to join or create.

## `[monaco]` section
***Please note that this is theoretical, Monaco protocol is not supported yet!***

### `mode` (one out of `off`, `station`, `bridge`, default: `off`)
* `off`: Monaco protocol disabled.
* `station`: Monaco protocol enabled (using the transport specified in the `transport` setting) as its own station. As a station, the player exposes play commands that can be mapped to any axis in the customary way.
* `bridge`: Monaco protocol enabled (using the transport specified in the `transport` setting) as a bridge, serializing/deserializing packets onto the serial port. The controller at the other end of the serial port should use a Monaco Satellite protocol to transmit / receive over the serial port itself.

### `transport` (one out of `espnow`, `bluetooth`, `udp`, default: `espnow`)
If `mode` is not `off`, this specifies which transport the Monaco protocol runs on: ESPnow, Bluetooth, or UDP over IP.