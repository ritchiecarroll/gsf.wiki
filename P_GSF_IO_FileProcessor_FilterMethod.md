# FileProcessor.FilterMethod Property 
 

Gets or sets the user-defined method by which to filter files before raising the <a href="E_GSF_IO_FileProcessor_Processing">Processing</a> event.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> FilterMethod { get; set; }
```

**VB**<br />
``` VB
Public Property FilterMethod As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ FilterMethod {
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ value);
}
```

**F#**<br />
``` F#
member FilterMethod : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FilterMethod();
function set_FilterMethod(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)

## See Also


#### Reference
<a href="T_GSF_IO_FileProcessor">FileProcessor Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />