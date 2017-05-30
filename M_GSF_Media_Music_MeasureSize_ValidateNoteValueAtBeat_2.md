# MeasureSize.ValidateNoteValueAtBeat Method (Double, Int32)
 

Validates that given note value will fit within this <a href="T_GSF_Media_Music_MeasureSize">MeasureSize</a> for specified beat.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ValidateNoteValueAtBeat(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> noteValue,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> beat
)
```

**VB**<br />
``` VB
Public Sub ValidateNoteValueAtBeat ( 
	noteValue As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	beat As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void ValidateNoteValueAtBeat(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> noteValue, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> beat
)
```

**F#**<br />
``` F#
member ValidateNoteValueAtBeat : 
        noteValue : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        beat : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ValidateNoteValueAtBeat(noteValue, beat);
```


#### Parameters
&nbsp;<dl><dt>noteValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Note value (i.e., length) to validate.</dd><dt>beat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Beat within in measure where note value is trying to fit.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_Music_MeasureSize">MeasureSize Class</a><br /><a href="Overload_GSF_Media_Music_MeasureSize_ValidateNoteValueAtBeat">ValidateNoteValueAtBeat Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />