# SynchronizedOperationType Enumeration
 

Represents the available types of synchronized operations.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum SynchronizedOperationType
```

**VB**<br />
``` VB
Public Enumeration SynchronizedOperationType
```

**C++**<br />
``` C++
public enum class SynchronizedOperationType
```

**F#**<br />
``` F#
type SynchronizedOperationType
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.SynchronizedOperationType = function();
GSF.Threading.SynchronizedOperationType.createEnum('GSF.Threading.SynchronizedOperationType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Threading.SynchronizedOperationType.Short">**Short**</td><td>0</td><td><a href="T_GSF_Threading_ShortSynchronizedOperation">ShortSynchronizedOperation</a></td></tr><tr><td /><td target="F:GSF.Threading.SynchronizedOperationType.Long">**Long**</td><td>1</td><td><a href="T_GSF_Threading_LongSynchronizedOperation">LongSynchronizedOperation</a></td></tr><tr><td /><td target="F:GSF.Threading.SynchronizedOperationType.LongBackground">**LongBackground**</td><td>2</td><td><a href="T_GSF_Threading_LongSynchronizedOperation">LongSynchronizedOperation</a> with IsBackground set to `true`</td></tr><tr><td /><td target="F:GSF.Threading.SynchronizedOperationType.Mixed">**Mixed**</td><td>3</td><td><a href="T_GSF_Threading_MixedSynchronizedOperation">MixedSynchronizedOperation</a></td></tr><tr><td /><td target="F:GSF.Threading.SynchronizedOperationType.DedicatedForeground">**DedicatedForeground**</td><td>4</td><td><a href="T_GSF_Threading_DedicatedSynchronizedOperation">DedicatedSynchronizedOperation</a> with IsBackground set to `false`</td></tr><tr><td /><td target="F:GSF.Threading.SynchronizedOperationType.DedicatedBackground">**DedicatedBackground**</td><td>5</td><td><a href="T_GSF_Threading_DedicatedSynchronizedOperation">DedicatedSynchronizedOperation</a> with IsBackground set to `true`</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />