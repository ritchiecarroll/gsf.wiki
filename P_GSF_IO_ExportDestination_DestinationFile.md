# ExportDestination.DestinationFile Property 
 

Path and file name of export destination.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/326b18eb" target="_blank">EditorAttribute</a>(typeof(<a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>), typeof(<a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>))]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> DestinationFile { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/326b18eb" target="_blank">EditorAttribute</a>(GetType(<a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>), GetType(<a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>))>
Public Property DestinationFile As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/326b18eb" target="_blank">EditorAttribute</a>(typeof(<a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>), typeof(<a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>))]
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ DestinationFile {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/326b18eb" target="_blank">EditorAttribute</a>(typeof(<a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>), typeof(<a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>))>]
member DestinationFile : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DestinationFile();
function set_DestinationFile(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_IO_ExportDestination">ExportDestination Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />