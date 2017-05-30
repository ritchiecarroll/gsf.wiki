# MultipleDestinationExporter.ExportTimeout Property 
 

Gets or sets the total allowed time in milliseconds for each export to execute.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)]
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ExportTimeout { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)>
Public Property ExportTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)]
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ExportTimeout {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)>]
member ExportTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ExportTimeout();
function set_ExportTimeout(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Set to Timeout.Infinite (-1) for no timeout.

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />