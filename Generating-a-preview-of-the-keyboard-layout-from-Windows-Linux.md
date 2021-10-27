# Windows

- Install WSL (I tried with WSL1).
- Install [VcXsrv](https://sourceforge.net/projects/vcxsrv/) (don't use Xming instead, it doesn't work).
- Copy the Linux layout file `us_qwerty-fr` to `C:\Program Files\VcXsrv\xkbdata\symbols\`.
- `gkbd-keyboard-display -l us_qwerty-fr`.

# Linux

- Copy the Linux layout file `us_qwerty-fr` to `/usr/share/X11/xkb/symbols/`.
- `gkbd-keyboard-display -l us_qwerty-fr`.