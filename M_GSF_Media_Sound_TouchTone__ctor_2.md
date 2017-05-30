# TouchTone Constructor (Int32)
 

Constructs a new <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> for specified touch tone key number.

**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TouchTone(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> key
)
```

**VB**<br />
``` VB
Public Sub New ( 
	key As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
TouchTone(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> key
)
```

**F#**<br />
``` F#
new : 
        key : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> TouchTone
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.TouchTone = function(key);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of touch tone to create (note that * = 10 and # = 11).</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*key* is not a valid touch tone number.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_Sound_TouchTone">TouchTone Class</a><br /><a href="Overload_GSF_Media_Sound_TouchTone__ctor">TouchTone Overload</a><br /><a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />