# Note.Damping Property 
 

Gets or sets the individual damping function used to lower the sound volume for this note over time. If this damping function is not defined, the damping algorithm of the song will be used for the note.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Media_Music_DampingFunction">DampingFunction</a> Damping { get; set; }
```

**VB**<br />
``` VB
Public Property Damping As <a href="T_GSF_Media_Music_DampingFunction">DampingFunction</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Media_Music_DampingFunction">DampingFunction</a>^ Damping {
	<a href="T_GSF_Media_Music_DampingFunction">DampingFunction</a>^ get ();
	void set (<a href="T_GSF_Media_Music_DampingFunction">DampingFunction</a>^ value);
}
```

**F#**<br />
``` F#
member Damping : <a href="T_GSF_Media_Music_DampingFunction">DampingFunction</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Damping();
function set_Damping(value);
```


#### Property Value
Type: <a href="T_GSF_Media_Music_DampingFunction">DampingFunction</a>

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />