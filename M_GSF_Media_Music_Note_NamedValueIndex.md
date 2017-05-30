# Note.NamedValueIndex Method 
 

Returns closest note value index (for <a href="T_GSF_Media_Music_NoteValue">NoteValue</a> or <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>) given the relative duration of a note.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> NamedValueIndex(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**VB**<br />
``` VB
Public Shared Function NamedValueIndex ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> NamedValueIndex(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**F#**<br />
``` F#
static member NamedValueIndex : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Note.NamedValueIndex = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Relative duration of the note.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Closest note value enumeration index given the relative duration of a note.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />