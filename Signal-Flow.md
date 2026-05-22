Signal flow is governed / manipulated by the following:
* The setting `signal_generator` in the `[global]` setting of `config.ini` adds / removes the signal generator to / from the mixer
* The setting `delay` in the `[file_player]` setting of `config.ini` adds / removes the delay effect block from the Effects Stream (which stays in the signal flow regardless of whether any effects are added)
* If the file name in the file player ends with `.stream`, it is parsed as an URL, in which case an URL stream is created as the input for the decoder stream with the URL and the constant MIME type of `audio/mp3`, and the MP3 decoder is chosen for the decoder stream.
* If the file name in the file player ends with `.wav` or `.mp3`, the decoder (WAV or MP3) for the decoder stream is chosen, and the file serves as an input.
* The cat stream switches between decoder and silence streams to continue a signal flow of silence when the decoder is at end (important so that time effects don't break up).
* The signal generator's input (saw / square / sine) is chosen based on the `waveform` setting in the `[signal_generator]` setting of `config.ini`.

<div align="center">
![Danube Fanfare Signal Flow](https://github.com/bjoerngiesler/DanubeFanfare/blob/main/doc/StreamSetup.png)
</div>
