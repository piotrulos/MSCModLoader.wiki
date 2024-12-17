# ModAudio.LoadAudioClipFromFile Method 
 

Load audio from file and return as AudioClip (supported formats: *.mp3, *.ogg, *.wav, *.aiff, *.flac)

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public static AudioClip LoadAudioClipFromFile(
	string path,
	bool doStream
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModAudio.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: System.String<br />Path to audio file</dd><dt>doStream</dt><dd>Type: System.Boolean<br />Stream from HDD instead of loading to memory</dd></dl>

#### Return Value
Type: AudioClip<br />AudioClip

## See Also


#### Reference
<a href="T_MSCLoader_ModAudio">ModAudio Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />