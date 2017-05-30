# MultipleDestinationExporter Constructor (String, Int32)
 

Initializes a new instance of the <a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter</a> class.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public MultipleDestinationExporter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingsCategory,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> exportTimeout
)
```

**VB**<br />
``` VB
Public Sub New ( 
	settingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	exportTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
MultipleDestinationExporter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingsCategory, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> exportTimeout
)
```

**F#**<br />
``` F#
new : 
        settingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        exportTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> MultipleDestinationExporter
```

**JavaScript**<br />
``` JavaScript
GSF.IO.MultipleDestinationExporter = function(settingsCategory, exportTimeout);
```


#### Parameters
&nbsp;<dl><dt>settingsCategory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The config file settings category under which the export destinations are defined.</dd><dt>exportTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The total allowed time in milliseconds for each export to execute.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="Overload_GSF_IO_MultipleDestinationExporter__ctor">MultipleDestinationExporter Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />