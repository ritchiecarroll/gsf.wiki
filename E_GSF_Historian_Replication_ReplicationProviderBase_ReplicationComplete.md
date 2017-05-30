# ReplicationProviderBase.ReplicationComplete Event
 

Occurs when the process of replicating the <a href="T_GSF_Historian_IArchive">IArchive</a> is complete.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Replication">GSF.Historian.Replication</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a> ReplicationComplete
```

**VB**<br />
``` VB
Public Event ReplicationComplete As <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ ReplicationComplete {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
}
```

**F#**<br />
``` F#
abstract ReplicationComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>
override ReplicationComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>
```

**JavaScript**<br />
``` JavaScript
function add_ReplicationComplete(value);
function remove_ReplicationComplete(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">System.EventHandler</a>

#### Implements
<a href="E_GSF_Historian_Replication_IReplicationProvider_ReplicationComplete">IReplicationProvider.ReplicationComplete</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Replication_ReplicationProviderBase">ReplicationProviderBase Class</a><br /><a href="N_GSF_Historian_Replication">GSF.Historian.Replication Namespace</a><br />