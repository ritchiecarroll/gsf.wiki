# Tempo.CalculateNoteValueTime Method (NoteValueBritish, Int32)
 

Calculates the actual time duration, in seconds, for the given tempo that the specified source note value will last. For example, if tempo is M.M. 120 crotchets per minute, then each crotchet would last a half-second.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> CalculateNoteValueTime(
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**VB**<br />
``` VB
Public Function CalculateNoteValueTime ( 
	source As <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>,
	dots As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> CalculateNoteValueTime(
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> source, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**F#**<br />
``` F#
member CalculateNoteValueTime : 
        source : <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> * 
        dots : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
function CalculateNoteValueTime(source, dots);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_GSF_Media_Music_NoteValueBritish">GSF.Media.Music.NoteValueBritish</a><br />Source note value.</dd><dt>dots</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total dotted note length extensions to apply.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Actual duration of note value in seconds.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Tempo">Tempo Class</a><br /><a href="Overload_GSF_Media_Music_Tempo_CalculateNoteValueTime">CalculateNoteValueTime Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />