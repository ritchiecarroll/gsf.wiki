# LogicalWriter Constructor (Stream, Boolean)
 

Creates a new instance of the <a href="T_GSF_PQDIF_Logical_LogicalWriter">LogicalWriter</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public LogicalWriter(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> leaveOpen = false
)
```

**VB**<br />
``` VB
Public Sub New ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	Optional leaveOpen As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
LogicalWriter(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> leaveOpen = false
)
```

**F#**<br />
``` F#
new : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        ?leaveOpen : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _leaveOpen = defaultArg leaveOpen false
*)
-> LogicalWriter
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.LogicalWriter = function(stream, leaveOpen);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream to write the PQDIF data to.</dd><dt>leaveOpen (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether to leave the stream open when disposing of the writer.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_LogicalWriter">LogicalWriter Class</a><br /><a href="Overload_GSF_PQDIF_Logical_LogicalWriter__ctor">LogicalWriter Overload</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />