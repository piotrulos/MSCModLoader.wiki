# ModAudio Class
 

Audio library (play local *.mp3, *.ogg, *.wav, *.aiff, *.flac)


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Object<br />&nbsp;&nbsp;&nbsp;&nbsp;Component<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Behaviour<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MonoBehaviour<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MSCLoader.ModAudio<br />
**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public class ModAudio : MonoBehaviour
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModAudio.cs" title="View the source code">View Source</a><br />
The ModAudio type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModAudio_LoadAudioClipFromFile">LoadAudioClipFromFile</a></td><td>
Load audio from file and return as AudioClip (supported formats: *.mp3, *.ogg, *.wav, *.aiff, *.flac)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_ModAudio_LoadAudioFromFile">LoadAudioFromFile</a></td><td>
Load audio from file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_ModAudio_Play">Play()</a></td><td>
Play loaded audio file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_ModAudio_Play_1">Play(Single, Single)</a></td><td>
Play loaded audio file from specifed time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_ModAudio_Stop">Stop</a></td><td>
Stop playing audio file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_ModAudio_Time">Time</a></td><td>
Get current time position of audio file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_ModAudio_TotalTime">TotalTime</a></td><td>
Get total time of audio file</td></tr></table>&nbsp;
<a href="#modaudio-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_ModAudio_audioSource">audioSource</a></td><td>
Your AudioSource goes here</td></tr></table>&nbsp;
<a href="#modaudio-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a><br />