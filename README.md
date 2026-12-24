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

Patches should be submitted to the ffmpeg-devel mailing list using
`git format-patch` or `git send-email`. Github pull requests should be
avoided because they are not part of our review process and will be ignored.

# Compiling for Warcraft Recorder (Linux)
```
# Static mbedTLS, for https support. Threading must be enabled.
MBEDTLS=$PWD/../mbedtls
git clone --depth 1 --branch v3.6.8 --recurse-submodules --shallow-submodules \
  https://github.com/Mbed-TLS/mbedtls.git $MBEDTLS
(cd $MBEDTLS && python3 scripts/config.py set MBEDTLS_THREADING_C)
(cd $MBEDTLS && python3 scripts/config.py set MBEDTLS_THREADING_PTHREAD)
cmake -S $MBEDTLS -B $MBEDTLS/build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
  -DUSE_STATIC_MBEDTLS_LIBRARY=ON \
  -DUSE_SHARED_MBEDTLS_LIBRARY=OFF \
  -DENABLE_PROGRAMS=OFF \
  -DENABLE_TESTING=OFF \
  -DCMAKE_INSTALL_LIBDIR=lib \
  -DCMAKE_INSTALL_PREFIX=$MBEDTLS/install
cmake --build $MBEDTLS/build -j$(nproc)
cmake --install $MBEDTLS/build

# Static dav1d, for AV1
DAV1D=$PWD/../dav1d
git clone --depth 1 --branch 1.5.5 \
  https://code.videolan.org/videolan/dav1d.git $DAV1D
meson setup $DAV1D/build $DAV1D \
  --prefix=$DAV1D/install \
  --libdir=lib \
  --buildtype=release \
  --default-library=static \
  -Denable_tools=false \
  -Denable_tests=false
ninja -C $DAV1D/build install

# Requires vulkan-headers
PKG_CONFIG_PATH=$DAV1D/install/lib/pkgconfig ./configure \
  --enable-gpl \
  --enable-version3 \
  --enable-libx264 \
  --enable-libopus \
  --enable-libdav1d \
  --enable-mbedtls \
  --enable-shared \
  --enable-static \
  --disable-sndio \
  --extra-cflags="-fPIC -include $PWD/glibc-compat.h -I$MBEDTLS/install/include" \
  --extra-cxxflags="-fPIC" \
  --extra-ldflags="-L$MBEDTLS/install/lib" \
  --prefix=$PWD/build

# Disable isatty to avoid seccomp sandbox crashes in Electron
sed -i 's/#define HAVE_ISATTY 1/#define HAVE_ISATTY 0/' config.h

make -j$(nproc)
make install
```

