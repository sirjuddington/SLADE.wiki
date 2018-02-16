# FAQ

**Q. Why are all graphics displayed in greyscale?** \
**A.** Doom format graphics (and some others) do not store colour information with them and require an external palette. Make sure a valid Base Resource Archive is selected, or a Palette is selected in the toolbar at the top of the window.

**Q. Why can't I play any MIDI music in SLADE?** \
**A.** SLADE needs to be configured correctly to play MIDI music using either fluidsynth or timidity. Make sure a soundfont is selected in the audio preferences.

# Troubleshooting

## Linux Issues

#### Audio from other applications crackles while SLADE is running

This is a known issue with PulseAudio, see here for a potential fix: https://wiki.archlinux.org/index.php/PulseAudio/Troubleshooting#Glitches.2C_skips_or_crackling