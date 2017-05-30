# IsamDataFileBase(*T*).Enabled Property 
 

Gets or sets a boolean value that indicates whether the file is currently enabled.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Enabled { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>>
Public Property Enabled As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Enabled {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value) sealed;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>>]
abstract Enabled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>>]
override Enabled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Enabled();
function set_Enabled(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_ISupportLifecycle_Enabled">ISupportLifecycle.Enabled</a><br />

## Remarks
Setting Enabled to true will open the file if it is closed, setting to false will close the file if it is open.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />