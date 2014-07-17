If you have a multichannel sound module, and a lot of speakers, you may wish to use tidal in multichannel mode. Another possibility is that you want to make a multitrack recording, or send a pattern to a headphone channel for previewing.

### Dirt ###

To do this, first you have to start the Dirt synth with more channels than the default of 2 (stereo).

As of commit [95fef4f6](https://github.com/yaxu/Dirt/commit/95fef4f60435392cca11da5b73b240c199ec8462) (July 8), you can start Dirt in multichannel mode with the command line option `--channels` or `-c`, like this:

```bash
$ ./dirt --channels 8
```

If you have an older version, you have to configure and recompile the Dirt synth.

First, edit the Makefile, changing `-DCHANNELS=2` into `-DCHANNELS=4`, or however many channels you have. You will probably also want to remove the `-DDIRTYCOMPRESSOR` option, as that is a mono compressors. Then, from a terminal window, change into the dirt folder, and run `make clean` and then `make`.

### Tidal ###

From Tidal, you address the different channels with the `pan` synth parameter, for example, this would play on each of the four speakers:

```
sound "numbers:0 numbers:1 numbers:2 numbers:3"
  |+| pan "0 1 2 3"
```

It does equal power panning, so for example `2.5` would be halfway between speakers 3 and 4 (since it starts counting at 0). If you go higher than the number of channels you have, it'll wrap round, so with 4 channels, the 5th speaker goes to the 1st channel.