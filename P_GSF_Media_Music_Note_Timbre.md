# Note.Timbre Property 
 

Gets or sets the individual tibre function used to synthesize the sounds for this note (i.e., the instrument). If this timbre function is not defined, the timbre of the song will be used for the note.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Media_Music_TimbreFunction">TimbreFunction</a> Timbre { get; set; }
```

**VB**<br />
``` VB
Public Property Timbre As <a href="T_GSF_Media_Music_TimbreFunction">TimbreFunction</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Media_Music_TimbreFunction">TimbreFunction</a>^ Timbre {
	<a href="T_GSF_Media_Music_TimbreFunction">TimbreFunction</a>^ get ();
	void set (<a href="T_GSF_Media_Music_TimbreFunction">TimbreFunction</a>^ value);
}
```

**F#**<br />
``` F#
member Timbre : <a href="T_GSF_Media_Music_TimbreFunction">TimbreFunction</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Timbre();
function set_Timbre(value);
```


#### Property Value
Type: <a href="T_GSF_Media_Music_TimbreFunction">TimbreFunction</a>

## Remarks
Set this value to null to use current timbre function of the song.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />