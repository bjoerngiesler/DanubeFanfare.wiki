# INI file structure
The module reads an INI file called `config.ini` from the root directory of the SD card. This file is ignored in number-of-files requests. It is structured with section headings enclosed in square brackets. There is one special section called `global` that is active before any section heading is encountered. Each non-heading line has the form `key=value`. Spaces are permitted but stripped, except on the inside of the key and value strings. Lines that start with a `#` or a `;` are ignored as comments.

Here is an example INI file:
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

## `global` section
### `bps` (integer >0, default: 9600)
Sets the bits-per-second speed on the serial line communicating with the host. Note that the original module only supports 9600bps, and some host libraries are fixed to that speed, but on some you can freely specify. Some host microcontrollers will require a fixed bps rating from the list 9600, 19200, 28800, 38400, 57600, 76800, 115200, 230400, 460800, 576000, 921600 or so. The ESP32 doesn't care and will happily accept bps rates of up to 5000000 (5Mbps). The recommendation is to experiment and go with the highest that reliably works.

### `restart_on_insert` (boolean, default: `true`)
If this is true, when you insert the SD card all functionality will be re-parameterized from the `config.ini` file and re-started. So for example if you take the card out, change the bps rate in `config.ini` on a computer and replace the card, that `bps` rate will be set to the new value, which will break communication with the host module unless it is aware and ready. If set to false, initialization happens only once on power on. 

### `play_on_startup` (filename, default: empty)
If this is non-empty, the named file will be played on power on.

### `play_on_insert` (filename, default: empty)
If this is non-empty, the named file will be played when the SD card is inserted.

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
Sets the startup volume.

### `monaco` (one out of `off` or `on`, default: `off`)
Switches Monaco protocol on or off.

### `wifi` (one out of `off` or `on`, default: `off`)
Switches Wifi on or off.

## `monaco` section
### `mode` (one out of `off`, `station`, `bridge`, default: `off`)
* `off`: Monaco protocol disabled.
* `station`: Monaco protocol enabled (using the transport specified in the `transport` setting) as its own station. As a station, the player exposes play commands that can be mapped to any axis in the customary way.
* `bridge`: Monaco protocol enabled (using the transport specified in the `transport` setting) as a bridge, serializing/deserializing packets onto the serial port. The controller at the other end of the serial port should use a Monaco Satellite protocol to transmit / receive over the serial port itself.

### `transport` (one out of `espnow`, `bluetooth`, `udp`, default: `espnow`)
If `mode` is not `off`, this specifies which transport the Monaco protocol runs on: ESPnow, Bluetooth, or UDP over IP.

## `wifi` section
### `ssid` (string)
This is the SSID for the network to join or create.
### `password` (string)
This is the password for the network to join or create.