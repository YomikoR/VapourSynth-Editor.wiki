### Preview
 - Display in 10-bit color depth in Linux when allowed.
 - Video clip will be resampled to 10-bit/8-bit RGB with dithering enabled. To prevent dithering, you need to provide your RGB30/RGB24 video clip in your output, and let VSEditor take the no-op.
 - Playback rate on VFR clip respects frame duration properties. A number of commonly used source filters tag `_DurationNum` and `_DurationDen` for each frame, which are used to decide its duration.
 - Variable format and variable shape video nodes are supported since mod-6.

### Interface
 - The programs launch as console applications in Windows (other than GUI applications). You can print things to the console.
 - Switch between output index 0-9 by hotkeys `0`-`9`. Note: index 0 must be available. Hotkeys can be assigned to other keys in settings.
 - Zoom ratio adjustment for mouse scrolling is limited to reasonable values and step sizes, e.g. only integer scaling is allowed for "Nearest".
 - A frame props panel by hotkey `P`.