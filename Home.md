Welcome to the VapourSynth-Editor wiki!

### About this fork

The purpose of this fork is
 - keeping compatibility with both VapourSynth API v3.6 and the newly introduced API v4.0 (since R55);
 - adding minor features for today's users.

The minimum supported VS version is R47. All distros mentioned in the official doc provide a newer version.

I don't plan to make big changes in UI as I won't have time to finish.

### Notes on some changes in this fork

 - When Qt can display 10-bit image in the current window, the preview clip is resampled to `RGB30` format. The exception is when the format of the preview clip is `RGB24`, it will be kept untouched.
 - The resampling to `RGB24` or `RGB30` for display now enables dithering method `error_diffusion` by default. To prevent dithering, you should resample the output clip to the same format by yourself, so that the VS internal resizer will pass through.
 - There's a setting entry asking for reloading script from disk before execution. This feature is a low-effort workaround letting the editor serve as a previewer, since there clearly exist much better Python editors. Be cautious if you edit the script via VapourSynth Editor meanwhile having this feature enabled, as there's no warning or hint for file changes.
 - In MacOS (and in Unity) the "native" menu bar on top of each screen is not used. Instead, the menu bar always follows the window of the editor. This change is made to prevent triggering a known bug which I don't have time to dig into.
 - Preview clip in `GRAY` format with RGB matrix is okay, i.e. the behavior is different from in VS.

### Notes on some VS changes that could affect the behavior of VapourSynth Editor

 - Spline64 was introduced since R49.