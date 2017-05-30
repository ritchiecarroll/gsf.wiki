# Song.Dynamic Property 
 

Gets or sets the prevailing dynamic (i.e., volume) expressed as percentage in the range of 0 to 1 for the song. Individual notes can choose to override this dynamic.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Dynamic { get; set; }
```

**VB**<br />
``` VB
Public Property Dynamic As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Dynamic {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value);
}
```

**F#**<br />
``` F#
member Dynamic : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Dynamic();
function set_Dynamic(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Value must be expressed as a fractional percentage between zero and one.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_Music_Song">Song Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />