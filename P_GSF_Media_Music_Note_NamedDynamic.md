# Note.NamedDynamic Property 
 

Gets or sets the named dynamic (i.e., volume) for this note. If the dynamic is undefined, the dynamic of the song will be used.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Media_Music_Dynamic">Dynamic</a> NamedDynamic { get; set; }
```

**VB**<br />
``` VB
Public Property NamedDynamic As <a href="T_GSF_Media_Music_Dynamic">Dynamic</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Media_Music_Dynamic">Dynamic</a> NamedDynamic {
	<a href="T_GSF_Media_Music_Dynamic">Dynamic</a> get ();
	void set (<a href="T_GSF_Media_Music_Dynamic">Dynamic</a> value);
}
```

**F#**<br />
``` F#
member NamedDynamic : <a href="T_GSF_Media_Music_Dynamic">Dynamic</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_NamedDynamic();
function set_NamedDynamic(value);
```


#### Property Value
Type: <a href="T_GSF_Media_Music_Dynamic">Dynamic</a>

## Remarks
Set this value to undefined to use the current dynamic of the song.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />