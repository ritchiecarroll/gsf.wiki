# Note.CalculateValueTime Method 
 

Calculates the actual time duration, in seconds, for the specified tempo that the note value will last. For example, if tempo is M.M. 120 quarter-notes per minte, then each quarter-note would last a half-second.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> CalculateValueTime(
	<a href="T_GSF_Media_Music_Tempo">Tempo</a> tempo
)
```

**VB**<br />
``` VB
Public Function CalculateValueTime ( 
	tempo As <a href="T_GSF_Media_Music_Tempo">Tempo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> CalculateValueTime(
	<a href="T_GSF_Media_Music_Tempo">Tempo</a>^ tempo
)
```

**F#**<br />
``` F#
member CalculateValueTime : 
        tempo : <a href="T_GSF_Media_Music_Tempo">Tempo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
function CalculateValueTime(tempo);
```


#### Parameters
&nbsp;<dl><dt>tempo</dt><dd>Type: <a href="T_GSF_Media_Music_Tempo">GSF.Media.Music.Tempo</a><br />Tempo used to calculate note value time.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Calculated note value time.

## Remarks
Calculated value is cached and available from <a href="P_GSF_Media_Music_Note_ValueTime">ValueTime</a> property.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />