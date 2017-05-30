# IsamDataFileBase(*T*).SaveOnClose Property 
 

Gets or sets a boolean value that indicates whether records loaded in memory are to be persisted to disk when the file is closed.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SaveOnClose { get; set; }
```

**VB**<br />
``` VB
Public Property SaveOnClose As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SaveOnClose {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member SaveOnClose : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_SaveOnClose();
function set_SaveOnClose(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
SaveOnClose will be effective only if records have been loaded in memory either manually by calling the <a href="M_GSF_IO_IsamDataFileBase_1_Load">Load()</a> method or automatically by settings <a href="P_GSF_IO_IsamDataFileBase_1_LoadOnOpen">LoadOnOpen</a> to true.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />