# Note.GetFrequency Method (String)
 

Gets the specified note frequency.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetFrequency(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> noteID
)
```

**VB**<br />
``` VB
Public Shared Function GetFrequency ( 
	noteID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetFrequency(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ noteID
)
```

**F#**<br />
``` F#
static member GetFrequency : 
        noteID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Note.GetFrequency = function(noteID);
```


#### Parameters
&nbsp;<dl><dt>noteID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />ID of the note to retrieve - expected format is "Note + Octave + S?" (e.g., A2 or C5S)</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The specified note.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>noteID is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Invalid note ID format - expected "Note + Octave + S?" (e.g., A2 or C5S).</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="Overload_GSF_Media_Music_Note_GetFrequency">GetFrequency Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />