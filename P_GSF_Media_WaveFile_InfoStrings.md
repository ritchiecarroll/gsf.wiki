# WaveFile.InfoStrings Property 
 

Gets list of info strings available in this <a href="T_GSF_Media_WaveFile">WaveFile</a> if any were available during load; otherwise an empty dictionary.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> InfoStrings { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property InfoStrings As <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ InfoStrings {
	<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ get ();
}
```

**F#**<br />
``` F#
member InfoStrings : <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_InfoStrings();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)

## Remarks
The current implementation only allows reading of loaded <a href="T_GSF_Media_WaveFile">WaveFile</a> metadata tags, not updating them.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />