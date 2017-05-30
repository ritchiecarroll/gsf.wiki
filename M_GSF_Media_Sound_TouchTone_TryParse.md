# TouchTone.TryParse Method 
 

Converts the character representation of a touch tone key into an instance of the <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> class. A return value indicates whether the conversion succeeded.

**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> key,
	out <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> result
)
```

**VB**<br />
``` VB
Public Shared Function TryParse ( 
	key As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef result As <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> key, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a>^% result
)
```

**F#**<br />
``` F#
static member TryParse : 
        key : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        result : <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.TouchTone.TryParse = function(key, result);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />A character containing a touch tone key to convert.</dd><dt>result</dt><dd>Type: <a href="T_GSF_Media_Sound_TouchTone">GSF.Media.Sound.TouchTone</a><br />When this method returns, contains an instance of the <a href="T_GSF_Media_Sound_TouchTone">TouchTone</a> class equivalent to the touch tone key, if the conversion succeeded, or null if the conversion failed. The conversion fails if the *key* parameter is not a valid touch tone.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if s was converted successfully; otherwise, false.

## See Also


#### Reference
<a href="T_GSF_Media_Sound_TouchTone">TouchTone Class</a><br /><a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />