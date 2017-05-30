# QueryPacketBase.RequestIDs Property 
 

Gets a list of historian identifiers whose information is being requested.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> RequestIDs { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property RequestIDs As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ RequestIDs {
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ get ();
}
```

**F#**<br />
``` F#
member RequestIDs : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_RequestIDs();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)

## Remarks
A singe entry with ID of -1 can be used to request information for all defined historian identifiers.

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />