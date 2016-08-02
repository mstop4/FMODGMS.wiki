v.0.6.1
-------

__FMODGMS Library__

- FMOD Studio API version used: 1.08.07
- Added preliminary support for read UTF-16 encoded tags from audio files (e.g. most ID3v2 tags in MP3s). FMODGMS can currently only read a small subset of UTF-8 and UTF-16 characters, i.e. the ASCII subset.
- build.sh in the source now uses clang++ instead of g++.

__FMODGMS Test Program (1.4.0)__

- Added ID3v2 tag reading example in MP3 demo.
- Added Vorbis tag reading example in OGG demo.
- Code optimizations to the GUI.

v.0.6.0.1
---------

__FMODGMS Test Program (1.3.5)__

- Added tag extraction demo
- Other minor changes to the UI

v.0.6.0
-------

__FMODGMS library__

- FMOD Studio version: 1.08.04
- Added follow tag functions:
    - FMODGMS_Snd_Get_TagTypeFromIndex
    - FMODGMS_Snd_Get_TagDataTypeFromIndex
    - FMODGMS_Snd_Get_TagRealFromIndex
    - FMODGMS_Snd_Get_TagStringFromIndex
    - FMODGMS_Snd_Get_TagTypeFromName
    - FMODGMS_Snd_Get_TagDataTypeFromName
    - FMODGMS_Snd_Get_TagRealFromName
    - FMODGMS_Snd_Get_TagStringFromName
- Modified some output strings in FMODGMS_Snd_Get_Type for added clarity

v.0.5.1
-------

- FMOD Studio version: 1.08.02

v.0.5.0
-------

__FMODGMS Test Program (1.3.1)__

- Windows: MIDI demo now properly loops

__FMODGMS library__

- Built with FMOD Studio 1.08.00
- Added preliminary FFT DSP and spectrum analysis support.
- Added the following functions:
 - FMODGMS_Sys_Get_SampleRate
 - FMODGMS_FFT_Set_WindowSize (buggy)
 - FMODGMS_FFT_Get_DominantFrequency
 - FMODGMS_FFT_Get_BinValue
 - FMODGMS_FFT_Get_NumBins
- Minor fixes to the error-handling in some functions

__FMODGMS Test Program (1.3.0)__

- Added dominant frequency indicator
- Added spectrum visualizer

v.0.4.1
-------

__FMODGMS library__

- Improved FMODGMS_Sys_Close
- Minor Fixes

__FMODGMS Test Program (1.2.1)__

- Added MIDI demo to Windows build. Demo would crash in Linux if no MIDI synth were found on the system.

v.0.4.0
-------

__FMODGMS library__

- Added the following functions:
 - FMODGMS_Sys_Update
 - FMODGMS_Chan_Set_Position
 - FMODGMS_Chan_Set_Volume
 - FMODGMS_Chan_Set_Frequency
 - FMODGMS_Chan_Set_Pitch
 - FMODGMS_Chan_Set_ModOrder
 - FMODGMS_Chan_Set_ModRow
 - FMODGMS_Chan_Get_Volume
 - FMODGMS_Chan_Get_Frequency
 - FMODGMS_Chan_Get_Pitch
- Some minor optimizations

__FMODGMS Test Program (1.2.0)__

- Added functions to manipulate volume, frequency and pitch
- Added MP3 demo with custom loop points. (Represents a more typical use case than the OGG demo.)

v.0.3.2
-------

- Built with FMOD Studio 1.07.07
- Fixed a bug where attempting to stop or remove a channel before it was first used would cause a crash.
- Added functions: FMODGMS_Chan_PauseChannel and FMODGMS_Chan_ResumeChannel.
- Changed all parameters named "index" to "channel" in Chan functions for consistency.

v.0.3.1
--------

- First test release
