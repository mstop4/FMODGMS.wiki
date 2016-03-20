Welcome to the FMODGMS wiki!

Changelog
---------

v.0.5.0
-------

__FMODGMS library__

- Added preliminary FFT DSP and spectrum analysis support.
- Added the following functions:
 - FMODGMS_Sys_Get_SampleRate
 - FMODGMS_FFT_Set_WindowSize (buggy)
 - FMODGMS_FFT_Get_DominantFrequency
 - FMODGMS_FFT_Get_BinValue
 - FMODGMS_FFT_Get_NumBins
- Minor fixes to the error-handling in some functions

__FMODGMS Test Program__

- Added dominant frequency indicator
- Added spectrum visualizer

v.0.4.1
-------

__FMODGMS library__

- Improved FMODGMS_Sys_Close
- Minor Fixes

__FMODGMS Test Program__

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

__FMODGMS Test Program__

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

