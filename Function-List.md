**Work in progress**

System Functions
-----

real **FMODGMS_Sys_Create**()  
Creates the system.

real **FMODGMS_Sys_Initialize**(real *maxChan*)  
Initializes the system.

real **FMODGMS_Sys_Update**()  
Updates the FMOD system and spectrum DSP.

real **FMODGMS_Sys_Close**()  
Closes and releases the system.

real **FMODGMS_Sys_Set_SoftwareFormat**(real *sampleRate*,real *speakermode*)  
Sets the playback sample rate and speaker mode.

real **FMODGMS_Sys_Get_SampleRate**()  
Gets the playback sample rate.

real **FMODGMS_Sys_Get_CPUUsage**()  
Return total CPU usage.

real **FMODGMS_Sys_Get_MaxSoundIndex**()  
Returns the highest index in the sound list (number of sounds - 1).

real **FMODGMS_Sys_Get_MaxChannelIndex**()  
Returns the highest index in channel list (number of channels - 1).

FFT (Spectrum) Functions
----

real **FMODGMS_FFT_Set_WindowSize**(real *size*)  
Sets the FFT window size (winodw size = 2 * nyquist = 2 * number of bins). FMODGMS_FFT_Get_NumBins should be called after this function to ensure the game know what the new number of bins are. (NOTE: Doesn't work yet.)

real **FMODGMS_FFT_Get_DominantFrequency**()  
Returns the domainant frequency.

real **FMODGMS_FFT_Get_BinValue**(real *index*)  
Returns the value of a certain bin in the spectrum.

real **FMODGMS_FFT_Get_NumBins**()  
Returns the number of nims in the spectrum data (= nyquist = windowSize / 2).

Sound Functions
----

real **FMODGMS_Snd_LoadSound**(string *filename*)  
Loads a sound and indexes it in the sound list.

real **FMODGMS_Snd_LoadStream**(string *filename*)  
Loads a sound to a stream and indexes it in sound list.

real **FMODGMS_Snd_Unload**(real index)  
real **FMODGMS_Snd_PlaySound**(real index,real channel)  
real **FMODGMS_Snd_Set_LoopMode**(real index,real modem,real times)  
real **FMODGMS_Snd_Set_LoopPoints**(real index,real start,real end)  
real **FMODGMS_Snd_Get_LoopPoints**(real index,real which)  
real **FMODGMS_Snd_Get_NumTags**(real index)  

string **FMODGMS_Snd_Get_TagName**(real soundIndex,real tagIndex)  
string **FMODGMS_Snd_Get_TagTypeFromIndex**(real soundIndex,real tagIndex)  
string **FMODGMS_Snd_Get_TagDataTypeFromIndex**(real soundIndex,real tagIndex)  
real **FMODGMS_Snd_Get_TagRealFromIndex**(real soundIndex,real tagIndex)  
string **FMODGMS_Snd_Get_TagStringFromIndex**(real soundIndex,real tagIndex)  

string **FMODGMS_Snd_Get_TagTypeFromName**(real soundIndex, string tagName)  
string **FMODGMS_Snd_Get_TagDataTypeFromName**(real soundIndex, string tagName)  
real **FMODGMS_Snd_Get_TagRealFromName**(real soundIndex, string tagName)  
string **FMODGMS_Snd_Get_TagStringFromName**(real soundIndex, string tagName)  

string **FMODGMS_Snd_Get_Type**(real index)  

// Channel Functions
real **FMODGMS_Chan_CreateChannel**()  
real **FMODGMS_Chan_RemoveChannel**(real channel)  
real **FMODGMS_Chan_PauseChannel**(real channel)  
real **FMODGMS_Chan_ResumeChannel**(real channel)  
real **FMODGMS_Chan_StopChannel**(real channel)  
real **FMODGMS_Chan_Set_Position**(real channel,real pos)  
real **FMODGMS_Chan_Set_Volume**(real channel,real vol)  
real **FMODGMS_Chan_Set_Frequency**(real channel,real freq)  
real **FMODGMS_Chan_Set_Pitch**(real channel,real pitch)  
real **FMODGMS_Chan_Set_ModOrder**(real channel,real ord)  
real **FMODGMS_Chan_Set_ModRow**(real channel,real row)  
real **FMODGMS_Chan_Get_Position**(real channel)  
real **FMODGMS_Chan_Get_Volume**(real channel)  
real **FMODGMS_Chan_Get_Frequency**(real channel)  
real **FMODGMS_Chan_Get_Pitch**(real channel)  
real **FMODGMS_Chan_Get_ModOrder**(real channel)  
real **FMODGMS_Chan_Get_ModPattern**(real channel)  
real **FMODGMS_Chan_Get_ModRow**(real channel)  

// Utility Functions
string **FMODGMS_Util_GetErrorMessage**()  