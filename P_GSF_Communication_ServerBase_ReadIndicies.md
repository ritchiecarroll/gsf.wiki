# ServerBase.ReadIndicies Property 
 

Gets current read indices for received data buffers incremented at each <a href="M_GSF_Communication_ServerBase_Read">Read(Guid, Byte[], Int32, Int32)</a> call.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> ReadIndicies { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property ReadIndicies As <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
	Get
```

**C++**<br />
``` C++
protected:
property <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ ReadIndicies {
	<a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ get ();
}
```

**F#**<br />
``` F#
member ReadIndicies : <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_ReadIndicies();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />