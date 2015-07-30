Welcome to the wave-viewer wiki!

This is a python command line tool to show waveform.

Currently the tool supports little-endian multi-channel raw data.

User can specify number of channels, sampling rate, sample size of the data,
and select one channel to view from command line.

E.g., ./wave-viewer -b 32 -r 48000 -c 8 -s 0 8ch_small.raw to view the first channel
of a 32-bit little-endian, 48000Hz sampling rate, 8-channel raw data.

This is how the program looks like:
![The example of wave-viewer usage](https://github.com/chiang831/wave-viewer/blob/master/resources/default_view.png)

You can scroll and scale vertically/horizontally at will.
![The example of scrolling and scaling usage](https://github.com/chiang831/wave-viewer/blob/master/resources/scaled_and_scrolled.png)
