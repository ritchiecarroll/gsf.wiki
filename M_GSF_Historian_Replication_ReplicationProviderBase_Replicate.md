# ReplicationProviderBase.Replicate Method 
 

Replicates the <a href="T_GSF_Historian_IArchive">IArchive</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Replication">GSF.Historian.Replication</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Replicate()
```

**VB**<br />
``` VB
Public Function Replicate As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Replicate() sealed
```

**F#**<br />
``` F#
abstract Replicate : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Replicate : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Replicate();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the replication is successful; otherwise false.

#### Implements
<a href="M_GSF_Historian_Replication_IReplicationProvider_Replicate">IReplicationProvider.Replicate()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td><a href="P_GSF_Historian_Replication_ReplicationProviderBase_ArchiveLocation">ArchiveLocation</a> or <a href="P_GSF_Historian_Replication_ReplicationProviderBase_ReplicaLocation">ReplicaLocation</a> is null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Replication_ReplicationProviderBase">ReplicationProviderBase Class</a><br /><a href="N_GSF_Historian_Replication">GSF.Historian.Replication Namespace</a><br />