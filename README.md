## filebroker FFmpeg fork

This fork adds mehd fragment_duration to HLS fMP4 output. Previously, the MP4 fragment init contained no duration,
which may cause clients (e.g. Chromium) to treat the stream as live instead of a VOD stream. On Chromium-based browsers,
this enables low-delay mode with a much shallower decoded-frame buffer, making high-bitrate playback significantly more
susceptible to stalls caused by demuxer underflow.

To install dependencies and build from source, you can run this command to execute the latest release build script
```bash
curl -fsSL \
  https://github.com/filebroker/FFmpeg/releases/latest/download/install.sh \
  | bash
```

### macOS and Linux

The command above uses sudo to install releases under `/opt/filebroker-ffmpeg`
and link `ffmpeg` and `ffprobe` into `/usr/local/bin`.

For a user installation without sudo, set an absolute, writable root.
On macOS the installer still uses Homebrew for build dependencies.
On Linux, install the build dependencies first. This mode skips system
package installation.

```bash
export FILEBROKER_FFMPEG_ROOT="$HOME/.local/filebroker-ffmpeg"
curl -fsSL https://github.com/filebroker/FFmpeg/releases/latest/download/install.sh | bash
```

Add the following line to your shell profile and start a new shell:

```bash
export PATH="$HOME/.local/filebroker-ffmpeg/current/bin:$PATH"
```

Adjust the path if you chose a different root. Each release gets its own
directory. The installer refuses to overwrite an existing release and
updates the `current` symlink after the build passes the HLS test.

### Windows (x86-64)

Open [MSYS2 UCRT64](https://www.msys2.org/) and run `pacman -Syu` before using the command above.
If MSYS2 asks to close the terminal, reopen UCRT64 and repeat the update.
The installer uses pacman to install build dependencies and Windows PowerShell to switch the
`current` directory junction after testing the build. Run it as your usual user.

By default, each release gets its own directory under `%LOCALAPPDATA%\filebroker-ffmpeg`.
To choose another writable location, export `FILEBROKER_FFMPEG_ROOT` in UCRT64 first.
Existing release directories are preserved. Add the printed `current\bin` directory to your
Windows PATH once. In a new PowerShell session, check `Get-Command ffmpeg -All` for older
installations that might take precedence.

# FFmpeg README

FFmpeg is a collection of libraries and tools to process multimedia content
such as audio, video, subtitles and related metadata.

## Libraries

* `libavcodec` provides implementation of a wider range of codecs.
* `libavformat` implements streaming protocols, container formats and basic I/O access.
* `libavutil` includes hashers, decompressors and miscellaneous utility functions.
* `libavfilter` provides means to alter decoded audio and video through a directed graph of connected filters.
* `libavdevice` provides an abstraction to access capture and playback devices.
* `libswresample` implements audio mixing and resampling routines.
* `libswscale` implements color conversion and scaling routines.

## Tools

* [ffmpeg](https://ffmpeg.org/ffmpeg.html) is a command line toolbox to
  manipulate, convert and stream multimedia content.
* [ffplay](https://ffmpeg.org/ffplay.html) is a minimalistic multimedia player.
* [ffprobe](https://ffmpeg.org/ffprobe.html) is a simple analysis tool to inspect
  multimedia content.
* Additional small tools such as `aviocat`, `ismindex` and `qt-faststart`.

## Documentation

The offline documentation is available in the **doc/** directory.

The online documentation is available in the main [website](https://ffmpeg.org)
and in the [wiki](https://trac.ffmpeg.org).

### Examples

Coding examples are available in the **doc/examples** directory.

## License

FFmpeg codebase is mainly LGPL-licensed with optional components licensed under
GPL. Please refer to the LICENSE file for detailed information.

## Contributing

Patches should be submitted to [Forgejo](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls) or the [ffmpeg-devel mailing list](https://lists.ffmpeg.org/mailman3/lists/ffmpeg-devel.ffmpeg.org/) using `git format-patch` or `git send-email`. Github pull requests should be avoided because they are not part of our review process and **will be ignored**.

See [https://ffmpeg.org/developer.html](https://ffmpeg.org/developer.html) for more information.
