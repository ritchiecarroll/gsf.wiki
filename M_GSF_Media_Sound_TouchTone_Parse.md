# TouchTone.Parse Method 
 

Converts the character representation of a touch tone key into an instance of the <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> key
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	key As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>
) As <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a>^ Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> key
)
```

**F#**<br />
``` F#
static member Parse : 
        key : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> -> <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.TouchTone.Parse = function(key);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />A character containing a touch tone key to convert.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a><br />An instance of the <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> class equivalent to the touch tone chracter contained in *key*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*key* is not a valid touch tone character.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_Sound_TouchTone">TouchTone Class</a><br /><a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />