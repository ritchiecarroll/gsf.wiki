# ServerBase.ClientIDs Property 
 

Gets the IDs of clients connected to the server.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[] ClientIDs { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
Public Overridable ReadOnly Property ClientIDs As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>()
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
virtual property array<<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>>^ ClientIDs {
	array<<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>>^ get ();
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
abstract ClientIDs : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[] with get
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
override ClientIDs : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[] with get
```

**JavaScript**<br />
``` JavaScript
function get_ClientIDs();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[]

#### Implements
<a href="P_GSF_Communication_IServer_ClientIDs">IServer.ClientIDs</a><br />

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />