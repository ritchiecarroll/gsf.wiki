# PacketBase.Source Property 
 

Gets or sets the data source identifier of the frame image.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> Source { get; set; }
```

**VB**<br />
``` VB
Public Property Source As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> Source {
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract Source : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> with get, set
override Source : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Source();
function set_Source(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>

#### Implements
<a href="P_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2_Source">ISupportSourceIdentifiableFrameImage(TSourceIdentifier, TTypeIdentifier).Source</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketBase">PacketBase Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />