# ReplicationProviderBase.OnReplicationProgress Method 
 

Raises the <a href="E_GSF_Historian_Replication_ReplicationProviderBase_ReplicationProgress">ReplicationProgress</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Replication">GSF.Historian.Replication</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReplicationProgress(
	<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> replicationProgress
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReplicationProgress ( 
	replicationProgress As <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnReplicationProgress(
	<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ replicationProgress
)
```

**F#**<br />
``` F#
abstract OnReplicationProgress : 
        replicationProgress : <a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> unit 
override OnReplicationProgress : 
        replicationProgress : <a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReplicationProgress(replicationProgress);
```


#### Parameters
&nbsp;<dl><dt>replicationProgress</dt><dd>Type: <a href="T_GSF_ProcessProgress_1">GSF.ProcessProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br /><a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> to send to <a href="E_GSF_Historian_Replication_ReplicationProviderBase_ReplicationProgress">ReplicationProgress</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Replication_ReplicationProviderBase">ReplicationProviderBase Class</a><br /><a href="N_GSF_Historian_Replication">GSF.Historian.Replication Namespace</a><br />