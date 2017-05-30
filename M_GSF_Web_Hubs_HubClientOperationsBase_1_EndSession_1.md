# HubClientOperationsBase(*T*).EndSession Method (String)
 

Disposes any associated <a href="T_GSF_Web_Hubs_IHubClient">IHubClient</a> when SignalR session is disconnected.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void EndSession(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionID
)
```

**VB**<br />
``` VB
Public Shared Sub EndSession ( 
	connectionID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
static void EndSession(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionID
)
```

**F#**<br />
``` F#
static member EndSession : 
        connectionID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hubs.HubClientOperationsBase.EndSession = function(connectionID);
```


#### Parameters
&nbsp;<dl><dt>connectionID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />SignalR connection ID.</dd></dl>

## Remarks
This method should be called within implementing SignalR hub when stop is called.

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_HubClientOperationsBase_1">HubClientOperationsBase(T) Class</a><br /><a href="Overload_GSF_Web_Hubs_HubClientOperationsBase_1_EndSession">EndSession Overload</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />