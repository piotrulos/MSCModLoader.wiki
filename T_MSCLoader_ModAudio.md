# ModAudio Class


Audio library (play local ".ogg", ".ogv", ".mp3", ".flac", ".wav", ".aiff" files)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.0.388

**C#**
``` C#
public class ModAudio : MonoBehaviour
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/ModAudio.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  ModAudio</td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_MSCLoader_ModAudio_LoadAudioClipFromFile">LoadAudioClipFromFile</a></td>
<td>Load audio from file and return as AudioClip (supported formats: *.mp3, *.ogg, *.wav, *.aiff, *.flac)</td></tr>
<tr>
<td><a href="M_MSCLoader_ModAudio_LoadAudioFromFile">LoadAudioFromFile</a></td>
<td>Load audio from file</td></tr>
<tr>
<td><a href="M_MSCLoader_ModAudio_Play">Play()</a></td>
<td>Play loaded audio file</td></tr>
<tr>
<td><a href="M_MSCLoader_ModAudio_Play_1">Play(Single, Single)</a></td>
<td>Play loaded audio file from specifed time.</td></tr>
<tr>
<td><a href="M_MSCLoader_ModAudio_Stop">Stop</a></td>
<td>Stop playing audio file</td></tr>
<tr>
<td><a href="M_MSCLoader_ModAudio_Time">Time</a></td>
<td>Get current time position of audio file</td></tr>
<tr>
<td><a href="M_MSCLoader_ModAudio_TotalTime">TotalTime</a></td>
<td>Get total time of audio file</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_MSCLoader_ModAudio_allowedExtensions">allowedExtensions</a></td>
<td>Allowed audio extensions (for easy string comparation)</td></tr>
<tr>
<td><a href="F_MSCLoader_ModAudio_audioSource">audioSource</a></td>
<td>Your AudioSource goes here</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
