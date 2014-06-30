[Dirt](https://github.com/yaxu/Dirt) implements inbuilt compression by default. (Anny sez this compressor has a strange property of modifying the loudness of channels based on gain relative to others. You may have a different experience.)

You may prefer to patch Dirt output into an external compressor (such as [Radium](https://packages.debian.org/sid/radium-compressor)). If so, in older versions of Dirt, you can disable this compression by changing the following line in Makefile:

```
CFLAGS += -g -I/usr/local/include -Wall -O3 -std=gnu99 -DCHANNELS=2 -DDIRTYCOMPRESSOR
```

Just remove `-DDIRTYCOMPRESSOR`, save, and `make clean; make` to recreate Dirt without the compressor.

In newer versions (more specifically, as of [Dirt/75cd48a](https://github.com/yaxu/Dirt/commit/75cd48acc65e1b7ce32c0f88014c50fb76e7c948)) the compressor is enabled by default regardless of this flag. In order to run Dirt without compression, pass a `--no-dirty-compressor` runtime argument:

```
./dirt --no-dirty-compressor
```