# ExportDestination Constructor (String, Boolean, String, String, String)
 

Constructs a new <a href="T_GSF_IO_ExportDestination">ExportDestination</a> given the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ExportDestination(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> destinationFile,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> connectToShare,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> domain = "",
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> userName = "",
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password = ""
)
```

**VB**<br />
``` VB
Public Sub New ( 
	destinationFile As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	connectToShare As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	Optional domain As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "",
	Optional userName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "",
	Optional password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = ""
)
```

**C++**<br />
``` C++
public:
ExportDestination(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ destinationFile, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> connectToShare, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ domain = L"", 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ userName = L"", 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password = L""
)
```

**F#**<br />
``` F#
new : 
        destinationFile : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        connectToShare : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?domain : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?userName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _domain = defaultArg domain ""
        let _userName = defaultArg userName ""
        let _password = defaultArg password ""
*)
-> ExportDestination
```

**JavaScript**<br />
``` JavaScript
GSF.IO.ExportDestination = function(destinationFile, connectToShare, domain, userName, password);
```


#### Parameters
&nbsp;<dl><dt>destinationFile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path and file name of export destination.</dd><dt>connectToShare</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines whether or not to attempt network connection to share specified in *destinationFile*.</dd><dt>domain (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Domain used to authenticate network connection if *connectToShare* is true.</dd><dt>userName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User name used to authenticate network connection if *connectToShare* is true.</dd><dt>password (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Password used to authenticate network connection if *connectToShare* is true.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_ExportDestination">ExportDestination Class</a><br /><a href="Overload_GSF_IO_ExportDestination__ctor">ExportDestination Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />