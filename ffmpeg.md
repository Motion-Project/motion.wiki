To compile your own ffmpeg and use it with motion:

```
git clone https://github.com/FFmpeg/FFmpeg.git ffmpeg
cd ffmpeg
./configure --prefix=/home/odroid/git/ffmpeg/out
make -j3
make install
cd ../motion/
PKG_CONFIG_PATH=/home/odroid/git/ffmpeg/out/lib/pkgconfig cmake .
make
```