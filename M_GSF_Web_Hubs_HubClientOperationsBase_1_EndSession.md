# HubClientOperationsBase(*T*).EndSession Method 
 

Disposes any associated <a href="T_GSF_Web_Hubs_IHubClient">IHubClient</a> when SignalR session is disconnected.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void EndSession()
```

**VB**<br />
``` VB
Public Overridable Sub EndSession
```

**C++**<br />
``` C++
public:
virtual void EndSession()
```

**F#**<br />
``` F#
abstract EndSession : unit -> unit 
override EndSession : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function EndSession();
```


## Remarks
This method should be called within implementing SignalR hub when stop is called.

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_HubClientOperationsBase_1">HubClientOperationsBase(T) Class</a><br /><a href="Overload_GSF_Web_Hubs_HubClientOperationsBase_1_EndSession">EndSession Overload</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />