# ModUI.ShowRetryCancelMessage Method 
 

Show simple retry/cancel message, and do something when user click retry.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void ShowRetryCancelMessage(
	string message,
	string title,
	Action ifRetry,
	UnityAction ifRetryUA = null
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModUI.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: System.String<br />>Message content</dd><dt>title</dt><dd>Type: System.String<br />Title of message</dd><dt>ifRetry</dt><dd>Type: System.Action<br />What to do when user click retry</dd><dt>ifRetryUA (Optional)</dt><dd>Type: UnityAction<br />What to do when user click retry (UnityAction)</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_ModUI">ModUI Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />