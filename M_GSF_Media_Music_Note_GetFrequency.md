# Note.GetFrequency Method (Char, Int32, Boolean)
 

Gets the specified note frequency.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetFrequency(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> note,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> octave,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> sharp
)
```

**VB**<br />
``` VB
Public Shared Function GetFrequency ( 
	note As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>,
	octave As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	sharp As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetFrequency(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> note, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> octave, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> sharp
)
```

**F#**<br />
``` F#
static member GetFrequency : 
        note : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        octave : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        sharp : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Note.GetFrequency = function(note, octave, sharp);
```


#### Parameters
&nbsp;<dl><dt>note</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Note (A - G) to retrieve.</dd><dt>octave</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Octave of the the note to retrieve (0 - 8).</dd><dt>sharp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates to get the "sharp" version of the note.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The specified note.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Notes must be A - G, octaves must be 0 - 8, first note is C0, last note is D8S.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Sharps are not defined for notes 'B' and 'E'.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="Overload_GSF_Media_Music_Note_GetFrequency">GetFrequency Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />