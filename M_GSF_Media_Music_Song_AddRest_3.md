# Song.AddRest Method (NoteValueBritish, Int32)
 

Add a rest for the given length for the current beat.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddRest(
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> restLength,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**VB**<br />
``` VB
Public Sub AddRest ( 
	restLength As <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>,
	dots As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void AddRest(
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> restLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**F#**<br />
``` F#
member AddRest : 
        restLength : <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> * 
        dots : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddRest(restLength, dots);
```


#### Parameters
&nbsp;<dl><dt>restLength</dt><dd>Type: <a href="T_GSF_Media_Music_NoteValueBritish">GSF.Media.Music.NoteValueBritish</a><br />Duration of wait specified as a note value.</dd><dt>dots</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total dotted note length extensions to apply.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_Music_Song">Song Class</a><br /><a href="Overload_GSF_Media_Music_Song_AddRest">AddRest Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />