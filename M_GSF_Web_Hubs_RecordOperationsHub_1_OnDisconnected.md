# RecordOperationsHub(*T*).OnDisconnected Method 
 

Called when a connection disconnects from this hub gracefully or due to a timeout.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> OnDisconnected(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> stopCalled
)
```

**VB**<br />
``` VB
Public Overrides Function OnDisconnected ( 
	stopCalled As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>^ OnDisconnected(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> stopCalled
) override
```

**F#**<br />
``` F#
abstract OnDisconnected : 
        stopCalled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> 
override OnDisconnected : 
        stopCalled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> 
```

**JavaScript**<br />
``` JavaScript
function OnDisconnected(stopCalled);
```


#### Parameters
&nbsp;<dl><dt>stopCalled</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if stop was called on the client closing the connection gracefully; otherwise, `false`, if the connection has been lost for longer than the <a href="http://msdn2.microsoft.com/en-us/library/jj908485" target="_blank">DisconnectTimeout()</a>. Timeouts can be caused by clients reconnecting to another SignalR server in scale-out.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>

#### Implements
IHub.OnDisconnected(Boolean)<br />

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T) Class</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />