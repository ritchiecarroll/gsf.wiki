# ProcessQueue(*T*).Sort Method (IComparer(*T*))
 

Sorts the elements in the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, using the specified comparer.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Sort(
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T> comparer
)
```

**VB**<br />
``` VB
Public Overridable Sub Sort ( 
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(Of T)
)
```

**C++**<br />
``` C++
public:
virtual void Sort(
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T>^ comparer
)
```

**F#**<br />
``` F#
abstract Sort : 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><'T> -> unit 
override Sort : 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><'T> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Sort(comparer);
```


#### Parameters
&nbsp;<dl><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The Generic.IComparer implementation to use when comparing elements, or null to use the default comparer: Generic.Comparer.Default.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The implementation of comparer caused an error during the sort. For example, comparer might not return 0 when comparing an item with itself.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>the comparer is null and the default comparer, Generic.Comparer.Default, cannot find an implementation of the IComparable generic interface or the IComparable interface for type T.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_Sort">Sort Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />