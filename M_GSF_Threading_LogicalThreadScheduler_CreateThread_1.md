# LogicalThreadScheduler.CreateThread Method (Int32)
 

Creates a new logical thread whose execution is managed by this scheduler.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Threading_LogicalThread">LogicalThread</a> CreateThread(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priorityLevels
)
```

**VB**<br />
``` VB
Public Function CreateThread ( 
	priorityLevels As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Threading_LogicalThread">LogicalThread</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Threading_LogicalThread">LogicalThread</a>^ CreateThread(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priorityLevels
)
```

**F#**<br />
``` F#
member CreateThread : 
        priorityLevels : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Threading_LogicalThread">LogicalThread</a> 

```

**JavaScript**<br />
``` JavaScript
function CreateThread(priorityLevels);
```


#### Parameters
&nbsp;<dl><dt>priorityLevels</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of levels of priority supported by the logical thread.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_LogicalThread">LogicalThread</a><br />A new logical thread managed by this scheduler.

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadScheduler">LogicalThreadScheduler Class</a><br /><a href="Overload_GSF_Threading_LogicalThreadScheduler_CreateThread">CreateThread Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />