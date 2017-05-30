# ProcessQueue(*T*).Sort Method (Comparison(*T*))
 

Sorts the elements in the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, using the specified comparison.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Sort(
	<a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><T> comparison
)
```

**VB**<br />
``` VB
Public Overridable Sub Sort ( 
	comparison As <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a>(Of T)
)
```

**C++**<br />
``` C++
public:
virtual void Sort(
	<a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><T>^ comparison
)
```

**F#**<br />
``` F#
abstract Sort : 
        comparison : <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><'T> -> unit 
override Sort : 
        comparison : <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><'T> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Sort(comparison);
```


#### Parameters
&nbsp;<dl><dt>comparison</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">System.Comparison</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The comparison to use when comparing elements.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The implementation of comparison caused an error during the sort. For example, comparison might not return 0 when comparing an item with itself.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>comparison is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_Sort">Sort Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />