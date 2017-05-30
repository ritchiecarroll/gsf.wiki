# MeasureSize.ValidateNoteValueAtBeat Method (NoteValueBritish, Int32, Int32)
 

Validates that given note value will fit within this <a href="T_GSF_Media_Music_MeasureSize">MeasureSize</a> for specified beat.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ValidateNoteValueAtBeat(
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> noteValue,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> beat,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**VB**<br />
``` VB
Public Sub ValidateNoteValueAtBeat ( 
	noteValue As <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>,
	beat As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	dots As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void ValidateNoteValueAtBeat(
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> noteValue, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> beat, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**F#**<br />
``` F#
member ValidateNoteValueAtBeat : 
        noteValue : <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> * 
        beat : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        dots : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ValidateNoteValueAtBeat(noteValue, beat, dots);
```


#### Parameters
&nbsp;<dl><dt>noteValue</dt><dd>Type: <a href="T_GSF_Media_Music_NoteValueBritish">GSF.Media.Music.NoteValueBritish</a><br />Named note value to validate.</dd><dt>beat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Beat within in measure where note value is trying to fit.</dd><dt>dots</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Dot length extensions to apply to named note value.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_Music_MeasureSize">MeasureSize Class</a><br /><a href="Overload_GSF_Media_Music_MeasureSize_ValidateNoteValueAtBeat">ValidateNoteValueAtBeat Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />