# TouchTone.GetTouchTones Method (String, Double, Double)
 

Get array of touch tones for given string.

**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_Sound_DTMF">DTMF</a>[] GetTouchTones(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> keys,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> keyDuration,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> interKeyPause
)
```

**VB**<br />
``` VB
Public Shared Function GetTouchTones ( 
	keys As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	keyDuration As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	interKeyPause As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="T_GSF_Media_Sound_DTMF">DTMF</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="T_GSF_Media_Sound_DTMF">DTMF</a>^>^ GetTouchTones(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ keys, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> keyDuration, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> interKeyPause
)
```

**F#**<br />
``` F#
static member GetTouchTones : 
        keys : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        keyDuration : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        interKeyPause : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_Media_Sound_DTMF">DTMF</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.TouchTone.GetTouchTones = function(keys, keyDuration, interKeyPause);
```


#### Parameters
&nbsp;<dl><dt>keys</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String of touch tone characters to convert to touch tones.</dd><dt>keyDuration</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Duration of touch tone key press in seconds, typically fractional.</dd><dt>interKeyPause</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Time to wait between key presses in seconds, typically fractional.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_Sound_DTMF">DTMF</a>[]<br />Array of touch tones for given string.

## Remarks
Non-touch tone characters are ignored. Commas are interpreted as a one second pause.

## See Also


#### Reference
<a href="T_GSF_Media_Sound_TouchTone">TouchTone Class</a><br /><a href="Overload_GSF_Media_Sound_TouchTone_GetTouchTones">GetTouchTones Overload</a><br /><a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />